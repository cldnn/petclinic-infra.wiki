> **목적**: WAS EC2 인스턴스 2대(AZ A, C)에 Java 8, Tomcat 9, PetClinic WAR, CloudWatch 에이전트를 설치한다. Tomcat 기동은 DB 구축 뒤 [05. WAS 기동과 내부 ALB](05-WAS-기동과-내부-ALB)에서 한다.

| 항목 | 내용 |
| --- | --- |
| 선행 조건 | [02. 네트워크](02-네트워크) 완료, 역할 `pet-shared-net-role-ec2-cwa-ssm` 존재 |
| 필요 권한 | `pet-shared-was-group`, `pet-shared-sec-group-all-01`, `pet-shared-sec-group-all-02`, 패키지 버킷 업로드는 `pet-shared-web-group` (`AmazonS3FullAccess`) |
| 작업 위치 | EC2 콘솔, 로컬 PC 터미널, Session Manager 세션 |
| 로컬 준비물 | AWS CLI v2, Session Manager 플러그인, Java 8 JDK, 저장소의 [`was/`](https://github.com/cldnn/petclinic-infra/tree/main/was) 소스 |

## 절차

### 1. EC2 인스턴스 생성 (2대)

EC2 → **Instances** → **Launch instances**에서 아래 값으로 2대를 만든다. 2a와 2c는 서브넷과 이름만 다르다.

| 항목 | 값 |
| --- | --- |
| Name | `pet-prod-was-ec2-2a`, `pet-prod-was-ec2-2c` (추측: 개발 환경 이름 `pet-dev-aml-was-ec2-2a` 기준) |
| AMI | Amazon Linux 2023 kernel-6.18 AMI, **64-bit (Arm)** |
| Instance type | `t4g.small` |
| Key pair | `<KEY_PAIR>` (4-2단계 SCP 전송에 필요) |
| VPC | `pet-prod-net-vpc` |
| Subnet | `pet-prod-was-sn-2a` / `pet-prod-was-sn-2c` |
| Auto-assign public IP | Disable |
| Firewall (security groups) | Select existing → `pet-prod-was-sg` |
| Advanced details → IAM instance profile | `pet-shared-net-role-ec2-cwa-ssm` |
| Advanced details → Termination protection | Enable |

**기대 결과**: 두 인스턴스가 `Running`이고 **Status check**가 `3/3 checks passed`다.

### 2. Session Manager 접속 확인

EC2 → 인스턴스 선택 → **Connect** → **Session Manager** → **Connect**. 접속 후 `ec2-user`로 바꾼다.

```bash
sudo -iu ec2-user
```

**기대 결과**: 셸 프롬프트가 열린다. 접속 버튼이 비활성이면 역할 연결 후 SSM Agent 등록까지 몇 분 기다린다.

### 3. WAR 빌드 (로컬 PC)

PetClinic은 Java 8로 빌드해야 한다. 로컬에 Java 8 JDK가 없으면 설치한다.

| OS | 설치 방법 |
| --- | --- |
| Windows | [Amazon Corretto 8 Windows x64 MSI](https://corretto.aws/downloads/latest/amazon-corretto-8-x64-windows-jdk.msi) 설치 → 환경 변수 `JAVA_HOME`을 JDK 폴더(예: `C:\Program Files\Amazon Corretto\jdk1.8.0_XXX`, `\bin` 제외)로, `Path`에 `%JAVA_HOME%\bin` 추가 → 터미널 재시작 |
| macOS | `brew install --cask zulu@8` → `export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)` (현재 터미널에만 적용) |
| Linux, WSL | `sudo apt install -y openjdk-8-jdk` |

저장소의 `was` 폴더(`pom.xml`, `mvnw`, `src`가 있는 곳)에서 빌드한다.

```bash
# macOS, Linux
./mvnw -PMySQL -Dmaven.test.skip=true clean package
```

```powershell
# Windows PowerShell
.\mvnw.cmd -PMySQL "-Dmaven.test.skip=true" clean package
```

**기대 결과**: `java -version`과 `javac -version`이 `1.8.0_...`이고, 빌드 후 `target/petclinic.war`가 생긴다.

### 4. 설치 파일 반입

WAS는 인터넷에 나갈 수 없다. Tomcat은 패키지 버킷(S3 게이트웨이 엔드포인트 경유)으로, WAR는 Session Manager 경유 SCP로 들여온다.

#### 4-1. Tomcat 설치 파일을 패키지 버킷에 올리기 (인터넷 PC)

1. 공식 사이트에서 두 파일을 같은 폴더에 받는다. 압축은 풀지 않는다.

   | 파일 | 주소 |
   | --- | --- |
   | 설치 파일 | `https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.122/bin/apache-tomcat-9.0.122.tar.gz` |
   | SHA-512 체크섬 | `https://downloads.apache.org/tomcat/tomcat-9/v9.0.122/bin/apache-tomcat-9.0.122.tar.gz.sha512` |

   ```bash
   curl -fLO https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.122/bin/apache-tomcat-9.0.122.tar.gz
   curl -fLO https://downloads.apache.org/tomcat/tomcat-9/v9.0.122/bin/apache-tomcat-9.0.122.tar.gz.sha512
   ```

   Windows에서는 `curl` 대신 `curl.exe`를 쓴다. 브라우저로 받을 때 체크섬 파일이 `.sha512.txt`로 저장되면 `.txt`를 지운다.
2. 패키지 버킷 `pet-prod-packages-s3`가 없으면 만든다: S3 → **Create bucket** → General purpose, `ap-northeast-2`, **Block all public access 켬**, 나머지 기본값.
3. S3 → `pet-prod-packages-s3` → `tools/tomcat/` 폴더(없으면 **Create folder**)에서 **Upload**로 두 파일을 올린다.

**기대 결과**: `s3://pet-prod-packages-s3/tools/tomcat/`에 아래 두 객체가 있고 크기가 0보다 크다.

```
apache-tomcat-9.0.122.tar.gz
apache-tomcat-9.0.122.tar.gz.sha512
```

#### 4-2. WAR 전송 (로컬 PC → EC2)

1. 액세스 키를 만든다: IAM → **Users** → 본인 → **Security credentials** → **Create access key** → **Command Line Interface (CLI)**.
2. 로컬 터미널에서 프로필을 등록한다.
   ```bash
   aws configure --profile was-user
   # Access key ID, Secret access key 입력 / region: ap-northeast-2 / output: (엔터)
   aws sts get-caller-identity --profile was-user
   ```
3. `was` 폴더에서 인스턴스마다 WAR를 보낸다. `<INSTANCE_ID>`는 2a, 2c 인스턴스 ID다.
   ```bash
   scp -i <KEY_PATH>/<KEY_PAIR>.pem \
     -o 'ProxyCommand=aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters portNumber=%p --region ap-northeast-2 --profile was-user' \
     target/petclinic.war ec2-user@<INSTANCE_ID>:/home/ec2-user/
   ```

**기대 결과**: `get-caller-identity`가 본인 IAM 사용자 ARN을 출력하고, EC2에서 `ls -lh ~/petclinic.war`가 파일을 보여 준다.

> 5단계부터는 **2a, 2c 인스턴스 각각**의 Session Manager 세션에서 `ec2-user`로 실행한다.

### 5. Java 8 설치와 버전 고정

```bash
sudo dnf install -y java-1.8.0-amazon-corretto-devel
sudo dnf install -y python3-dnf-plugin-versionlock
sudo dnf versionlock add 'java-1.8.0-amazon-corretto*'
java -version
sudo dnf versionlock list
```

**기대 결과**: `java -version`이 `1.8.0_...`이고, `versionlock list`에 `java-1.8.0-amazon-corretto`가 있다.

### 6. Tomcat 설치

패키지 버킷에서 받아 체크섬을 확인한 뒤 설치한다.

```bash
cd /tmp
aws s3 cp s3://pet-prod-packages-s3/tools/tomcat/apache-tomcat-9.0.122.tar.gz . --region ap-northeast-2
aws s3 cp s3://pet-prod-packages-s3/tools/tomcat/apache-tomcat-9.0.122.tar.gz.sha512 . --region ap-northeast-2
sha512sum -c apache-tomcat-9.0.122.tar.gz.sha512
```

**기대 결과**: `apache-tomcat-9.0.122.tar.gz: OK`. `FAILED`가 나오면 설치하지 않고 4-1단계부터 다시 받는다.

```bash
[ -e /opt/tomcat/apache-tomcat-9.0.122 ] && echo "기존 설치 폴더가 있다. 덮어쓰기 전에 확인한다."
sudo mkdir -p /opt/tomcat
sudo tar --no-same-owner -xzf /tmp/apache-tomcat-9.0.122.tar.gz -C /opt/tomcat
sudo chown -R ec2-user:ec2-user /opt/tomcat/apache-tomcat-9.0.122
/opt/tomcat/apache-tomcat-9.0.122/bin/version.sh
```

- `--no-same-owner`: 압축 파일에 기록된 소유자 ID를 복원하지 않는다.

**기대 결과**: 첫 줄은 신규 설치라면 아무것도 출력하지 않는다. `version.sh` 출력은 아래와 같다.

```
Server version: Apache Tomcat/9.0.122
...
Architecture:   aarch64
JVM Version:    1.8.0_...
```

### 7. WAR 배치

```bash
cp ~/petclinic.war /opt/tomcat/apache-tomcat-9.0.122/webapps/
chmod 644 /opt/tomcat/apache-tomcat-9.0.122/webapps/petclinic.war
```

**기대 결과**: `ls -l /opt/tomcat/apache-tomcat-9.0.122/webapps/petclinic.war`의 소유자가 `ec2-user`, 권한이 `-rw-r--r--`다.

### 8. `setenv.sh` 작성 (Parameter Store 값 읽기)

Tomcat이 시작할 때 Parameter Store에서 JDBC URL과 Secret ARN을 읽어 JVM 옵션으로 넘긴다. 파라미터는 [05. WAS 기동과 내부 ALB](05-WAS-기동과-내부-ALB)에서 만든다.

```bash
tee /opt/tomcat/apache-tomcat-9.0.122/bin/setenv.sh > /dev/null <<'EOF'
#!/bin/sh

PETCLINIC_JDBC_URL="$(aws ssm get-parameter \
  --name /petclinic/prod/jdbc-url \
  --region ap-northeast-2 \
  --query 'Parameter.Value' --output text)" || exit 1

PETCLINIC_SECRET_ARN="$(aws ssm get-parameter \
  --name /petclinic/prod/secret-arn \
  --region ap-northeast-2 \
  --query 'Parameter.Value' --output text)" || exit 1

[ -n "$PETCLINIC_JDBC_URL" ] && [ "$PETCLINIC_JDBC_URL" != "None" ] || exit 1
[ -n "$PETCLINIC_SECRET_ARN" ] && [ "$PETCLINIC_SECRET_ARN" != "None" ] || exit 1

CATALINA_OPTS="${CATALINA_OPTS:-} -Djdbc.url=${PETCLINIC_JDBC_URL} -Djdbc.username=${PETCLINIC_SECRET_ARN}"
export CATALINA_OPTS
EOF
chmod 640 /opt/tomcat/apache-tomcat-9.0.122/bin/setenv.sh
```

- `jdbc.username`에 Secret ARN을 넣는 것은 의도한 값이다. AWS Secrets Manager JDBC 드라이버는 사용자 이름 자리의 Secret ID로 실제 사용자 이름과 암호를 조회한다.
- 파라미터를 읽지 못하면 `exit 1`로 Tomcat 시작이 실패한다. 잘못된 설정으로 기동하지 않게 하려는 것이다.

**기대 결과**: `ls -l .../bin/setenv.sh`의 권한이 `-rw-r-----`다.

### 9. 신뢰 프록시 설정 (`RemoteIpValve`)

`/opt/tomcat/apache-tomcat-9.0.122/conf/server.xml`의 `<Host ...>`와 `</Host>` 사이, 기존 `AccessLogValve` 위에 추가한다.

```xml
<Valve className="org.apache.catalina.valves.RemoteIpValve"
       remoteIpHeader="X-Forwarded-For"
       internalProxies="10\.9\.[01]\.(12[89]|13[0-9]|14[0-3]|16[0-9]|17[0-5])" />
```

`internalProxies`는 웹 서버(`10.9.0.128/28`, `10.9.0.160/28`)와 WAS(`10.9.1.128/28`, `10.9.1.160/28`) 대역이다. 이 값에서는 밸브가 사실상 동작하지 않는다 (유의 사항 참고).

**기대 결과**: Tomcat 기동 로그에 `server.xml` 파싱 오류가 없다. 기동은 [05](05-WAS-기동과-내부-ALB) 2단계에서 하므로 그때 확인한다.

### 10. systemd 서비스 등록

```bash
sudo tee /etc/systemd/system/petclinic-tomcat.service > /dev/null <<'EOF'
[Unit]
Description=Petclinic Tomcat 9
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=ec2-user
Group=ec2-user
Environment=JRE_HOME=/usr
WorkingDirectory=/opt/tomcat/apache-tomcat-9.0.122
ExecStart=/opt/tomcat/apache-tomcat-9.0.122/bin/catalina.sh run
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable petclinic-tomcat
```

DB와 파라미터가 아직 없으므로 여기서는 시작(`start`)하지 않는다.

**기대 결과**: `systemctl is-enabled petclinic-tomcat`이 `enabled`다.

### 11. CloudWatch 에이전트 설치 (메모리 지표)

```bash
sudo dnf install -y amazon-cloudwatch-agent

sudo tee /opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json > /dev/null <<'EOF'
{
  "agent": {
    "metrics_collection_interval": 60
  },
  "metrics": {
    "namespace": "CWAgent",
    "append_dimensions": {
      "InstanceId": "${aws:InstanceId}"
    },
    "metrics_collected": {
      "mem": {
        "measurement": ["mem_used_percent"]
      }
    }
  }
}
EOF

sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 \
  -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json -s
sudo systemctl enable amazon-cloudwatch-agent
```

**기대 결과**: `amazon-cloudwatch-agent-ctl -a status`의 `status`가 `running`이다. 몇 분 뒤 CloudWatch → **Metrics** → `CWAgent` 네임스페이스에 인스턴스별 `mem_used_percent`가 보인다.

### 12. 엔드포인트 이름 확인

```bash
for h in ssm ssmmessages secretsmanager monitoring; do
  echo -n "$h: "; getent ahostsv4 $h.ap-northeast-2.amazonaws.com | awk '{print $1}' | sort -u | tr '\n' ' '; echo
done
```

**기대 결과**: 4개 모두 `10.9.3.x` 사설 IP로 해석된다. 공인 IP가 나오면 [02. 네트워크](02-네트워크) 7단계의 프라이빗 DNS 설정을 확인한다.

## 유의 사항

- **파일 권한 근거**: Tomcat은 `logs`, `temp`, `work`, `webapps`에 쓰기 때문에 설치 폴더 소유자를 실행 계정(`ec2-user`)으로 맞춘다. `setenv.sh`는 `catalina.sh`가 셸로 읽어 들이므로 실행 권한이 필요 없고, 다른 사용자가 못 읽게 `640`으로 둔다. WAR는 실행 파일이 아니므로 `644`로 둔다. 운영에서는 Tomcat 전용 계정을 두는 편이 낫다.
- **Tomcat 설치 파일 주소**: `dlcdn.apache.org`와 `downloads.apache.org`에는 최신 버전만 남는다. 9.0.122가 내려가면 `https://archive.apache.org/dist/tomcat/tomcat-9/v9.0.122/bin/`에서 두 파일을 받는다.
- **패키지 버킷 접근 경로**: EC2는 S3 게이트웨이 엔드포인트로 버킷에 접근한다. 엔드포인트 정책([02](02-네트워크) 7단계)과 EC2 역할의 `pet-shared-sec-pol-project-packages-s3`가 모두 `pet-prod-packages-s3/tools/*`만 허용하므로, 파일은 반드시 `tools/` 아래에 둔다. 버킷 이름을 바꾸면 두 정책도 함께 고친다.
- **업로드 권한**: `pet-shared-was-group`에는 S3 쓰기 권한이 없다. 업로드는 `pet-shared-web-group` 구성원이 하거나 WAS 그룹에 해당 경로의 `s3:PutObject`를 추가한다.
- **WAR도 S3로 반입 가능**: WAR를 `tools/petclinic/` 아래에 올리고 6단계처럼 `aws s3 cp`로 받으면 4-2단계의 액세스 키와 키 페어가 필요 없다.
- **액세스 키**: 본인만 쓰고 저장소나 문서에 붙이지 않는다. 작업이 끝나면 IAM에서 비활성화하거나 삭제한다.
- **AMI에 포함되는 상태**: 이 인스턴스로 [06. WAS Auto Scaling](06-WAS-Auto-Scaling)의 AMI를 만든다. AMI를 만들기 전에 여기와 05의 설정을 모두 끝낸다.
- **ASG 단위 메모리 지표**: Auto Scaling 그룹 전체 메모리를 보려면 `append_dimensions`에 `"AutoScalingGroupName": "${aws:AutoScalingGroupName}"`을 더한다.
- **`RemoteIpValve`가 동작하지 않는 이유**: Tomcat에 직접 연결하는 쪽은 내부 ALB(`10.9.1.0/27`, `10.9.1.64/27`)인데 `internalProxies`에 이 대역이 없다. 그래서 밸브는 `X-Forwarded-For`를 건드리지 않는다. `whoami.jsp`는 이 헤더를 원래 모습(`사용자, CloudFront, 외부 ALB, 웹 서버`)으로 받아 직접 나눠 표시하므로, 지금 상태가 `whoami.jsp`와 맞는다. 내부 ALB 대역을 `internalProxies`에 넣으면 밸브가 헤더에서 신뢰 프록시 IP를 지우므로 `whoami.jsp`의 CloudFront, 웹 서버 IP 표시가 달라진다. 바꾸려면 `whoami.jsp`도 함께 고친다.

## 참고 문서

- [Start a session - SSH connections - AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html)
- [AWS Secrets Manager JDBC driver - GitHub](https://github.com/aws/aws-secretsmanager-jdbc)
- [Create the CloudWatch agent configuration file manually - Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Agent-Configuration-File-Details.html)
- [RemoteIpValve - Apache Tomcat 9 Configuration Reference](https://tomcat.apache.org/tomcat-9.0-doc/config/valve.html#Remote_IP_Valve)
