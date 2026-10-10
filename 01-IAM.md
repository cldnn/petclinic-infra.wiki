> **목적**: IAM 사용자를 생성하고, 권한을 IAM 사용자 그룹 단위로 부여하고, EC2 인스턴스에 설정할 IAM 역할을 생성한다.

| 항목 | 내용 |
| --- | --- |
| 선행 조건 | 관리 계정으로 AWS 콘솔에 로그인한 상태 |
| 작업 위치 | IAM 콘솔 |
| 산출물 | 고객 관리형 정책, 사용자 그룹 여섯 개, IAM 역할 세 개 |

## 절차

### 1. IAM 사용자 생성

IAM → IAM users → Create user로 각 작업자가 사용할 IAM 사용자를 생성한다.

> [!NOTE]
>
> - 교차 수행 검토 역할의 신뢰 정책 때문에 사용자명은 `c9`으로 시작하여야 한다.
> - 비밀번호를 최초 로그인 시에 변경하도록 설정한다.

### 2. IAM 사용자 그룹 생성

IAM → IAM user groups → Create group으로 그룹을 생성한다. 사용자를 그룹에 추가한다.

- 전원 그룹 1 (`pet-shared-sec-group-all-01`)
- 전원 그룹 2 (`pet-shared-sec-group-all-02`)
- 작업 기반 (네트워크) 담당 그룹 (`pet-shared-net-group`)
- 웹 서버 담당 그룹 (`pet-shared-web-group`)
- WAS 담당 그룹 (`pet-shared-was-group`)
- DB 서버 담당 그룹 (`pet-shared-db-group`)

### 3. 정책·역할 관리용 정책 생성

IAM → Policies → Create policy → JSON 탭에 [`pet-shared-net-pol-role-mgmt`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-net-pol-role-mgmt.json) 내용을 붙여 넣는 방식을 사용하여 정책(고객 관리형)을 생성한다.

> [!CAUTION]
>
> 이 정책은 권한 상승을 시도할 수 있는 위험이 있으므로 실무에서 그대로 사용하면 안 된다.
>
> - 권한 경계를 두고 그 경계를 변경하지 못하게 하여 관리 담당자가 지금보다 좀 더 제한된 권한을 갖게 하여야 한다.
> - 정책 작성은 자유롭게 가능하지만 승인된 정책만 리소스에 연결할 수 있도록 미승인 경로(path)와 승인 경로를 달리하여 권한을 부여하는 편이 낫다.

### 4. 정책·역할 관리 담당 그룹에 정책 연결

> [!NOTE]
>
> 본 절차서에서는 작업 기반 담당 그룹이 정책과 역할을 관리한다.

IAM → IAM user groups에서 해당 그룹 (`pet-shared-net-group`) 페이지를 방문하여 Permissions 탭 → Add permissions → Attach policies로 [`pet-shared-net-pol-role-mgmt`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-net-pol-role-mgmt.json) 정책을 그룹에 연결한다.

**기대 결과**: CloudShell에서 아래 명령을 실행하였을 때 위 정책이 출력된다.

```bash
aws iam list-attached-group-policies --group-name pet-shared-net-group \
  --query 'AttachedPolicies[].PolicyName' --output table
```

### 5. 정책·역할 관리 담당 그룹의 사용자로 로그인

### 6. 정책 생성

IAM → Policies → Create policy → JSON 탭에 파일 내용을 붙여 넣는 방식으로 정책(고객 관리형)을 생성한다.

> [!NOTE]
>
> 용도를 보고 필요하다고 판단되는 정책만 생성해도 된다.

