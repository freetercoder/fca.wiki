# 분류
[API 목록](https://github.com/freetercoder/fca/wiki/API-%EB%AA%A9%EB%A1%9D)

# 개요
PHP의 배열을 래핑한 클래스입니다.

# 함수 목록
## val
### 설명
`FArray` 객체를 PHP의 배열로 반환합니다.

### 함수 원형
```PHP
public function val() : array
```

### 반환값
PHP의 배열을 반환합니다.

## find
### 설명
연관배열의 키로 값을 찾습니다. 중첩되어 있는 배열도 찾을 수 있습니다.  
JSON 요청을 파싱할 때 유용하게 사용됩니다.

### 함수 원형
```PHP
public function find($key, $default=null) : Mixed
```

### 반환값
찾아낸 값을 반환합니다.

### 매개변수
#### `$key`
찾을 연관배열의 키입니다.

#### `$default`
키에 해당하는 값을 찾지 못했을 경우 반환할 값입니다.

### 예제
```PHP
$sample = [
    "first" => "first value",
    "second" => [
        "third" => [
            "fourth" => "fourth depth value"
        ]
    ]
];

echo farray($sample)->find("first"); // first value
echo farray($sample)->find("second.third.fourth"); // fourth depth value
echo farray($sample)->find("nothing", "NULL"); // NULL
```

## slice
### 설명
배열을 슬라이싱합니다.

### 함수 원형
```PHP
public function slice($start=0, $end=null) : FArray
```

### 반환값
슬라이싱한 값을 내부에 보관하고 FArray 객체를 반환합니다.


### 매개변수
#### `$start`
시작할 인덱스입니다.


#### `$end`
마지막 인덱스입니다. 생략하면 배열의 가장 마지막 값으로 간주됩니다.

### 예제
```PHP
$arr = [1,2,3,4,5];
$a = farray($arr)->slice(0,1)->val(); // [1]
$b = farray($arr)->slice(2)->val(); // [3,4,5]
$c = farray($arr)->slice(1)->slice(2)->val(); // [4,5]
```

## join
### 설명
순차 배열을 합쳐서 문자열로 만듭니다.

### 함수 원형
```PHP
public function join($glue="") : string 
```

### 반환값
합쳐진 문자열을 반환합니다.


### 매개변수
#### `$glue`
각 배열을 연결할 문자열입니다.


### 예제
```PHP
$arr = [1,2,3,4,5];
farray($arr)->join(" - "); // string(17) "1 - 2 - 3 - 4 - 5"
```

## add
### 설명
순차 배열에 값을 추가합니다.

### 함수 원형
```PHP
 public function add($value) : FArray
```


### 매개변수
#### `$value`
추가할 값입니다.


### 예제
```PHP
$a = farray($arr)->add(6)->val(); // [1,2,3,4,5,6]
```

## map
### 설명
배열 항목에 $func 함수를 적용한 결과를 반환합니다.

### 함수 원형
```PHP
public function map($func) : FArray
```

### 매개변수
#### `$func`
적용할 함수입니다.


### 예제
```PHP
$a = farray($arr)
        ->map(
            function($x){
                return $x * 2;
            }
        ) ->val(); // [2,4,6,8,10]        
```

## farray
### 설명
FArray 객체를 생성하는 팩토리 함수입니다.

### 함수 원형
```PHP
function farray($_array) : FArray
```

### 반환값
새로운 FArray 객체 인스턴스를 반환합니다.

### 매개변수
#### `$_array`
데이터로 사용할 배열입니다.

### 예제
```PHP
$a = farray([1,2,3]);
var_dump($a);
```

**결과**
```PHP
object(FArray)#4 (1) {
  ["_array":"FArray":private]=>
  array(3) {
    [0]=>
    int(1)
    [1]=>
    int(2)
    [2]=>
    int(3)
  }
}
```