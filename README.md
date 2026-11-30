# paas-k8s-manifests
# GitHub 점검 (2026-11-30)

## 확인한 공개 상태 (11/30 14시 30분경, 공개 저장소를 직접 받아서 확인)
- 공개 repo 3개: iaas-nhncloud-web-db(커밋 9개, 11/18), k8s-cluster-ops(커밋 2개, 11/18), paas-k8s-manifests(커밋 9개, 11/24~25). 11/25 이후 변경 없음
- 프로필 README, bio, 고정 repo 없음. 세 repo 모두 Topics 없음. paas-k8s-manifests는 About 설명도 없음
- 전체 커밋 이력에서 토큰, Webhook, 비밀번호, 실제 IP, 회사 이름 흔적을 찾지 못함. Secret 값은 `<set-at-deploy>`만 있음
- 커밋 작성자 이메일이 실제 주소로 공개돼 있음

## 문제와 판단
1. k8s-cluster-ops의 "다음 단계: PaaS 설계(구축 예정)" 섹션과 paas-design.png가 제출 서류의 PaaS 구축 내용(HAProxy L4, VM 5대)과 어긋남. 개요의 "Worker 1~2"도 부정확(실제 Worker 1)
2. paas-k8s-manifests는 서류 1번 경험(PaaS)의 실제 GitOps 저장소인데 README가 제목 한 줄이라 증거 역할을 못 함
3. 커밋 이력 정리는 하지 않기로 판단. force push가 필요하고, paas는 Argo CD가 읽는 저장소라 위험함

## PaaS 정리 문서(사진 133장, 11/30 채팅에 첨부)에서 확인한 것
- Argo CD Application gitops-demo: repo paas-k8s-manifests, path `apps/gitops-demo`, automated(prune, selfHeal). 워크플로 추가는 안전
- Argo CD 접속: master에서 `kubectl port-forward svc/argocd-server -n argocd 8080:443`과 argocd CLI 로그인. 초기 비밀번호를 바꾸고 initial-admin-secret 삭제함. argocd-server는 ClusterIP이고 Ingress 없음
- 검증 결과: Git replicas 2에서 3 반영(3분 이내), kubectl scale 5를 selfHeal이 3으로 되돌림. 시크릿 없이 GHCR pull 시 401. NFS 데이터 Pod 재배치 후 유지. Worker01 중지 시 HAProxy가 DOWN 처리, 1초 간격 요청 중 중지 직후 약 30초 동안 일부 실패(000) 뒤 모두 200. NFS 서버 중지 시 쓰기 멈춤과 FailedMount, 재시작 후 재개. 잘못된 StorageClass 이름은 Pending, 없는 NFS 경로는 mount exit 32. StorageAppDown 규칙으로 Slack FIRING과 RESOLVED. 외부에서 LB 22번 접속 차단 확인. 역할별 Security Group 6개
- Grafana, Prometheus, Alertmanager는 kube-prometheus-stack으로 설치, Ingress 호스트로 접속
- 주의: 문서 본문에 GitHub 토큰 2개(GHCR 올리기용, 받기용)가 평문으로 있음. 폐기 필요. 이 문서는 어디에도 올리지 않음

## 11/30에 전달한 파일
- paas-k8s-manifests_README.md (위 문서 기준으로 다시 씀): 영역별 구성과 검증, 통합 확인, 매니페스트, 배포 전 검사, 보안 설정, 장애 검증 6건, 트러블슈팅 5건, 한계 5건
- k8s-cluster-ops_README.md: Worker 1로 수정, PaaS 설계 섹션을 지우고 paas 저장소 링크로 대체, community ingress-nginx 지원 종료를 한계로 추가, 기호와 이모지 제거
- validate-manifests.yml: yamllint와 kubeconform(Kubernetes 1.29.15 strict). actions/checkout v7.0.1 커밋 SHA 고정, kubeconform v0.8.0 SHA-256 확인. 현재 매니페스트 4개가 1.29.15 strict 스키마를 통과함을 Python jsonschema로 확인. kubeconform 실행 파일은 이 작업 환경에서 실행이 막혀 돌려보지 못함

## 추론이 들어간 문장 (사용자 확인 필요)
- 트러블슈팅 3의 증상 문장과 조치 값(Cluster)
- 트러블슈팅 4(403)의 원인 설명은 마운트 동작과 화면으로 판단한 것
- Worker 중지 때 약 30초 실패의 원인: 노드가 NotReady로 판정되기 전까지 다른 노드가 중지된 노드의 Pod로 요청을 보낸 것으로 추정(externalTrafficPolicy Cluster). README에는 원인을 쓰지 않음
- 한계 표의 Prometheus 분리, 메트릭 포트 Security Group 재점검은 제안

## 남은 작업
- 업로드 순서: 워크플로 추가와 실행 확인, paas README 교체, About과 Topics, k8s README 교체와 paas-design.png 삭제, bio와 고정 repo, 이메일 비공개 설정
- 토큰 2개 폐기와 받기용 새 토큰으로 ghcr-pull 시크릿 재생성
- 실제 구성(HAProxy L4)을 그린 구성도가 없음. 있으면 마스킹해서 paas README에 추가
- 선택: 핵심 증거 화면 2~3장(selfHeal, Slack 알림, 통합 확인 페이지)을 IP 가려서 README에 추가
- 다음 추가 후보: 1월 "점검, 조치, 재점검" 프로젝트를 새 repo로 (도구 실행 결과가 나온 뒤에 올림)
