# 1.준비하기
## 1.1. 소프트웨어 준비하기
PHP, MySQL을 준비하세요.  
개별적으로 설치하기 번거로우시다면 [XAMPP](https://www.apachefriends.org/)를 사용하세요.

## 1.2. 필요한 PHP 버전
FCA는 PHP 5.6 이상 버전에서 동작합니다.

## 1.3. FCA 설치
그냥 [다운로드](https://github.com/freetercoder/fca/releases)하세요. 그리고 아무 디렉토리에 압축을 푸세요.

## 1.4. 데이터베이스 시작하기
MariaDB 서버를 시작하세요.  

![K-001](https://github.com/freetercoder/fca/assets/136301018/00ea25d2-89b9-4e05-a8c7-d82d6eb71190)

## 1.5. 데이터베이스 생성
테스트할 데이터베이스를 생성해요.
```SQL
CREATE DATABASE `fca` /*!40100 COLLATE 'utf8mb4_general_ci' */;
```

# 2. 설정하기
## 2.1. FCA에게 데이터베이스 정보를 알려주세요.
`_fca/user/user.config.php`
```php
//////////////////////////////////////////////////
// database
//////////////////////////////////////////////////

const DB_HOST = "localhost";
const DB_PORT = "3306";
const DB_USER = "fca_user";
const DB_PASSWORD = "1234";
const DB_NAME = "fca";
const DB_CHARSET = "utf8";
```

## 2.2. 서버를 시작해요.
```
php -S localhost:7000
```

# 3. 만들기
## 3.1. 데이터베이스 테이블을 만들어요.
### 3.1.1. Gen 페이지 접속
1. [http://localhost:7000/__dev/gen.php](http://localhost:7000/__dev/gen.php) 에 접속하세요.  
![K-002](https://github.com/freetercoder/fca/assets/136301018/a29a2c51-f2f2-4add-9504-27e7dec4fd98)

### 3.1.2. 생성하기
1. 커맨드에 `article title content` 를 입력하세요.
2. APPLY DB를 선택하세요.
3. create member table을 체크하세요.
4. generate 버튼을 클릭하세요.
![K-003](https://github.com/freetercoder/fca/assets/136301018/025a7e6c-0bce-4e7f-9b15-c2e1e15426fd)

### 3.1.3. SQL RESULT 항목 확인하기
SQL RESULT 항목이 나왔는지 확인해요.
![K-004](https://github.com/freetercoder/fca/assets/136301018/36f5bd91-2c56-438d-afb2-290a1cf0b293)  

### 3.1.4. 데이터베이스 테이블 확인하기
`article` 테이블과 `member` 테이블이 생성되었는지 확인하세요.
![K-005](https://github.com/freetercoder/fca/assets/136301018/222da50e-a853-48ca-a8a5-f6bc8b00d915)  
  
![K-006](https://github.com/freetercoder/fca/assets/136301018/9d512595-4e75-40d2-a536-2e6843535809)  
  
![K-007](https://github.com/freetercoder/fca/assets/136301018/8690df3e-9a48-4768-9483-a6aeab65b64b)  

### 3.1.5. `member` 샘플 데이터 확인하기
`member` 테이블에 샘플 데이터가 있는지 확인해요.  
![K-008](https://github.com/freetercoder/fca/assets/136301018/4a1b3275-1b4b-4832-b52e-fa76d475ec79)

## 3.2. API 초안을 생성해요.
### 3.2.1. 파일 생성하기
1. [http://localhost:7000/__dev/gen.php](http://localhost:7000/__dev/gen.php) 페이지로 돌아가요.
2. 커맨드에 `article title content`가 입력되어 있는지 확인해요.
3. SQL 항목은 ONLY SHOW로 변경해요.
3. create member table을 체크 해지하세요.
4. Template API Generate 항목을 APPLY FILE을 선택해요.
5. generate 버튼을 클릭해요.

![K-009](https://github.com/freetercoder/fca/assets/136301018/b83b1d77-6f5a-49e9-886b-63b6b278ab06)

### 3.2.2. FILE RESULT 항목 확인하기
FILE RESULT 항목이 나왔는지 확인해요.
![K-010](https://github.com/freetercoder/fca/assets/136301018/834e23ed-0f74-4dac-8250-8357d726e169)

### 3.2.3. 생성된 파일 확인하기
API 초안 PHP 파일이 생성되었는지 확인해요.
![K-011](https://github.com/freetercoder/fca/assets/136301018/50579321-8438-43ba-94b4-82bde5ed6409)


# 4. API를 테스트해요.
## 4.1. 데이터 생성 테스트
### 4.1.1. 회원 토큰 확인하기
자동 생성된 회원의 토큰을 확인해요.  
![K-012](https://github.com/freetercoder/fca/assets/136301018/39806b14-4fc7-4f0c-8e2c-a43d47e86697)

1. 테스트 페이지 [http://localhost:7000/__dev/test.php](http://localhost:7000/__dev/test.php) 에 접속해요.
2. bearer 부분에 자동 생성된 회원의 토큰을 입력해요.
3. 메소드는 POST(기본값) 인지 확인해요.
4. URL 은 `/article` 을 입력해요.
5. 본문은 다음의 코드를 입력해요.

```JSON
{
    "title" : "fca title",
    "content" : "fca content"
}
```

6. send request를 눌러요.
7. 결과를 확인해요.

![K-013](https://github.com/freetercoder/fca/assets/136301018/8c894cf0-90de-48eb-af62-5733bde79b32)

### 4.1.2. 데이터베이스에서도 확인하기
데이터베이스에서도 다시 한번 확인해요.  
![K-014](https://github.com/freetercoder/fca/assets/136301018/73dd27cf-c703-469e-b289-9e332d7c5f07)

## 4.2. 데이터 목록 조회 테스트
1. 테스트 페이지 [http://localhost:7000/__dev/test.php](http://localhost:7000/__dev/test.php) 로 돌아와요.
2. bearer 는 비워둬요.
3. 메소드를 GET으로 변경해요.
4. URL 은 `/article`인지 확인해요.
5. 본문은 비워둬요.
6. send request를 눌러요.
7. 결과를 확인해요.

![K-015](https://github.com/freetercoder/fca/assets/136301018/1f52527a-e1ae-42b0-afae-4093db14c09c)

## 4.3. 데이터 개별 조회 테스트
1. 테스트 페이지 [http://localhost:7000/__dev/test.php](http://localhost:7000/__dev/test.php) 로 돌아와요.
2. bearer 는 비워둬요.
3. 메소드를 GET으로 변경해요.
4. URL 은 `/article/1`로 변경해요.
5. 본문은 비워둬요.
6. send request를 눌러요.
7. 결과를 확인해요.

![K-016](https://github.com/freetercoder/fca/assets/136301018/d36c33a0-813c-4c3c-9f90-9c2d62b59443)

## 4.4. 데이터 수정 테스트
1. 테스트 페이지 [http://localhost:7000/__dev/test.php](http://localhost:7000/__dev/test.php) 에 접속해요.
2. bearer는 비워둬요.
3. 메소드는 PUT으로 변경해요.
4. URL 은 `/article`을 입력해요.
5. 본문은 다음의 코드를 입력해요.

```JSON
{
    "title" : "fca title modified",
    "content" : "fca content is changed"
}
```

6. send request를 눌러요.
7. 결과를 확인해요.

![K-017](https://github.com/freetercoder/fca/assets/136301018/b3a80d1b-885d-4d62-a969-95302326a83f)

**실패했어요!** `bearer`가 비어있기 때문에 인증되지 않았다는 오류가 보여요.  
![K-018](https://github.com/freetercoder/fca/assets/136301018/9f9c7030-787a-4a60-afb9-0ece6aa4a35e)

1. `bearer`를 채우고 다시 send request를 눌러요.

![K-019](https://github.com/freetercoder/fca/assets/136301018/c3f7335d-1f66-4755-ae8b-e6dab205c9d0)

## 4.5. 데이터 삭제 테스트
1. 테스트 페이지 [http://localhost:7000/__dev/test.php](http://localhost:7000/__dev/test.php) 에 접속해요.
2. bearer를 채워요.
3. 메소드는 DELETE 로 변경해요.
4. URL 은 `/article/1`을 입력해요.
5. send request를 눌러요.
6. 결과를 확인해요.

![K-020](https://github.com/freetercoder/fca/assets/136301018/70bf0fb5-e941-4b36-ae63-638710a5bd00)


# 5. 코드 둘러보기
