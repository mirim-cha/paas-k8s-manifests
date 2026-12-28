# paas-k8s-manifests

NHN Cloud VM 위 kubeadm 클러스터(v1.29.15)의 앱 매니페스트 저장소입니다.
Argo CD가 `main` 브랜치를 클러스터에 자동 동기화하고, `main`에는 CI 검사를 통과한 PR만 들어갑니다.

[![validate-manifests](https://github.com/mirim-cha/paas-k8s-manifests/actions/workflows/validate-manifests.yml/badge.svg)](https://github.com/mirim-cha/paas-k8s-manifests/actions/workflows/validate-manifests.yml)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.29.15-326CE5?logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-3.0.23-EF7B4D?logo=argo&logoColor=white)

![PaaS 전체 구성도](overview.png)

## 1. 구조

```text
.github/workflows/
  validate-manifests.yml    # CI workflow: PR마다 YAML 문법·스키마 검사
apps/
  gitops-demo/              # 앱 web (namespace gitops-demo): nginx + NFS 콘텐츠
    deployment.yaml  service.yaml  ingress.yaml
    pvc.yaml  networkpolicy.yaml  pdb.yaml
  demo-app/                 # 앱 demo-app (namespace demo-app): Flask
    deployment.yaml  service.yaml  ingress.yaml
```

## 2. 배포 흐름

```text
PR → CI(validate-manifests.yml) 통과 필수 → merge → Argo CD가 main을 pull → 클러스터 반영
```

- demo-app 이미지: [paas-demo-app](https://github.com/mirim-cha/paas-demo-app) 저장소의 CI가 image digest를 바꾸는 PR을 자동 생성
- 클러스터에서 kubectl로 직접 바꾼 값: Argo CD selfHeal이 Git 값으로 복구

## 3. CI (validate-manifests.yml)

- yamllint (`relaxed` 규칙): YAML 문법
- kubeconform (`-strict`, Kubernetes 1.29.15 스키마): 없는 필드도 실패 처리
- 모든 PR에서 실행, 권한은 `contents: read`
- checkout action은 커밋 SHA로 고정, kubeconform 바이너리는 sha256 확인 후 실행
- `main` 브랜치 보호: PR 필수 · required check `validate`(이 workflow의 job) · 관리자 우회 금지

## 4. 구성 이유

| 영역 | 왜? | 답 |
|---|---|---|
| GitOps | Git(GitHub)을 기준으로 | 변경 기록·PR 검토·커밋 되돌리기로 롤백. 코드·CI·이미지 저장소(GHCR, GitHub Container Registry)가 한곳 |
| | Argo CD (pull 방식) | GitHub에 kubeconfig 없음, API 서버(6443) 외부 미개방. 읽기 전용 Deploy Key로 읽기만 |
| | PR 필수 검사 | 자동 동기화라 main = 클러스터. 깨진 YAML은 merge 전에 차단 |
| 트래픽 | Service | 바뀌는 Pod IP를 고정 이름으로 묶고, ready Pod 목록(EndpointSlice)을 자동 관리 |
| | Ingress (IngressClass `nginx` = F5 NGINX Ingress Controller) | 모든 도메인이 외부 LB(HAProxy) 하나로 들어와 Host로 분기. 커뮤니티 ingress-nginx는 은퇴 |
| | NetworkPolicy | web Pod는 Ingress Controller의 namespace(`nginx-ingress`)에서 오는 TCP 80만 허용. CNI(Calico)가 적용 |
| 배치 | topologySpreadConstraints (`nodeTaintsPolicy: Honor`) | 워커 2대에 2:1 분산. taint 있는 master를 계산에서 빼야 3번째 Pod가 Pending 안 됨 |
| | PodDisruptionBudget (`maxUnavailable: 1`) | drain 때 한 번에 1개만 내려감 |
| 헬스체크 | web: readiness `httpGet`, liveness `tcpSocket` | 콘텐츠 확인은 readiness(실패 시 EndpointSlice에서 빠져 트래픽만 제외). liveness는 프로세스만 확인 → NFS 장애 때 재시작 반복 방지 |
| | readiness 5s 주기, liveness 10s 후 시작 | 문제 Pod는 빨리 빼고, 기동 중 오판으로 재시작하지 않게 |
| 이미지 | image를 digest로 고정 | 태그는 재사용 가능 → 내용 해시로 같은 이미지 보장 |
| | imagePullSecret `ghcr-pull` | GHCR 이미지가 private. `read:packages` 토큰으로 클러스터에서 만든 Secret |
| 자원 | CPU limit 없음 | CPU throttling 방지. 메모리 limit으로 노드 보호 |
| 스토리지 | PVC `web-content`: RWX, StorageClass `nfs-csi` | 두 노드의 web Pod 3개가 같은 콘텐츠 공유 |
| | 콘텐츠 볼륨 `readOnly` 마운트 | nginx는 읽기만. 콘텐츠는 NFS에서 수정 → 재배포 없이 반영 |

## 5. 클러스터에서 따로 관리하는 것

- Secret `ghcr-pull`
- IngressClass `nginx` (F5 NGINX Ingress Controller Helm 설치 시 생성)
- StorageClass `nfs-csi` (csi-driver-nfs, 기본 StorageClass)
- Argo CD Application (이 저장소의 경로 → namespace 동기화 설정)
- 모니터링 kube-prometheus-stack (Helm)

## 6. 관련 저장소

- [paas-demo-app](https://github.com/mirim-cha/paas-demo-app): demo-app 코드와 CI
- [iaas-nhncloud-web-db](https://github.com/mirim-cha/iaas-nhncloud-web-db): NHN Cloud IaaS (HAProxy TLS 종료, WEB, DB)
- [k8s-cluster-ops](https://github.com/mirim-cha/k8s-cluster-ops): VMware VM에서 kubeadm 구축과 장애 재현
