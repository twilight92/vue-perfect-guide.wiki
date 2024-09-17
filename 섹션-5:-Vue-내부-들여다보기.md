# Vue 반응성 심층 분석
## Proxy란?
[공식 문서](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Proxy)<br>
모던 JavaScript에 내장된 생성자 함수로<br>
Proxy 객체를 사용하면 한 객체에 대한 기본 작업을 가로채고 재정의하는 프록시를 만들 수 있다.<br><br>
Proxy 객체를 사용하면 원래 Object 대신 사용할 수 있는 객체를 만들지만,<br>
이 객체의 속성 가져오기, 설정 및 정의와 같은 기본 객체 작업을 재정의할 수 있다.<br><br>

### 예제1 - 기본
```js
const data = {
  message: "Hello!",
};

const handler = {
  set(target, key, value) {
    console.log(`target:`, target);
    console.log(`key:`, key);
    console.log(`value:`, value);
  },
};

const proxy = new Proxy(data, handler);

proxy.message = "Hello!!!!!";

```

- 첫 번째 인수 target: 래핑할 객체 → proxy를 통해 message에 엑세스 가능
- 두 번째 인수 handler1: 래핑된 객체에 대한 핸들러를 담고 있는 객체
  - handler 객체에는 특정 기능을 사용할 수 있는데, 프록시가 지원하는 일명 트랩을 설정할 수 있다.
  - 예시는 set 트랩
    - 정의된 setter 함수는 proxy에 새로운 프로퍼티가 설정될 때마다 트리거된다.<br>이를 통해 새 값이 설정된 프로퍼티가 무엇이며<br>설정된 새 값은 무엇이고 래핑된 원본 객체가 무엇인지 알 수 있다.
<br>

