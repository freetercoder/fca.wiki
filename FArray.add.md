## 분류
[API 목록](https://github.com/freetercoder/fca/wiki/API-%EB%AA%A9%EB%A1%9D) > [FArray](https://github.com/freetercoder/fca/wiki/FArray)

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
$arr = [1,2,3,4,5];
$a = farray($arr)->add(6)->val(); // [1,2,3,4,5,6]
```