> **목적**: 구성이 끝난 WAS로 AMI와 시작 템플릿을 만들고, CPU 사용률에 따라 2~4대로 조정되는 Auto Scaling 그룹(ASG)을 만든다.

| 항목 | 내용 |
| --- | --- |
| 선행 조건 | [05. WAS 기동과 내부 ALB](05-WAS-기동과-내부-ALB) 완료 (대상 2개 `healthy`) |
| 필요 권한 | `pet-shared-was-group`, `pet-shared-sec-group-all-02` (역할 전달) |
| 작업 위치 | EC2 콘솔 |

## 절차

### 1. AMI 생성

EC2 → `pet-prod-was-ec2-2a` 선택 → **Actions** → **Image and templates** → **Create image**

| 항목 | 값 |
| --- | --- |
| Image name | `pet-prod-was-ec2-img-v1` (추측: 개발 환경 `pet-dev-aml-was-ec2-img-v2` 기준) |
| Reboot instance | 켬 (기본값, 파일 시스템 일관성 확보) |
| Instance volumes | 기본값 |

**기대 결과**: EC2 → **AMIs**에서 상태가 `Available`이 된다. 생성 중 2a 인스턴스가 재부팅되어 잠시 `unhealthy`가 되었다가 돌아온다.

### 2. 시작 템플릿 생성

EC2 → **Launch templates** → **Create launch template**

