# ☸️ Kubernetes PaaS on NHN Cloud

> NHN Cloud VM 5대에 **kubeadm 클러스터를 직접 구축**하고, 그 위에 **트래픽 · GitOps · 레지스트리 · 스토리지 · 모니터링**을 올린 PaaS.
> 영역마다 정상 흐름과 **장애 주입까지 검증**했습니다. 이 저장소는 **Argo CD가 실제로 동기화하는 GitOps 저장소**입니다.
> 2026.12에는 **CI 게이트**(PR 필수 검사)와 **워크로드 보호**(NetworkPolicy, PDB, Probe, 이미지 digest 고정)를 더했습니다.

[![validate-manifests](https://github.com/mirim-cha/paas-k8s-manifests/actions/workflows/validate-manifests.yml/badge.svg)](https://github.com/mirim-cha/paas-k8s-manifests/actions/workflows/validate-manifests.yml)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.29.15-326CE5?logo=kubernetes&logoColor=white)
![containerd](https://img.shields.io/badge/containerd-2.2.1-575757?logo=containerd&logoColor=white)
![Calico](https://img.shields.io/badge/Calico-3.27_VXLAN-F7652F)
![HAProxy](https://img.shields.io/badge/HAProxy-L4-106DA9)
![NGINX](https://img.shields.io/badge/F5_NGINX_Ingress-5.5.4-009639?logo=nginx&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-3.0.23-EF7B4D?logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Grafana-E6522C?logo=prometheus&logoColor=white)

---

## 📋 개요

| | |
|---|---|
| **기간** | 2026.11 구축 · 2026.12 보완 (🆕 표시) |
| **역할** | VM · Security Group 구성부터 클러스터 구축 · 검증 · 트러블슈팅까지 **단독 수행** (AI의 단계별 안내를 받고, 모든 명령은 직접 실행해 출력으로 확인) |
| **환경** | NHN Cloud · VPC · Public Subnet · VM 5대 · Ubuntu 24.04 |
| **구성** | Bastion(+NFS) · HAProxy LB · Control Plane 1 · Worker 2 |
| **결과** | 흐름 검증 **5** · 장애 주입 **5** · 트러블슈팅 **5** |

<details>
<summary><b>구성 요소 · 버전</b></summary>

| 영역 | 구성 | 버전 · 설정 |
|---|---|---|
| Cluster | kubeadm · containerd | v1.29.15 · 2.2.1 |
| CNI | Calico (tigera-operator) | v3.27 · VXLAN Always |
| LB | HAProxy (k8s-LB VM) | L4 mode tcp · check |
| Ingress | F5 NGINX Ingress Controller | 5.5.4 (chart 2.6.4) |
| Storage | NFS + csi-driver-nfs | NFSv4.1 · v4.13.6 |
| Registry | GHCR (private) | imagePullSecret |
| GitOps | Argo CD | v3.0.23 · auto sync |
| CI 🆕 | GitHub Actions + branch protection | yamllint · kubeconform (required check) |
| Monitoring | kube-prometheus-stack | Operator v0.76 · Slack |

</details>

## 🗺️ 아키텍처

![인프라 구성도](architecture.png)

- 외부 진입점은 **HAProxy 80/443**(서비스)과 **Bastion SSH 22**(관리) 두 곳. 둘 다 **관리자 IP(/32)에서만** 허용
- HAProxy(L4)가 워커 2대의 **고정 NodePort 30080/30443**으로 전달하고, 호스트별 라우팅은 Ingress(L7)가 담당
- kubectl · Helm은 **Bastion에서만** 실행하고, 노드 SSH도 Bastion 경유만 허용. Bastion은 NFS 서버 겸용

## 🧭 설계 & 보안

**① 트래픽 — L4 전달과 L7 라우팅 분리**

HAProxy는 L4(`mode tcp`)로 워커 NodePort에 전달하고, 능동 헬스체크(`check`)로 장애 워커를 자동 제외한다(OSS NGINX에서는 Plus 기능). CCM이 없어 LoadBalancer 타입 대신 고정 NodePort를 쓰고, Ingress Controller가 1개라 `externalTrafficPolicy: Cluster`로 어느 워커로 들어와도 처리되게 했다(트러블슈팅 ③). 커뮤니티 Ingress NGINX는 2026년 3월 은퇴해 이후 보안 패치가 없으므로 **F5 NGINX Ingress Controller**를 썼다.

Pod 네트워크는 Calico **VXLAN Always**로 항상 캡슐화한다. CrossSubnet은 같은 서브넷에서 캡슐화 없이 Pod IP로 보내는데, 클라우드 네트워크가 이를 막을 수 있다(트러블슈팅 ②).

**Ingress 공통 노출** — 서비스 5개(web, argocd 🆕, grafana, prometheus, alertmanager)는 모두 같은 HAProxy와 Ingress Controller를 거쳐 `*.lab.local` 호스트로 접속한다. 그래서 접근 제한과 TLS는 서비스별 설정이 아니라 다섯 개 모두에 똑같이 적용된다.
- **접근 제한** — LB의 SG가 80, 443을 관리자 IP 3개에서만 허용
- **TLS** — 아직 미적용(HTTP). 한계 표에 cert-manager로 개선할 항목으로 적었다
- **Argo CD만의 설정** — TLS 없이 Ingress 뒤에서 동작하도록 `server.insecure: true`로 HTTP 응답 🆕

**② GitOps · CI · 레지스트리 — Git이 기준, 검사를 통과한 것만, 권한은 최소로**

Argo CD auto sync(`prune` · `selfHeal`)로 Git을 source of truth로 두고, 클러스터에서 손으로 바꾼 것(drift)은 selfHeal로 되돌린다. Git 접근은 이 저장소 1개에 한정된 **읽기 전용 Deploy Key**, 이미지 pull은 **`read:packages`만 가진 토큰**을 쓴다. Secret은 Git 밖에서 직접 만들어 히스토리와 저장소 복제본에 비밀 값이 남지 않게 했다.

🆕 main은 **브랜치 보호**로 직접 커밋을 막았다. 변경은 PR로만 들어오고, required check(`validate`: yamllint, kubeconform)가 통과해야 merge된다. merge된 것만 Argo CD가 클러스터에 반영한다. 앱 이미지는 태그 대신 **digest(`@sha256`)로 고정**해, 같은 태그에 다른 이미지가 올라와도 배포되는 이미지는 바뀌지 않는다.

**③ 스토리지 · 모니터링 — 재시작해도 남는 데이터, 밖에서 받는 알림**

Bastion을 NFS 서버로 겸용하고(NFSv4로 2049만 개방, `no_root_squash`는 서브넷으로 범위 제한), csi-driver-nfs로 PVC마다 하위 디렉터리를 동적 프로비저닝한다(RWX). Prometheus TSDB도 PVC에 둬 Pod가 재시작돼도 남고, 알림은 Alertmanager → Slack `#k8s-alerts`로 받는다. kubeadm 기본값으로 127.0.0.1에만 열린 컨트롤 플레인 메트릭은 0.0.0.0으로 열되 **SG로 노드 간 접근만 허용**했다(트러블슈팅 ④).

**④ Security Group — 역할별 조합, 내부 출발지는 SG 참조**

역할별 SG 6개를 VM에 조합해 붙이고, VPC 내부 출발지는 IP 대신 **SG 참조**로 지정했다. default SG는 제거했다.

**인바운드 허용 규칙** (표에 적힌 접속만 허용하고, 나머지는 모두 차단)

| 받는 쪽 VM (붙인 SG) | 포트 | 접속을 허용한 곳 | 용도 |
|---|---|---|---|
| Bastion (bastion-nfs) | 22 | 관리자 IP 3개 | 관리자 SSH 접속 |
| Bastion (bastion-nfs) | 2049 | 모든 노드 | NFS 마운트 |
| LB VM (LB) | 80, 443 | 관리자 IP 3개 | 웹 접속 |
| master, worker 2대, LB VM (ssh) | 22 | Bastion | Bastion을 거친 SSH |
| master (master) | 6443 | 모든 노드, Bastion | Kubernetes API (kubectl) |
| master (master) | 2381, 10257, 10259 | 모든 노드 | etcd, controller-manager, scheduler 메트릭 |
| worker 2대 (worker) | 30080, 30443 | LB VM | HAProxy가 보내는 NodePort 요청 |
| 모든 노드 (node) | 179, 4789(UDP), 5473 | 모든 노드 | Calico 노드 간 통신 (BGP, VXLAN, Typha) |
| 모든 노드 (node) | 9100, 10249 | 모든 노드 | node-exporter, kube-proxy 메트릭 |
| 모든 노드 (node) | 10250 | 모든 노드 | kubelet API |

- **모든 노드**는 master와 worker 2대
- "접속을 허용한 곳"의 Bastion, LB VM, 모든 노드는 IP가 아니라 그 VM에 붙은 **SG로 지정**
- 차단도 직접 확인했다. 관리자 PC에서 LB VM으로 SSH(22) 접속은 막혔고, 관리자 IP가 아닌 LTE 망에서 LB 웹(80) 접속은 시간 초과로 끝났다

**⑤ 워크로드 보호 — 앱 Pod 단위의 안전장치** 🆕

| 설정 | 값 | 의도 |
|---|---|---|
| Probe | readiness `httpGet /`, liveness `tcpSocket 80` | 준비 안 된 Pod에는 트래픽을 보내지 않고, 응답 없는 컨테이너는 재시작 |
| Resources | requests cpu 50m, memory 64Mi / limits memory 128Mi | 스케줄링 기준을 정하고, Pod 하나가 노드 메모리를 독차지하지 못하게 |
| PDB | `maxUnavailable: 1` | drain 같은 자발적 중단 때 한 번에 1개까지만 내려감 |
| NetworkPolicy | nginx-ingress 네임스페이스에서 오는 TCP 80만 허용 | Ingress Controller를 거치지 않은 접근 차단 |

NetworkPolicy는 같은 요청을 출발 네임스페이스만 바꿔 확인했다. default에서는 timeout, nginx-ingress에서는 200(HTML).

<details>
<summary><b>NetworkPolicy 확인 출력</b></summary>

```text
$ kubectl run np-test -n default --rm -it --restart=Never --image=busybox:1.36 -- wget -qO- -T 3 http://web.gitops-demo.svc
wget: download timed out
pod default/np-test terminated (Error)

$ kubectl run np-test -n nginx-ingress --rm -it --restart=Never --image=busybox:1.36 -- wget -qO- -T 3 http://web.gitops-demo.svc
<!DOCTYPE html>
<html><head><meta charset="utf-8"><title>PaaS Integrated Test v2</title></head>
...
```

</details>

## ✅ 검증

**흐름 검증** — 영역마다 정상 흐름을 끝까지 따라가 확인

| 흐름 | 확인 방법 | 결과 |
|---|---|---|
| Traffic | 브라우저로 `web.lab.local` (HAProxy → NodePort → Ingress → Pod) | 200 OK ✅ |
| GitOps | Git에서 replicas 2 → 3 커밋 / `kubectl scale`로 5개 수동 변경 | auto sync로 3개 · selfHeal로 3개 복귀 ✅ |
| Registry | `kubectl describe pod` | GHCR private 이미지 Pulled ✅ |
| Storage | Pod 삭제 + `cordon`으로 다른 노드에 재배치 | `/data` 유지 · NFS의 `index.html` 수정 즉시 반영 ✅ |
| Monitoring | storage-app replicas 0 | Slack FIRING → RESOLVED ✅ |

<table>
<tr>
<td><img src="verify-integrated-page.png" alt="통합 확인 페이지" width="400"></td>
<td><img src="verify-slack-alert.png" alt="Slack 알림" width="400"></td>
</tr>
<tr>
<td align="center">GHCR 이미지 · Argo CD 배포 · NFS PVC 콘텐츠를 한 페이지로 확인</td>
<td align="center">Slack <code>#k8s-alerts</code> FIRING → RESOLVED</td>
</tr>
</table>

**장애 주입** — 일부러 고장을 내고 어디에서 어떻게 드러나는지 확인

| 주입 | 결과 |
|---|---|
| worker01 VM 중지 | HAProxy는 수 초 만에 DOWN, Node는 약 40초 뒤 NotReady. 사용자 요청은 처음 약 35초 간헐 실패 후 모두 200 |
| GHCR 인증 제거 | 401 Unauthorized → ImagePullBackOff |
| NFS 서버 중지 | 새 Pod는 FailedMount, 기존 Pod는 `/data` I/O 대기 |
| Storage 설정 오류 3종 | StorageClass 오타 · 없는 share 경로 · CSI controller 0 → 셋 다 PVC Pending. 원인은 Events와 CSI 로그에서 각각 확인 |
| 잘못된 매니페스트 PR 🆕 (`replicas`를 `replica`로 오타) | kubeconform이 실패(Valid 5, Invalid 1)해 required check가 막히고 merge 버튼이 비활성. main과 클러스터는 그대로 |

<img src="verify-ci-blocked.png" alt="Required check 실패로 merge 버튼 비활성" width="640">

<details>
<summary><b>CI 로그 발췌 (kubeconform)</b></summary>

```text
apps/gitops-demo/deployment.yaml - Deployment web is invalid: problem validating schema. Check JSON formatting: jsonschema validation ...
... /v1.29.15-standalone-strict/deployment-apps-v1.json#' - at '/spec': additional properties 'replica' not allowed
Summary: 6 resources found in 6 files - Valid: 5, Invalid: 1, Errors: 0, Skipped: 0
Error: Process completed with exit code 1.
```

</details>

<details>
<summary><b>worker01 중지 타임라인 — 계층별 인지 시점</b></summary>

| 경과 | VM (콘솔) | HAProxy | Node (kubectl) | 사용자 (curl) |
|---|---|---|---|---|
| 0:07 | 중지 요청 | UP | Ready | 200 |
| 0:29 | SHUTOFF | DOWN | Ready | 000 → 간헐 000 |
| 1:11 | SHUTOFF | DOWN | NotReady | 200 |
| 2:52 | 시작 요청 | DOWN | NotReady | 200 |
| 3:14 | ACTIVE | DOWN | NotReady | 200 |
| 3:37 | ACTIVE | DOWN | Ready | 200 |
| 3:45 | ACTIVE | DOWN 1/2 | Ready | 200 |
| 5:17 | ACTIVE | UP | Ready | 200 |

- **인지** — HAProxy는 수 초, Node는 약 40초 뒤. VM이 SHUTOFF여도 Node는 한동안 Ready로 보인다
- **복구** — VM → Node → HAProxy 순. HAProxy `check` 기본값(inter 2s · fall 3 · rise 2)이라 헬스체크 1회 성공에 DOWN 1/2, 2회 성공에 UP

</details>

## 🧩 트러블슈팅

> **진단 원칙** — 5건 중 4건이 **직접 정하지 않은 기본값**과 관련됐다. ①③④는 기본 설정값이 원인이었고, ②는 default SG가 누락을 가리고 있었다. 설치 직후 **기본값부터 확인**하고, 범위는 같은 노드 / 다른 노드처럼 **구간을 나눠** 좁힌다.

<details>
<summary><b>① cgroup 드라이버 불일치 — worker02 Pod만 재시작 1,261~2,546회</b></summary>

- **증상** — worker02의 Pod(calico-node · calico-typha · csi-node-driver · kube-proxy)만 재시작이 1,261~2,546회까지 쌓임.
- **확인** — `/etc/containerd/config.toml`이 **0 byte**. 설정 파일이 비어 containerd 기본값으로 돌고 있었다.
- **원인** — containerd 기본값 `SystemdCgroup = false` ≠ kubelet의 systemd cgroup 드라이버.
- **조치** — 기본 설정을 다시 만들어 `SystemdCgroup = true`로 바꾸고 containerd · kubelet 재시작.

```bash
ls -l /etc/containerd/config.toml                       # 0 byte
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
# SystemdCgroup = false → true 로 수정
sudo systemctl restart containerd && sudo systemctl restart kubelet
sudo containerd config dump | grep -n SystemdCgroup     # 실제 적용값 = true
```

- **검증** — 5시간 53분 동안 재시작 없음.
- **교훈** — 서비스가 `active`여도 정상은 아니다. **실제 적용된 설정**(config dump)까지 확인한다.
- **참고** — 4주차 실습([k8s-cluster-ops ①](https://github.com/mirim-cha/k8s-cluster-ops))에서도 같은 증상을 겪었다. 그때는 worker에 수정이 빠진 경우, 이번에는 설정 파일 자체가 비어 있던 경우다.

</details>

<details>
<summary><b>② 노드 간 Pod 통신 실패 — 다른 노드의 CoreDNS에 닿지 않음</b></summary>

- **증상** — 테스트 Pod(`dnstest`)에서 DNS 조회 시 `connection timed out; no servers could be reached`.
- **확인** — CoreDNS 2개가 모두 worker01에 있었고, worker01의 Pod에서는 조회 성공 → **노드 간 Pod 통신만 실패**.
- **원인** — SG 수신 규칙이 22뿐이라 VXLAN(4789/UDP) · BGP(179)가 막혀 있었고, IP Pool은 `vxlanMode: CrossSubnet`. default SG가 이 누락을 가리고 있었다.

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide   # CoreDNS 위치
kubectl get ippool -o yaml | grep -i vxlanMode                # CrossSubnet
```

- **조치** — `vxlanMode: Always`와 SG 4789/UDP · 179 허용을 **함께 적용**. 둘을 동시에 바꿔서, 어느 쪽이 단독 원인인지는 분리하지 못했다.
- **검증** — worker02에 고정한 Pod에서 `nslookup` 성공.
- **교훈** — 같은 노드 / 다른 노드로 나눠 테스트해 **overlay 구간**으로 범위를 좁혔다.

</details>

<details>
<summary><b>③ NodePort timeout — worker01로 간 요청만 버려짐</b></summary>

- **증상** — `worker01:30080`만 timeout(000). `worker02:30080`은 404 응답(Controller 도달).
- **확인** — Ingress Controller는 1개(worker02), Service의 `externalTrafficPolicy`는 차트 기본값 `Local`.
- **원인** — `Local`은 Endpoint(Controller Pod)가 없는 노드로 들어온 트래픽을 drop한다.
- **조치** — helm upgrade로 `Cluster`로 변경.

```bash
kubectl get svc -n nginx-ingress -o jsonpath='{.items[0].spec.externalTrafficPolicy}'   # Local
helm upgrade nginx-ingress oci://ghcr.io/nginx/charts/nginx-ingress \
  --version 2.6.4 -n nginx-ingress --reuse-values \
  --set controller.service.externalTrafficPolicy=Cluster
```

- **검증** — `worker01:30080` → 404 (Controller 도달).
- **교훈** — 차트 기본값은 **Controller 배치와 함께** 확인한다.

</details>

<details>
<summary><b>④ Prometheus Target 4개 DOWN — 컨트롤 플레인 메트릭 바인딩</b></summary>

- **증상** — controller-manager · scheduler · etcd · kube-proxy Target이 DOWN(connection refused).
- **원인** — kubeadm 기본값으로 메트릭이 `127.0.0.1`에만 바인딩.
- **조치** — static Pod manifest의 `--bind-address`(controller-manager · scheduler), `--listen-metrics-urls`(etcd)와 kube-proxy의 `metricsBindAddress`를 `0.0.0.0`으로 변경. 대신 **SG(node)로 노드 간 접근만 허용**.

```bash
sudo grep -n -E 'bind-address|listen-metrics-urls' /etc/kubernetes/manifests/*.yaml
```

- **검증** — 4개 Target 모두 UP.
- **교훈** — 바인딩을 넓히면 노출도 넓어진다. **열되, 범위는 SG로 좁힌다.**

</details>

<details>
<summary><b>⑤ Argo CD Synced인데 Progressing — Ingress ADDRESS 비어 있음</b></summary>

- **증상** — Application `gitops-demo`가 `Synced`인데 Health가 `Progressing`에서 멈춤.
- **원인** — NodePort 구성이라 Ingress의 ADDRESS가 비어 있었다. Argo CD는 Ingress에 ADDRESS가 있어야 Healthy로 판정한다.
- **조치** — NGINX Ingress ConfigMap에 `external-status-address`(LB 사설 IP)를 지정 → 모든 Ingress에 ADDRESS 기록.
- **참고** — 처음 안내받은 Helm 키가 `helm show values`에 없어서, 적용 전에 공식 문서 기준 키로 바로잡았다.
- **검증** — `Synced` · `Healthy`.
- **교훈** — `Synced`(Git과 일치)와 `Healthy`(리소스 상태)는 별개 판정이다.

</details>

## 💡 배운 점 & 개선 방향

**배운 점**
- 문제 5건 중 4건이 기본값과 관련됐다. 설치 직후 **기본값부터** 확인한다 (트러블슈팅 ①~④)
- 장애는 **계층마다 인지 시점이 다르다** — HAProxy 수 초, Node 약 40초 (worker01 중지)
- 증상이 같아도(PVC Pending) 원인에 따라 **확인할 곳이 다르다** — Events, CSI 로그
- 🆕 CI는 **문법과 스키마**를 본다. 의미가 같은 들여쓰기 변경은 경고만 나고 통과했고(yamllint relaxed), 없는 필드(`replica`)는 strict 스키마 검사에서 막혔다

**개선 방향**

| 한계 | 영향 | 개선안 |
|---|---|---|
| Ingress Controller 1개 | 재시작 · 노드 장애 시 접속 중단 | replicas 2 · topologySpread · PDB |
| LB VM 1대 | LB 장애 = 외부 접속 중단 | 관리형 NHN Cloud LB / HAProxy 이중화 |
| NFS · Bastion 겸용 | Bastion 장애 시 관리 · 저장 동시 중단 | NFS 별도 VM / 관리형 스토리지 |
| CoreDNS 2개 worker01 집중 | worker01 장애 시 DNS 중단 | topologySpread · anti-affinity |
| 역할 분리 미적용 (워커 2대) | 분리하면 역할마다 SPOF | 노드 증설 후 taint · nodeSelector |
| Prometheus 데이터가 NFS | 공식 문서상 NFS 미지원 | 로컬 스토리지 / remote write |
| TLS 미적용 (HTTP) | 평문 전송 | cert-manager + TLS |
| 지원 종료 버전 | K8s 1.29 · Argo CD 3.0 · Calico 3.27 | 마이너 버전 단계별 업그레이드 |

## 📂 저장소 구성

```text
apps/gitops-demo/              # Argo CD Application이 바라보는 경로
├── deployment.yaml            # nginx ×3 · topologySpread · NFS PVC(읽기 전용)
│                              # 🆕 이미지 digest 고정 · probe · resources
├── service.yaml               # ClusterIP
├── ingress.yaml               # web.lab.local 호스트 라우팅
├── pvc.yaml                   # nfs-csi · 1Gi · RWX
├── networkpolicy.yaml         # 🆕 nginx-ingress 네임스페이스의 TCP 80만 허용
└── pdb.yaml                   # 🆕 maxUnavailable 1
.github/workflows/
└── validate-manifests.yml     # yamllint + kubeconform (K8s 1.29.15 strict)
```

- `prune`이 켜져 있어 Git의 실수가 그대로 클러스터에 반영된다. 그래서 main은 브랜치 보호로 막고, 모든 PR에서 **yamllint**(문법)와 **kubeconform**(1.29.15 스키마)을 required check로 돌린다 🆕
- 외부 의존성은 고정 — Action은 태그 대신 **커밋 SHA**, 내려받는 도구는 **SHA-256**, 앱 이미지는 **digest** 🆕

## 🔗 관련 저장소

- [iaas-nhncloud-web-db](https://github.com/mirim-cha/iaas-nhncloud-web-db) — NHN Cloud IaaS에서 HAProxy(TLS) · WEB · DB를 분리 구축
- [k8s-cluster-ops](https://github.com/mirim-cha/k8s-cluster-ops) — 이 PaaS 이전 단계. VMware VM에서 kubeadm 구축과 장애 재현 실습
