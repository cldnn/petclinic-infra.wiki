> **목적**: 팀원 권한을 사용자 그룹 단위로 부여하고, EC2 인스턴스가 쓸 IAM 역할을 만든다.

| 항목 | 내용 |
| --- | --- |
| 선행 조건 | IAM 관리 권한이 있는 계정 (관리자) |
| 작업 위치 | IAM 콘솔 |
| 산출물 | 고객 관리형 정책, 사용자 그룹 6개, IAM 역할 3개 |

## 절차

### 1. 고객 관리형 정책 생성

IAM → **Policies** → **Create policy** → **JSON** 탭에 파일 내용을 붙여 넣고, 정책 이름은 파일 이름(확장자 제외)으로 저장한다.

| 정책 | 용도 |
| --- | --- |
| [`pet-shared-sec-pol-mfa`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-mfa.json) | 본인 MFA 장치 설정 |
| [`pet-shared-sec-pol-seoulonly`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-seoulonly.json) | 글로벌 서비스를 뺀 모든 작업을 서울 리전으로 제한 |
| [`pet-shared-sec-pol-list`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-list.json) | 콘솔 화면에 필요한 일부 조회 |
| [`pet-shared-sec-pol-access-key`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-access-key.json) | 본인 액세스 키 관리 |
| [`pet-shared-sec-pol-review-role`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-review-role.json) | 교차 리뷰용 역할 전환 |
| [`pet-shared-sec-pol-ec2-role-setter`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-ec2-role-setter.json) | EC2에 `pet-shared-net-role-ec2-*` 역할 연결 |
| [`pet-shared-sec-pol-ec2-ssm-session`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-ec2-ssm-session.json) | Session Manager 셸 세션 |
| [`pet-shared-sec-pol-ssm-ssh-access`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-ssm-ssh-access.json) | Session Manager를 통한 SSH/SCP |
| [`pet-shared-sec-pol-param-store`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-param-store.json) | Parameter Store 읽기, 쓰기, 삭제 |
| [`pet-shared-db-pol-rds-proxy`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-db-pol-rds-proxy.json) | RDS Proxy와 Proxy용 역할 생성 |
| [`pet-shared-db-pol-rds-monitoring`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-db-pol-rds-monitoring.json) | RDS 향상된 모니터링 역할 관리 |
| [`pet-shared-net-pol-role-mgmt`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-net-pol-role-mgmt.json) | IAM 역할과 정책 관리 |
| [`pet-shared-net-pol-demo`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-net-pol-demo.json) | 시연용 ARC 영역 이동 (zonal shift), Run Command |
| [`pet-shared-net-pol-fis`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-net-pol-fis.json) | AWS FIS 사용, FIS 역할 전달 |
| [`pet-shared-net-pol-sns`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-net-pol-sns.json) | CloudWatch 경보와 SNS 주제 |
| [`pet-shared-sec-pol-read-secrets`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-read-secrets.json) | (EC2 역할용) Secrets Manager 값 읽기 |
| [`pet-shared-sec-pol-read-param-store`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-read-param-store.json) | (EC2 역할용) Parameter Store 읽기 |
| [`pet-shared-sec-pol-read-target-health`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-read-target-health.json) | (EC2 역할용) 대상 상태 조회, 대시보드용 |
| [`pet-shared-sec-pol-read-instances`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-read-instances.json) | (EC2 역할용) 인스턴스 정보 조회, 대시보드용 |
| [`pet-shared-sec-pol-ssm-agent-s3`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-ssm-agent-s3.json) | (EC2 역할용) SSM Agent 업데이트 파일 받기 |
| [`pet-shared-sec-pol-project-packages-s3`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-project-packages-s3.json) | (EC2 역할용) 패키지 버킷 `tools/` 파일 받기 |

**기대 결과**: Policies 목록에서 **Filter by Type: Customer managed**로 위 21개가 보인다.

### 2. 사용자 그룹 생성과 정책 연결

IAM → **User groups** → **Create group**에서 그룹을 만들고 아래 정책을 연결한 뒤 구성원을 추가한다.

