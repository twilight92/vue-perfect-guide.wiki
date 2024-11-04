## Vuex란?
여러 컴포넌트 또는 앱 전체에서 공유하고 싶은 데이터를 교체, 제공, 주입하는데 사용할 수 있다.<br><br>
Vuex는 Vue.js 애플리케이션에서 전역 상태 관리(Global state)를 위한 라이브러리이다.<br>
보통 프론트엔드 개발에서는 컴포넌트 간에 데이터를 주고받으며 작업하는데,<br>
규모가 커질수록 데이터를 여러 컴포넌트 사이에서 일관되게 관리하기 어려워진다.<br>
**Vuex는 이 문제를 해결하기 위해 모든 컴포넌트가 공유할 수 있는 중앙 저장소(store)을 만들어 주는 것이다.**<br><br>

### 지역 상태
하나의 컴포넌트 내부에서 관리되는 데이터, 상태이다.<br>
해당 컴포넌트에만 영향을 주며<br>
프로퍼티를 통해 간접적으로 자식 컴포넌트에도 영향을 준다.<br><br>

예시)
- 입력 요소에 입력된 사용자 입력간
- 어떠한 컨테이너를 표시하거나 숨기는 버튼
<br><br>

### 전역 상태
여러 컴포넌트 혹은 앱 전체에 걸쳐 영향을 주는 데이터, 상태이다.<br>
다양한 위치에서 필요로 하는 데이터이다.<br>
Vuex는 이 전역 상태에 관한 도움을 제공한다.<br><br>

provide와 inject를 통해 이 상태를 관리하는데<br>
문제가 될 수 있는 몇 가지 단점이 있다.<br>
하나의 예는 모든 데이터와, 데이터를 변경하는 모든 메서드를 하나의 컴포넌트에 넣어야 한다는 것이다.<br>
해당 컴포넌트는 덩치가 더 커질 것이고<br>
템플릿에 꼭 필요하진 않지만 다른 컴포넌트에서는 필요할 수도 있는 데이터와 메서드도 많이 가지게 된다.<br><br>

이렇게 하나의 커다란 컴포넌트에서 컴포넌트 상태를 전부 관리하면<br>
애플리케이션이 커짐에 따라 관리해줄 전역 상태도 늘어나면서 유지 관리가 어려워질 수 있다.<br>
게다가 provide와 inject는 반응성과 관련된 복잡한 문제를 일으킬 수도 있다.<br><br>


예시)
- 사용자의 로그인 여부를 알리는 사용자 인증 상태
- 앱의 다른 부분에서 표시될 수도 있는 장바구니 항목
<br><br>

## 왜 Vuex가 좋은 솔루션일까?<br>
앱 전역 상태관리는 어렵다.

- Fat Componenets<br>다른 컴포넌트엔 필요하더라도 해당 컴포넌트 템플릿엔 필요도 없는<br>엄청나게 많은 로직이 포함된 거대한 컴포넌트가 만들어질지도 모른다.
- Unpredictable<br>예측할 수 없는 동작이 애플리케이션에 일어날 수도 있고<br>
어디서 상태가 변경되는지 즉시 눈에 띄게 나타나지 않거나<br>
원하지 않는 방향으로 상태가 변경되어버릴지도 모르는 것이다.<br>
- Error-prone<br>실수로 상태 업데이트가 발생하거나 누락될 수도 있으니 오류도 자주 날 것이다.<br><br>

Vuex는 이런 부분을 도와준다.
- 상태 관리를 Vuex에 아웃소싱<br>컴포넌트와 분리되어 별도로 위치(엄청나게 큰 컴포넌트가 생기지 않는다.)
- 예측 가능<br>상태가 어디서 관리되어야 하고 어떻게 업데이트 및 공유되어야 하는지에 대한 명확한 규칙이 있다.
- 오류도 덜 발생한다<br>지켜야 할 규칙이 명확히 정의된 데이터 플로우가 있기 때문이다.
<br><br>

## Vuex의 핵심 개념 네 가지
- State(상태) - data
  - Vuex의 상태는 말 그대로 애플리케이션의 데이터이다.<br>예를들면, 로그인한 사용자의 정보, 장바구니 아이템 등이 있다.
  - 컴포넌트들이 이 상태를 공유할 수 있고, 일관성 있는 데이터 관리가 가능해진다.
