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