| 사용자 그룹 | 구성원 | 연결 정책 |
| --- | --- | --- |
| `pet-shared-sec-group-all-01` | 전원 | `AmazonEC2ReadOnlyAccess`, `AmazonRDSReadOnlyAccess`, `AWSCloudShellFullAccess`, `IAMReadOnlyAccess`, `CloudFrontReadOnlyAccess`, `pet-shared-sec-pol-mfa`, `pet-shared-sec-pol-seoulonly`, `pet-shared-sec-pol-list`, `pet-shared-sec-pol-access-key`, `pet-shared-sec-pol-review-role` |
| `pet-shared-sec-group-all-02` | 전원 | `pet-shared-sec-pol-ec2-role-setter`, `pet-shared-sec-pol-ec2-ssm-session`, `pet-shared-net-pol-demo`, `pet-shared-net-pol-fis`, `pet-shared-net-pol-sns`, `PricingPlanManagerFullAccess` |
| `pet-shared-net-group` | 김태준, 양진현 | `AmazonEC2FullAccess`, `pet-shared-net-pol-role-mgmt` |
| `pet-shared-web-group` | 양진현, 김승환 | `AmazonEC2FullAccess`, `CloudFrontFullAccess`, `AmazonS3FullAccess`, `AWSWAFFullAccess` |
| `pet-shared-was-group` | 김건형, 우수빈 | `AmazonEC2FullAccess`, `pet-shared-sec-pol-ssm-ssh-access`, `pet-shared-sec-pol-param-store` |
| `pet-shared-db-group` | 우수빈, 김건형 | `AmazonRDSDataFullAccess`, `AmazonRDSFullAccess`, `SecretsManagerReadWrite`, `pet-shared-db-pol-rds-proxy`, `pet-shared-db-pol-rds-monitoring` |

**기대 결과**: CloudShell에서 그룹마다 아래 명령을 실행하면 표의 정책이 모두 나온다.

```bash
aws iam list-attached-group-policies --group-name pet-shared-sec-group-all-01 \
  --query 'AttachedPolicies[].PolicyName' --output table
```

### 3. EC2 인스턴스 역할 생성: `pet-shared-net-role-ec2-cwa-ssm`

웹 서버와 WAS가 Systems Manager, CloudWatch, Secrets Manager, Parameter Store를 호출할 때 쓰는 역할이다.

1. IAM → **Roles** → **Create role** → **Trusted entity type: AWS service**, **Use case: EC2**.
2. 아래 권한 정책을 연결한다.
   - `AmazonSSMManagedInstanceCore`
   - `CloudWatchAgentServerPolicy`
   - `pet-shared-sec-pol-read-secrets`
   - `pet-shared-sec-pol-read-param-store`
   - `pet-shared-sec-pol-read-target-health`
   - `pet-shared-sec-pol-read-instances`
   - `pet-shared-sec-pol-ssm-agent-s3`
   - `pet-shared-sec-pol-project-packages-s3`
3. 역할 이름 `pet-shared-net-role-ec2-cwa-ssm`으로 만든다.

신뢰 정책은 콘솔이 자동으로 넣는다. 내용은 [`trust/pet-shared-net-role-ec2-cwa-ssm.json`](https://github.com/cldnn/petclinic-infra/blob/main/iam/trust/pet-shared-net-role-ec2-cwa-ssm.json)과 같아야 한다.

**기대 결과**: 같은 이름의 인스턴스 프로파일이 함께 생긴다. EC2 시작 화면의 **IAM instance profile** 목록에 `pet-shared-net-role-ec2-cwa-ssm`이 보인다.

### 4. 교차 리뷰 역할 생성: `pet-shared-sec-role-review`

1. **Create role** → **Trusted entity type: Custom trust policy**에 [`trust/pet-shared-sec-role-review.json`](https://github.com/cldnn/petclinic-infra/blob/main/iam/trust/pet-shared-sec-role-review.json)을 붙여 넣고 `<ACCOUNT_ID>`를 계정 ID로 바꾼다.
2. 권한 정책으로 프로젝트에서 쓴 정책을 모두 연결한다. 범위가 겹치면 더 넓은 정책을 연결한다.

**기대 결과**: 이름이 `c9`로 시작하는 IAM 사용자가 콘솔 오른쪽 위 계정 메뉴 → **Switch role**로 이 역할에 전환할 수 있다.

### 5. FIS 역할 생성: `pet-shared-net-role-fis`

1. **Create role** → **Custom trust policy**에 [`trust/pet-shared-net-role-fis.json`](https://github.com/cldnn/petclinic-infra/blob/main/iam/trust/pet-shared-net-role-fis.json)을 붙여 넣는다.
2. 실험에서 쓸 액션에 맞는 권한 정책을 연결한다. (원본 절차서에 권한 정책이 정해져 있지 않다.)

**기대 결과**: FIS 실험 템플릿의 **IAM role** 목록에 `pet-shared-net-role-fis`가 보인다.

## 유의 사항

- 권한은 그룹에만 부여하고 개인에게 직접 붙이지 않는다.
- 사용자 그룹 하나에 붙일 수 있는 관리형 정책은 기본 10개다. `pet-shared-sec-group-all-01`은 이미 10개이므로 정책을 더하려면 다른 그룹을 쓴다.
- MFA 장치 이름은 `<사용자 이름>-<장치 이름>` 형식이어야 한다. `pet-shared-sec-pol-mfa`가 이 형식만 허용한다.
- 권한이 있는지 확인하려면 IAM **Policy simulator**를 쓴다.
- VPC 엔드포인트 정책은 [02. 네트워크](02-네트워크)의 7단계에 있다.
