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

