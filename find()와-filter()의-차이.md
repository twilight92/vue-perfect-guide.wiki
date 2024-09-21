## 공통점
둘 다 배열에서 특정 조건을 만족하는 요소를 찾는 데 사용.
<br><br>


## 차이점
동작 방식과 반환 값이 다름
<br><br>

## `find()` 메서드
- 목적<br>배열에서 조건을 만족하는 **첫 번째 요소**를 반환
- 반환 값<br>조건을 만족하는 첫 번째 요소 반환<br>조건을 만족하는 요소가 없을 경우 `undefined`를 반환
```js
const numbers = [1, 2, 3, 4, 5];
const result = numbers.find(num => num > 3);
console.log(result);  // 4 (첫 번째로 조건을 만족하는 요소)
```
<br>

## `filter()` 메서드
- 목적<br>배열에서 조건을 만족하는 **모든 요소**들을 새로운 배열로 반환
- 반환 값<br>조건을 만족하는 요소들로 구성된 **새로운 배열**을 반환<br>조건을 만족하는 요소가 없을 경우 빈 배열을 반환
```js
const numbers = [1, 2, 3, 4, 5];
const result = numbers.filter(num => num > 3);
console.log(result);  // [4, 5] (조건을 만족하는 모든 요소)
```