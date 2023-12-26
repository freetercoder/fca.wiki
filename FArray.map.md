## 분류
[API 목록](https://github.com/freetercoder/fca/wiki/API-%EB%AA%A9%EB%A1%9D) > [FArray](https://github.com/freetercoder/fca/wiki/FArray)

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
$arr = [1,2,3,4,5];
$a = farray($arr)
        ->map(
            function($x){
                return $x * 2;
            }
        ) ->val(); // [2,4,6,8,10]        
```