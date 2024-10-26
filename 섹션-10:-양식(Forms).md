# 요소의 양식 받는 법
모두 v-model을 활용한다.
- input[type="text"]
- input[type="number"]
- select
- input[type="checkbox"]
- input[type="radio"]

## v-model로 가리키는 초깃값
- input[type="text"]<br>→ 빈 문자열 `this.userName = '';`
- input[type="number"]<br>→ null `this.userAge = null;`
- select<br>→ value `this.referrer = 'wom';`
- input[type="checkbox"]
  - 단수 → 빈 배열 `this.interest = [];` (추가되는 값은 value)
  - 복수 → 참/거짓 `this.confirm = false;`
- input[type="radio"]<br>→ `this.how = null;`

## 특이점
v-model 대신 $ref를 사용할 수 있는데<br>
숫자의 경우 숫자가 아닌 문자를 가져옴<br>
원리가 다르지만 데이터를 한 번 읽으면 된다면 $ref도 좋은 선택
