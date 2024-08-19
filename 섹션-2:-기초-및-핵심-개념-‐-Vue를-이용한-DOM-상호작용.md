# Vue 앱 인스턴스 생성 및 연결
```html
<section id="app"></section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            
        }
    }
});

app.mount('#app');
```
<br>

# 데이터 출력
## 보간법 및 데이터 바인딩
```html
<section id="app">
    <p>{{ courseGoal }}</p>
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            courseGoal: 'Finish the course and learn Vue!'
        }
    }
});

app.mount('#app');
```
<br>

## “v-bind” 디렉티브로 속성 바인딩
데이터 출력은 항상 보간법으로만 하는 것이 아니다.<br>
이중 중괄호 구문은 여닫는 HTML 태그에 대해서만 사용 가능하기 때문에<br>
보간 구문을 속성으로 대체한 버전<br>
```html
<section id="app">
    <a v-bind:href="vueLink"></a>
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            vueLink: 'https://vuejs.org/'
        }
    }
});

app.mount('#app');
```
<br>

## Vue 앱의 "메서드" 이해하기
methods 객체에서 쓸 함수의 이름은 어떻게 지어도 괜찮지만<br>
이 객체에서 정의하는 프로퍼티는 호출 가능한 “함수”여야한다.<br>
이 때 function()을 사용하거나 data에서와 마찬가지로 메서드 속기법 사용 가능<br>
```html
<section id="app">
    <p>{{ ouputGoal() }}</p>
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            
        }
    },
    methods: {
        ouputGoal: function() {

        }
    }
});

app.mount('#app');
```
<br>

## Vue 앱 내에서 데이터 작업하기
this 키워드는 data 내의 객체가 아니라 다른 걸 참조하는 것이 보통이지만<br>
Vue 때문에 data 내의 객체를 참조할 수 있게 된다.<br><br>
Vue는 data 객체에서 반환하는 데이터 전체를 가져다가<br>
데이터를 병합해서 전역 Vue 인스턴스 객체를 만든다.<br>
<br>
methods도 마찬가지.<br>
this 키워드를 사용하면 전역 Vue 인스턴스 객체에 저장된 모든 데이터에 액세스할 수 있다.<br>
그래서 methods 내부의 사용자 설정 메서드에 쓰인 this 키워드를 사용해서 data를 참조할 수 있다<br>
```html
<section id="app">
    <p>{{ ouputGoal() }}</p>
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            courseGoalA: 'courseGoalA Text',
            courseGoalB: 'courseGoalB Text',
        }
    },
    methods: {
        ouputGoal() {
            const randomNumber = Math.random();
            if (randomNumber < 0.5) {
                return this.courseGoalA;
            } else {
                return this.courseGoalA;
            }
        }
    }
});

app.mount('#app');
```
<br>

## v-html을 사용하여 원시 HTML 콘텐츠 출력하기
```html
<section id="app">
    <p v-html="ouputGoal()"></p>
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            courseGoalA: 'courseGoalA Text',
            courseGoalB: '<h2>courseGoalB Text</h2>',
        }
    },
    methods: {
        ouputGoal() {
            const randomNumber = Math.random();
            if (randomNumber < 0.5) {
                return this.courseGoalA;
            } else {
                return this.courseGoalB;
            }
        }
    }
});

app.mount('#app');
```