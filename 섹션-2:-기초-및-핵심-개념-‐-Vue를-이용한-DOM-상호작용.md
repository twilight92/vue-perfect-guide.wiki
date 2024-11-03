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
데이터라는 속성에는 컴포넌트 단위로 개발할 때 컴포넌트 간의 데이터가 공유되지 않게,<br>
값의 참조가 일어나서 공유되지 않도록 data에 function을 연결해서 새 객체를 리턴해 줌<br>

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
<br>
<br>

# 이벤트
## 이벤트 바인딩 이해하기
```html
<section id="app">
    <button v-on:click="counter++">Add</button>
    <button v-on:click="counter = counter - 1">Reduce</button>
    <!--
        이벤트 리스너는 둘 이상 있어도 된다.
        <button v-on:click="counter = counter - 1" v-on:keyup="">Reduce</button>
    -->
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            counter: 0, 
        }
    }
});

app.mount('#app');
```
<br>

## HTML 로직 JavaScript로 이동<br>
위 방법은 HTML 코드에서 counter를 업데이트함<br>
Vue의 제어 부분이지만 HTML 코드에 속하고<br>
HTML 코드는 출력에 집중해야하므로 너무 많은 로직을 넣으면 안좋다.<br><br>
그럼 이 로직을 어떻게 JavaSciprt 코드에 넣을까?<br>
```html
<section id="app">
    <button v-on:click="add">Add</button>
    <button v-on:click="reduce">Reduce</button>
    <!--
        reduce() 명시적으로 호출하거나 reduce 포인트로 가리키는 방법 모두 가능
        <button v-on:click="reduce()">Reduce</button>
    -->
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            counter: 0, 
        }
    },
    methods: {
        add() {
            this.counter = this.counter + 1;
        },
        reduce() {
            this.counter = this.counter - 1;
            // this.counter--;
        },
    }
});

app.mount('#app');
```
중요한 변화는 로직이 javascript로 아웃소싱된다는 점.<br>
HTML 코드가 간결해지니 이게 더 좋은 방법이다.<br>
<br>

## 이벤트 인수 활용하기
매개변수를 설정하고 그 값으로 메서드를 호출하도록 Vue에게 알림<br><br>

함수를 실행하는 방법 2가지
- 함수이름 - 포인터로 가리킴
- 함수이름() - 함수 호출

호출할 경우 개발자가 메서드의 매게변수에 전달할 값에 대한 모든 권한을 가지게 된다.
```html
<section id="app">
    <button v-on:click="add(10)">Add</button>
    <button v-on:click="reduce(5)">Reduce</button>
    <!--
        reduce()를 호출하거나 reduce 가리키는 방법 모두 가능
        <button v-on:click="reduce()">Reduce</button>
    -->
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            counter: 0, 
        }
    },
    methods: {
        add(num) {
            this.counter = this.counter + num;
        },
        reduce(num) {
            this.counter = this.counter - num;
            // this.counter--;
        },
    }
});

app.mount('#app');
```
<br>

## 네이티브 이벤트 객체 사용하기
이벤트가 발생할 때 실행될 함수를 가리키면<br>
그 함수가 자동으로 인수를 하나 얻게됨<br>
그 인수는 발생한 이벤트를 설명하는 객체<br>
### OPTION 1
```html
<section id="app">
    <input type="text" v-on:input="setName">
    <p>Your Name: {{ name }}</p>
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            name: '', 
        }
    },
    methods: {
        setName(event) {
            this.name = event.target.value;
        }
    }
});

app.mount('#app');
```
<br>

### OPTION 2
기본 이벤트 객체를 첫 번째 인수로 받을 수 없거나 가리키지 못할 경우
```html
<section id="app">
    <input type="text" v-on:input="setName($event, '박')">
    <p>Your Name: {{ name }}</p>
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            name: '', 
        }
    },
    methods: {
        setName(lastName) {
        /*
            setName(event, lastName) {
            원한다면 첫번째 인수로 전달
        */
            this.name = event.target.value + ' ' + lastName;
        }
    }
});

app.mount('#app');
```
<br>

## 이벤트 수식어 알아보기
브라우저 기본값 방지<br>
예제에서는 form 새로고침 방지<br>

### OPTION 1(순수 자바스크립트 사용)
```html
<section id="app">
    <form v-on:submit="submitForm">
        <input type="text">
        <button>Sign Up</button>
    </form>
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            name: '', 
        }
    },
    methods: {
        submitForm(event) {
            event.preventDefault();
            alert('Submotted!')
        }
    }
});

app.mount('#app');
```
<br>

