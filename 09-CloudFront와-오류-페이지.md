> **목적**: 사용자 요청을 HTTPS로 받는 CloudFront 배포를 만들어 외부 ALB 앞에 두고, 오류 응답은 S3의 사용자 지정 페이지로 보여 준다. ALB는 CloudFront를 거친 요청만 처리하게 한다.

| 항목 | 내용 |
| --- | --- |
| 선행 조건 | [08. 외부 ALB와 웹 Auto Scaling](08-외부-ALB와-웹-Auto-Scaling) 완료, 오류 페이지 파일 `pet_404.html` |
| 필요 권한 | `pet-shared-web-group`, `pet-shared-sec-group-all-02` (`PricingPlanManagerFullAccess`) |
| 작업 위치 | S3 콘솔, CloudFront 콘솔, EC2 콘솔, CloudShell |

## 절차

### 1. 오류 페이지 버킷 생성과 업로드

S3 → **Create bucket**

| 항목 | 값 |
| --- | --- |
| Bucket type / Region | General purpose / `ap-northeast-2` |
| Bucket name | `pet-prod-error-bucket-cloud-nine` |
| Object Ownership | ACLs disabled (recommended) |
| Block Public Access | **Block all public access 켬** (기본값) |
| Versioning / Encryption | Disable / SSE-S3 (기본값) |

버킷 → **Upload** → `pet_404.html`을 버킷 최상위(폴더 없이)에 올린다.

**기대 결과**: 버킷 **Objects**에 `pet_404.html`이 경로 없이 보이고, **Permissions** 탭의 퍼블릭 액세스 차단이 `On`이다.

### 2. 사용자 지정 헤더 값 생성

CloudFront가 ALB로 보낼 비밀 헤더 값을 만든다. 값은 문서, 채팅, 저장소에 남기지 않고 팀 비밀 저장소에만 둔다.

```bash
openssl rand -hex 32
```

헤더 이름은 `X-Origin-Verify`처럼 정하고, 이름도 공개 문서에는 쓰지 않는 편이 낫다.

**기대 결과**: 64자리 16진수 문자열이 출력된다.

### 3. CloudFront 배포 생성 (오리진: 외부 ALB)

CloudFront → **Distributions** → **Create distribution**

| 단계 | 항목 | 값 |
| --- | --- | --- |
| 요금제 | Pricing plan | Free (추측: 원본의 "무료버전") |
| 시작 | Distribution name | `pet-prod-cf` (추측) |
| | Distribution type | Single website or app |
| | Domain | 건너뜀 (사용자 지정 도메인 없음) |
| Specify origin | Origin type | Elastic Load Balancer |
| | Origin | `pet-prod-web-alb` |
| | Settings | **Customize origin settings** |
| Enable security protections | AWS WAF | 켬 (정액 요금제는 web ACL이 필수) |

**Customize origin settings**에서 결과가 아래 값이 되도록 설정한다.

| 항목 | 값 | 이유 |
| --- | --- | --- |
| Protocol | **HTTP only**, HTTP port `80` | ALB에 인증서가 없다. 권장 설정(HTTPS only)을 그대로 두면 502 오류가 난다. |
| Add custom header | `<헤더 이름>` : 2단계 값 | 7단계 ALB 규칙이 이 헤더를 검사한다. |
| Viewer protocol policy | Redirect HTTP to HTTPS | |
| Allowed HTTP methods | GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE | 등록, 수정 폼 처리 |
| Cache policy | `CachingDisabled` (Do not cache by default) | 동적 페이지 변경을 즉시 반영 |
| Origin request policy | `AllViewer` | 쿠키, 쿼리 문자열, `Host` 헤더를 ALB까지 전달 |

**기대 결과**: 배포 목록에서 상태가 `Enabled`이고 **Last modified**가 `Deploying`에서 날짜로 바뀐다. **Distribution domain name**(`dxxxxxxxxxxxxx.cloudfront.net`)을 기록한다.

### 4. S3 오리진 추가 (OAC)

배포 → **Origins** → **Create origin**

| 항목 | 값 |
| --- | --- |
| Origin domain | `pet-prod-error-bucket-cloud-nine.s3.ap-northeast-2.amazonaws.com` |
| Origin access | **Origin access control settings (recommended)** → **Create new OAC** (Signing behavior: Sign requests) |