### 출력 결과 1
![image](https://github.com/user-attachments/assets/f1a1b79d-9f9e-46b1-bd4e-1e3b9656e1a1)<br>
- 첫 번째 target은 래핑된 객체
- 두 번째 key는 message → 방금 새로운 값을 설정한 프로퍼티
- 세 번째 value는 설정한 값 Hello!!!!!
<br><br>


### 예제2 - 자체적인 반응형 시스템 구축
```js
const data = {
  message: "Hello!",
  longMessage: "Hello! World!",
};

const handler = {
  set(target, key, value) {
    // longMessage는 message가 변경되면 바뀌어야 함
    if (key === "message") {
      target.longMessage = value + "덧붙이는 말";
    }

    target.message = value;
  },
};

const proxy = new Proxy(data, handler);

proxy.message = "Hello!!!!!";

console.log(proxy.longMessage);
```
<br>

### 출력 결과 2
![image](https://github.com/user-attachments/assets/18b3c7fa-bfa0-4ebe-9ff0-d1638c0bf347)<br>
- message 설정으로 longMessage가 업데이트 되었다.
- message 프로퍼티 하나를 추적할 때 다른 프로퍼티도 message의 변경 사항에 따라 업데이트 되는 것

↑ 바로 이런 작업을 Vue가 내부적으로 하는 것(Vue의 작동 원리)

- 모든 data 프로퍼티를 추적하고
- 프로퍼티에 변경 사항이 발생하면 해당 프로퍼티가 사용된 부분을 업데이트
<br>

# 여러 개의 Vue앱 사용이 가능할까?
가능하다!<br>
- 이 때 각각의 앱은 독립적으로 움직인다.
- HTML 코드 당 하나의 앱만 사용해야한다.
  - HTML 코드에서 동일한 부분을 여러 앱으로 제어해서는 안된다.
  - 하나의 앱으로 HTML의 여러 부분을 제어하는 것도 안된다.
- 템플릿을 추가하는 다른 방법
  - 앱 구성 객체에 template 옵션 사용하기
<br>

# 🌟 Ref 활용하기
input 요소로부터 값을 가지고 오는 여러 방법

### 방법1
- input 이벤트를 수신해서 모든 키 입력에 대해 saveInput 실행
- currentUserInput 프로퍼티로 저장한 후 해당 프로퍼티를 이용해 입력된 값을 message로 할당
```html
<section id="app">
  <h2>How Vue Works</h2>
  <input type="text" @input="saveInput" />
  <button @click="setText">Set Text</button>
  <p>{{ message }}</p>
</section>
```
```js
const app = Vue.createApp({
  data() {
    return {
      currentUserInput: "",
      message: "Vue is great!",
    };
  },
  methods: {
    saveInput(event) {
      this.currentUserInput = event.target.value;
    },
    setText() {
      this.message = this.currentUserInput;
    },
  },
});

app.mount("#app");
```
<br>

### 방법2 - v-model
- v-model을 사용해서 currentUserInput 바인딩
  - 방법 1의 input 바인딩 삭제 가능
```html
<section id="app">
  <h2>How Vue Works</h2>
  <input type="text" v-model="currentUserInput"/>
  <button @click="setText">Set Text</button>
  <p>{{ message }}</p>
</section>
```
```js
const app = Vue.createApp({
  data() {
    return {
      currentUserInput: "",
      message: "Vue is great!",
    };
  },
  methods: {
    setText() {
      this.message = this.currentUserInput;
    },
  },
});

app.mount("#app");
```
<br>

어떤 방식을 사용하든, 기본적으로 사용자의 모든 키 입력을 출력하는데<br>
사용자가 입력한 값이 모두 필요할 때도 있지만<br>
가끔 전부 알 필요가 없을 때도 있다. <br><br>

## ➡️ ref
필요할 때만 DOM 요소로부터 값을 가지고 오는 기능<br>
Vue는 ref를 감지하고 내부에 이를 저장한다.<br>
- 해당 input 요소에 엑세스하고자 한다는 점을 기억
- JavaScript 코드에서 엑세스를 갖도록 한다.
```html
<section id="app">
  <input type="text" ref="userText" />
</section>
```
```js
const app = Vue.createApp({
  methods: {
    setText() {
      // 해당 input 요소의 DOM 객체 가리킴
      console.dir(this.$refs.userText);
    },
  },
});

```
모든 키 입력에 대해서가 아니라<br>
필요할 때(setText가 실행되었을 때)만 이루어지는 작업이라는 것이 차이

![image](https://github.com/user-attachments/assets/cfe20859-8c77-4686-a2d2-722a73563ff2)

<br>

# Vue가 DOM을 업데이트하는 방법
성능 최적화 방식으로 업데이트 수행하는 일<br>
즉, Vue는 가상 DOM이라는 개념을 통해 화면 전체가 아닌 필요한 부분만 업데이트<br>
![image](https://github.com/user-attachments/assets/59a8dfea-be51-44ad-aa63-49f05ee40239)

<br>

## 이는 어떤 원리이며 왜 이런 방식으로 DOM을 업데이트할까?
데이터와 연산 프로퍼티에 변경 사항이 있는 경우(사용자의 입력/클릭)<br>
Vue가 전체 페이지에 대한 재편가 및 리렌더링을 진행하면<br>
단순한 텍스트 변화만으로도 앱 성능이 저하될 수 있다.

<br>

## Vue는 어떻게 이를 감지하고 전체 페이지가 아닌 일부만 업데이트할까?
### 가상 DOM이란?
실제 DOM의 가상 복사본<br>
전적으로 JavaScript가 관리하므로 JS 기반 DOM이고 **메모리**에 위치한다.<br>
<br>
JavaScript 객체의 집합으로 Vue는 어떤 HTML 태그가 필요하며 해당 태그의 콘텐츠가 무엇인지를 기억하고<br>
데이터에 업데이트가 발생하면 새로운 가상 DOM을 생성해서 새로운 가상 DOM과 기존 DOM을 비교한다<br>
그리고 두 가상 DOM 간 차이점만 실제 DOM에 쓰인다.(성능👍)<br>
<br>

# 🌟 Vue앱 생명 주기
## createApp({...})
앱 생성<br>
DOM에 mount 메서드로 마운트(Vue가 앱을 어디에 렌더링할지 알 수 있도록)<br>
<br>
앱을 생성하고 화면에 무언가 나타나기 시작하면 해당 앱이 몇 개의 지점에 도달한다.<br>
이 지점은 생명 주기 단계로 메서드에 반영되며<br>
Vue 앱 구성 객체에 추가하여 해당 시점에 실행해야하는코드를 실행할 수 있다.
<br><br>

## 생성 생명 주기
### beforeCreate()
앱이 완전히 초기화되기 이전에 호출
### created()
시작된 이후 호출<br><br>이 시점까지 화면에 표시되는 것이 아무것도 없다<br>
created 단계가 지나서야 Vue가 데이터 프로퍼티를 인식하고 일반 앱 구성에 대해서 인지<br><br>

```
created() --- Compile template ---> beforeMount()
```
이제부터 템플릿을 컴파일할 수 있다.<br>
모든 동적 플레이스홀더와 보간 등이 제거된 후 사용자에게 표시될 구체적인 값으로 대체되는 단계
### beforeMount()
Vue가 화면에 무언가 표시하기 직전 단계
### mounted()
화면에 뭔가 나타나기 시작<br>
Vue앱이 초기화되고 템플릿도 컴파일을 마침<br><br>
Vue가 화면에 표시할 대상을 인지하고 브라우저에 지시 사항을 넘겨서<br>
브라우저가 이에 따라 Vue앱이 정의한대로 모든 콘텐츠가 있는 HTML 요소를 추가<br>
→ 이것으로 마운트된 Vue 앱, 마운트된 Vue 인스턴스가 완성
<br><br>

## 데이터에 대한 변경 사항 발생 후 새 생명 주기 트리거
### beforeUpdate()
Vue가 앱 내에서 업데이트를 완전히 처리하지 않았을 때<br>
해당 단계에서는 렌더링이 없다.
### updated()
해당 처리가 완료되었을 때<br>
해당 단계가 되면 업데이트된 사항을 화면에서도 볼 수 있다.<br>
템플릿의 마운트가 해제되지 않아서 다시 mounted 단계를 거칠 필요가 없다.<br>
변경 사항만 처리된 후 화면에 렌더링<br>
<br><br>

## 마운트 해제 시에도 두 개의 생명 주기 훅을 거친다.
※ 앱의 마운트가 해제되면 화면의 모든 콘텐츠가 삭제되며 앱 사용이 불가하다.
### beforeUnmount
콘텐츠 삭제 직전
### unmounted
콘텐츠 삭제 