### OPTION 2(이벤트 수식어 사용)
https://ko.vuejs.org/guide/essentials/event-handling#event-modifiers<br>
내장된 수식어를 사용하면<br>
수신하는 이벤트에 연결해서 이벤트 동작을 바꿀 수 있다.
<br>

**예제 1) 기본 이벤트 방지**
```html
<section id="app">
    <form v-on:submit.prevent="submitForm">
        <input type="text">
        <button>Sign Up</button>
    </form>
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            name: '', 
        }
    },
    methods: {
        submitForm(event) {
            alert('Submotted!')
        }
    }
});

app.mount('#app');
```
<br>

**예제 2) 마우스 우클릭 적용**<br>
left (기본), middle, right
```html
<section id="app">
    <button v-on:click.right="reduct(5)">Sign Up</button>
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            counter: 0, 
        }
    },
    methods: {
        reduce(num) {
            this.counter = this.counter - num;   
        }
    }
});

app.mount('#app');
```
<br>

**예제 3) 특정한 키를 눌렀다가 뗄 때만 이벤트에 반응**<br>
enter, ctrl, shift, page-down 등
```html
<section id="app">
    <form v-on:submit.prevent="submitForm">
        <input
            type="text"
            v-on:input="setName('박')"
            v-on:keyup.enter="confirmInput"
        />
    </form>
    <p>Your Name: {{ confirmedName }}</p>
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            name: '',
            confirmedName: '', 
        }
    },
    methods: {
        confirmInput() {
            this.confirmedName = this.name;
        },
        setName(event, lastName) {
            this.name = event.target + ' ' + lastName
        }
    }
});

app.mount('#app');
```
<br>

## v-once로 콘텐츠 잠그기
만약 일부 데이터는 변경하고<br>
초기 상태는 유지하면서 상태를 바꾸지 않는다면 사용할 수 있는 특별한 디렉티브(초기값 고정)<br><br>
거의 사용할 일은 없으나 가끔 유용하게 쓰일 수 있음
```html
<section id="app">
    <button v-on:click="add(10)">Add</button>
    <button v-on:click.right="reduce(5)">Reduce</button>
    <p v-once>Starting Counter: {{ counter }}</p>
    <p>Result: {{ counter }}</p>
</section>
```
```js
const app = Vue.createApp({
    data() {
        return {
            counter: 0, 
        }
    },
    methods: {
        add(num) {
            this.counter = this.counter + num;
        },
        reduce(num) {
            this.counter = this.counter - num;
        },
    }
});

app.mount('#app');
```
<br>

