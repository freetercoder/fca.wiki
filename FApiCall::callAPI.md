## 분류
[API 목록](https://github.com/freetercoder/fca/wiki/API-%EB%AA%A9%EB%A1%9D) > [FApiCall](https://github.com/freetercoder/fca/wiki/FApiCall)

## callAPI
### 설명
외부 API를 호출합니다.  http, https 둘 다 지원합니다.

### 함수 원형
```PHP
public static function callAPI($method, $url, $data=[], $is_json_request = true, $http_headers=[])
```

### 매개변수
#### `$method`
http 메소드입니다. GET, POST, PUT, DELETE 등을 지원합니다.

#### `$url`
호출한 URL 주소입니다.

#### `$data`
전달할 데이터입니다. POST, PUT일 경우 http body로 전달되며, 그 외의 경우에는 쿼리 스트링 형식으로 API를 호출합니다.  
`$is_json_request` 매개변수가 `true`라면 JSON 형식으로 바꿔서 API를 호출하며, `false`라면 `http_build_query` 방식으로 호출합니다.

#### `$is_json_request`
요청이 JSON인지 나타냅니다.  
`true`로 설정될 경우 호출 헤더에 `application/json`이 추가됩니다.
`true`로 설정된 경우 `$data` 매개변수를 JSON 형식으로 변경합니다.

#### `$http_headers`
`추가로 전달할 http 헤더 정보를 기술합니다.

### 예제
```
FApiCall::callAPI("PUT", "http://localhost:8000/article/4", 
    ["title" => "api title", "content" => "api content"], 
    true, 
    ["Authorization" => "bearer 657fdc1c1ae3a3.19476978"]
);
```
이 예제는 http://localhost:8000/article/4 주소에 PUT 메소드로 `title`, `content` 정보를 `Authorization` 헤더와 함께 전송합니다.