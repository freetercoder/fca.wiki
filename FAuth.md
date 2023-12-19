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