> **목적**: 인터넷에 나갈 수 없는 부하 발생용 EC2 인스턴스에 부하 시험 도구 k6를 패키지 버킷을 거쳐 설치한다. 선택 작업이다.

| 항목 | 내용 |
| --- | --- |
| 선행 조건 | [02. 네트워크](02.-네트워크) 완료, 패키지 버킷 `pet-prod-packages-s3` 존재 ([03](03.-WAS) 4-1단계) |
| 필요 권한 | 업로드: `pet-shared-web-group`, 설치: `pet-shared-sec-group-all-02` (Session Manager) |
| 작업 위치 | 인터넷 PC, S3 콘솔, 부하 발생용 EC2 Session Manager 세션 |
| 설치 버전 | k6 `v2.3.0`, Linux ARM64 압축 바이너리 |
| 설치 위치 | `/usr/local/bin/k6` |

## 절차

### 1. 부하 발생용 EC2 준비

| 항목 | 값 |
| --- | --- |
| AMI | Amazon Linux 2023, 64-bit (Arm) |
| Instance type | `t4g` 계열 (추측: 원본에 크기 없음) |
| Subnet | `pet-prod-vpce-sn-2a` |
| Security group | `pet-prod-alb-ext-sg` |
| IAM instance profile | `pet-shared-net-role-ec2-cwa-ssm` |

`pet-prod-vpce-sg`에 443/TCP 인바운드 규칙을 소스 `pet-prod-alb-ext-sg`로 **임시 추가**해야 Session Manager로 접속된다.

**기대 결과**: Session Manager로 접속되고 아래 명령이 `aarch64`와 각 도구 경로를 출력한다.

```bash
uname -m
aws --version
command -v tar sha256sum awk
```

### 2. 공식 파일 받기 (인터넷 PC)

| 파일 | 주소 |
| --- | --- |
| 실행 파일 압축 | `https://github.com/grafana/k6/releases/download/v2.3.0/k6-v2.3.0-linux-arm64.tar.gz` |
| 체크섬 목록 | `https://github.com/grafana/k6/releases/download/v2.3.0/k6-v2.3.0-checksums.txt` |

```bash
curl -fLO https://github.com/grafana/k6/releases/download/v2.3.0/k6-v2.3.0-linux-arm64.tar.gz
curl -fLO https://github.com/grafana/k6/releases/download/v2.3.0/k6-v2.3.0-checksums.txt
```

- `linux-arm64` 파일만 받는다. `amd64`, `windows`, `macos` 파일은 대상이 아니다.
- 압축은 PC에서 풀지 않는다.

**기대 결과**: 두 파일의 크기가 0보다 크고 파일 이름에 `(1)` 같은 접미사가 없다.

### 3. 패키지 버킷에 올리기

S3 → `pet-prod-packages-s3` → `tools/k6/` 폴더 (없으면 **Create folder**) → **Upload**로 두 파일을 올린다.

**기대 결과**: `s3://pet-prod-packages-s3/tools/k6/`에 두 객체가 있다.

### 4. EC2로 받기와 체크섬 확인

```bash
mkdir -p ~/package-install/k6-v2.3.0 && cd ~/package-install/k6-v2.3.0
aws s3 cp s3://pet-prod-packages-s3/tools/k6/k6-v2.3.0-linux-arm64.tar.gz . --region ap-northeast-2
aws s3 cp s3://pet-prod-packages-s3/tools/k6/k6-v2.3.0-checksums.txt . --region ap-northeast-2

awk '$2 == "k6-v2.3.0-linux-arm64.tar.gz" || $2 == "*k6-v2.3.0-linux-arm64.tar.gz"' \
  k6-v2.3.0-checksums.txt > k6-arm64.sha256
sha256sum -c k6-arm64.sha256
```

체크섬 목록에는 모든 OS와 아키텍처가 들어 있으므로 ARM64 줄만 뽑아 비교한다.

**기대 결과**: `k6-v2.3.0-linux-arm64.tar.gz: OK`. `FAILED`나 `no properly formatted checksum lines found`가 나오면 설치하지 않고 2단계부터 다시 한다.

### 5. 설치

```bash
tar -xzf k6-v2.3.0-linux-arm64.tar.gz
[ -f /usr/local/bin/k6 ] && sudo cp -p /usr/local/bin/k6 "/usr/local/bin/k6.backup-$(date +%Y%m%d%H%M%S)"
sudo install -m 0755 ./k6-v2.3.0-linux-arm64/k6 /usr/local/bin/k6
hash -r
```

- 기존 `k6`가 있으면 날짜가 붙은 파일로 백업한 뒤 교체한다.

**기대 결과**: 오류 없이 끝난다.

### 6. 설치 확인

```bash
cd ~
command -v k6
k6 version
```

**기대 결과**: `/usr/local/bin/k6`가 출력되고, 버전 출력에 `k6 v2.3.0`과 `linux/arm64`가 있다.

## 유의 사항

- **RPM을 쓰지 않는 이유**: k6 공식 RPM 저장소는 x86_64 패키지만 제공한다. `t4g` (ARM64)에서는 공식 ARM64 압축 바이너리를 사용한다. 이 방식으로 설치하면 `dnf`나 `rpm -q` 목록에 나타나지 않으므로 6단계 명령으로 확인한다.
- **업데이트**: 새 버전 파일로 2~6단계를 반복한다.
- **사용 후 정리**: 부하 시험이 끝나면 1단계에서 추가한 `pet-prod-vpce-sg` 임시 규칙을 지우고 인스턴스를 종료한다.

| 증상 | 확인할 것 |
| --- | --- |
| `NoSuchKey` | 버킷, `tools/k6/` 경로, 파일 이름과 버전 |
| `AccessDenied` | 객체가 `tools/` 아래에 있는지, EC2 역할과 엔드포인트 정책 |
| S3 다운로드 시간 초과 | `pet-prod-vpce-rtb`에 S3 게이트웨이 엔드포인트 경로(`pl-...`)가 있는지 |
| `Exec format error` | `uname -m`이 `aarch64`인데 `amd64` 파일을 받지 않았는지 |
| `k6: command not found` | `/usr/local/bin/k6 version`으로 직접 실행해 보고 `echo $PATH`에 `/usr/local/bin`이 있는지 |

## 참고 문서

- [Install k6 - Grafana k6](https://grafana.com/docs/k6/latest/set-up/install-k6/)
- [k6 v2.3.0 release - GitHub](https://github.com/grafana/k6/releases/tag/v2.3.0)
- [Gateway endpoints for Amazon S3 - Amazon VPC](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
