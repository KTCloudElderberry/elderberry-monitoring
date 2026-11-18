# monitoring

KT Cloud 관제 지대에서 **AWS(Active)·온프레미스(Standby)·Cloudflare 진입점**을 통합 감시하는 모니터링 스택입니다.
Pod 장애는 Discord로 알리고, AWS 사이트 장애는 진단 엔진을 호출해 DR 판단 근거를 제공합니다.

> 하이브리드 클라우드 기반 장애 진단·자동 복구 플랫폼 · 5팀 (KTCloudElderberry)

---

## 모니터링 흐름

| 순서 | 단계 | 내용 |
| --- | --- | --- |
| ① | 수집 | Prometheus가 온프렘 수집기(직접), AWS 로컬 Prometheus(전달), Blackbox 외부 점검, CloudWatch 지표를 모은다 |
| ② | 계산 | 가용성·지연 SLI, Error Budget 소진 속도, 쿠폰 발급·중복 건수를 recording rule로 미리 계산한다 |
| ③ | 판단 | 알림 규칙이 Pod 장애·자원 이상인지, AWS 사이트 장애인지 구분한다 |
| ④ | 알림 | Pod 장애·자원 이상은 Discord, AWS 사이트 장애는 Discord·이메일 + 진단 엔진 웹훅 |
| ⑤ | 근거 제공 | 진단 엔진이 사이트 장애·Standby 안전 여부를 판단하고, 복구 엔진이 회복 여부를 검증할 때 Prometheus를 조회한다 |
| ⑥ | 시각화·기록 | Grafana로 서비스 품질, 하이브리드 상태, 장애·복구 타임라인, 쿠폰 정합성을 보여주고 MTTD·RTO·RPO 근거를 남긴다 |

---

## 구성

| 위치 | 구성 | 수집 방식 |
| --- | --- | --- |
| **KT 모니터링 VM** | Prometheus, Alertmanager, Grafana, Blackbox Exporter | 이 저장소 (Docker Compose) |
| 온프레미스 | node_exporter, kube-state-metrics, CNPG 메트릭 | KT Prometheus가 Tailscale로 **직접 수집** |
| AWS EKS | Prometheus(local), 앱 메트릭, kube-state-metrics, CNPG 메트릭 | 로컬에서 모은 뒤 **KT로 전달** |
| AWS | CloudWatch | Grafana가 직접 조회 |
| 외부 | Cloudflare 서비스 도메인, AWS ALB | Blackbox가 외부에서 점검 |

온프렘은 Standby라 수집 대상이 적고 고정돼 있어 직접 수집하고, AWS는 Pod가 계속 바뀌어서 클러스터 안에서 먼저 모은 뒤 넘깁니다.

### 버전

| 컴포넌트 | 이미지 | 비고 |
| --- | --- | --- |
| Prometheus | `prom/prometheus:v3.13.5` | LTS (2027.07까지 지원) |
| Alertmanager | `prom/alertmanager:v0.35.0` | |
| Blackbox Exporter | `prom/blackbox-exporter:v0.29.1` | |
| Grafana | `grafana/grafana:13.3.1` | |
| node_exporter (온프렘) | `v1.12.1` | 온프렘 VM에 설치 |

### VM 사양

| 항목 | 값 |
| --- | --- |
| 위치 | KT Cloud KOR-Seoul M2 |
| OS | Rocky Linux 8.10 |
| 사양 | 2vCore / 2GB + Swap |
| 접속 | SSH (공인 포트 2222 → 22, 허용 IP만) |

---

## 디렉터리

```
monitoring/
├── docker-compose.yml
├── .env.example                  # 비밀값 목록 (실제 .env는 Git 제외)
├── prometheus/
│   ├── prometheus.yml            # 수집 대상
│   └── rules/                    # recording·alert 규칙
├── alertmanager/
│   ├── alertmanager.yml          # 알림 라우팅
│   └── secrets/                  # 웹훅 URL 등 (Git 제외)
├── blackbox/
│   └── blackbox.yml              # 점검 모듈
└── grafana/
    └── provisioning/
        ├── datasources/          # Prometheus, CloudWatch
        └── dashboards/           # 대시보드 JSON
```

---

## 실행 방법

