> **목적**: WAS가 읽을 접속 정보를 Parameter Store에 넣고 Tomcat을 기동한 뒤, 웹 서버의 요청을 WAS 2대로 나누는 내부 ALB를 만든다.

| 항목 | 내용 |
| --- | --- |
| 선행 조건 | [03. WAS 서버](03-WAS-서버), [04. 데이터베이스 서버](04-데이터베이스-서버) 완료 |
| 필요 권한 | `pet-shared-was-group` |
| 작업 위치 | Systems Manager 콘솔, EC2 콘솔, WAS Session Manager 세션 |

## 절차

### 1. Parameter Store 파라미터 생성

Systems Manager → **Parameter Store** → **Create parameter**로 2개를 만든다.

| Name | Tier | Type | Data type | Value |
| --- | --- | --- | --- | --- |
| `/petclinic/prod/jdbc-url` | Standard | String | text | `jdbc-secretsmanager:mysql://<PROXY_ENDPOINT>:3306/petclinic?sslMode=REQUIRED` |
| `/petclinic/prod/secret-arn` | Standard | String | text | `pet-prod-db-sm`의 Secret ARN |

| JDBC URL 부분 | 의미 |
| --- | --- |
| `jdbc-secretsmanager:mysql://` | Secrets Manager JDBC 드라이버로 MySQL에 연결 |
| `<PROXY_ENDPOINT>` | RDS → Proxies → `pet-prod-db-proxy` → Proxy endpoints의 기본 엔드포인트 |
| `/petclinic` | DB 이름 |
| `?sslMode=REQUIRED` | TLS 연결 강제 (MySQL Connector/J 옵션) |

**기대 결과**: WAS 세션에서 아래 명령이 두 값을 출력한다.

```bash
aws ssm get-parameters --names /petclinic/prod/jdbc-url /petclinic/prod/secret-arn \
  --query 'Parameters[].[Name,Value]' --output table
```

### 2. Tomcat 기동 (WAS 2대 각각)

```bash
sudo systemctl start petclinic-tomcat
sudo journalctl -u petclinic-tomcat -n 100 --no-pager
curl -sI --connect-timeout 5 --max-time 10 http://127.0.0.1:8080/petclinic/ | head -1
systemctl is-enabled petclinic-tomcat
systemctl is-active petclinic-tomcat
```

**기대 결과**:

- 로그 끝에 `org.apache.catalina.startup.Catalina.start Server startup in [...] milliseconds`가 있다.
- `curl` 결과가 `HTTP/1.1 200`이다.
- `enabled`, `active`가 출력된다.

### 3. 대상 그룹 생성

EC2 → **Target groups** → **Create target group**

| 항목 | 값 |
| --- | --- |
| Target type | Instances |
| Target group name | `pet-prod-was-arm-tg` |
| Protocol / Port | HTTP / `8080` |
| IP address type / VPC | IPv4 / `pet-prod-net-vpc` |
| Protocol version | HTTP1 |
| Health check protocol / path | HTTP / `/petclinic/` |
| Health check port | Traffic port |
| Healthy threshold | `3` |
| Unhealthy threshold | `2` |
| Timeout | `5` 초 |
| Interval | `20` 초 |
| Success codes | `200` |
| Register targets | WAS 2대 선택, 포트 `8080` → **Include as pending below** |

**기대 결과**: 대상 그룹에 인스턴스 2개가 `unused` 상태로 등록된다 (ALB에 연결되기 전이라서).

### 4. 내부 ALB 생성

EC2 → **Load balancers** → **Create load balancer** → **Application Load Balancer**

| 항목 | 값 |
| --- | --- |
| Load balancer name | `pet-prod-was-arm-alb` |
| Scheme | **Internal** |
| Load balancer IP address type | IPv4 |
| VPC | `pet-prod-net-vpc` |
| Availability Zones and subnets | `ap-northeast-2a` → `pet-prod-alb-int-sn-2a`, `ap-northeast-2c` → `pet-prod-alb-int-sn-2c` |
| Security groups | `pet-prod-alb-int-sg` (`default` 제거) |
| Listener | HTTP : `80` → Forward to target groups → `pet-prod-was-arm-tg` |

**기대 결과**: ALB 상태가 `Active`이고, 대상 그룹의 두 대상이 1분 남짓 뒤 `healthy`가 된다. ALB의 **DNS name**(`internal-pet-prod-was-arm-alb-....elb.amazonaws.com`)을 기록한다 ([07. 웹 서버](07-웹-서버)에서 쓴다).

## 유의 사항

- **내부 ALB 서브넷**: 내부 ALB는 WAS 서브넷이 아니라 `pet-prod-alb-int-sn-*`에 둔다. WAS 서브넷(`/28`)은 IP가 11개뿐이라 ALB 요구(`/27` 이상, 여유 IP 8개 이상)를 맞추기 어렵고, 설계의 IP 계획과도 어긋난다.
- **Internal만으로는 접근 제한이 끝나지 않는다**: VPC 안의 다른 리소스도 internal ALB에 닿을 수 있다. `pet-prod-alb-int-sg`가 `pet-prod-web-sg`만 허용하는 것이 실제 제한이다.
- **ALB 동작 확인**: `alb-int-sg`가 웹 서버만 허용하므로 WAS에서 내부 ALB를 직접 호출할 수 없다. `whoami.jsp` 확인은 [07. 웹 서버](07-웹-서버) 8단계에서 한다.
- **ALB를 고른 이유**: 요청이 모두 HTTP이고 경로 기반 분기 여지가 있으며, 고정 IP나 UDP 요구가 없다. NLB가 필요한 조건이 없다.

## 참고 문서

- [Create an Application Load Balancer - Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html)
- [Health checks for Application Load Balancer target groups - Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
