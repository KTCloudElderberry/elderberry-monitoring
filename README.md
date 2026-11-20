# monitoring

KT Cloud 관제 지대에서 **AWS(Active)·온프레미스(Standby)·Cloudflare 진입점**을 통합 감시하는 모니터링 스택입니다.
Pod 장애는 Discord로 알리고, AWS 사이트 장애는 진단 엔진을 호출해 DR 판단 근거를 제공합니다.

> 하이브리드 클라우드 기반 장애 진단 및 자동 복구 플랫폼
> 5팀 (KTCloudElderberry)

---

## 모니터링 흐름

| 순서 | 단계 | 내용 |
| --- | --- | --- |
| 1 | 수집 | Prometheus가 온프렘 수집기(직접), AWS Prometheus Agent(전달), Blackbox 외부 점검 결과를 모으고, Grafana가 CloudWatch를 조회한다 |
| 2 | 계산 | 가용성·지연 SLI, Error Budget 소진 속도, 사이트별 쿠폰 발급량을 recording rule로 미리 계산한다 |
| 3 | 판단 | 알림 규칙이 Pod 장애·자원 이상인지, AWS 사이트 장애인지 구분한다 |
| 4 | 알림 | Pod 장애·자원 이상은 Discord, AWS 사이트 장애·품질 저하는 Discord + 진단 엔진 웹훅 |
| 5 | 근거 제공 | 진단 엔진이 사이트 장애·Standby 안전 여부를 판단하고, 복구 엔진이 회복 여부를 검증할 때 Prometheus를 조회한다 |
| 6 | 시각화·기록 | Grafana로 서비스 품질, 하이브리드 상태, 장애·복구 타임라인, 쿠폰 정합성을 보여주고 MTTD·RTO·RPO 근거를 남긴다 |

---

## 구성

| 위치 | 구성 | 수집 방식 |
| --- | --- | --- |
| **KT 모니터링 VM** | Prometheus, Alertmanager, Grafana, Blackbox Exporter | 이 저장소 (Docker Compose) |
| 온프레미스 | node_exporter, kube-state-metrics, CNPG 메트릭, 쿠폰 앱 | KT Prometheus가 Tailscale로 **직접 수집** |
| AWS EKS | Prometheus Agent, 쿠폰 앱, kube-state-metrics, CNPG 메트릭 | Agent가 모은 뒤 KT로 **remote_write 전달** |
| AWS | CloudWatch | Grafana가 직접 조회 |
| 외부 | Cloudflare 서비스 도메인, AWS ALB | Blackbox가 외부에서 점검 |

온프렘은 Standby라 수집 대상이 적고 고정돼 있어 직접 수집하고, AWS는 Pod가 계속 바뀌어서 클러스터 안의 Agent가 먼저 모은 뒤 넘깁니다. Agent 모드는 저장·조회·알림 기능이 없어 EKS 부담이 적습니다.

### 버전

| 컴포넌트 | 이미지 | 비고 |
| --- | --- | --- |
| Prometheus | `prom/prometheus:v3.13.5` | LTS |
| Alertmanager | `prom/alertmanager:v0.35.0` | |
| Blackbox Exporter | `prom/blackbox-exporter:v0.29.1` | |
| Grafana | `grafana/grafana:13.3.1` | |
| AWS Agent | `kube-prometheus-stack` (Helm, `agentMode: true`) | 설정: `aws-agent/values-agent.yaml` |

### VM 사양

| 항목 | 값 |
| --- | --- |
| 위치 | KT Cloud KOR-Seoul M2 |
| OS | Rocky Linux 8.10 |
| 사양 | 2vCore / 2GB + Swap |
| 접속 | SSH (포트포워딩, 허용 IP만) |

### 컨테이너 메모리 제한

| 컨테이너 | 제한 |
| --- | --- |
| Prometheus | 768m |
| Grafana | 512m (256m에서는 디스크 재읽기로 화면이 느려짐) |
| Alertmanager | 128m |
| Blackbox | 64m |

---

## 디렉터리

```
monitoring/
├── docker-compose.yml
├── .env.example                  # 비밀값 목록 (실제 .env는 Git 제외)
├── prometheus/
│   ├── prometheus.yml            # 수집 대상
│   └── rules/
│       ├── recording.yml         # SLI·Error Budget·쿠폰 계산 규칙
│       └── alerts.yml            # 알림 규칙
├── alertmanager/
│   ├── alertmanager.yml          # 알림 라우팅
│   ├── templates/discord.tmpl    # Discord 메시지 형식
│   └── secrets/                  # 웹훅 URL 등 (Git 제외)
├── blackbox/
│   └── blackbox.yml              # 점검 모듈
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/          # Prometheus (uid 고정)
│   │   └── dashboards/           # 대시보드 폴더 자동 로드 설정
│   └── dashboards/               # 대시보드 JSON
└── aws-agent/
    └── values-agent.yaml         # AWS Prometheus Agent Helm 설정
```

---

## 실행 방법

모든 명령은 `/opt/monitoring`에서 실행합니다.

### 1. 사전 준비 (VM)

```bash
dnf -y install dnf-plugins-core
```

