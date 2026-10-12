펫 클리닉 3계층 아키텍처 운영 인프라를 아래 구성도에 따라 구축할 때 참고할 수 있는 절차를 기록하였다.

## 구성도

![인프라 설계 Ver. 4 구성도](images/architecture-v4.png)

## 구축 순서

| 순서 | 제목 | 주요 내용 |
| --- | --- | --- |
| 0 | [설계 기준](00.-설계-기준) (참고 문서) | 트래픽 경로, 포트, IP 계획 |
| 1 | [IAM](01.-IAM) | 사용자 그룹, 고객 관리형 정책, EC2 역할 |
| 2 | [네트워크](02.-네트워크) | VPC, 서브넷, 라우팅 테이블, 보안 그룹, VPC 엔드포인트 |
| 3 | [WAS](03.-WAS) | WAS EC2 두 개 (Java 8, Tomcat 9, WAR, CloudWatch 에이전트) |
| 4 | [데이터베이스 서버](04.-데이터베이스-서버) | RDS MySQL, 애플리케이션 계정과 Secret, RDS Proxy, 초기 데이터 |
| 5 | [WAS 기동과 내부 ALB](05.-WAS-기동과-내부-ALB) | Parameter Store 값, Tomcat 기동, 내부 ALB와 대상 그룹, 정상 대상 수 경보 |
| 6 | [WAS Auto Scaling](06.-WAS-Auto-Scaling) | WAS AMI, 시작 템플릿, Auto Scaling 그룹 |
| 7 | [웹 서버](07.-웹-서버) | 웹 서버 EC2 두 개 (Apache 리버스 프록시) |
| 8 | [외부 ALB와 웹 Auto Scaling](08.-외부-ALB와-웹-Auto-Scaling) | 외부 ALB와 대상 그룹, 웹 AMI, 시작 템플릿, Auto Scaling 그룹 |
| 9 | [CloudFront와 오류 페이지](09.-CloudFront와-오류-페이지) | 오류 페이지 S3 버킷, CloudFront 배포, ALB 헤더 검사 규칙 |
| 부록 A | [부하 시험용 데이터](부록-A.-부하-시험용-데이터) | 테스트 데이터 10만 건 |
| 부록 B | [k6 설치](부록-B.-k6-설치) | 부하 발생용 EC2의 k6 |

※ WAS는 데이터베이스 서버 준비가 완료되어야 정상 작동 할 수 있어서 WAS 기동을 5번으로 두었다.

## 알아둘 사항

- 문서 구성: 목적 → 선행 조건 → 절차 → 유의 사항 → 롤백
  - 일부 문서는 이 구성을 따르지 않는다.
  - 롤백 절(section)은 필수 기록 대상이 아니다.
- 직접 변경이 필요한 값: `<ACCOUNT_ID>`처럼 앵글 브래킷이 포함된 값
- 리전: `ap-northeast-2` (서울)
  - 가용 영역: `ap-northeast-2a`, `ap-northeast-2c`
- 리소스명: 운영용 리소스는 `pet-prod-`로 시작하고 공용(개발용 + 운영용) 리소스는 `pet-shared-`로 시작한다.
- VPC: `pet-prod-net-vpc` (`10.9.0.0/22`)
- 인스턴스 유형
  - 웹 서버: `t4g.micro` (Amazon Linux 2023 (arm64))
  - WAS: `t4g.small` (Amazon Linux 2023 (arm64))
  - DB 서버: `db.t4g.small`
- 서버 접속: Systems Manager Session Manager 사용

## 관련 파일

정책 JSON, 설정 파일, 스크립트는 저장소 [cldnn/petclinic-infra](https://github.com/cldnn/petclinic-infra)에 있다. 각 절차서의 링크는 저장소 파일로 연결된다.

| 폴더 | 내용 |
| --- | --- |
| [`iam/`](https://github.com/cldnn/petclinic-infra/tree/main/iam) | IAM 권한 정책(`identity/`), 신뢰 정책(`trust/`) |
| [`web/`](https://github.com/cldnn/petclinic-infra/tree/main/web) | Apache 리버스 프록시 설정, 안내 페이지, 오류 페이지 |
| [`was/`](https://github.com/cldnn/petclinic-infra/tree/main/was) | PetClinic 애플리케이션 소스 |
| [`db/`](https://github.com/cldnn/petclinic-infra/tree/main/db) | 테스트 데이터 SQL과 실행 스크립트 |
