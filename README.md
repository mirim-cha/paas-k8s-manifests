# paas-k8s-manifests

NHN Cloud VM 위 kubeadm 클러스터(v1.29.15)의 앱 매니페스트 저장소입니다.
Argo CD가 `main` 브랜치를 클러스터에 자동 동기화하고, `main`에는 CI 검사를 통과한 PR만 들어갑니다.

[![validate-manifests](https://github.com/mirim-cha/paas-k8s-manifests/actions/workflows/validate-manifests.yml/badge.svg)](https://github.com/mirim-cha/paas-k8s-manifests/actions/workflows/validate-manifests.yml)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.29.15-326CE5?logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-3.0.23-EF7B4D?logo=argo&logoColor=white)

![PaaS 전체 구성도](overview.png)

## 1. 구조

```text
.
├── .github/workflows/
│   └── validate-manifests.yml   # CI: YAML 문법·스키마 검사
└── apps/
    ├── gitops-demo/             # 앱 web (nginx + NFS 콘텐츠)
    │   ├── deployment.yaml
    │   ├── service.yaml
    │   ├── ingress.yaml         # web.lab.local
    │   ├── pvc.yaml             # web-content (RWX)
    │   ├── networkpolicy.yaml
    │   └── pdb.yaml
    └── demo-app/                # 앱 demo-app (Flask)
        ├── deployment.yaml
        ├── service.yaml
        └── ingress.yaml         # demo.lab.local
```

`apps/` 아래 폴더 이름이 곧 namespace 이름입니다.

## 2. 배포 흐름

1. PR 생성
2. CI(`validate-manifests.yml`) 통과 (필수)
3. `main`에 merge
4. Argo CD가 `main`을 pull해 클러스터에 반영

- demo-app 이미지는 [paas-demo-app](https://github.com/mirim-cha/paas-demo-app)의 CI가 digest를 바꾸는 PR을 자동 생성
- 클러스터에서 kubectl로 직접 바꾼 값은 Argo CD selfHeal이 Git 값으로 복구

## 3. 구성 이유

| 영역 | 설정 | 이유 |
|---|---|---|
| GitOps | Git(GitHub) 기준 | 변경 이력·PR 검토·revert로 롤백. 코드·CI·이미지(GHCR)가 한곳 |
| | Argo CD pull 방식 | GitHub에 kubeconfig 없음, API 서버 외부 미개방 |
| | PR 필수 검사 | 자동 동기화라 깨진 YAML은 merge 전에 차단 |
| 트래픽 | Service | 바뀌는 Pod IP를 고정 이름으로 묶고, ready Pod만 연결(EndpointSlice) |
| | Ingress (IngressClass `nginx` = F5 NGINX Ingress Controller) | LB 하나로 들어온 여러 도메인을 Host로 분기. 커뮤니티 ingress-nginx는 은퇴 |
| | NetworkPolicy | web은 Ingress Controller namespace(`nginx-ingress`)의 TCP 80만 허용 |
| 배치 | topologySpreadConstraints (`nodeTaintsPolicy: Honor`) | 워커 2대에 2:1 분산. master를 계산에서 빼야 3번째 Pod가 Pending 안 됨 |
| | PodDisruptionBudget (`maxUnavailable: 1`) | drain 때 한 번에 1개만 내려감 |
| 헬스체크 | web: readiness `httpGet`, liveness `tcpSocket` | 콘텐츠 확인은 readiness, liveness는 프로세스만 → NFS 장애 때 재시작 반복 방지 |
| | readiness 5s 주기, liveness 10s 후 시작 | 문제 Pod는 EndpointSlice에서 빨리 빠지고, 기동 중 오판 재시작 방지 |
| 이미지 | digest 고정, imagePullSecret `ghcr-pull` | 항상 같은 이미지. private GHCR은 읽기 전용 토큰 Secret으로 pull |
| 자원 | CPU limit 없음 | CPU throttling 방지. 메모리 limit으로 노드 보호 |
| 스토리지 | PVC `web-content`: RWX(StorageClass `nfs-csi`), `readOnly` 마운트 | 두 노드의 Pod 3개가 같은 콘텐츠 공유. NFS에서 고치면 재배포 없이 반영 |

## 4. CI (validate-manifests.yml)

- yamllint(`relaxed`) + kubeconform(`-strict`, 1.29.15 스키마): YAML 문법과 없는 필드까지 검사
- 모든 PR에서 실행. `main` 보호: PR 필수, required check `validate`, 관리자 우회 금지
- checkout은 커밋 SHA로 고정, kubeconform은 sha256 확인 후 실행

## 5. 클러스터에서 따로 관리하는 것

- Secret `ghcr-pull`
- IngressClass `nginx`
- StorageClass `nfs-csi`
- Argo CD Application
- kube-prometheus-stack

## 6. 관련 저장소

- [paas-demo-app](https://github.com/mirim-cha/paas-demo-app): demo-app 코드와 CI
- [iaas-nhncloud-web-db](https://github.com/mirim-cha/iaas-nhncloud-web-db): NHN Cloud IaaS (HAProxy TLS 종료, WEB, DB)
- [k8s-cluster-ops](https://github.com/mirim-cha/k8s-cluster-ops): VMware VM에서 kubeadm 구축과 장애 재현