```bash
dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

```bash
dnf -y install docker-ce docker-ce-cli containerd.io docker-compose-plugin git jq --allowerasing
```

```bash
systemctl enable --now docker
```

Tailscale 가입 (`tag:kt` 인증키 필요, `--accept-routes` 필수). 인증키는 가입 후 폐기하고 문서·채팅에 남기지 않습니다.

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
| `alertmanager/secrets/diagnosis_webhook` | 진단 엔진 수신 주소 한 줄 |

### 4. 실행

```bash
docker compose up -d
```

```bash
docker compose ps
```

4개 컨테이너가 모두 `Up`이면 정상입니다.

### 5. 수집 확인

```bash
curl -sG localhost:9090/api/v1/query --data-urlencode 'query=up' | jq -r '.data.result[] | "\(.metric.job)\t\(.value[1])"'
```

모든 job이 `1`이면 정상입니다. 쿼리에 `{ }`가 들어가면 curl이 중괄호를 지우므로 반드시 `-G --data-urlencode` 형식을 씁니다.

---


## 라벨 규칙

진단, 복구 엔진이 이 라벨로 쿼리하므로 모든 수집 대상에 공통으로 붙입니다.

| 라벨 | 값 | 용도 |
| --- | --- | --- |
| `env` | `aws` / `onprem` | 사이트 구분 |
| `service` | `coupon` | SLI 계산 (Failover 후에도 이어지도록 `env`가 아닌 `service` 기준) |
| `node` | 서버 호스트 이름 (예: `onprem-cp`) | Tailscale SNAT로 `instance`가 라우터 IP로 보이는 문제 대응. node_exporter의 `nodename`과 같은 값으로 맞춤 |
| `category` | `pod` / `resource` / `site` / `quality` / `standby` / `tunnel` / `data` | 알림 분류 |
| `severity` | `critical` / `warning` / `info` | 알림 등급 |
| `target_name` | `service-domain`, `aws-alb`, `onprem-standby`, `tunnel-onprem` | Blackbox 점검 대상 |

kube-state-metrics 수집에는 `node` 라벨을 붙이지 않습니다. 지표에 원래 있는 `node`(Pod가 있는 노드) 값을 덮어쓰기 때문입니다.

---

## 수집 및 점검 대상

### Blackbox 외부 점검

| 대상 | target_name | 모듈 | 판단 |
| --- | --- | --- | --- |
| Cloudflare 서비스 도메인 | `service-domain` | `http_2xx` | 사용자 입장에서 서비스 가능 여부 |
| AWS ALB (원본) | `aws-alb` | `http_2xx` | Active 원본 생존 여부 |
| 온프렘 cloudflared 경로 | `onprem-standby` | `http_2xx` | Standby 수신 준비 여부 |
| 온프렘 노드 | `tunnel-onprem` | `tcp_connect` | KT ↔ 온프렘 Tailscale 터널 상태 |

AWS 터널 끊김은 Agent 지표가 끊기는 것으로 감지합니다 (`AWSMetricsMissing`).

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
| AWS·온프렘 | 쿠폰 앱 `/metrics` | 요청 수·응답 시간·상태 코드 (`http_request_duration_seconds`), 사이트별 발급 결과 (`coupon_issue_total`) |
| AWS | kube-state-metrics | Pod Ready, 재시작 횟수 |
| AWS | CNPG Primary·Standby | DB 상태, 복제 전송 |
| AWS | CloudWatch | EC2 CPU·네트워크 |

실제 중복 발급 여부는 지표가 아니라 DB 조회로 검증합니다.

---


## 대시보드

대시보드는 `grafana/dashboards/`에 JSON 파일로 관리하고, Grafana가 30초마다 자동으로 읽어옵니다 (Monitoring 폴더). VM을 새로 만들어도 저장소만 받으면 그대로 복구됩니다.

| 대시보드 | 내용 | 상태 |
| --- | --- | --- |
| 하이브리드 상태 | 수집 대상 상태, 도메인·ALB·온프렘 점검, 복제 지연, 터널 상태 | 초안 (수집 대상 상태) |
| 서비스 품질 | 가용성·지연 SLI, Error Budget 잔량, 목표 달성 여부 | 예정 |
| 장애·복구 타임라인 | 알림 → 승인 요청 → DB 승격 → 트래픽 전환 → 회복 시점 | 예정 |
| 쿠폰 정합성 | 사이트별 발급 수, 에러, DR 전후 비교 | 예정 |
| Node Exporter Full | 노드 CPU·메모리·디스크 상세 | Grafana.com ID `1860` Import (Git 미관리) |

새 대시보드 추가 방법

| 순서 | 할 일 |
| --- | --- |
| 1 | Grafana 화면에서 만들기 |
| 2 | Export → Export as JSON → 복사 |
| 3 | `grafana/dashboards/<이름>.json`으로 저장 (`jq empty <파일>`로 문법 확인) |
| 4 | 화면에서 만든 원본은 삭제 (중복 방지) |
| 5 | Git 커밋 |


## 보안

- `.env`, `alertmanager/secrets/*`는 `.gitignore`로 제외합니다. 비밀값은 Git에 올리지 않습니다.
- IP, 포트, 계정, 인증키 등 접속 정보는 README에 적지 않고 팀 노션 비공개 페이지에서 관리합니다.
- 모니터링 포트는 공인 IP에 열지 않고 Tailscale ACL로 허용된 기기에서만 접근합니다.

---


## 담당

| 이름 | 역할 |
| --- | --- |
| 김채원 | 모니터링 (Prometheus, Alertmanager, Grafana, Blackbox, SLO 알림 규칙) |