저장 후 화면에 나오는 **Copy policy**로 정책을 복사해 S3 버킷 → **Permissions** → **Bucket policy**에 붙여 넣는다. 형태는 아래와 같다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipal",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::pet-prod-error-bucket-cloud-nine/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::<ACCOUNT_ID>:distribution/<DISTRIBUTION_ID>"
        }
      }
    }
  ]
}
```

**기대 결과**: **Origins** 탭에 ALB와 S3 오리진 2개가 있고, 버킷 정책이 저장된다.

### 5. 오류 페이지 동작 추가

배포 → **Behaviors** → **Create behavior**

| 항목 | 값 |
| --- | --- |
| Path pattern | `/pet_*` |
| Origin and origin groups | 4단계 S3 오리진 |
| Viewer protocol policy | Redirect HTTP to HTTPS |
| Allowed HTTP methods | GET, HEAD |
| Cache policy | `CachingOptimized` |

**기대 결과**: **Behaviors** 탭에 `/pet_*`(우선순위 0)와 `Default (*)` 두 개가 있다.

### 6. 사용자 지정 오류 응답 설정

배포 → **Error pages** → **Create custom error response**를 오류 코드마다 반복한다.

| HTTP error code | Error caching minimum TTL | Customize error response | Response page path | HTTP Response code |
| --- | --- | --- | --- | --- |
| 403 | 0 | Yes | `/pet_404.html` | 403 |
| 404 | 0 | Yes | `/pet_404.html` | 404 |
| 500, 502, 503, 504 | 0 | Yes | `/pet_404.html` | 원래 코드와 같게 |

**기대 결과**: **Error pages** 탭에 6개 규칙이 있다.

### 7. ALB 리스너 규칙: CloudFront 헤더가 있는 요청만 전달

EC2 → **Load balancers** → `pet-prod-web-alb` → **Listeners and rules** → `HTTP:80`

1. **Add rule**: Name `from-cloudfront`, Condition **HTTP header** `<헤더 이름>` = 2단계 값, Action **Forward to target groups** → `pet-prod-web-alb-tg`, Priority `1`.
2. **Default** 규칙 편집: Action을 **Return fixed response**로 바꾸고 Response code `403`, Content type `text/plain`, Response body `Access denied`.

**기대 결과**: 리스너 규칙이 2개(우선순위 1의 헤더 규칙, Default의 403 고정 응답)다.

### 8. 캐시 무효화와 최종 확인

배포 → **Invalidations** → **Create invalidation** → Object paths `/*`. 상태가 `Completed`가 되면 브라우저 시크릿 창에서 확인한다.

| 주소 | 기대 결과 |
| --- | --- |
| `https://<CF_DOMAIN>/` | 웹 서버 안내 페이지 |
| `https://<CF_DOMAIN>/petclinic/owners/find` | PetClinic 소유자 검색 화면 |
| `https://<CF_DOMAIN>/invalid-path-test` | `pet_404.html` 화면, 상태 코드 404 |
| `http://<CF_DOMAIN>/` | `https://`로 이동 |

```bash
curl -sI https://<CF_DOMAIN>/invalid-path-test | head -1   # HTTP/2 404
```

## 유의 사항

- **오류 페이지 공개 범위**: 원본은 버킷 퍼블릭 액세스를 풀고 `Principal: "*"` 정책을 썼다. 이 문서는 설계대로 OAC를 쓰므로 버킷은 비공개로 두고 CloudFront만 읽는다.
- **오류 응답 코드**: 원본은 404에도 403을 돌려주도록 적혀 있고 설명은 200으로 바꾼다고 적혀 있어 서로 어긋난다. 이 문서는 원래 오류 코드를 그대로 돌려준다. 다른 값으로 정했다면 6단계 표를 고친다.
- **헤더 값 교체**: 헤더 값이 새면 ALB 직접 접근 차단이 무력해진다. 교체할 때는 CloudFront에 새 헤더 추가 → ALB 규칙에 새 값 추가 → 기존 헤더 제거 → 기존 규칙 값 제거 순서로 해 중단을 피한다.
- **직접 접근 시험**: `alb-ext-sg`가 CloudFront 대역만 허용하므로 로컬 PC에서 ALB로 직접 요청하면 403이 아니라 시간 초과가 난다. 둘 다 정상이다.
- **정액 요금제 제약**: 요금제에 가입된 배포는 삭제할 수 없으므로 요금제를 먼저 취소한다 (Free 요금제는 즉시 취소된다). 요금제를 쓰는 동안에는 web ACL도 떼어 낼 수 없다.

## 참고 문서

- [Create a distribution - Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-creating-console.html)
- [Preconfigured distribution settings reference - Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/template-preconfigured-origin-settings.html)
- [Restrict access to Application Load Balancers - Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)
- [Restrict access to an Amazon S3 origin - Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [CloudFront flat-rate pricing plans - Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html)
