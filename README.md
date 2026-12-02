# ☸️ Kubernetes PaaS on NHN Cloud

> NHN Cloud VM 5대에 **kubeadm 클러스터를 직접 올려** 트래픽부터 모니터링까지 PaaS로 구성하고, **일부러 고장 내며 검증**했습니다.
> 이 저장소는 **Argo CD가 실제로 동기화하는 GitOps 저장소**이고, main에는 **CI 검사를 통과한 변경만** 들어갑니다.

[![validate-manifests](https://github.com/mirim-cha/paas-k8s-manifests/actions/workflows/validate-manifests.yml/badge.svg)](https://github.com/mirim-cha/paas-k8s-manifests/actions/workflows/validate-manifests.yml)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.29.15-326CE5?logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-3.0.23-EF7B4D?logo=argo&logoColor=white)
![Calico](https://img.shields.io/badge/Calico-3.27_VXLAN-F7652F)
![NGINX](https://img.shields.io/badge/F5_NGINX_Ingress-5.5.4-009639?logo=nginx&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Grafana-E6522C?logo=prometheus&logoColor=white)

| | |
|---|---|
| **기간** | 2026.11 구축 · 2026.12 보완 (🆕) |
| **역할** | 단독 수행 (AI의 단계별 안내를 받고, 모든 명령은 직접 실행해 출력으로 확인) |
| **환경** | NHN Cloud VM 5대 · Bastion(+NFS) · HAProxy LB · Control Plane 1 · Worker 2 |

## ✨ 핵심

- **장애를 계층별로 측정** — worker 1대를 끄고 1초 간격으로 기록했다. HAProxy는 수 초, Node는 약 40초 뒤에 장애를 알아챘다
- **검사를 통과한 것만 클러스터로** 🆕 — PR과 required check(yamllint, kubeconform)를 거쳐야 main에 들어간다. 오타 PR은 merge 단계에서 막혀 클러스터에 닿지 않았다
- **기본값부터 의심** — 트러블슈팅 5건 중 4건이 직접 정하지 않은 기본값과 관련됐다

## 🗺️ 아키텍처

![PaaS 전체 구성도](overview.png)

- 외부 요청은 HAProxy(L4)가 워커의 고정 NodePort로 넘기고, 호스트별 라우팅은 Ingress(L7)가 맡는다
- 관리 경로는 Bastion 하나. kubectl, Helm, 노드 SSH 모두 Bastion에서만 쓴다

## 🧱 구성과 검증

| 영역 | 구성 | 검증 |
|---|---|---|
| Traffic | HAProxy L4(헬스체크) · F5 NGINX Ingress · 고정 NodePort | `web.lab.local` 200 OK ✅ |
| GitOps | Argo CD auto sync(prune, selfHeal) · 읽기 전용 Deploy Key | replicas 변경 커밋 자동 반영, 수동 scale은 selfHeal로 복귀 ✅ |
| CI 🆕 | 브랜치 보호 · required check(yamllint, kubeconform) | 모든 PR에서 검사, 통과해야 merge ✅ |
| Registry | GHCR private · pull 전용 토큰 · 이미지 digest 고정 🆕 | 시크릿 없으면 401, 있으면 Pulled ✅ |
| Storage | NFS + csi-driver-nfs (RWX) | Pod를 다른 노드로 옮겨도 데이터 유지 ✅ |
| Monitoring | kube-prometheus-stack · Alertmanager의 Slack 알림 | Slack으로 FIRING, RESOLVED 수신 ✅ |
| Workload 🆕 | Probe · Resources · PDB · NetworkPolicy | nginx-ingress에서는 200, default 네임스페이스에서는 timeout ✅ |

<details>
<summary><b>검증 화면</b></summary>

<table>
<tr>
<td><img src="verify-integrated-page.png" alt="통합 확인 페이지" width="400"></td>
<td><img src="verify-slack-alert.png" alt="Slack 알림" width="400"></td>
</tr>
<tr>
<td align="center">GHCR 이미지, Argo CD 배포, NFS 콘텐츠를 한 페이지로 확인</td>
<td align="center">Slack <code>#k8s-alerts</code> 알림</td>
</tr>
</table>

</details>

## 💥 장애 주입 5건

| 주입 | 결과 |
|---|---|
| worker01 VM 중지 | HAProxy는 수 초 만에 DOWN, Node는 약 40초 뒤 NotReady. 처음 약 35초 간헐 실패 후 모두 200 |
| GHCR 인증 제거 | 401 Unauthorized, ImagePullBackOff |
| NFS 서버 중지 | 새 Pod는 FailedMount, 기존 Pod는 I/O 대기 |
| Storage 설정 오류 3종 | 셋 다 PVC Pending. 원인은 Events와 CSI 로그에서 각각 확인 |
| 잘못된 매니페스트 PR 🆕 | kubeconform 실패로 merge 버튼 비활성. main과 클러스터는 그대로 |

<img src="verify-ci-blocked.png" alt="Required check 실패로 merge 버튼 비활성" width="480">

<details>
<summary><b>worker01 중지 타임라인</b></summary>

| 경과 | VM (콘솔) | HAProxy | Node (kubectl) | 사용자 (curl) |
|---|---|---|---|---|
| 0:07 | 중지 요청 | UP | Ready | 200 |
| 0:29 | SHUTOFF | DOWN | Ready | 000, 이후 간헐 000 |
| 1:11 | SHUTOFF | DOWN | NotReady | 200 |
| 2:52 | 시작 요청 | DOWN | NotReady | 200 |
| 3:14 | ACTIVE | DOWN | NotReady | 200 |
| 3:37 | ACTIVE | DOWN | Ready | 200 |
| 3:45 | ACTIVE | DOWN 1/2 | Ready | 200 |
| 5:17 | ACTIVE | UP | Ready | 200 |

- **인지** — HAProxy는 수 초, Node는 약 40초 뒤. VM이 SHUTOFF여도 Node는 한동안 Ready로 보인다
- **복구** — VM, Node, HAProxy 순서로 돌아옴. HAProxy `check` 기본값(inter 2s · fall 3 · rise 2)이라 헬스체크 1회 성공에 DOWN 1/2, 2회 성공에 UP

</details>

<details>
<summary><b>CI 로그 발췌</b></summary>

```text
apps/gitops-demo/deployment.yaml - Deployment web is invalid: problem validating schema. Check JSON formatting: jsonschema validation ...
... /v1.29.15-standalone-strict/deployment-apps-v1.json#' - at '/spec': additional properties 'replica' not allowed
Summary: 6 resources found in 6 files - Valid: 5, Invalid: 1, Errors: 0, Skipped: 0
Error: Process completed with exit code 1.
```

</details>

## 🧩 트러블슈팅 5건

> 5건 중 4건이 **직접 정하지 않은 기본값**과 관련됐다. 설치 직후 기본값부터 확인한다.

| | 증상 | 원인 | 조치 |
|---|---|---|---|
| ① | worker02 Pod만 재시작 1,261~2,546회 | 설정 파일이 비어 containerd 기본값 `SystemdCgroup = false` | 설정을 다시 만들고 true로 변경 |
| ② | 다른 노드의 Pod와 통신, DNS 실패 | SG에 VXLAN(4789) 누락(default SG가 가림), Calico CrossSubnet | 4789, 179 허용과 VXLAN Always를 함께 적용. 단독 원인은 분리하지 못함 |
| ③ | worker01 NodePort만 timeout | 차트 기본값 `externalTrafficPolicy: Local`, Controller는 worker02에만 | `Cluster`로 변경 |
| ④ | Prometheus Target 4개 DOWN | kubeadm 기본값으로 메트릭이 127.0.0.1에만 바인딩 | 0.0.0.0으로 열고 SG로 노드 간 접근만 허용 |
| ⑤ | Argo CD가 Synced인데 Progressing | NodePort 구성이라 Ingress ADDRESS가 비어 있음 | `external-status-address` 지정 |

<details>
<summary><b>상세 (확인 명령, 검증, 교훈)</b></summary>

#### ① cgroup 드라이버 불일치 — worker02 Pod만 재시작 1,261~2,546회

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

#### ② 노드 간 Pod 통신 실패 — 다른 노드의 CoreDNS에 닿지 않음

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

#### ③ NodePort timeout — worker01로 간 요청만 버려짐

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

#### ④ Prometheus Target 4개 DOWN — 컨트롤 플레인 메트릭 바인딩

- **증상** — controller-manager · scheduler · etcd · kube-proxy Target이 DOWN(connection refused).
- **원인** — kubeadm 기본값으로 메트릭이 `127.0.0.1`에만 바인딩.
- **조치** — static Pod manifest의 `--bind-address`(controller-manager · scheduler), `--listen-metrics-urls`(etcd)와 kube-proxy의 `metricsBindAddress`를 `0.0.0.0`으로 변경. 대신 **SG(node)로 노드 간 접근만 허용**.

```bash
sudo grep -n -E 'bind-address|listen-metrics-urls' /etc/kubernetes/manifests/*.yaml
```

- **검증** — 4개 Target 모두 UP.
- **교훈** — 바인딩을 넓히면 노출도 넓어진다. **열되, 범위는 SG로 좁힌다.**

#### ⑤ Argo CD Synced인데 Progressing — Ingress ADDRESS 비어 있음

- **증상** — Application `gitops-demo`가 `Synced`인데 Health가 `Progressing`에서 멈춤.
- **원인** — NodePort 구성이라 Ingress의 ADDRESS가 비어 있었다. Argo CD는 Ingress에 ADDRESS가 있어야 Healthy로 판정한다.
- **조치** — NGINX Ingress ConfigMap에 `external-status-address`(LB 사설 IP)를 지정 → 모든 Ingress에 ADDRESS 기록.
- **참고** — 처음 안내받은 Helm 키가 `helm show values`에 없어서, 적용 전에 공식 문서 기준 키로 바로잡았다.
- **검증** — `Synced` · `Healthy`.
- **교훈** — `Synced`(Git과 일치)와 `Healthy`(리소스 상태)는 별개 판정이다.

</details>

## 🔒 보안 설계

- 외부 진입점은 HAProxy 80/443과 Bastion 22 두 곳이고, 둘 다 **관리자 IP에서만** 열린다. web, argocd 🆕, grafana, prometheus, alertmanager는 모두 같은 Ingress를 거치므로 이 제한이 다섯 서비스에 똑같이 적용된다
- **역할별 SG 6개**를 조합하고, 내부 출발지는 IP 대신 SG로 지정했다. default SG는 제거했다
- Git은 읽기 전용 Deploy Key, 이미지는 pull 전용 토큰으로 받는다. Secret은 Git 밖에서 만든다
- 외부에서 가져오는 것은 고정한다. Action은 커밋 SHA, 도구는 SHA-256, 앱 이미지는 digest 🆕

<details>
<summary><b>네트워크 구성도와 Security Group 인바운드 규칙</b></summary>

![네트워크와 Security Group 구성도](architecture.png)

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

"모든 노드"는 master와 worker 2대. 차단도 확인했다. 관리자 PC에서 LB VM으로 SSH(22)는 막혔고, 관리자 IP가 아닌 LTE 망에서 LB 웹(80)은 시간 초과로 끝났다.

</details>

## 📌 한계와 다음 단계

| 한계 | 다음 단계 |
|---|---|
| TLS 미적용 (모든 서비스가 HTTP) | cert-manager로 TLS 적용 |
| 지원 종료 버전 (K8s 1.29, Argo CD 3.0, Calico 3.27) | 마이너 버전 단계별 업그레이드 |
| 단일 장애점 (Ingress Controller 1개, LB VM 1대, NFS와 Bastion 겸용) | Controller 2개와 PDB, LB 이중화, NFS 분리 |
| Prometheus 데이터가 NFS에 있음 (공식 문서상 미지원) | 로컬 스토리지 또는 remote write |

## 📂 저장소

- `apps/gitops-demo/` — Argo CD가 동기화하는 경로. deployment, service, ingress, pvc, networkpolicy 🆕, pdb 🆕
- `.github/workflows/validate-manifests.yml` — yamllint와 kubeconform(1.29.15 strict). 문법과 스키마를 보므로, 의미가 같은 들여쓰기 변경은 통과하고 없는 필드는 막는다

## 🔗 관련 저장소

- [iaas-nhncloud-web-db](https://github.com/mirim-cha/iaas-nhncloud-web-db) — NHN Cloud IaaS에서 HAProxy(TLS) · WEB · DB를 분리 구축
- [k8s-cluster-ops](https://github.com/mirim-cha/k8s-cluster-ops) — 이 PaaS 이전 단계. VMware VM에서 kubeadm 구축과 장애 재현 실습
