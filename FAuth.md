# 분류
[API 목록](https://github.com/freetercoder/fca/wiki/API-%EB%AA%A9%EB%A1%9D)

# 개요
인증에 관련된 정적 함수가 모여있는 클래스입니다.

# 함수 목록
## headers
### 설명
http 요청의 모든 헤더를 가지고 옵니다. `getallheaders`의 별칭입니다.

### 함수 원형
```PHP
public static function headers()
```

### 반환값
헤더의 연관 배열을 반환합니다.

### 예제
```PHP
var_dump(FAuth::headers());
```

**응답**
```PHP
array(15) {
  ["Host"]=>
  string(14) "localhost:7000"
  ["Connection"]=>
  string(10) "keep-alive"  
  ["Accept"]=>
  string(46) "application/json, text/javascript, */*; q=0.01"
  ["Content-Type"]=>
  string(31) "application/json; charset=utf-8"
  ["X-Requested-With"]=>
  string(14) "XMLHttpRequest"  
  ["User-Agent"]=>
  string(129) "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/118.0.0.0 Whale/3.23.214.17 Safari/537.36"
    ["Sec-Fetch-Site"]=>
  string(11) "same-origin"
  ["Sec-Fetch-Mode"]=>
  string(4) "cors"
  ["Sec-Fetch-Dest"]=>
  string(5) "empty"
  ["Referer"]=>
  string(36) "http://localhost:7000/__dev/test.php"
  ["Accept-Encoding"]=>
  string(17) "gzip, deflate, br"
  ["Accept-Language"]=>
  string(35) "ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7"
}
```

## bearer
### 설명
HTTP 헤더 `Authorization bearer {VALUE}` 가 있다면 `{VALUE}` 에 해당하는 값을 가지고 옵니다.


### 함수 원형
```PHP
public static function bearer($default=null) : str | $default
```

### 반환값
HTTP 요청 헤더에 Authorization bearer가 있다면 해당하는 값을 반환합니다.
그렇지 않다면 `$default`를 반환합니다.

### 매개변수
#### `$default`
bearer를 찾지 못해을 경우 반환할 값입니다.


### 예제 - bearer 있음.
**REST 요청**
```
GET /article
Authorization: bearer 657fdc1c1ae3a3.19476978
```

**PHP 코드**
```PHP
$a = FAuth::bearer();
var_dump($a);
```

**결과**
```
string(23) "657fdc1c1ae3a3.19476978"
```

### 예제 2 - bearer 없음
**REST 요청**
```
GET /article
```

**PHP 코드**
```PHP
$a = FAuth::bearer();
var_dump($a);
```

**결과**
```
null
```

## bearer_or_401
### 설명
HTTP 헤더 Authorization bearer {VALUE} 가 있다면 {VALUE} 에 해당하는 값을 가지고 옵니다. 해당하는 값이 없다면 401 Unauthorized 오류를 클라이언트에 내보냅니다.  
인증이 필수인 요청을 처리할 때 사용합니다.

### 함수 원형
```PHP
public static function bearer_or_401() : string | FResponse::_401_not_authorized()
```

### 반환값
성공하면 `bearer` 값을 가지고 옵니다.  
실패하면 클라이언트에 401 오류를 내보내고 더이상 요청은 처리되지 않습니다.

### 예제 - 성공
**REST 요청**
```
GET /article
Authorization: bearer 657fdc1c1ae3a3.19476978
```

**PHP 코드**
```PHP
echo "before" . PHP_EOL;
$a = FAuth::bearer_or_401();
echo "after" . PHP_EOL;
var_dump($a);
echo "after";
```

**결과**
```
before
after
string(23) "657fdc1c1ae3a3.19476978"
after
```

### 예제 - 실패
**REST 요청**
```
GET /article
```

**PHP 코드**
```PHP
echo "before" . PHP_EOL;
$a = FAuth::bearer_or_401();
echo "after" . PHP_EOL;
var_dump($a);
echo "after";
```

**결과**
```
before
```

## bearer_member_or_401
### 설명
bearer 에 일치하는 회원 정보가 있다면 해당 회원을 반환합니다.  
만약 없다면 http response 401 오류를 클라이언트에 반환하고 실행을 끝냅니다.

### 사전 준비
이 함수가 실행되려면 데이터베이스에 `member` 테이블이 필요합니다.  
아직 `member` 테이블이 없다면 [시작하기 - 3.1. 데이터베이스 테이블을 만들어요.](https://github.com/freetercoder/fca/wiki/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0#31-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%ED%85%8C%EC%9D%B4%EB%B8%94%EC%9D%84-%EB%A7%8C%EB%93%A4%EC%96%B4%EC%9A%94)를 참고해서 `member` 테이블을 생성합니다.  
만약 직접 테이블을 생성하고 싶다면 다음의 쿼리를 실행하세요.  
```SQL
CREATE TABLE `member` 
( 
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,    
    `member_token` VARCHAR(255) NULL  ,
    `visible_status` CHAR(10) NULL DEFAULT 'public' ,
    `insert_dt` datetime NOT NULL  DEFAULT CURRENT_TIMESTAMP,
    `update_dt` datetime NULL  on update CURRENT_TIMESTAMP,

    PRIMARY KEY (`id`)
) ENGINE = InnoDB CHARSET=utf8mb4 COLLATE utf8mb4_general_ci;    
```

임시 회원 토큰도 생성하려면 다음의 쿼리도 실행합니다.
```SQL
insert into member (member_token) values ('658142cda98558.51469325');
```

### 함수 원형
```PHP
public static function bearer_member_or_401() : array
```

### 반환값
bearer에 해당하는 회원 레코드 연관 배열을 반환합니다.

### 예제 - 성공
**REST 요청**
```
GET /article
Authorization: bearer 657fdc1c1ae3a3.19476978
```

**PHP 코드**
```PHP
echo "before" . PHP_EOL;
$member = FAuth::bearer_member_or_401();    
var_dump($member);
echo "after" . PHP_EOL;
```

**결과**
```
before
array(5) {
  ["id"]=>
  string(1) "1"
  ["member_token"]=>
  string(23) "657fdc1c1ae3a3.19476978"
  ["visible_status"]=>
  string(6) "public"
  ["insert_dt"]=>
  string(19) "2023-12-18 14:43:56"
  ["update_dt"]=>
  NULL
}
after
```

### 예제 - 실패
**REST 요청**
```
GET /article
```

**PHP 코드**
```PHP
echo "before" . PHP_EOL;
$member = FAuth::bearer_member_or_401();    
var_dump($member);
echo "after" . PHP_EOL;
```

**결과**
```
before
```