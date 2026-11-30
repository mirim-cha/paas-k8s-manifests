# paas-k8s-manifests
# Kubernetes PaaS 구축 (NHN Cloud)

NHN Cloud VM 5대에 kubeadm으로 클러스터를 만들고, 그 위에 트래픽, GitOps, 레지스트리, 스토리지, 모니터링 다섯 영역을 구성해 영역마다 동작과 장애를 검증한 PaaS입니다.
이 저장소는 Argo CD가 읽어 가는 GitOps 저장소이기도 합니다. `apps/` 아래 매니페스트를 바꾸면 Argo CD가 클러스터에 반영합니다.

[![validate-manifests](https://github.com/mirim-cha/paas-k8s-manifests/actions/workflows/validate-manifests.yml/badge.svg)](https://github.com/mirim-cha/paas-k8s-manifests/actions/workflows/validate-manifests.yml)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.29.15-326CE5?logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-3.0.23-EF7B4D?logo=argo&logoColor=white)
![Calico](https://img.shields.io/badge/Calico-3.27-F7652F)
![NGINX Ingress](https://img.shields.io/badge/NGINX_Ingress-5.5.4-009639?logo=nginx&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Grafana-E6522C?logo=prometheus&logoColor=white)

---

## 개요

| 항목 | 내용 |
|---|---|
| 기간 | 2026.11 |
| 역할 | 구축부터 검증까지 단독 수행. AI(Claude)의 단계별 안내를 받았고, 모든 명령은 직접 실행해 출력으로 확인함 |
| 환경 | NHN Cloud VM 5대 (Bastion 겸 NFS 서버 1, HAProxy 1, Control Plane 1, Worker 2), Ubuntu 24.04 |
| 버전 | Kubernetes 1.29.15 (kubeadm), containerd 2.2.1, Calico 3.27, Argo CD 3.0.23, F5 NGINX Ingress Controller 5.5.4, kube-prometheus-stack |

## 영역별 구성과 검증

| 영역 | 구성 | 검증한 것 |
|---|---|---|
| Traffic | HAProxy(L4)가 80, 443을 받아 워커 2대의 NGINX Ingress NodePort로 나누고 헬스체크 | 호스트 이름(web, app1, app2)별로 다른 앱이 응답 |
| GitOps | Argo CD가 읽기 전용 Deploy Key로 이 저장소를 읽고 auto sync(prune, selfHeal) | Git에서 replicas를 2에서 3으로 바꾸자 3분 안에 반영. kubectl로 5개로 늘리자 selfHeal이 바로 3개로 되돌림 |
| Registry | 이미지를 GHCR private 저장소에 올리고, 클러스터는 imagePullSecret으로 받음 | 시크릿 없이 배포하면 401 Unauthorized로 ErrImagePull. 시크릿을 넣은 뒤 워커의 containerd가 인증해 받음 |
| Storage | NFS 서버와 CSI 드라이버, 기본 StorageClass `nfs-csi`로 PVC를 동적 생성 (ReadWriteMany) | Pod를 지우고 다른 노드로 옮겨도 데이터 유지 |
| Monitoring | Prometheus, Grafana, Alertmanager. 직접 만든 알림 규칙을 Slack으로 전송 | 앱 Pod가 0개가 되자 Slack에 FIRING, 복구되자 RESOLVED 도착 |

Grafana, Prometheus, Alertmanager도 Ingress 호스트 이름으로 접속하게 구성했습니다.

### 통합 확인

한 페이지로 세 영역을 같이 확인했습니다. GHCR private 이미지의 nginx를 Argo CD가 배포하고, 페이지 내용은 NFS PVC에서 읽습니다.
NFS 서버에서 `index.html`만 고치자 재배포 없이 페이지가 새 내용으로 바뀌었습니다.

## 매니페스트 (`apps/gitops-demo`)

| 파일 | 내용 |
|---|---|
| `deployment.yaml` | nginx 3개 복제. `topologySpreadConstraints`로 노드마다 고르게 나누고, `nodeTaintsPolicy: Honor`로 taint가 있는 Control Plane은 분산 계산에서 뺌. GHCR 이미지를 `ghcr-pull` 시크릿으로 받고, 페이지 파일은 NFS PVC를 읽기 전용으로 마운트 |
| `service.yaml` | ClusterIP Service |
| `ingress.yaml` | 호스트 `web.lab.local`로 들어온 요청을 Service로 연결 (ingressClassName `nginx`) |
| `pvc.yaml` | `nfs-csi` StorageClass, 1Gi, ReadWriteMany |

## 배포 전 검사 (GitHub Actions)

auto sync에 prune을 켜 두면 Git에서 지운 리소스는 클러스터에서도 지워집니다. 그래서 잘못된 매니페스트가 main에 들어가기 전에 걸러야 합니다.
[`validate-manifests`](.github/workflows/validate-manifests.yml) 워크플로가 `apps/` 변경마다 두 가지를 검사합니다.

1. yamllint로 YAML 문법 검사
2. kubeconform으로 클러스터 버전(1.29.15)의 스키마에 맞는지 엄격 모드로 검사

외부 의존성은 버전을 고정했습니다. Action은 태그가 아니라 커밋 SHA로, 내려받는 검사 도구는 SHA-256 체크섬으로 확인합니다.

## 보안 설정

- 역할별(Bastion과 NFS, SSH, LB, 노드 공통, master, worker)로 Security Group을 나누고 기본 Security Group을 제거함. master에 열려 있던 불필요한 NodePort 허용 규칙도 정리함
- 외부에서 LB의 22번 포트로 접속이 막히는 것을 확인함
- master에 있던 관리 도구를 Bastion으로 옮겨 관리 경로를 한 곳으로 모음
- GHCR 토큰을 올리기용과 받기용으로 나누고, 클러스터가 쓰는 받기용은 `read:packages` 권한만 줌
- Argo CD의 Deploy Key는 읽기 전용. 초기 관리자 비밀번호를 바꾸고 초기 비밀번호 시크릿을 삭제함
- 토큰, 시크릿, Slack Webhook 주소는 저장소에 두지 않음

## 장애 검증

| 시나리오 | 결과 |
|---|---|
| Worker 1대 중지 | HAProxy 헬스체크가 그 노드를 DOWN으로 빼고 나머지 노드로 서비스를 이어감. 1초마다 보낸 요청 중 중지 직후 약 30초 동안 일부가 실패했고, 그 뒤로는 모두 200. 노드를 다시 켜자 UP으로 복귀 |
| GHCR 인증 실패 | 401 Unauthorized로 ErrImagePull, ImagePullBackOff. 컨테이너가 한 번도 실행되지 않아 RESTARTS는 0 |
| NFS 서버 중지 | 기존 Pod의 쓰기가 응답 없이 멈추고, 새 Pod는 마운트 시간 초과로 ContainerCreating에 머묾. 서버를 다시 켜자 쓰기가 다시 기록됨 |
| 없는 StorageClass 이름 | PVC가 Pending (StorageClass를 찾지 못함) |
| 없는 NFS 경로를 쓰는 StorageClass | 프로비저닝 실패 (mount exit status 32, No such file or directory) |
| 앱 Pod 0개 | 알림 규칙이 Slack에 FIRING, 복구 후 RESOLVED |

## 트러블슈팅

구축 중 만난 문제는 직접 정하지 않은 기본값에서 시작된 경우가 많았습니다. 그래서 설치 직후 기본값부터 점검하는 습관을 갖게 됐습니다.

<details>
<summary><b>1. Calico 설치 단계에서 worker의 Pod만 재시작을 반복함</b></summary>

- **증상**: Pod가 CrashLoopBackOff를 반복했고, worker 한 대의 재시작 횟수가 1,261~2,546회까지 쌓였습니다. master는 0회였습니다.
- **확인**: `containerd config dump`에서 해당 노드의 `SystemdCgroup`이 false였고, `config.toml`은 0바이트였습니다.
- **조치**: 기본 설정을 다시 생성해 `SystemdCgroup = true`로 바꾸고 containerd와 kubelet을 재시작한 뒤, 재시작이 멈춘 것까지 확인했습니다.
- **참고**: 빈 설정 파일이 생긴 이유는 패키지 설치가 실패한 상태에서 설정을 쓴 것으로 추정합니다.

</details>

<details>
<summary><b>2. Prometheus Target 4개가 DOWN</b></summary>

- **증상**: controller-manager, scheduler, etcd, kube-proxy의 Target이 DOWN이었습니다.
- **원인**: kubeadm 기본값으로 이 컴포넌트들의 메트릭이 127.0.0.1에만 열려 있었습니다.
- **조치**: `/etc/kubernetes/manifests`에서 controller-manager와 scheduler의 `--bind-address`, etcd의 `--listen-metrics-urls`를 바꾸고, kube-proxy는 ConfigMap의 `metricsBindAddress`를 바꾼 뒤 재시작했습니다. 네 Target 모두 UP이 됐습니다.

</details>

<details>
<summary><b>3. Ingress Controller가 없는 노드로 간 요청이 버려짐</b></summary>

- **증상**: HAProxy를 거친 요청 중 일부가 응답 없이 실패했습니다.
- **원인**: NGINX Ingress 차트의 `externalTrafficPolicy` 기본값(Local)은 Endpoint가 없는 노드로 온 요청을 버립니다.
- **조치**: 정책 값을 Cluster로 바꿔 어느 워커로 들어와도 처리되게 했습니다.

</details>

<details>
<summary><b>4. NFS 볼륨을 붙이자 403 Forbidden</b></summary>

- **증상**: nginx의 페이지 경로에 NFS PVC를 마운트하자 403 Forbidden이 나왔습니다.
- **원인**: 새로 만든 볼륨은 비어 있는데, 마운트하면 이미지 안의 기본 페이지 경로를 덮습니다. 보여줄 `index.html`이 없어 403이 됐습니다.
- **조치**: NFS 쪽 볼륨 경로에 `index.html`을 만들어 페이지가 나오는 것을 확인했습니다.

</details>

<details>
<summary><b>5. Argo CD가 Synced인데 Progressing에 머묾</b></summary>

- **증상**: Ingress를 배포한 뒤 Sync는 Synced인데 상태가 Progressing에서 넘어가지 않았습니다.
- **확인**: 안내받은 Helm 키가 `helm show values` 출력에 없다는 것을 확인했습니다.
- **조치**: 공식 문서 기준의 키로 바로잡아 해결했습니다.
- **배운 점**: AI의 답은 가설로 보고, 적용 전에 명령 출력으로 검증합니다.

</details>

## 한계와 다음 단계

| 한계 | 개선 방향 |
|---|---|
| Kubernetes 1.29, Argo CD 3.0, Calico 3.27은 지원이 끝난 계열 | 마이너 버전을 한 단계씩 올리는 업그레이드 (kubeadm은 버전 건너뛰기를 지원하지 않음) |
| PaaS 구간은 TLS 미적용 | cert-manager로 TLS 적용 (IaaS에서 만든 Private CA 경험 활용) |
| Worker 중지 직후 약 30초 동안 일부 요청 실패 | 실패 구간의 원인을 확인하고 감지 시간을 줄이는 설정 검토 |
| 메트릭 수집을 위해 바인딩 주소를 넓힘 | 메트릭 포트가 노드 사이에서만 열려 있는지 Security Group 재점검 |
| Prometheus 데이터가 NFS 위에 있음 | 전용 블록 스토리지로 분리 검토 |

## 관련 저장소

- [k8s-cluster-ops](https://github.com/mirim-cha/k8s-cluster-ops): 이 PaaS 이전에 VMware에서 진행한 kubeadm 클러스터 구축과 장애 재현 실습
- [iaas-nhncloud-web-db](https://github.com/mirim-cha/iaas-nhncloud-web-db): NHN Cloud IaaS에서 WEB과 DB를 분리 구축한 프로젝트
