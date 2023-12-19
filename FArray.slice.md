## 분류
[API 목록](https://github.com/freetercoder/fca/wiki/API-%EB%AA%A9%EB%A1%9D) > [FArray](https://github.com/freetercoder/fca/wiki/FArray)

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