> **목적**: CloudFront의 요청을 받을 internet-facing ALB를 만들고, 웹 서버를 Auto Scaling 그룹으로 운영한다.

| 항목 | 내용 |
| --- | --- |
| 선행 조건 | [07. 웹 서버](07-웹-서버) 완료 |
| 필요 권한 | `pet-shared-web-group`, `pet-shared-sec-group-all-02` |
| 작업 위치 | EC2 콘솔 |

## 절차

### 1. 대상 그룹 생성

EC2 → **Target groups** → **Create target group**

| 항목 | 값 |
| --- | --- |
| Target type | Instances |
| Target group name | `pet-prod-web-alb-tg` |
| Protocol / Port | HTTP / `80` |
| IP address type / VPC | IPv4 / `pet-prod-net-vpc` |
| Health check protocol / path | HTTP / `/` (추측: 원본에 없음, 기본값) |
| Register targets | 웹 서버 2대, 포트 `80` → **Include as pending below** |

**기대 결과**: 대상 그룹에 인스턴스 2개가 등록된다.

### 2. 외부 ALB 생성

EC2 → **Load balancers** → **Create load balancer** → **Application Load Balancer**

| 항목 | 값 |
| --- | --- |
| Load balancer name | `pet-prod-web-alb` (추측: 개발 환경 `pet-dev-web-elb` 기준) |
| Scheme | **Internet-facing** |
| Load balancer IP address type | IPv4 |
| VPC | `pet-prod-net-vpc` |
| Availability Zones and subnets | `ap-northeast-2a` → `pet-prod-alb-ext-sn-2a`, `ap-northeast-2c` → `pet-prod-alb-ext-sn-2c` |
| Security groups | `pet-prod-alb-ext-sg` (`default` 제거) |
| Listener | HTTP : `80` → Forward to target groups → `pet-prod-web-alb-tg` |

**기대 결과**: ALB 상태가 `Active`이고 대상 2개가 `healthy`다. 로컬 PC에서 ALB DNS 이름으로 접속하면 응답 없이 시간 초과된다 (보안 그룹이 CloudFront만 허용).

### 3. 웹 AMI 생성

EC2 → `pet-prod-web-ec2-2a` → **Actions** → **Image and templates** → **Create image**

| 항목 | 값 |
| --- | --- |
| Image name | `pet-prod-web-ec2-img-v1` (추측) |
| Instance volumes | 8 GiB (기본값) |

**기대 결과**: AMI 상태가 `Available`이다.

### 4. 시작 템플릿 생성

| 항목 | 값 |
| --- | --- |
| Launch template name | `pet-prod-web-lt` (추측) |
| Auto Scaling guidance | 체크 |
| AMI | My AMIs → 3단계 AMI |
| Instance type | `t4g.micro` |
| Key pair | Don't include |
| Subnet | Don't include in launch template |
| Security groups | `pet-prod-web-sg` |
| Advanced details → IAM instance profile | `pet-shared-net-role-ec2-cwa-ssm` |

**기대 결과**: 시작 템플릿 버전 1이 생성된다.

### 5. Auto Scaling 그룹 생성

[06. WAS Auto Scaling](06-WAS-Auto-Scaling) 3~5단계와 같은 방법으로 만들고, 아래 값만 바꾼다.

| 항목 | 값 |
| --- | --- |
| Auto Scaling group name | `pet-prod-web-asg` |
| Launch template | `pet-prod-web-lt` |
| Subnets | `pet-prod-web-sn-2a`, `pet-prod-web-sn-2c` |
| Target group | `pet-prod-web-alb-tg` |
| 그 밖의 값 (용량, 정책, 상태 검사, 유지 관리 정책) | WAS와 같음 (추측: 원본에 값 없음) |

**기대 결과**: 대상 그룹 `pet-prod-web-alb-tg`의 모든 대상이 `healthy`다.

## 유의 사항

- **외부 ALB 보안 그룹**: 원본 웹 절차서는 ALB 보안 그룹에 `0.0.0.0/0`의 80번을 열었다. 설계 Ver. 4에서는 [02. 네트워크](02-네트워크)에서 만든 `pet-prod-alb-ext-sg`(CloudFront 접두사 목록만 허용)를 쓴다.
- **상태 검사 경로 `/`**: 웹 계층만 검사하므로 WAS 장애 때 웹 서버까지 교체되지 않는다. WAS 상태는 내부 ALB가 따로 검사한다.
- **CloudFront 헤더 규칙**: 리스너 기본 규칙을 403 고정 응답으로 바꾸는 작업은 CloudFront 배포를 만든 뒤 [09](09-CloudFront와-오류-페이지) 7단계에서 한다. 먼저 바꾸면 CloudFront 연결 전까지 서비스가 막힌다.
- **영역 이동 (zonal shift)**: AZ 장애 시연에 ARC 영역 이동을 쓰려면 ALB **Attributes**의 영역 이동 통합 설정(`zonal_shift.config.enabled`)을 켠다. (추측: 시연 여부 미정)

## 참고 문서

- [Create an Application Load Balancer - Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html)
- [Restrict access to Application Load Balancers - Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)