## 데이터 바인딩 + 이벤트 바인딩 = 양방향 바인딩(v-model)
[Form Input Bindings](https://vuejs.org/guide/essentials/forms.html#ad)<br>
사용자가 입력한 요소에 값을 설정하고 버튼과 같은 로직으로 재설정 하는 경우<br>
입력을 그냥 수신하는 것이 아니라 저장된 값을 value 프로퍼티에 바인딩해서 입력 요소에 전달하는 패턴<br><br>
→ Vue에서 축약어 제공(v-model)<br>
: v-model은 v-bind:value v-on:input의 축약어이다.
```html
<!-- 
<section id="app">
  <p>Result: {{ name }}</p>
  <input type="text" v-bind:value="name" v-on:input="setName">
  <button v-on:click="resetInput">Reset Input</button>
</section>
 -->
 
<section id="app">
  <p>Result: {{ name }}</p>
  <input type="text" v-model="name">
  <button v-on:click="resetInput">Reset Input</button>
</section>
```
```js
const app = Vue.createApp({
  data() {
    return {
      name: '',
    }
  },
  methods: {
    resetInput() {
      this.name='';
    }
  }
});

app.mount('#app');
```
<br>

## 데이터 바인딩에 사용되는 메서드 작동 원리
위 예제에서 name 프로퍼티에 성을 추가하고 싶을 때
<br>
### OPTION 1) 메서드 이용(성능면에서 최고의 방법X)
Vue는 메서드가 하는 일을 알 수 없다.<br>
이벤트에 바인딩되지 않은 모든 메서드는 화면에 변경이 생길 때마다 Vue에 의해 재실행<br>
→ **메서드는 동적으로 계산된 값을 출력하기 위한 최선의 해결책이 아니다.**
```html
<section id="app">
  <p>Result: {{ outputFullName() }}</p>
  <input type="text" v-bind:value="name" v-on:input="setName">
  <button v-on:click="resetInput">Reset Input</button>
</section>
```
```js
const app = Vue.createApp({
  data() {
    return {
      name: '',
    }
  },
  methods: {
    outputFullName() {
      console.log('재실행됨');
      if (this.name === '') {
        return '';
      }
      
      return this.name + ' ' + '박';
    },
  }
});

app.mount('#app');
```
<br>

### OPTION 2) 연산(computed) 프로퍼티 활용
연산 프로퍼티가 메서드와 다른 점:<br>
**의존성 중 하나가 변경된 경우에만 재실행**<br><br>
기술적으로는 메서드이지만<br>
메서드가 아니라 데이터 프로퍼티처럼 사용함<br>
(computed 내 메서드를 outputfullname이 아닌 fullname으로 지정한 이유)<br><br>

메서드처럼 사용하지 않고 호출하지도 않는다.<br>
→ 호출 괄호 없이 입력하는 것이 중요<br>
(직접 호출하는게 아니라 가리키기만 하면 Vue가 호출됨)<br><br>
Vud가 실행되면 기본적으로 fullname 데이터 프로퍼티가 있는지 확인하고<br>
없다면 computed 프로퍼티에 있는지 확인한다.<br>
Vue는 연산 프로퍼티의 의존성을 인식한다.(이 경우 name이 의존성.)<br><br>
연산 프로퍼티 값을 캐시에 저장하고 유일한 의존성인 name 프로퍼티가 변경된 경우에만 재계산하고 재평가<br>
값을 출력하는 대부분의 경우 메서드보다 연산 프로퍼티를 사용하는 것이 성능 면에서 좋으나<br>
여전히 메서드가 필요할 때도 있다.<br>

- 뭔가 하나라도 변경될 때마다 계산하거나
- 이벤트를 가지고 있고 이벤트가 발생하면 특정 메서드가 트리거 되기를 원할 때

```html
<section id="app">
  <p>Result: {{ fullname }}</p>
  <input type="text" v-model="name">
  <button v-on:click="resetInput">Reset Input</button>
</section>
```
```js
const app = Vue.createApp({
  data() {
    return {
      name: '',
    }
  },
  computed: {
    fullname() {
      console.log('재실행됨');
      if (this.name === '') {
        return '';
      }b
      
      return this.name + ' ' + '가가';
    }
  },
  methods: {
    setName(event) {
      this.name = event.target.value
    },
    resetInput() {
      this.name='';
    }
  }
});

app.mount('#app');
```
<br>

### computed 속성을 이용한 클래스 코드 작성 방법
![image](https://github.com/user-attachments/assets/f9a65e7e-b7c1-47e5-bdae-8e9acea42ef6)<br>
![image](https://github.com/user-attachments/assets/b144c35b-3d71-434e-8e1b-2845b7d110fc)<br>
![image](https://github.com/user-attachments/assets/4fbcbedf-6507-4fde-b99a-3b85ef012a1a)<br>
![image](https://github.com/user-attachments/assets/666bf4f3-a468-49cf-ac7c-03333fac393d)<br>
<br>


## 감시자(Watcher)
감시자란 의존성 중 하나가 변경될 때 Vue에 실행하도록 지시할 수 있는 함수<br>
데이터 프로퍼티나 연산 프로퍼티에서 사용한 이름을 감시자 메서드에 이름으로 사용하면<br>
프로퍼티에 있는 이름이 변경될 때마다 감시자 메서드가 Vue에 의해 자동으로 실행<br>
(이 경우 name이 변경될 때마다 감시자 메서드는 재실행)<br><br>
watch는 Vue 인스턴스의 특정 프로퍼티가 변경될때 지정한 콜백함수가 실행되는 기능
```html
<section id="app">
  <p>Result: {{ fullname }}</p>
  <input type="text" v-model="name">
  <button v-on:click="resetInput">Reset Input</button>
</section>
```
```js
const app = Vue.createApp({
  data() {
    return {
      name: '',
      fullname: ''
    }
  },
  watch: {
    name(value) {
      /* 
        감시자 함수는 watch 프로퍼티의 마지막 값을 인수로 가져온다(value)
        this.fullname = this.name + ' ' + '가가';

        원한다면 두 가지 인수를 받을 수 있는데 새 값과 오래된 값이다.
      */
      if (value === '') {
        this.fullname = '';
      } else {
        this.fullname = value + ' ' + '가가';
      }
    }
  },
  methods: {

  }
});

app.mount('#app');
```

<br>
문제는 연산 프로퍼티가 하나 이상의 의존성을 사용할 때이다.<br>
대안인 연산 프로퍼티와 비교하면 코드가 많아진다.<br>
```html
<section id="app">
  <p>Result: {{ fullname }}</p>
  <input type="text" v-model="name">
  <input type="text" v-model="lastName">
  <button v-on:click="resetInput">Reset Input</button>
</section>
```
```js
const app = Vue.createApp({
  data() {
    return {
      name: '',
      fullname: '',
      lastName: '',
    }
  },
  watch: {
    name(value) {
      if (value === '') {
        this.fullname = '';
      } else {
        this.fullname = value + ' ' + this.lastName;
      }
    },
    lastName(value) {
      if (value === '') {
        this.fullname = '';
      } else {
        this.fullname = this.name + ' ' + value;
      }
    }
  }
});

app.mount('#app');
```
<br>

위의 코드를 연산 프로퍼티를 이용하면 더 적은 코드로 원하는 동작을 얻을 수 있다.
```html
<section id="app">
  <p>Result: {{ fullname }}</p>
  <input type="text" v-model="name">
  <input type="text" v-model="lastName">
  <button v-on:click="resetInput">Reset Input</button>
</section>
```
```js
const app = Vue.createApp({
  data() {
    return {
      name: '',
      lastName: '',
    }
  },
  computed: {
    fullname() {
      if (this.name === '' || this.lastName === '') {
        return '';
      }
      return this.name + ' ' + this.lastName;
    }
  }
});

app.mount('#app');
```
<br>

**감시자를 사용할 수 있지만 더 나쁘다면 감시자는 왜 있을까?**<br>
이건 감시자의 주요 용도가 아니기 때문<br><br>
아래와 같은 종류의 작업에 감시자를 유용하게 사용할 수 있다.<br>
카운터가 50을 초과하면 재설정하는 경우<br>
데이터 프로퍼티를 업데이트하지만 항상 업데이트해선 안되는 로직<br>
```html
<section id="app">
    <button v-on:click="add(10)">Add</button>
    <p>Result: {{ counter }}</p>
</section>
```
```js
const app = Vue.createApp({
  data() {
      return {
          counter: 0, 
      }
  },
  watch: {
    counter(value) {
      if (value > 50) {
        this.counter = 0;
      }
    }
  },
  methods: {
      add(num) {
          this.counter = this.counter + num;
      }
  }
});

app.mount('#app');
```
<br>

다른 예로 특정 데이터가 변경되면 보내는 HTTP 요청이나<br>
특정 값이 변경되면 성정하는 타이머
```js
const app = Vue.createApp({
  data() {
      return {
          counter: 0, 
      }
  },
  watch: {
    counter(value) {
      if (value > 50) {
        const that = this;
        setTimeout(function () {
          /*
            여기 this는 외부 this와 같은 것을 참조하지 않기 때문에
            this를 다른 상수 that에 저장하고 사용
            this.counter = 0;
          */
          that.counter = 0;
        }, 2000);
      }
    }
  },
  methods: {
      add(num) {
          this.counter = this.counter + num;
      }
  }
});

app.mount('#app');
```
<br>

메서드, 연산 프로퍼티(Computed), 감시자(Watcher) 중 감시자의 사용 빈도가 가장 낮을 것.<br>
이벤트 바인딩에는 항상 메서드를 사용하고<br>
다른 데이터에 의존하는 데이터 출력엔 연산 프로퍼티(Computed) 사용
<br><br>

## v-bind 및 v-on 축악어
v-on:속성명 → @속성명<br>
v-bind:속성명 → :속성명<br>
※ v-model의 축약어는 없다.<br>
<br><br>

## 참고) computed와 watch의 차이
- https://blog.jeongwoo.in/vue-js-watch%EC%99%80-computed-%EC%9D%98-%EC%B0%A8%EC%9D%B4%EC%99%80-%EC%82%AC%EC%9A%A9%EB%B2%95-e2edce37ec34
- [watch 속성과 computed 속성 차이점에 관한 공식 문서 링크](https://vuejs.org/v2/guide/computed.html#ad)

공식 문서에 의하면 웬만하면 computed를 쓰는 게 좋고, watch보다는 computed가 대부분의 케이스에 적합하다고 쓰여있다.<br>
실제로 서비스를 구현하다 보면 computed로 해결될 수 있는데 굳이 watch로 꺼냈을 때의 문제점은<br>
코드가 너저분해지고 computed가 이미 캐싱과 같은 내부적인 튜닝이 많이 되어있기 때문에<br>
watch보다는 computed를 통해서 간단한 값들을 계산하는 것들을 추천한다.<br><br>
만약 computed로 구현가능한 것이라면 watch가 아니라 computed로 구현하는것이 대게의 경우 옳다.<br><br>


## 참고) 이벤트 버블링, 이벤트 캡처 그리고 이벤트 위임까지
https://joshua1988.github.io/web-development/javascript/event-propagation-delegation/