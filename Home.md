PetClinic 3계층 운영 환경(`pet-prod`)을 AWS 서울 리전에 구축하는 절차를 모은 문서다. 위에서 아래 순서로 수행한다.

![인프라 설계 Ver. 4 구성도](images/architecture-v4.png)

## 구축 순서

| 순서 | 절차서 | 원본 작성 | 만드는 것 |
| --- | --- | --- | --- |
| 0 | [설계 기준 (Ver. 4)](00-설계-기준) | 김태준 | (참고 문서) 트래픽 경로, 포트, IP 계획 |
| 1 | [IAM](01-IAM) | 김태준 | 사용자 그룹, 고객 관리형 정책, EC2 역할 |
| 2 | [네트워크](02-네트워크) | 김태준 | VPC, 서브넷, 라우팅 테이블, 보안 그룹, VPC 엔드포인트 |
| 3 | [WAS 서버](03-WAS-서버) | 김건형 | WAS EC2 2대 (Java 8, Tomcat 9, WAR, CloudWatch 에이전트) |
| 4 | [데이터베이스](04-데이터베이스) | 우수빈 | RDS MySQL, 애플리케이션 계정과 Secret, RDS Proxy, 초기 데이터 |
| 5 | [WAS 기동과 내부 ALB](05-WAS-기동과-내부-ALB) | 김건형 | Parameter Store 값, Tomcat 기동, 내부 ALB와 대상 그룹 |
| 6 | [WAS Auto Scaling](06-WAS-Auto-Scaling) | 김건형 | WAS AMI, 시작 템플릿, Auto Scaling 그룹 |
| 7 | [웹 서버](07-웹-서버) | 양진현 | 웹 EC2 2대 (Apache 리버스 프록시) |
| 8 | [외부 ALB와 웹 Auto Scaling](08-외부-ALB와-웹-Auto-Scaling) | 양진현 | 외부 ALB와 대상 그룹, 웹 AMI, 시작 템플릿, Auto Scaling 그룹 |
| 9 | [CloudFront와 오류 페이지](09-CloudFront와-오류-페이지) | 양진현 | 오류 페이지 S3 버킷, CloudFront 배포, ALB 헤더 검사 규칙 |
| 부록 A | [부하 시험용 데이터](부록-A-부하-시험용-데이터) | 우수빈 | 테스트 데이터 10만 건 |
| 부록 B | [k6 설치](부록-B-k6-설치) | 김승환 | 부하 발생용 EC2의 k6 |

3번과 4번은 서로 걸쳐 있다. 4번(DB)에서 WAS EC2를 MySQL 클라이언트로 쓰고, WAS는 4번이 끝나야 기동할 수 있다. 그래서 WAS 기동을 5번으로 분리했다.

## 공통 값

| 항목 | 값 |
| --- | --- |
| 리전 | `ap-northeast-2` (서울) |
| 가용 영역 | `ap-northeast-2a`, `ap-northeast-2c` (2b, 2d는 IP 대역만 예약) |
| 리소스 이름 | 운영 리소스 `pet-prod-<계층>-<종류>`, 공용 IAM 리소스 `pet-shared-<담당>-<종류>-<이름>` |
| VPC | `pet-prod-net-vpc`, `10.9.0.0/22` |
| 운영 체제 | Amazon Linux 2023 (arm64) |
| 인스턴스 유형 | 웹 `t4g.micro`, WAS `t4g.small`, DB `db.t4g.small` |
| 서버 접속 | Systems Manager Session Manager만 사용 (SSH 포트 미개방) |

## 문서 규칙

- 각 문서는 **목적 → 선행 조건 → 절차 → 유의 사항 → 롤백** 순서로 쓴다. 롤백이 의미 없는 문서는 생략한다.
- 절차의 각 단계 끝에 **기대 결과**를 둔다. 결과가 다르면 다음 단계로 넘어가지 않는다.
- `<ACCOUNT_ID>`처럼 꺾쇠로 감싼 대문자는 환경마다 다른 값이다. 직접 바꿔 넣는다.
- 콘솔 항목은 영어 콘솔 표기를 기준으로 쓰고, 한국어 콘솔로 작업한 부분은 괄호에 한국어 표기를 함께 쓴다.
- `(추측)` 표시는 원본 절차서에 값이 없어 다른 문서나 개발 환경 값을 근거로 채운 항목이다. 실제 값으로 확인한 뒤 표시를 지운다.
- 비밀번호, 액세스 키, CloudFront 사용자 지정 헤더 값은 문서와 저장소에 쓰지 않는다.

## 관련 파일

정책 JSON, 설정 파일, 스크립트는 저장소 [cldnn/petclinic-infra](https://github.com/cldnn/petclinic-infra)에 있다. 각 절차서의 링크는 저장소 파일로 연결된다.

| 폴더 | 내용 |
| --- | --- |
| [`iam/`](https://github.com/cldnn/petclinic-infra/tree/main/iam) | IAM 권한 정책(`identity/`), 신뢰 정책(`trust/`) |
| [`web/`](https://github.com/cldnn/petclinic-infra/tree/main/web) | Apache 리버스 프록시 설정, 안내 페이지, 오류 페이지 |
| [`was/`](https://github.com/cldnn/petclinic-infra/tree/main/was) | PetClinic 애플리케이션 소스 |
| [`db/`](https://github.com/cldnn/petclinic-infra/tree/main/db) | 테스트 데이터 SQL과 실행 스크립트 |