- Mutations(변이) - method
  - 상태를 변경하는 유일한 방법이다.<br>직접 `state`를 수정하는 건 권장되지 않고, mutation을 통해서만 상태를 변경할 수 있다.
  - `commit`을 통해 호출하며, 동기적으로 실행된다.<br>여기서 동기적이란 말은 코드가 한 줄 한 줄 순서대로 실행된다는 의미이다.
- Actions(액션) - [비동기](https://joshua1988.github.io/web-development/javascript/javascript-asynchronous-operation/) method
  - 비동기 작업을 할 때 사용하는 개념이다. 시간이 걸리는 작업을 `actions`에 정의한다.
    - 서버에서 데이터를 불러올 때
    - [Promise](https://joshua1988.github.io/web-development/javascript/promise-for-beginners/)
    - ES6 async
    - setTimeout
  - 액션은 `dispatch`로 호출하고, 내부에서 mutaion을 사용해서 상태를 변경한다.
- Gettsers(게터) - computed
  - Vuex의 상태를 쉽게 조회할 수 있게 해주는 함수들이다. 데이터를 특정 형식으로 가공해주는 역할도 해서,<br>컴포넌트에서 상태를 가져다 쓸 때 유용하다.

<br><br>
## Vuex 흐름 정리
컴포넌트에서 Actions을 `dispatch`하고, Actions는 Mutation을 `commit`해서 상태를 업데이트 한다.<br>
업데이트된 상태는 필요할 때 getters로 조회할 수 있다.

<br><br>
## 저장소 생성(createStore) 및 사용
Vuex 저장소는 앱당 하나가 있어야 한다.<br>
createStore 함수를 불러온다.<br>
(어떠한 패턴을 발견할 수 있는데 메인 Vue 앱은 createApp, 라우터는 createRouter, 저장소는 createStore이다.)<br><br>

createStore를 호출하는데<br>
createStore는 저장소를 구성한 객체를 취한다.<br>

```js
import { createApp } from 'vue';
import { createStore } from 'vuex'; // 저장소 생성

import App from './App.vue';

const store = createStore({
});

const app = createApp(App);

app.use(store); // app.use를 호출해 저장소를 전달

app.mount('#app');
```
### 상태(state)
저장소 구축 시 가장 중요한 건 바로 state인데<br>
state는 상태 객체를 반환하는 메서드이다.(컴포넌트의 data와 비슷하다.)<br>
이게 애플리케이션의 상태가 된다.<br>
즉, 이 객체는 애플리케이션 전체와 관련된 데이터를 보유하고<br>
저장소는 전체 애플리케이션당 하나만 가진다.<br>
```js
import { createApp } from 'vue';
import { createStore } from 'vuex';

import App from './App.vue';

const store = createStore({
  state() { // 상태 객체를 반환하는 메서드
    return {
      counter: 0,
    };
  },
});

const app = createApp(App);

app.use(store);

app.mount('#app');
```
<br><br>

### 변형(Mutations)
Mutation은 상태를 **변경**하는 역할을 한다.<br>
상태(state)에 있는 데이터를 저장소(store)에서 편집하기 위해 변형(Mutations)를 사용한다.<br>
애플리케이션 어디에서나 상태를 바꿀 수 있는 것이 이상적인 상황이 아니다.<br>
상태(state)를 직접적으로 수정할 수 있는 유일한 방법은 Mutation을 통해 이루어진다.<br>
commit 메서드를 통해 호출되고, **동기적**으로 실행된다.<br><br>

#### state는 왜 직접 변경하지 않고 mutations로 변경할까?
- 여러 개의 컴포넌트에서 아래처럼 state를 변경하는 경우 **어느 컴포넌트에서 해당 state를 변경했는지 추적하기 어려움**
```js
methods: {
  increaseCounter() { this.$store.state.counter++; }
}
```
- 특정 시점에 어떤 컴포넌트가 state를 접근하여 변경한 건지 확인이 어렵기 때문
- 따라서, 뷰의 반응성을 거스르지 않게 명시적으로 상태 변화를 수행.<br>**반응성, 디버깅, 테스팅 혜택**

<br>
변형(Mutations)은 명확하게 정의된 메서드로 상태를 업데이트하는 로직을 가지고 있다.<br>
이는 컴포넌트 내부에 있으며 직접 상태를 바꾸는 대신에 **변형을 트리거**하게 된다.<br>
변형을 트리거함으로써 상태를 편집하고자 하는 모든 컴포넌트는 같은 방식으로 동작하게 된다.<br>

```js
// main.js
import { createApp } from 'vue';
import { createStore } from 'vuex';

import App from './App.vue';

const store = createStore({
  state() {
    return {
      counter: 0,
    };
  },
  mutations: {
    increment(state) {
      // 메서드는 자동으로 현재 상태를 인수로 받는다.(인수로 받도록 Vuex가 보장)
      state.counter = state.counter + 1;
    },
  },
});

const app = createApp(App);

app.use(store);

app.mount('#app');
```
mutations는 객체를 받고 이 객체에 메서드를 정의한다.<br>
메서드는 자동으로 현재 상태를 인수로 받도록 Vuex가 보장한다.<br>
Vuex는 이 메서드가 트리거 될 때 현재 상태를 준다.(최신 상태 보장)<br>
로직을 바꾸어야 한다면 여기서 바꾸면 된다.<br><br>

이제 상태를 바꿔야 하는 모든 곳에서 변형을 트리거 한다.<br>

```js
// ChangeCounter.vue
<template>
  <button @click="addOne">Add 1</button>
</template>

<script>
export default {
  methods: {
    addOne() {
      this.$store.commit('increment');
    },
  },
};
</script>
```
상태가 업데이트되는 로직을 컴포넌트 밖으로 옮겼다.<br>
그리고 해당 변형을 커밋했다.<br>
변형을 사용하여 좀 더 멋지고 예측 가능한 상태를 업데이트할 수 있게 되었다.<br><br>

#### 페이로드를 사용하여 변형(Mutation)에 데이터 전달
어떤 변형(Mutation) 메서드는 인수를 요구하기도 한다.<br>
위 예제의 경우, 하드코딩이 아닌 변형이 커밋(commit)될 때 정의한 값을 더하고 싶다.<br>
이렇게 하기 위해서 변형에 두 번째 인수인 payload를 추가한다.<br>
```js
// main.js
import { createApp } from 'vue';
import { createStore } from 'vuex';

import App from './App.vue';

const store = createStore({
  state() {
    return {
      counter: 0,
    };
  },
  mutations: {
    increment(state) {
      state.counter = state.counter + 1;
    },
    increase(state, payload) { // payload
      state.counter = state.counter + payload.value;
    },
  },
});

const app = createApp(App);

app.use(store);

app.mount('#app');
```
```js
// ChangeCounter.vue
<template>
  <button @click="addOne">Add 10</button>
</template>

<script>
export default {
  methods: {
    addOne() {
      this.$store.commit('increase', { value: 10 });
    },
  },
};
</script>
```
어떤 변형(Mutation) 메서드는 인수를 요구하기도 한다.<br>
위의 예제에서는 더하고자 하는 값을 하드코딩하였으나<br>
이번에는 하드코딩된 값이 아닌 변형이 커밋(Commit)될 때 정의한 값을 더하고 싶다면?<br><br>

변형에 두 번째 인수인 payload를 추가한다.<br>
인수의 이름은 원하는 대로 지을 수 있지만 여기서는 payload를 사용했다.<br>
payload의 타입은 무엇이든 상관없다.(숫자, 문자열, 객체 모두 OK)<br><br>

이 예제에서는 value 프로퍼티가 있는 객체라고 가정했다.<br>
따라서 호출할 때도 value 프로퍼티를 가진 객체를 받도록 작성했다.<br><br>

#### 다른 방식으로 commit하는 법
commit을 호출하고 객체를 전달할 수 있다.<br>
이 객체에는 type 프로퍼티가 필요하고 여기에 커밋해야 할 변형의 이름을 넣는다.<br>
추가로, 원하는 만큼 많은 프로퍼티를 넣을 수 있다.<br>
예를들면 위 예제에서 필요한 value 프로퍼티이다.<br>
그러면 이 객체는 increase 변형의 payload로 제공된다.<br>
그저 커밋하는 다른 방식이며 어떤 방식을 사용해도 무방하다.<br><br>

#### 정리
컴포넌트 내부에서 변형을 커밋하여<br>
컴포넌트 내부에 상태를 직접 변경하지 않았다.<br>
직접 변경하지 않았다는 사실이 매우 중요하다.<br><br>

## 게터(Getters) 데이터는 얻는 더 나은 방법
컴포넌트 내부에서 상태를 직접 편집해서도 안되지만<br>
직접 상태를 읽어오는 것도 이상적이지 않을 수 있다.<br>
왜? <br>
```js
const store = createStore({
  state() {
    return {
      counter: 10,
    };
  },
  getters: {
    doubleCount(state) {
      return state.counter * 2;
    },
  },
});

console.log(store.getters.doubleCount); // 20
```
Getter는 상태를 **조회**하는 역할을 한다.<br>
단순히 상태 값을 반환할 뿐만 아니라 **계산된 상태(Computed State)**를 제공할 때 사용한다.<br>
Getter는 **캐싱**되어 동일한 결과에 대해서는 대시 계산하지 않고 기존 결과를 반환해 성능을 최적화 한다.<br>
store.getters를 통해 조회하며 상태를 가공해서 새로운 값을 반환한다.<br><br>

```js
const store = createStore({
  state() {
    return {
      counter: 0,
    };
  },
  mutations: {
    increment(state) {
      state.counter = state.counter + 1;
    },
    increase(state, payload) {
      state.counter = state.counter + payload.value;
    },
  },
  getters: {
    finalCounter(state) {
      return state.counter * 2;
    },
    normalizedCounter(_, getters) { // _ 의미: state(상태)가 들어가는 자리인데 관행으로 두 번째 인수를 얻기 위해 이 인수를 사용하지만 이 인수로 작업하지 않는 다는 뜻으로 _(언더바)를 사용
      const finalCounter = getters.finalCounter; // 두 번째 인수 getters를 참조하여 코드 복제 방지
      if (finalCounter < 0) {
        return 0;
      }
      if (finalCounter > 100) {
        return 100;
      }
      return finalCounter;
    },
  }
});
```
<br><br>
## 액션(Actions)으로 비동기 코드 실행하기
![image](https://github.com/user-attachments/assets/ee86b638-1a4b-45dc-8f43-bfacd1507d0d)<br>

HTTP 요청을 보내고 응답을 기다리는 상황이 있다고 치자.<br>
응답을 받은 후에야 상태를 바꾸는 것이다.<br>
다른 말로 비동기식으로 실행하는 어떤 코드는 즉시 실행을 완료하는 것이 아니라 미래의 어떤 시점에 완료하게 된다.<br><br>

변형의 문제는 언제나 동기식이라는 것이다.<br>
변형에는 비동기식 코드가 허용되지 않는다.<br>
따라서 변형이 실행되면 중단없이 단계별로 실행되며 상태는 즉시 바뀌어야 한다.<br>
나중에 바뀌는 것은 허용되지 않는다.<br><br>

이렇게 작동하는 이유는 만약에 여러 변형이 실행되면<br>
모든 변형이 최신 상태를 받아야만 하기 때문이다.<br>
만약 다른 변형이 커밋되고 실행이 완료되지 않는다면<br>
이 상황은 예상하지 못하기 때문에 프로그램에 오류를 발생시킨다.<br>
따라서 변형의 필수 조건은 동기식으로 동작해야 한다는 것이다.<br><br>

Vuex에는 비동기식 코드를 위한 더 나은 개념이 있다.<br>
액션(Actions)이다.<br>
컴포넌트는 액션을 트리거하고 이는 변형을 커밋한다.<br>
액션은 비동기식 코드를 사용할 수 있기 때문에<br>
컴포넌트와 변형 사이에 액션을 넣는 것은 일반적으로 좋은 방식이라고 여겨진다.<br><br>

동기식 코드만을 사용한다면 문제될 것이 없고<br>
컴포넌트 내부에서 변형을 직접 커밋하는 것도 종종 문제가 되진 않는다.<br>
그럼에도 액션을 사이에 놓는 건 변형에 실수로 비동기식 코드를 넣는 것을 방지해주기 때문에<br>
좋은 관행으로 여겨진다.<br><br>

#### 예제 1
```js
// store.js
state: {
  num: 10
},
mutaions: {
  doubleNumber(state) {
    state.num * 2;
  }
},
actions: {
  delayDoubleNumber(context) {
    setTimeout(() => context.commit('doubleNumber'), 2000);
  }
}

// App.vue
this.$store.dispatch('delayDoubleNumber');
```

#### 예제 2
```js
// store.js
mutations: {
  setData(state, fetchData) {
    state.product = fetchData;
  }
},
actions: {
  fetchProductData(context) {
    return axios.get('https://domain.com/products/1')
                .then(response => context.commit('setData', response));
  }
}

// App.vue
methods: {
  getProduct() {
    this.$store.dispatch('fetchProductData');
  }
}
```
<br><br>
### 왜 비동기 처리 로직은 actions에 선언해야 할까?
state 값의 변화를 추적하기 어렵기 때문에 mutations 속성에는 동기 처리 로직만 넣어야 한다.<br>
![image](https://github.com/user-attachments/assets/dfb25ef4-ffa1-4d60-a29d-e9cda389d3b6)<br>



### 예시로 보는 뮤테이션과 액션의 차이
#### 예시 1: 장바구니에 아이템 추가
- 사용자가 장바구니에 상품을 추가하는 경우, 뮤테이션을 사용한다.
- 이 작업은 바로 수행할 수 있고, 비동기적 처리가 필요하지 않기 때문에 단순히 상태를 업데이트하기만 하면 된다.

```js
mutations: {
  addItemToCart(state, item) {
    state.cart.push(item); // 상태 직접 업데이트
  },
}
```

#### 예시 2: 서버에서 사용자 데이터 가져오기
- 사용자가 로그인했을 때, 사용자 정보를 서버에서 가져와 상태에 저장해야 한다고 가정해 본다.
- 이 경우 액션을 사용해 서버에 요청하고, 데이터가 받아지면 뮤테이션을 커밋해 상태를 업데이트한다.
- 데이터 요청은 비동기 작업이기 때문에, 액션을 통해 이를 처리하고 뮤테이션에서 상태를 변경하는 것.

```js
actions: {
  async fetchUserData({ commit }) {
    const data = await fetchUserDataFromServer(); // 비동기 작업
    commit('setUserData', data); // 데이터가 받아지면 뮤테이션을 통해 상태 변경
  },
},
mutations: {
  setUserData(state, data) {
    state.user = data; // 상태 직접 업데이트
  },
}
```

#### 뮤테이션과 액션 정리
- 동기적 상태 변경 → 뮤테이션 사용.
- 비동기 작업 후 상태 변경 → 액션에서 비동기 작업을 수행하고, 그 결과를 뮤테이션으로 상태에 반영.

비동기 작업과 상태 변경을 명확히 분리해 코드 가독성을 높이고,<br>
상태 관리의 예측 가능성을 확보할 수 있다.<br><br>

## 각 속성들을 더 쉽게 사용하는 방법 Helper
Store에 있는 아래 4가지 속성들을 간편하게 코딩하는 방법<br>
컴포넌트에서 Vuex의 의 액션을 쉽게 연결할 수 있도록 도와주는 헬퍼 함수이다.<br>
- state - mapState
- getters - mapGetters
- mutations - mapMutations
- actions - mapActions

#### 헬퍼의 사용법
![image](https://github.com/user-attachments/assets/1f2ebfc3-8071-42fc-aa53-74cbaa151960)<br>
[Object Spread Operator](https://joshua1988.github.io/es6-online-book/spread-operator.html)<br>
![image](https://github.com/user-attachments/assets/24b6b438-1766-4e66-b960-fd7748469387)<br>


<br><br>
## mapState
![image](https://github.com/user-attachments/assets/deab6c07-3729-4292-81e5-5ca532996a4e)
<br>

## mapGetters
![image](https://github.com/user-attachments/assets/38c6d717-8f13-4b9b-8377-93d87eb94f45)<br><br>
![image](https://github.com/user-attachments/assets/c7e28b38-85bd-4070-931f-faffa6713841)<br><br>
![image](https://github.com/user-attachments/assets/460b878f-cb9f-451f-be15-ec29b58641f7)<br>
⬇️ mapGetters 사용<br>
![image](https://github.com/user-attachments/assets/9f52712f-484e-43d4-b281-96b18b52a1b3)<br><br>
참고) 위 처럼 배열 리터럴을 사용하면 getters의 이름과 동일해야하는데,<br>
객체 리터럴을 사용하면 getters와 이름이 달라도 연동이 가능하다.<br>
![image](https://github.com/user-attachments/assets/006f4c24-7ac0-4927-b085-70eb91e7a1c8)<br>
![image](https://github.com/user-attachments/assets/acd8db9a-b69e-4e74-ba3c-fdb36c3b0f85)<br>

배열을 인수로 받는 곳에 연산 프로퍼티로 받아와야 하는 게터의 이름을 넣는데<br>
때에 따라 여러 개의 게터가 될 수도 있다.<br>
특히 컴포넌트에서 게터를 여러 개 사용할 경우 저장소를 불필요하게 파고들 필요 없이(`this.$store.getters.finalCounter`)<br>
코드를 효율적으로 작성할 수 있다.<br><br>

```js
export default {
  computed: {
    ...mapGetters(['finalCounter', 'more']);
  }
};
```
<br><br>

## mapMutations
![image](https://github.com/user-attachments/assets/987263b4-2efa-4e16-a412-b78518e295e0)<br>
<br><br>

## mapActions
![image](https://github.com/user-attachments/assets/38d413e1-6adb-426a-9c15-a8dbab6485c7)<br>

보통 Vuex에서 액션을 사용할 때마다 `this.$store.dispatch('액션 이름')`을 직접 호출하는 대신,<br>
`mapActions`를 사용하면 액션을 컴포넌트의 메서드처럼 간단히 호출할 수 있다.<br>

### mapActions 기본 사용법
컴포넌트에서 methods 옵션에 넣어서 사용하는 것이 일반적이다.<br>
이렇게 하면 액션을 편리하게 호출할 수 있다.<br><br>
mapGetters처럼 computed가 아닌 methods 내부에서 호출한다.<br><br>

![image](https://github.com/user-attachments/assets/a43fb856-dfbd-4dea-84f0-71a7e64abd4c)<br>
이를 통해 메서드를 자체적으로 만드는 시간을 절약할 수 있다.<br>


```js
// store.js
import { createStore } from 'vuex';

export default createStore({
  state: {
    count: 0,
  },
  mutations: {
    increment(state) {
      state.count++;
    },
  },
  actions: {
    incrementAsync({ commit }) {
      setTimeout(() => {
        commit('increment');
      }, 1000);
    },
  },
});
```
```js
<template>
  <div>
    <p>Count: {{ $store.state.count }}</p>
    <button @click="incrementAsync">Increment After 1s</button>
  </div>
</template>

<script>
import { mapActions } from 'vuex';

export default {
  methods: {
    // mapActions를 사용하여 actions를 methods처럼 등록
    ...mapActions(['incrementAsync']),
  },
};
</script>
```

- `mapActions(['incrementAsync'])`: 이렇게 배열 형태로 액션 이름을 넘기면,<br>`incrementAsync` 액션이 컴포넌트의 메서드처럼 등록된다.
- 이제 `this.incrementAsync()`로 호출할 수 있고, 템플릿에서는 단순히 @click="incrementAsync"로 사용할 수 있다.

#### mapActions의 장점
- 코드 간결화: this.$store.dispatch('액션 이름') 대신 짧게 호출할 수 있다.
- 가독성 향상: 액션을 직접 컴포넌트 메서드처럼 다룰 수 있어 코드가 더 직관적이다.
- 이름 변경 용이: 객체 형태로 사용하면 액션 이름을 원하는 대로 바꿀 수 있다.
<br>
mapActions를 잘 활용하면 Vuex 액션 호출이 더 직관적이고 코드도 깔끔해질 것이다.
