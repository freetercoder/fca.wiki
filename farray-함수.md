## 분류
[API 목록](https://github.com/freetercoder/fca/wiki/API-%EB%AA%A9%EB%A1%9D) > [FArray](https://github.com/freetercoder/fca/wiki/FArray)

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