### 1. 사전 준비 (VM)

```bash
dnf -y install dnf-plugins-core
```

```bash
dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

```bash
dnf -y install docker-ce docker-ce-cli containerd.io docker-compose-plugin git --allowerasing
```

```bash
systemctl enable --now docker
```

Tailscale 가입 (`tag:kt` 인증키 필요, `--accept-routes` 필수)

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

```bash
tailscale up --authkey=<인증키> --advertise-tags=tag:kt --hostname=kt-monitoring --accept-routes
```

### 2. 저장소 받기

```bash
git clone https://github.com/KTCloudElderberry/monitoring.git /opt/monitoring
```

```bash
cd /opt/monitoring
```

### 3. 비밀값 설정

```bash
cp .env.example .env
```

| 파일 | 내용 |
| --- | --- |
| `.env` | `GF_ADMIN_PASSWORD` (Grafana 관리자 비밀번호, 최초 실행 시에만 적용) |
| `alertmanager/secrets/discord_webhook` | Discord 웹훅 URL 한 줄 |

```bash
echo "<Discord 웹훅 URL>" > alertmanager/secrets/discord_webhook
```

### 4. 실행

```bash
docker compose up -d
```

```bash
docker compose ps
```

4개 컨테이너가 모두 `Up`이면 정상입니다.

---

## 접속

| 서비스 | 포트 | 접속 방법 |
| --- | --- | --- |
| Grafana | 3000 | `http://kt-monitoring:3000` (Tailscale) · ID `admin` |
| Prometheus | 9090 | `http://kt-monitoring:9090` |
| Alertmanager | 9093 | `http://kt-monitoring:9093` |
| Blackbox | 9115 | 내부용 |

모든 포트는 **공인 IP에 열지 않고** Tailscale 대역에서만 접근합니다. Tailscale 연결 전에는 SSH 터널로 확인합니다.

```bash
ssh -p 2222 -L 3000:localhost:3000 -L 9090:localhost:9090 root@<KT 공인 IP>
```

---

## 라벨 규칙

진단·복구 엔진이 이 라벨로 쿼리하므로 모든 수집 대상에 공통으로 붙입니다.

| 라벨 | 값 | 용도 |
| --- | --- | --- |
| `env` | `aws` / `onprem` | 사이트 구분 |
| `service` | `coupon` | SLI 계산 (Failover 후에도 이어지도록 `env`가 아닌 `service` 기준) |
| `node` | 노드 이름 | Tailscale SNAT로 `instance`가 라우터 IP로 보이는 문제 대응 |

---

## 수집·점검 대상

### Blackbox 외부 점검

| 대상 | 모듈 | 판단 |
| --- | --- | --- |
| Cloudflare 서비스 도메인 | `http_2xx` | 사용자 입장에서 서비스 가능 여부 |
| AWS ALB (원본) | `http_2xx` | Active 원본 생존 여부 |
| 온프렘 cloudflared 경로 | `http_2xx` | Standby 수신 준비 여부 |
| 온프렘·AWS 노드 | `tcp_connect` | Tailscale 터널 상태 |

| 결과 조합 | 의미 |
| --- | --- |
| 도메인 실패 + ALB 실패 | AWS 원본 장애 → 사이트 장애 후보 |
| 도메인 실패 + ALB 정상 | Cloudflare 경로 문제 |
| 온프렘 점검 실패 | Standby 이상 → DR 불가 경고 |

### 내부 지표

| 위치 | 대상 | 주요 지표 |
| --- | --- | --- |
| 온프렘 | node_exporter | CPU, 메모리, 디스크 |
| 온프렘 | kube-state-metrics | 대기 Pod Ready |
| 온프렘 | CNPG | **복제 지연** (RPO, HOLD 판단) |
| AWS | 쿠폰 앱 `/metrics` | 요청 수, 응답 시간, 발급 수, 중복 발급 건수 |
| AWS | kube-state-metrics | Pod Ready, 재시작 횟수 |
| AWS | CNPG Primary·Standby | DB 상태, 복제 전송 |
| AWS | CloudWatch | EC2 CPU·네트워크 |

---

## SLO 목표