| 항목 | 값 |
| --- | --- |
| Launch template name | `pet-prod-was-lt` (추측: 개발 환경 `pet-dev-was-al-lt` 기준) |
| Template version description | `pet prod was launch template` |
| Auto Scaling guidance | 체크 |
| AMI | **My AMIs** → Owned by me → 1단계 AMI |
| Instance type | `t4g.small` |
| Key pair | `<KEY_PAIR>` (SCP를 쓰지 않으면 Don't include) |
| Subnet | **Don't include in launch template** (ASG에서 고른다) |
| Security groups | Select existing → `pet-prod-was-sg` |
| Advanced details → IAM instance profile | `pet-shared-net-role-ec2-cwa-ssm` |
| Advanced details → Detailed CloudWatch monitoring | Enable (1분 간격 EC2 지표, 추가 요금) |

AMI에 Tomcat과 CloudWatch 에이전트 서비스가 `enabled`로 들어 있으므로 사용자 데이터는 넣지 않는다.

**기대 결과**: 시작 템플릿 버전 1이 생성된다.

### 3. Auto Scaling 그룹 생성

EC2 → **Auto Scaling groups** → **Create Auto Scaling group**

| 단계 | 항목 | 값 |
| --- | --- | --- |
| 1 | Auto Scaling group name | `pet-prod-was-asg` |
| | Launch template / Version | `pet-prod-was-lt` / Default (1) |
| 2 | VPC | `pet-prod-net-vpc` |
| | Availability Zones and subnets | `pet-prod-was-sn-2a`, `pet-prod-was-sn-2c` |
| | Availability Zone distribution | **Balanced best effort** |
| 3 | Load balancing | Attach to an existing load balancer → Choose from your load balancer target groups → `pet-prod-was-arm-tg` |
| | VPC Lattice | No VPC Lattice service |
| | Health checks | **Elastic Load Balancing health checks** 켬, **Amazon EBS health checks** 켬 |
| | Health check grace period | `60` 초 |
| 4 | Desired capacity | `2` |
| | Min / Max desired capacity | `2` / `4` |
| | Automatic scaling | Target tracking scaling policy |
| | Metric type / Target value | Average CPU utilization / `70` |
| | Instance warmup | `60` 초 |
| | Disable scale in | 체크하지 않음 |
| | Instance maintenance policy | **Launch before terminating**, Max `150` % |
| | Instance scale-in protection | 체크하지 않음 |
| | Monitoring | Enable group metrics collection within CloudWatch 체크 |
| | Default instance warmup | 켬, `80` 초 |
| | Deletion protection | None (default) |
| 5 | Notifications | 추가하지 않음 |
| 6 | Tags | `Name` = `pet-prod-was-asg-ec2`, Tag new instances 체크 (추측: 원본에 태그 없음) |

**기대 결과**: ASG가 생성되고 **Activity** 탭에 인스턴스 2대 시작 기록이 남는다. 새 인스턴스가 대상 그룹에서 `healthy`가 된다.

### 4. 기존 WAS 2대를 ASG에 연결

EC2 → `pet-prod-was-ec2-2a` 선택 → **Actions** → **Instance settings** → **Attach to Auto Scaling Group** → `pet-prod-was-asg`. 2c도 같은 방법으로 연결한다.

**기대 결과**: ASG → **Instance management**에 4대가 `InService`로 보이고, Desired capacity가 4가 된다.

### 5. 기존 WAS 2대에 축소 보호 설정

ASG → **Instance management** → 기존 2대 선택 → **Actions** → **Set scale-in protection**

**기대 결과**: 두 인스턴스의 **Protected from** 열에 `Scale-in`이 표시된다. CPU가 낮으면 대상 추적 정책이 보호되지 않은 새 인스턴스부터 줄여 Desired 2로 돌아간다.

### 6. (선택) 확장 동작 확인

웹 서버 또는 `pet-prod-alb-int-sg`가 허용한 출발지에서 내부 ALB로 부하를 준다.

```bash
while true; do
  seq 1 900 | xargs -P 900 -I '{}' curl -sS -L --connect-timeout 5 --max-time 15 -o /dev/null \
    'http://<INTERNAL_ALB_DNS>/petclinic/owners?lastName='
done
```

**기대 결과**: 평균 CPU가 70%를 넘으면 **Activity** 탭에 인스턴스 시작 기록이 생기고 최대 4대까지 늘어난다. 부하를 멈추면 다시 줄어든다.

## 유의 사항

| 설정 | 근거 |
| --- | --- |
| Balanced best effort | 한 AZ에서 시작이 실패하면 다른 정상 AZ에서 시작한다. AZ A 장애 시 AZ C에 WAS를 늘려 서비스를 유지하는 시나리오에 맞는다. `Balanced only`는 실패한 AZ에서 계속 시도한다. |
| ELB 상태 검사 | EC2가 살아 있어도 Tomcat이 응답하지 않으면 ALB의 `unhealthy` 판정으로 교체한다. |
| EBS 상태 검사 | 루트 볼륨 I/O가 멈춘 장애도 교체 기준에 넣는다. 용량 부족을 검사하는 기능은 아니다. |
| 유예 기간 60초 | 인스턴스 시작부터 Tomcat 기동까지 40초가 걸리지 않았다. |
| 인스턴스 워밍업 60초 / 기본 80초 | 정책에 지정한 값(60초)이 그룹 기본값(80초)보다 우선한다. 기본값은 교체, 인스턴스 새로 고침에 쓰인다. |
| Launch before terminating, 150% | 교체 시 2대 → 새 인스턴스 1대 추가(최대 3대) → 준비 후 기존 1대 종료 순서로 가용 용량을 유지한다. 그만큼 잠시 비용이 늘어난다. |
| 그룹 지표 수집 | ASG 인스턴스 수 지표를 1분 간격으로 수집하며 추가 요금이 없다. EC2 세부 모니터링이나 CloudWatch 에이전트 지표와는 별개다. |

- **기존 인스턴스 연결 시 Desired 증가**: 인스턴스를 연결할 때마다 Desired capacity가 1씩 늘어난다. Max(4)를 넘으면 연결이 실패한다.
- **기존 인스턴스를 ASG 밖에 둘 경우**: 4~5단계를 건너뛰면 기존 2대는 대상 그룹에만 남고 ASG 교체 대상이 아니다. 둘 중 하나로 운영 방식을 정한다.
- **AMI 갱신**: WAR를 바꾸면 새 AMI → 시작 템플릿 새 버전 → ASG **Instance refresh** 순서로 반영한다.

## 참고 문서

- [Auto Scaling groups with multiple Availability Zones - Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-availability-zone-balanced.html)
- [Instance maintenance policies - Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-instance-maintenance-policy.html)
- [Attach EC2 instances to your Auto Scaling group - Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/attach-instance-asg.html)
