# ☸️ Kubernetes PaaS on NHN Cloud

NHN Cloud VM 5대에 kubeadm으로 클러스터를 직접 구축하고, 그 위에 트래픽, GitOps, 레지스트리, 스토리지, 모니터링을 올린 PaaS입니다.
이 저장소는 **Argo CD가 실제로 동기화하는 GitOps 저장소**이고, main에는 **CI 검사를 통과한 변경만** 들어갑니다.

[![validate-manifests](https://github.com/mirim-cha/paas-k8s-manifests/actions/workflows/validate-manifests.yml/badge.svg)](https://github.com/mirim-cha/paas-k8s-manifests/actions/workflows/validate-manifests.yml)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.29.15-326CE5?logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-3.0.23-EF7B4D?logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Grafana-E6522C?logo=prometheus&logoColor=white)

![PaaS 전체 구성도](overview.png)

| | |
|---|---|
| **기간** | 2026.11 구축, 2026.12 보완 (🆕) |
| **역할** | 단독 수행 (AI의 단계별 안내를 받고, 모든 명령은 직접 실행해 출력으로 확인) |

## ✨ 핵심

- **worker 장애 시 200 유지 실험**: Ingress Controller를 노드당 1개로 두고 worker 1대를 중지했습니다. 중지 직후 약 36~47초는 요청이 실패했고, Node가 NotReady로 바뀐 뒤부터 200을 유지했습니다. 원인(NotReady 전까지 죽은 Endpoint로 전달)과 개선안을 한계에 정리했습니다
- **검사를 통과한 것만 클러스터로** 🆕: PR마다 yamllint와 kubeconform을 필수 검사로 돌리고, 오타가 있는 PR은 merge 단계에서 막혀 클러스터에 닿지 않았습니다
- **진입점과 권한 최소화**: 외부 진입점 두 곳(HAProxy, Bastion)은 관리자 IP만 허용하고, 역할별 Security Group, 읽기 전용 Deploy Key, pull 전용 토큰을 썼습니다

## 🧱 구성

| 영역 | 구성 |
|---|---|
| Traffic | HAProxy L4가 워커의 고정 NodePort로 전달하고, F5 NGINX Ingress가 호스트별로 라우팅 |
| GitOps | Argo CD auto sync(prune, selfHeal), 읽기 전용 Deploy Key |
| CI 🆕 | 브랜치 보호, PR 필수 검사(yamllint, kubeconform 1.29.15 strict) |
| Registry | GHCR private, pull 전용 토큰, 이미지 digest 고정 🆕 |
| Storage | Bastion의 NFS와 csi-driver-nfs로 PVC 동적 프로비저닝(RWX) |
| Monitoring | kube-prometheus-stack, Alertmanager의 Slack 알림 |
| Workload 🆕 | gitops-demo 앱에 Probe, Resources, PDB, NetworkPolicy |

영역마다 정상 흐름을 확인했고, worker 중지, GHCR 인증 제거, NFS 서버 중지, 잘못된 매니페스트 PR로 장애를 일부러 일으켜 동작을 검증했습니다.

**한계**: 노드 장애 감지 지연(worker 중지 시 요청 실패 약 36~47초), PaaS의 TLS 미적용, 지원 종료 버전(Kubernetes 1.29, Argo CD 3.0, Calico 3.27), 단일 장애점(LB VM, NFS와 Bastion 겸용)이 남아 있습니다. externalTrafficPolicy Local과 노드마다 Controller(DaemonSet), cert-manager 기반 TLS, 마이너 버전 단계별 업그레이드, 이중화를 다음 단계로 정리했습니다.

## 🔗 관련 저장소

- [iaas-nhncloud-web-db](https://github.com/mirim-cha/iaas-nhncloud-web-db): NHN Cloud IaaS에서 HAProxy(TLS 종료), WEB, DB를 분리 구축
- [k8s-cluster-ops](https://github.com/mirim-cha/k8s-cluster-ops): 이 PaaS 이전 단계로, VMware VM에서 kubeadm 구축과 장애 재현 실습