| 지표 | 목표 |
| --- | --- |
| 쿠폰 발급 API 가용성 | 99.5% (30일) |
| 응답 시간 | 요청의 99%가 300ms 이내 |
| MTTD | 2분 이내 |
| Pod 장애 MTTR | 3분 이내 |
| 사이트 전환 RTO | 5분 이내 |
| RPO | 1분 이내 |
| 쿠폰 중복 발급 | 0건 |

---

## 알림 라우팅

| 구분 | 알림 | 채널 |
| --- | --- | --- |
| Pod 장애 | PodCrashLooping, PodNotReady | Discord |
| 자원 | NodeHighCPU, DiskFull | Discord |
| **사이트 장애** | ServiceDomainDown, AWSOriginDown, AWSMetricsMissing | Discord + 이메일 + **진단 엔진 웹훅** |
| 품질 저하 | ErrorBudgetFastBurn | Discord + 진단 엔진 웹훅 |
| Standby | ReplicationLagHigh, StandbyNotReady | Discord |
| 터널 | TunnelDown | Discord |

AWS 사이트 장애 알림이 발생하면 하위 Pod 알림은 억제해 알림 폭주를 막습니다.

---

## 대시보드

| 대시보드 | 내용 |
| --- | --- |
| 서비스 품질 | 가용성·지연 SLI, Error Budget 잔량, 목표 달성 여부 |
| 하이브리드 상태 | 도메인·ALB·온프렘 점검, 복제 지연, 터널 상태, CloudWatch 지표 (상관관계 분석 화면) |
| 장애·복구 타임라인 | 알림 → 승인 요청 → DB 승격 → 트래픽 전환 → 회복 시점 |
| 쿠폰 정합성 | 발급 수, 남은 수량, 중복 발급 건수, DR 전후 비교 |

---

## 진행 상황

| 단계 | 내용 | 상태 |
| --- | --- | --- |
| Step 1 | KT 모니터링 VM, Docker, Tailscale 설치, 저장소 연동 | 완료 |
| Step 2 | 중앙 스택 실행 (Prometheus, Alertmanager, Grafana, Blackbox) | 진행 중 |
| Step 3 | 온프렘 수집기 연결 | 예정 |
| Step 4 | AWS 로컬 Prometheus 연결, CloudWatch 연동 | 예정 |
| Step 5 | Blackbox 외부 점검 | 예정 |
| Step 6 | SLI·Error Budget·쿠폰 지표 계산 규칙 | 예정 |
| Step 7 | 알림 규칙, Discord·이메일·진단 엔진 웹훅 | 예정 |
| Step 8 | Grafana 대시보드 4종 | 예정 |
| Step 9 | 진단·복구·실험 파트 쿼리 제공 | 예정 |

---

## 트러블슈팅

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| 컨테이너가 `permission denied`로 종료 | Rocky의 SELinux | 볼륨 마운트 끝에 `:Z` 추가 |
| Docker 설치 시 패키지 충돌 | 기본 설치된 podman | `--allowerasing` 옵션 |
| 온프렘·AWS 사설 IP 접근 불가 | 리눅스는 서브넷 경로를 기본으로 안 받음 | `tailscale up`에 `--accept-routes` |
| 여러 줄 명령어 붙여넣기 실패 | Xshell 붙여넣기 시 줄바꿈 누락 | 한 줄씩 실행 |
| `git push` 403 | Fine-grained 토큰의 Repository access가 Public으로 설정 | Resource owner를 `KTCloudElderberry`, 저장소 `monitoring` 선택, Contents Read and write |
| Grafana 비밀번호가 안 바뀜 | `.env` 값은 최초 실행 때만 적용 | Grafana 화면에서 변경 |

---

## 보안

- `.env`, `alertmanager/secrets/*`는 `.gitignore`로 제외합니다. 비밀값은 Git에 올리지 않습니다.
- 모니터링 포트는 공인 IP에 열지 않고 Tailscale ACL로 허용된 대역에서만 접근합니다.
- CloudWatch는 **읽기 전용 IAM 자격 증명**만 사용합니다.

---

## 담당

| 이름 | 역할 |
| --- | --- |
| 김채원 | 모니터링 (Prometheus, Alertmanager, Grafana, Blackbox, SLO 알림 규칙) |