| 정책 | 용도 |
| --- | --- |
| [`pet-shared-sec-pol-mfa`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-mfa.json) | 사용자 본인 MFA 장치 설정 |
| [`pet-shared-sec-pol-seoulonly`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-seoulonly.json) | 일부 글로벌 서비스를 제외하고 작업 리전을 서울로 제한 |
| [`pet-shared-sec-pol-list`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-list.json) | 콘솔 화면에서 일부 항목 조회 허용 |
| [`pet-shared-sec-pol-access-key`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-access-key.json) | 사용자 본인 액세스 키 관리 |
| [`pet-shared-sec-pol-review-role`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-review-role.json) | 교차 수행 검토용 역할 전환 |
| [`pet-shared-sec-pol-ec2-role-setter`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-ec2-role-setter.json) | EC2 인스턴스에 `pet-shared-net-role-ec2-*` 역할 연결 |
| [`pet-shared-sec-pol-ec2-ssm-session`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-ec2-ssm-session.json) | Session Manager 셸 세션 |
| [`pet-shared-sec-pol-ssm-ssh-access`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-ssm-ssh-access.json) | Session Manager로 SSH/SCP 사용 |
| [`pet-shared-sec-pol-param-store`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-param-store.json) | Parameter Store 사용 |
| [`pet-shared-db-pol-rds-proxy`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-db-pol-rds-proxy.json) | RDS Proxy와 Proxy용 역할 생성 |
| [`pet-shared-db-pol-rds-monitoring`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-db-pol-rds-monitoring.json) | RDS 향상된 모니터링 역할 관리 |
| [`pet-shared-net-pol-demo`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-net-pol-demo.json) | (시연용) ARC Zonal Shift, Run Command |
| [`pet-shared-net-pol-fis`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-net-pol-fis.json) | (실험용) AWS FIS 사용, FIS 역할 전달 |
| [`pet-shared-net-pol-sns`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-net-pol-sns.json) | SNS 주제(Topic), CloudWatch 경보 |
| [`pet-shared-sec-pol-read-secrets`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-read-secrets.json) | (EC2 역할용) Secrets Manager 값 읽기 |
| [`pet-shared-sec-pol-read-param-store`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-read-param-store.json) | (EC2 역할용) Parameter Store 값 읽기 |
| [`pet-shared-sec-pol-read-target-health`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-read-target-health.json) | (EC2 역할용) 대상 상태 조회 |
| [`pet-shared-sec-pol-read-instances`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-read-instances.json) | (EC2 역할용) EC2 인스턴스 정보 조회 |
| [`pet-shared-sec-pol-ssm-agent-s3`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-ssm-agent-s3.json) | (EC2 역할용) SSM Agent 업데이트 파일 받기 |
| [`pet-shared-sec-pol-project-packages-s3`](https://github.com/cldnn/petclinic-infra/blob/main/iam/identity/pet-shared-sec-pol-project-packages-s3.json) | (EC2 역할용) 패키지 버킷 `tools/` 파일 받기 |

**기대 결과**: Policies 목록에서 Filter by Type을 Customer managed로 두면 지금까지 생성한 정책들이 모두 보인다.

### 7. 사용자 그룹에 정책 연결

- 전원 그룹 1 (`pet-shared-sec-group-all-01`) 정책
  - `AmazonEC2ReadOnlyAccess`
  - `AmazonRDSReadOnlyAccess`
  - `AWSCloudShellFullAccess`
  - `IAMReadOnlyAccess`
  - `CloudFrontReadOnlyAccess`
  - `pet-shared-sec-pol-mfa`
  - `pet-shared-sec-pol-seoulonly`
  - `pet-shared-sec-pol-list`
  - `pet-shared-sec-pol-access-key`
  - `pet-shared-sec-pol-review-role`
- 전원 그룹 2 (`pet-shared-sec-group-all-02`) 정책
  - `pet-shared-sec-pol-ec2-role-setter`
  - `pet-shared-sec-pol-ec2-ssm-session`
  - `pet-shared-net-pol-demo`
  - `pet-shared-net-pol-fis`
  - `pet-shared-net-pol-sns`
  - `PricingPlanManagerFullAccess`
- 작업 기반 담당 그룹 (`pet-shared-net-group`) 정책
  - `AmazonEC2FullAccess`
  - `pet-shared-net-pol-role-mgmt`
- 웹 서버 담당 그룹 (`pet-shared-web-group`) 정책
  - `AmazonEC2FullAccess`
  - `CloudFrontFullAccess`
  - `AmazonS3FullAccess`
  - `AWSWAFFullAccess`
- WAS 담당 그룹 (`pet-shared-was-group`) 정책
  - `AmazonEC2FullAccess`
  - `pet-shared-sec-pol-ssm-ssh-access`
  - `pet-shared-sec-pol-param-store`
- DB 서버 담당 그룹 (`pet-shared-db-group`) 정책
  - `AmazonRDSDataFullAccess`
  - `AmazonRDSFullAccess`
  - `SecretsManagerReadWrite`
  - `pet-shared-db-pol-rds-proxy`
  - `pet-shared-db-pol-rds-monitoring`

**기대 결과**: CloudShell에서 아래 명령을 실행하였을 때 그룹별 정책 목록이 위 내용과 일치한다.

```bash
aws iam list-attached-group-policies --group-name pet-shared-sec-group-all-01 \
  --query 'AttachedPolicies[].PolicyName' --output table

aws iam list-attached-group-policies --group-name pet-shared-sec-group-all-02 \
  --query 'AttachedPolicies[].PolicyName' --output table

aws iam list-attached-group-policies --group-name pet-shared-net-group \
  --query 'AttachedPolicies[].PolicyName' --output table

aws iam list-attached-group-policies --group-name pet-shared-web-group \
  --query 'AttachedPolicies[].PolicyName' --output table

aws iam list-attached-group-policies --group-name pet-shared-was-group \
  --query 'AttachedPolicies[].PolicyName' --output table

aws iam list-attached-group-policies --group-name pet-shared-db-group \
  --query 'AttachedPolicies[].PolicyName' --output table
```

### 8. EC2 인스턴스 역할 생성

> [!NOTE]
>
> 웹 서버와 WAS가 Systems Manager, CloudWatch, Secrets Manager, Parameter Store를 호출할 때 사용할 역할을 생성하는 단계다.

1. IAM → Roles 페이지에서 Create role을 누른다.
2. Select trusted entity에서 아래 내용처럼 선택한다. 그러면 신뢰 정책은 콘솔이 자동으로 설정한다. 내용은 [`trust/pet-shared-net-role-ec2-cwa-ssm.json`](https://github.com/cldnn/petclinic-infra/blob/main/iam/trust/pet-shared-net-role-ec2-cwa-ssm.json)과 동일할 것이다.
   - Trusted entity type: AWS service
   - Use case: EC2
3. 아래 권한 정책을 선택한다.
   - `AmazonSSMManagedInstanceCore`
   - `CloudWatchAgentServerPolicy`
   - `pet-shared-sec-pol-read-secrets`
   - `pet-shared-sec-pol-read-param-store`
   - `pet-shared-sec-pol-read-target-health`
   - `pet-shared-sec-pol-read-instances`
   - `pet-shared-sec-pol-ssm-agent-s3`
   - `pet-shared-sec-pol-project-packages-s3`
4. 이름을 `pet-shared-net-role-ec2-cwa-ssm`으로 하여 역할을 생성한다.

**기대 결과**: CloudShell에서 아래 명령을 실행하면 동일한 이름의 인스턴스 프로파일이 존재함을 확인할 수 있다.

```bash
aws iam list-instance-profiles
```

### 9. 교차 수행 검토 역할 생성

1. IAM → Roles 페이지에서 Create role을 누른다.
2. Select trusted entity에서 Trusted entity type를 Custom trust policy로 선택한다.
3. Custom trust policy에 [`trust/pet-shared-sec-role-review.json`](https://github.com/cldnn/petclinic-infra/blob/main/iam/trust/pet-shared-sec-role-review.json) 내용을 붙여 넣고 `<ACCOUNT_ID>`를 실제 계정 ID로 변경한다.
4. EC2 역할용 정책을 제외하고 교차 수행 검토에 필요한 정책을 모두 선택한다.
5. 이름을 `pet-shared-sec-role-review`으로 하여 역할을 생성한다.

**기대 결과**: 이름이 `c9`로 시작하는 IAM 사용자가 콘솔 오른쪽 위 계정 메뉴 → Switch role로 이 역할에 전환할 수 있다. 왜냐하면 해당 역할을 맡을 권한이 `pet-shared-sec-pol-review-role` 정책으로 이미 주어진 상태이기 때문이다.

### 10. FIS 역할 생성 : `pet-shared-net-role-fis`

> [!NOTE]
>
> 이 단계는 필수가 아니다. AWS Fault Injection Service (AWS FIS)를 사용하려고 할 때에만 생성한다.

1. IAM → Roles 페이지에서 Create role을 누른다.
2. Select trusted entity에서 Trusted entity type를 Custom trust policy로 선택한다.
3. Custom trust policy에 [`trust/pet-shared-net-role-fis.json`](https://github.com/cldnn/petclinic-infra/blob/main/iam/trust/pet-shared-net-role-fis.json)을 붙여 넣는다.
4. 테스트에 사용할 액션에 맞는 권한 정책을 선택한다.
5. 이름을 `pet-shared-net-role-fis`로 하여 역할을 생성한다.

**기대 결과**: FIS 실험 템플릿 IAM role 목록에 `pet-shared-net-role-fis`가 보인다.

## 유의 사항

- 권한은 그룹에만 부여한다.
- 그룹 하나에 붙일 수 있는 관리형 정책은 기본 10개다. `pet-shared-sec-group-all-01` 그룹에 연결된 정책이 10개이기 때문에 다른 그룹을 추가로 둔 것이다.
- MFA 장치 이름은 `<사용자 이름>-<장치 이름>` 형식이어야 한다. `pet-shared-sec-pol-mfa` 정책이 이 형식만 허용한다.
- 어떤 액션을 실행할 권한이 있는지 확인하려면 IAM Policy simulator를 사용해 볼 수 있다.
- VPC 엔드포인트 정책은 [02. 네트워크](02-네트워크)의 7단계에 있다.
