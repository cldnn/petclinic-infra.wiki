> **목적**: 부하 시험 전에 `owners` 2만, `pets` 3만, `visits` 5만, 총 10만 건의 테스트 데이터를 넣는다. 선택 작업이다.

| 항목 | 내용 |
| --- | --- |
| 선행 조건 | [04. 데이터베이스 서버](04.-데이터베이스-서버) 9단계 완료 (스키마, 기본 데이터) |
| 작업 위치 | WAS Session Manager 세션 (`ec2-user`) |
| 사용 파일 | [`db/test-data/generate_test_data.sql`](https://github.com/cldnn/petclinic-infra/blob/main/db/test-data/generate_test_data.sql), [`db/test-data/run_generate_data.sh`](https://github.com/cldnn/petclinic-infra/blob/main/db/test-data/run_generate_data.sh) |

## 절차

### 1. 작업 폴더와 파일 준비

```bash
mkdir -p ~/testsql && cd ~/testsql
vi generate_test_data.sql   # db/test-data/generate_test_data.sql 내용 붙여 넣기
vi run_generate_data.sh     # db/test-data/run_generate_data.sh 내용 붙여 넣기
chmod +x run_generate_data.sh
```

**기대 결과**: `ls -l`에 두 파일이 있고 `run_generate_data.sh`에 실행 권한(`x`)이 있다.

### 2. 실행

```bash
DB_HOST=<PROXY_ENDPOINT> ./run_generate_data.sh
```

암호 입력 프롬프트가 세 번 나온다 (기존 데이터 확인, 생성, 최종 확인). `cloud9-pet` 암호를 입력한다.

**기대 결과**:

```
owners : 20000 / 20000
pets   : 30000 / 30000
visits : 50000 / 50000

[SUCCESS] 테스트 데이터 생성 완료 (총 100,000건, ...)
```

## 유의 사항

- **중복 방지**: 이름이 `LT_OWNER_`, `LT_PET_`, `LT_VISIT_`로 시작하는 데이터가 하나라도 있으면 스크립트가 멈춘다.
- **트랜잭션**: 세 테이블 삽입이 하나의 트랜잭션이다. 중간에 실패하면 `COMMIT` 전이므로 연결이 끊기면서 롤백된다.
- **FK 검증 결과**: 로그 파일의 `pets_without_owner`, `pets_without_type`, `visits_without_pet`가 모두 0이어야 한다.

## 롤백

```sql
START TRANSACTION;
DELETE v FROM visits v JOIN pets p ON v.pet_id = p.id WHERE p.name LIKE 'LT_PET_%';
DELETE FROM pets   WHERE name LIKE 'LT_PET_%';
DELETE FROM owners WHERE first_name LIKE 'LT_OWNER_%';
COMMIT;
```

**기대 결과**: 세 테이블에서 `LT_` 접두사 데이터 건수가 0이다.
