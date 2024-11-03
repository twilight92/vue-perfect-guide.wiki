```js
// main.js
import { createApp } from 'vue';
import { createRouter, createWebHistory} from 'vue-router';

import App from './App.vue';
import TeamsList from './components/teams/TeamsList.vue';
import UsersList from './components/users/UsersList.vue';

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/teams', component: TeamsList }, // our-domain.com/teams => TeamsList
    { path: '/users', component: UsersList }, // our-domain.com/teams => TeamsList
  ],
});

const app = createApp(App);

app.use(router);
app.mount('#app');
```
```js
// App.vue
<template>
  <the-navigation @set-page="setActivePage"></the-navigation>
  <main>
    <router-view></router-view>
  </main>
</template>
```
## history 설정
history는 라우팅 히스토리 관리 방법이다.<br>

### createWebHistory 함수
이전에는 브라우저에서 JS를 이용하여 사용자가 어느 페이지에 있고, 어디서 왔는지 브라우저의 메모리를 조작하는 것이 항상 가능하지는 않았다.<br>
따라서 이전에는 라우터가 이 동작을 emulate 해야했다.<br>
내장 브라우저 히스토리를 사용하지도 않았다.<br><br>
하지만 지난 몇 년 전부터 createWebHistory 함수를 호출하여 라우터에게 사용자가 어디로부터 왔는지에  대한 정보 등을 알려 주는 데에 아무 문제가 없어서 브라우저 내장 메커니즘을 사용하게 되었다.<br>
이로 인해 지금처럼 라우터에게 내장 브라우저 지원 기능을 사용하라고 지정하면 되는 것이다.<br><br><br>

## mode
![image](https://github.com/user-attachments/assets/f1268674-27ab-4503-a7bc-be9cd2eb4933)<br>
url에 #(해시)을 빼고 싶으면 mode에 'history'를 넣어준다.<br>
![image](https://github.com/user-attachments/assets/95503225-7629-461c-a340-4e96e9e3be4e)
<br><br>
## routes 설정
![image](https://github.com/user-attachments/assets/321d0490-8a89-4a9d-a3c1-ea0428334faf)<br>

페이지의 라우팅 정보(어떤 URL로 이동했을 때 어떤 페이지가 뜰 것인가)<br><br>
routes 배열에는 JS 객체를 전달해야한다.<br>
페이지의 개수만큼 객체의 개수가 필요하다.<br>
모든 객체는 하나의 라우트에 해당하며 라우트에 대한 구성이 있어야 한다.<br>

### path
모든 라우트에 대해 설정하는 중요한 옵션으로는 경로(path) 옵션이 있다.<br>
path는 URL에서 도메인의 뒷부분에 해당하며 라우터가 어떤 컴포넌트를 로드해야 하는지 알려주는 역할을 한다.<br>

### componenet
가령 /terms에 대해 특정 컴포넌트가 로드된다고 하면, 로드되어야 하는 컴포넌트가 있는데<br>
두 번째 옵션인 컴포넌트(componenet) 옵션이 등장한다.<br>
path에 해당하는 경로의 도메인을 방문했을 때 Vue 라우터가 어떤 컴포넌트를 로드해야 하는지 정의<br><br><br>

## `app.use(router);`
Vue 앱에 라우트의 router 상수가 있음을 알려야 한다.<br>
app 상수에서 use 메서드를 통해 알린다.<br>
use는 내장 메서드로 Vue 앱에 서드 파티 패키지와 다른 기능을 연결해 주는 역할을 한다.<br>
router를 전달하면 Vue 앱이 이 router를 인식하게 된다.<br><br><br>

## `<router-view></router-view>`
![image](https://github.com/user-attachments/assets/4a9404bd-0d5c-4cce-8858-5961e61354c8)<br>

컴포넌트를 어디에 로드해야하는지 라우터에게 알려줘야한다.<br>
Vue 라우터에게 렌더링 위치를 알려주는 특수한 컴포넌트가 있다.<br><br>
이제는 내장형이 된 몇 가지 컴포넌트를 사용한다.<br>
내장형이라고 하는 이유는 Vue 앱에서 Vue 라우터를 쓸 때만 해당 컴포넌트를 사용할 수 있기 때문이다.<br>
사용할 수 있게 된 내장 컴포넌트는 router-view 컴포넌트로 해당 위치로 선택된 컴포넌트가 로드되어야 한다고 Vue 앱에 알리는 플레이스홀더의 역할을 한다.<br><br>
이렇게 라우팅을 통해 컴포넌트를 로드하면<br>
전역 컴포넌트든 지역 컴포넌트든 컴포넌트를 추가 등록할 필요가 없다.<br><br><br>

## `<router-link></router-link>`
![image](https://github.com/user-attachments/assets/4a537a62-2a88-4da3-8616-9f9f2e2e15f2)<br>

라우터 등록 후 앱 내에서 해당 라우트에 접속하도록 할 차례이다.<br><br>
`<router-link></router-link>`는 Vue 라우터에서 사용할 수 있는 내장 컴포넌트이다.<br>
HTML 요소의 내장 앵커 태그와 비슷하다고 생각할 수 있으나 좀 더 특별한 앵커 태그이다.<br>
다른 페이지를 로드해서 전체 앱을 새로고침하여 현재 상태를 잃게 되는 특별 앵커 태그가 아니라<br>
브라우저 기본값으로 다른 페이지가 로드되는 것을 막고<br>
Vue 라우터를 통해 사용자가 클릭한 링크를 분석하여 알맞은 컴포넌트를 로드하며 URL을 업데이트하는 특별 앵커 태그이다.<br><br>

이 컴포넌트 내에는 텍스트도 입력해서 전달할 수 있고<br>
그 외 HTML 요소 또한 전달할 수 있다.<br>
router-link가 내부적으로 슬롯을 사용하기 때문이다.<br>

### to
가장 중요한 구성은 to 프로퍼티이다.<br>
to 프로퍼티는 여러 값을 가질 수 있는데<br>
가장 흔한 사용 방법으로는 접속하고자 하는 경로를 문자열로 입력하는 것이다.(/teams)<br>
이 때 경로는 routes 구성을 통해 지원하고 있는 라우트여야 한다.<br><br>

router-link는 내부적으로 앵커 태그를 렌더링하기 때문에 앵커 태그에 대해 스타일을 지정해야한다.<br>
href 속성을 갖는 앵커 태그로 렌더링 되는데 브라우저의 기본 동작(새로고침)을 막기 때문에<br>
브라우저에서 자체적으로 다른 HTML 파일을 로드하는 일이 없다.<br>
대신 라우터가 href 속성의 값을 분석하고 라우팅 구성을 확인하여 알맞은 Vue 컴포넌트가 로드될 수 있도록 한다.<br><br>

### `router-link-active`와 `router-link-exact-active`클래스
![image](https://github.com/user-attachments/assets/de6747b0-3c14-4d58-90c7-a5bb57e8e5f2)<br>
`router-link-active`와 `router-link-exact-active`클래스가 추가된 것도 특징이다.<br>
해당 클래스는 Vue 라우터가 자동으로 추가한 것으로<br>
현재 선택된 링크, 즉 현재 활성 상태인 라우트에 대해서만 추가된다.<br>

#### `router-link-active`와 `router-link-exact-active`클래스의 차이
`router-link-exact-active`는 현재 경로와 완벽하게 일치하는 네비게이션 항목에만 적용되<br>
`router-link-active`는 이 항목에도 적용되지만<br>
teams/teamid와 같이 중첩되는 라우트에도 적용된다.<br>

#### 활성화 클래스를 커스텀하고 싶다면? `linkActiveClass`, `linkExactActiveClass`
```js
// main.js
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/teams', component: TeamsList }, // our-domain.com/teams => TeamsList
    { path: '/users', component: UsersList }, // our-domain.com/users => UsersList
  ],
  linkActiveClass: 'active',
});
```

라우터를 생성한 main.js를 보면 구성옵션이 더 많다.<br>
`linkActiveClass`, `linkExactActiveClass`를 통해 다른 클래스 이름을 사용할 수 있다.<br>

![image](https://github.com/user-attachments/assets/02a8d673-7872-48a4-b421-d6ff8398fa7c)<br><br><br>


## `this.$router`
[공식 문서](https://v3.router.vuejs.org/kr/guide/essentials/navigation.html)<br>
`this.$router`에서 사용할 수 있는 다양한 메서드가 있다.<br>
라우터 패키지를 추가했기 때문에 `$router`를 사용할 수 있다.<br>

이동을 트리거 해야할 경우 어떻게 하면 될까?<br><br>

### 이동을 트리거하는 `this.$router.push()`
변수에 일부 데이터를 저장하거나 서버에 데이터를 보낼 때 페이지 변경이 필요할 때가 있다.<br>
양식이 제출되면 사용자를 다른 곳으로 이동시켜야 하는 경우이다.<br>
이동뿐만 아니라 다른 것도 수행해야하는 경우 router-link를 사용하지 않는다.<br>


```js
this.$router.push('/teams');
```

프로그램 자체에서 이동하기 위해 push 메서드를 써서 라우팅 히스토리에 새 라우트를 푸시하는 예가 있다.<br>
브라우저에 저장되는 라우팅 메모리에 새 라우트를 추가만 하면 된다.<br>
가장 간단한 형태의 push는 이동하려는 경로가 담긴 문자열을 취한다.<br>

### 뒤로가기 앞으로가기는 `this.$router.back()` `this.$router.forward()`
```js
this.$router.back();
this.$router.forward();
```
<br><br>

## 라우트 매개변수를 사용하여 데이터 전달하기(동적 세그먼트)
콜론`:`과 어떤 이름이든 추가하면 동적 경로 세그먼트가 정의된다.<br><br>

```js
// main.js
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/teams', component: TeamsList }, // our-domain.com/teams => TeamsList
    { path: '/users', component: UsersList }, // our-domain.com/users => UsersList
    { path: '/teams/new', component: TeamMembers },
    { path: '/teams/:teamId', component: TeamMembers },
  ],
  linkActiveClass: 'active',
  linkExactActiveClass: 'exact-active',
});
```
teamId라는 이름을 추가해서 /teams 뒤에 /무언가를 입력하면 이 라우트가 활성화 되도록 한다.<br>
이 때 순서가 중요하다.<br>
/teams/new라는 다른 라우트가 있을 경우 new는 동적 세그먼트가 아닌 단순한 문자이기 때문에 new가 먼저 와야한다.<br>
뒤로 올 경우 이 동적 세그먼트 라우트가 new까지 teamId 중 하나라고 인식해서 관리하게 될 수 있기 때문이다.<br><br><br>

## `this.$route`
$route는 다양한 정보에 액세스하게 해준다.
```js
this.$route.path
```
예를들면 경로이다.<br>
해당 컴포넌트가 router를 통해 로드되었기 때문에 route를 사용할 수 있다.<br>
따라서 해당 경로의 팀 id를 파싱할 수 있지만 굳이 그럴 필요는 없다.<br>
다른 프로퍼티를 사용할 수 있는데 바로 params 프로퍼티이다.<br><br>

### `this.$route.params`
params는 페이지 로드에 사용된 모든 라우트 매개변수를 갖고 있다.<br>
`/teams/:teamId`라는 경로가 있다면 콜론`:`으로 시작하는 모든 것을 라우트 매개변수라고 한다.<br>
콜론`:` 뒤 선택한 이름이 사용자가 제공한 값을 추출할 수 있는 이름이 된다.<br>
여기선 teamId이다. 즉 params.teamId에 액세스 할 수 있다.<br><br>

### `to` 프로퍼티
to 프로퍼티는 고정된 링크에만 설정할 수 있는 것이 아니라<br>
v-bind나 축약형으로 콜론`:`을 사용해서 동적 값에 바인딩할 수도 있다.<br>

## 감시자(Watcher)로 매개변수 데이터 업데이트 하기
만약 특정 팀으로 가야하는 router-link가 있다고 치자.
```js
<router-link to="/teams/t2">2팀으로 가기</router-link>
```

특정 매개변수에 대해 로드된 페이지가 있는데<br>
바로 그 페이지에서 매개변수의 다른 값에 대한 페이지로 가야하는 상황이다.<br><br>

그런데 2팀 페이지에서도, 1팀 페이지에서도 클릭했을 때 바뀌는 것이 없다.<br>
왜그럴까?<br><br>

동적 매개변수로 로드된 페이지에서 다른 페이지로 가고 싶으면,<br>
**즉 매개변수의 다른 값을 가진 페이지로 간다면**(사실상 같은 페이지) 문제가 생긴다.<br>
URL이 바뀌는데(teams/t2 → teams/t1) 화면에 표시되는 데이터는 그대로라면 버그일까?<br><br>

그렇지 않다. 이는 의도된 동작이다.<br>
페이지 탐색 시 Vue 라우터는 로드된 컴포넌트를 파기하고 새로 구축하지 않는다.<br>
URL이 바뀔 때마다 파기하고 새로 구축하기보다 캐시에 저장하는 것이 훨씬 효율적이며<br>
거기서 문제가 발생한다.<br><br>

예제의 데이터는 created()로 로드되고 있다.<br>
created()의 호출은 컴포넌트가 생성될 때(created) 일어난다.<br>
Vue 라우터는 URL이 바뀌었다고 컴포넌트를 파기하고 새로 생성하지 않는다.<br>
즉 URL이 바뀌더라도 created()가 다시 실행되지 않는다.<br>
그래서 다른 데이터, 새로운 매개변수를 가진 페이지를 로드하고 싶어도 Vue 라우터는 기본 설정상 반응하지 않는다.<br><br>

### 반응하고록 고치려면? watch, $route
URL이 바뀌면 다른 중요한 요소도 바뀌는데 이 중요한 요소는 바로 $route 프로퍼티이다.<br>
로드한 라우트에 대한 최신 정보를 담고 있는 데다가 URL이 바뀌면 업데이트되는 프로퍼티이다.<br>
따라서 $route 객체는 언제나 최신 매개변수를 포함한다.<br>
그래서 여기에 감시자(Watcher)를 추가하면 내장 프로퍼티인 $route가 변하는 것을 감시할 수 있다.<br><br>
```js
watch: {
    $route(newRoute) {
      this.loadTeamMembers(newRoute);
    },
  },
```

### watch, $route로 처리했을 때의 문제점
라우팅을 통해서만 로드되는 점이 문제가 된다.<br>
이 컴포넌트(teamMembers)를 다른 방식으로 사용하고 싶을 때,<br>
예를 들면 한 번은 라우팅을 통하고 다른 한 번은 템플릿의 태그를 통해 로드해서 다른 위치에서 사용하고 싶다면 문제가 될 수 있다.<br>
따라서 해당 컴포넌트를 로드할 때 teamId 프로퍼티를 사용하도록 변경하였다.<br><br>

그런데 라우터는 기본 설정상 로드된 컴포넌트에 프로퍼티를 추가하지 않는다.<br>
teamId는 프로퍼티일 거라고  기대하면서 라우팅으로 로드했을 경우 에러가 발생한다.<br>
이를 해결하려면 라우트 구성 코드에서 해당 컴포넌트(teamMembers)를 로드하는 라우트에 옵션을 추가하면 된다.<br><br>

```js
// main.js
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/teams', component: TeamsList },
    { path: '/users', component: UsersList },
    { path: '/teams/:teamId', component: TeamMembers, props: true }, // props 추가
  ],
  linkActiveClass: 'active',
  linkExactActiveClass: 'exact-active',
});
```
props 옵션을 추가하고 참(true)로 설정하면 된다.<br>
Vue 라우터에 동적 매개변수가 $route 프로퍼티에만 전달되는 게 아니라 프로퍼티로서 컴포넌트에 전달되어야 한다고 알려주는 기능을 한다.<br>
이제 /teamId/:teamId에서 콜론 뒤로 정의한 이름과 같은 프로퍼티가 생긴다.(이 경우 teamId)<br>
URL 일부인 이 값은 이제 컴포넌트가 로드될 때 프로퍼티로서 전달된다.<br><br>

장점은 해당 컴포넌트의 활용성이 더욱 높아진다는 것이다.<br>
teamId 프로퍼티만 제공이 되면 어디에서나 사용할 수 있다.<br>
더 이상 라우팅에 묶여있지 않기 때문이다.<br><br>

$route 대신에 프로퍼티를 사용하면 컴포넌트를 다시 사용하는 것이 편해진다.<br>
컴포넌트를 달리 다른 곳에서 활용할 계획이 없더라도<br>
$route 매개변수 프로퍼티를 통해 데이터를 찾는 것보다 프로퍼티를 통해서 데이터를 받는 쪽이 더 편할 수도 있다.<br><br>

## 리디렉션 및 "Catch All" 라우트
![image](https://github.com/user-attachments/assets/aed9cf19-51cf-4a58-ad1e-7a2f80d60d87)<br>
도메인 주소로 페이지에 접속하면 빈 화면이 뜬다.<br>
라우터가 '/'라는 경로를 찾지 못하기 때문이다.<br>
즉, '도메인 주소/'와 일치하는 라우트를 못 찾는 것이다.<br><br>

### redirect 프로퍼티
```js
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', redirect: '/teams' }, // TeamsList 컴포넌트를 로드하는 대신 /teams에 해당하는 라우트로 리디렉션
    { path: '/teams', component: TeamsList },
    { path: '/users', component: UsersList },
    { path: '/teams/:teamId', component: TeamMembers, props: true },
  ],
  linkActiveClass: 'active',
  linkExactActiveClass: 'exact-active',
});
```
redirect 프로퍼티를 쓰면 URL이 바뀐다.<br>
실제로 다른 경로로 리디렉션하기 때문이다.<br><br>

### alias(별칭) 옵션
```js
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/teams', component: TeamsList, alias: '/' }, // 동일한 컴포넌트를 출력한 alias 옵션의 경로 추가
    { path: '/users', component: UsersList },
    { path: '/teams/:teamId', component: TeamMembers, props: true },
  ],
  linkActiveClass: 'active',
  linkExactActiveClass: 'exact-active',
});
```
alias 옵션의 경우 URL이 바뀌지 않는다는 단점이 있다.<br>
다른 라우트에서 같은 컴포넌트를 로드할 뿐이다.<br><br>

### catchAll 라우트: 지원하지 않는 라우트 대응
```js
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', redirect: '/teams' },
    { path: '/teams', component: TeamsList },
    { path: '/users', component: UsersList },
    { path: '/teams/:teamId', component: TeamMembers, props: true },
    { path: '/:notFound(.*)', redirect: '/teams' }, // catchAll 라우트
  ],
  linkActiveClass: 'active',
  linkExactActiveClass: 'exact-active',
});
```
하단에 입력한다.<br>
우선순위가 가장 낮으며 상단의 라우트로 처리하지 못할 때만 catchAll 라우트가 처리한다.<br>
'.*'은 정규 표현식으로 Vue 라우터가 지원하는 구문이다.<br>
문자 조합은 어느 것이든 간에 이 경로의 값으로 사용되면 결국 로드한 이 라우터에 연결되어야 한다는 뜻이다.<br>
마지막에 작성하지 않으면 다른 라우트를 덮어쓴다.<br><br>
component를 사용하여 어떤 컴포넌트를 로드할지 정의하거나<br>
redirect를 사용하여 리디렉션할 경로를 정의할 수 있다.<br><br>

## 중첩 라우트 사용하기
### children 옵션
```js
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', redirect: '/teams' },
    {
      path: '/teams',
      component: TeamsList,
      children: [ // 중첩 라우트
        { path: ':teamId', component: TeamMembers, props: true },
      ],
    },
    { path: '/users', component: UsersList },
    { path: '/:notFound(.*)', component: NotFound },
  ],
  linkActiveClass: 'active',
  linkExactActiveClass: 'exact-active',
});

```
children 옵션은 배열을 취하며 해당 배열에는 라우트가 있다.<br>
그러므로 routes에 설정한 동일한 라우트를 children 옵션에 추가한다.<br><br>

자식 라우트에는 전체 경로를 중복해서 작성할 필요가 없다.<br>
(/teams 뒤에 따라올 세그먼트인 :teamId만 작성한다.)<br><br>

이 때, router-view 컴포넌트는 앱 전체에 사용하는 최상단의 컴포넌트로 오직 루트 라우트만 다룬다.<br>
따라서 자식 라우트는 router-view에 렌더링 되지 않는다.<br>
대신 현재 자식 라우트를 자식 컴포넌트로 정의한 부모 컴포넌트에 두 번째 router-view를 추가해야한다.<br>
(이 경우에는 TeamList 컴포넌트)<br><br>

## 이름이 있는 라우트 및 위치 객체 더 알아보기
### router-link to 프로퍼티
문자열 링크만 다루지는 않는다.
객체도 사용할 수 있다. 이 경우 :을 동적으로 바인딩한다.
```js
<template>
  <li>
    <h3>{{ name }}</h3>
    <div class="team-members">{{ memberCount }} Members</div>
    <router-link :to="teamMembersLink">View Members</router-link>
  </li>
</template>

<script>
export default {
  props: ['id', 'name', 'memberCount'],
  computed: {
    teamMembersLink() {
      return {
        path: '/teams' + this.id
      }
    },
  },
};
</script>
```

### Named Routes(기명 라우트) - name, params 프로퍼티
우리가 작성한 모든 라우트에 이름을 할당할 수 있다.<br>
라우트 구성에 name 프로퍼티만 추가하면 된다.<br>
```js
// main.js
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', redirect: '/teams' },
    {
      name: 'teams', // Named Routes
      path: '/teams',
      component: TeamsList,
      children: [
        {
          name: 'team-members', // Named Routes
          path: ':teamId',
          component: TeamMembers,
          props: true,
        },
      ],
    },
    { path: '/users', component: UsersList },
    { path: '/:notFound(.*)', component: NotFound },
  ],
  linkActiveClass: 'active',
  linkExactActiveClass: 'exact-active',
});
```

to에 전달할 라우트 위치 객체에 name 프로퍼티 설정한다.<br>
이 라우트에 있는 동적 세그먼트도 객체에 설정해 주어야하는데<br>
객체에 이동하고자 하는 목적지를 나타내는 두 번째 프로퍼티 params 프로퍼티를 추가한다.<br><br>

params 프로퍼티는 객체를 취하며 키-값 쌍으로 입력할 수 있다.<br>
params에는 동적 세그먼트(:)에 사용한 이름을 넣는다.<br>

```js
<template>
  <li>
    <h3>{{ name }}</h3>
    <div class="team-members">{{ memberCount }} Members</div>
    <router-link :to="teamMembersLink">View Members</router-link>
  </li>
</template>

<script>
export default {
  props: ['id', 'name', 'memberCount'],
  computed: {
    teamMembersLink() {
      return {
        name: 'team-members',
        params: {
          teamId: this.id,
        },
      };
    },
  },
};
</script>
```
가독성과 유지관리에도 좋지만<br>
다른 경로를 사용하기로 할 경우 (문자열 수정)<br>
컴포넌트로 이동해서 모든 경로를 업데이트 할 필요가 없다.<br><br>

그래서 to 프로퍼티로 문자열보다 객체를 전달하는게 더 유용하다.<br><br>

## 쿼리 매개변수 사용하기
위처럼 객체 형태로 위치를 나타내거나 링크의 목적지를 작성하는 방법은<br>
이름을 사용하거나 긴 문자열이 아닌, 보다 쉬운 방법으로 링크를 설정한다는 점 외에도 또 다른 유용한 점이 있다.<br>
필요한 정보를 추가할 수 있기 때문이다.<br><br>

**쿼리 매개변수**란 라우트나 일부 URL 물음표 뒤에 나타나는 것으로<br>
예를 들면 ?sort=asc와 같은 것이다.<br>
쿼리 매개변수는 라우트 매개변수에 작성하는 선택 사항으로<br>
컴포넌트를 찾거나 로드할 때 필요한 것은 아니지만 컴포넌트에 정보를 전달할 때 사용할 수 있다.<br><br>

### query 프로퍼티
```js
// TeamsItem.vue
export default {
  props: ['id', 'name', 'memberCount'],
  computed: {
    teamMembersLink() {
      return {
        name: 'team-members',
        params: {
          teamId: this.id,
        },
        query: { // 쿼리 매개변수
          sort: 'asc',
        },
      };
    },
  },
};
```
![image](https://github.com/user-attachments/assets/bb172b95-c666-4ce1-bc1e-de69a8de821c)<br>

만약 해당 쿼리 매개변수를 통해 로드하는 컴포넌트에 사용한다면(이 경우 TeamMembers)<br>
`this.$route.query`를 넣어 콘솔에 값을 출력할 수 있다.<br>
```js
// TeamMembers.vue
created() {
    console.log(this.$route.query);
  },
```
![image](https://github.com/user-attachments/assets/39acc276-3b2a-4c13-8739-4ba992534375)<br><br>

## 이름이 있는 라우터 보기(View)로 여러 라우트 렌더링
같은 레벨에 생성하는 여러개의 `<route-view></route-view>`

### components
components는 키-값 쌍을 정의하는 객체를 취한다.<br>
키로는 여러 router-view를 구분하고 값으로는 해당 router-view에 로드해야하는 컴포넌트가 들어간다.<br>
슬롯에 이름을 부여할 수 있는 것처럼 router-view에 이름을 부여하면 그 역할을 수행한다.<br><br>
```js
// App.vue
<template>
  <the-navigation></the-navigation>
  <main>
    <router-view></router-view> // 이름 없는 router-view
  </main>
  <footer>
    <router-view name="footer"></router-view> // 이름 있는 router-view
  </footer>
</template>
```
```js
// main.js
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', redirect: '/teams' },
    {
      name: 'teams',
      path: '/teams',
      components: { // components는 키-값 쌍을 정의하는 객체
        default: TeamsList,
        footer: TeamsFooter,
      },
      children: [
        {
          name: 'team-members',
          path: ':teamId',
          component: TeamMembers,
          props: true,
        },
      ],
    },
    {
      path: '/users',
      components: {
        default: UsersList,
        footer: UsersFooter,
      },
    },
    { path: '/:notFound(.*)', component: NotFound },
  ],
  linkActiveClass: 'active',
  linkExactActiveClass: 'exact-active',
});
```
슬롯에서와 마찬가지로 같은 레벨에서 router-view 하나는 이름이 없어도 괜찮다.<br>
이름이 없는 게 기본 router-view가 된다.<br><br>

## 스크롤 동작 제어하기
### scrollBehavior 프로퍼티
라우트를 이동할 때마다 스크롤을 올려서 사용자가 페이지 하단에 머무르지 않고<br>
항상 전체 페이지를 새로 확인할 수 있게 함<br>
```js
// main.js
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', redirect: '/teams' },
    {
      name: 'teams',
      path: '/teams',
      components: {
        default: TeamsList,
        footer: TeamsFooter,
      },
      children: [
        {
          name: 'team-members',
          path: ':teamId',
          component: TeamMembers,
          props: true,
        },
      ],
    },
    {
      path: '/users',
      components: {
        default: UsersList,
        footer: UsersFooter,
      },
    },
    { path: '/:notFound(.*)', component: NotFound },
  ],
  linkActiveClass: 'active',
  linkExactActiveClass: 'exact-active',
  scrollBehavior(to, from, savedPosition) { // scrollBehavior
    if (savedPosition) {
      return savedPosition;
    }

    return { left: 0, top: 0 };
  },
});
```
savedPosition 프로퍼티는 사실 메서드이다.<br>
페이지가 바뀔 때마다 Vue 라우터로 호출하는 메서드이다.<br><br>

savedPosition 메서드는 자동으로 인수를 세 개 갖는데<br>
`to`, `from`, `savedPosition`이다.<br><br>

`to`와 `from`은 라우트 객체이다.<br>
컴포넌트 내부에서 this.$route로 얻는 값이다.<br>
이동할 페이지와 이동하기 전의 페이지를 나타낸다.<br><br>

위 코드는 사용자 경험 개선을 위해 savedPosition를 이용해 값이 있는지 검사한 후<br>
값이 null이 아니라면 savedPosition을 반환하는 코드이다.<br>
savedPosition 메서드는 페이지가 바뀌었을 때 이동할 브라우저의 스크롤 위치를 나타내는 객체를 반환한다.<br><br>

## 네비게이션 가드
네비게이션 가드는 인증과 같은 기능을 추가할 때 유용하게 쓰인다.<br>
인증하지 않은 사용자가 특정 라우트에 액세스할 수 없도록 방지하는 경우를 예로 들 수 있다.<br>
하지만 일부 코드를 실행하고 싶을 때 페이지 변화를 감지하기에도 유용하며<br>
사용자가 양식을 수정하고 저장하지 않은 상태에서 실수로 페이지를 나가지 않도록 방지하는 데에도 도움이 된다.<br><br>

```js
// main.js
const router = createRouter({ 생략 });

router.beforeEach(function (to, from, next) {
  console.log('Global beforeEach');
  console.log(to, from);
  next();
  //   next(false);
  //   next('/user');
});

const app = createApp(App);
```
main.js 파일에 생성한 라우터인 메인 라우터에서<br>
Vue 앱으로 router를 전달하기 전에<br>
이렇게 router.beforeEach를 호출할 수 있다.<br><br>

beforeEach는 내장된 메서드이며 함수를 인수로서 취한다.<br>
Vue 라우터는 우리가 한 페이지에서 다른 페이지로 이동(navigate)할 때마다 작성한 함수를 호출한다.<br>
beforeEach의 네비게이션 동작인 인수로 사용된 함수가 호출된다.<br><br>

이 함수는 라우터로부터 가져온 세 개의 인수를 취하는데<br>
이동할 페이지의 라우트 객체인 to와<br>
이동하기 전 페이지의 라우트 객체인 from이 있고<br>
우리가 네비게이션 동작을 승인하거나 취소하기 위해 호출해야하는 함수인 next 가 있다.<br>
원하지 않을 때 네비게이션 동작을 취소할 수 있다.<br><br>

next()를 호출하면 페이지 이동을 승인(next(true)오 이동을 승인),<br>
next(false)와 같이 false 전달 시 페이지 이동을 취소한다.<br>

이 외에 문자열이나 위치 객체를 전달할 수도 있다.<br>
문자열에는 이동하려는 라우트를 작성(상단에 등록한 라우트 중 하나)<br>
혹은 라우트를 나타내는 네비게이션 객체를 전달한다.<br><br>

## 네비게이션 가드 자세히 알아보기
전역 가드만 있는 것이 아니다.<br>
beforeEach(function)는 모든 네비게이션 액션(action)에서<br>
어느 라우트로부터 어느 라우트로 이동하는지는 전혀 상관 없이 실행된다.<br>
그러나 개별 라우트를 보호해야 할 때가 있다.<br><br>

if 검사를 사용해서 to, from 객체를 확인하고<br>
라우트에 따라 다른 로직을 사용해서 개별 라우트를 보호할 수도 있지만<br>
beforeEach 네비게이션 가드를 각 라우트에 설정하는 방법도 있다.<br><br>

### beforeEnter
```js
// main.js
const router = createRouter({
  routes: [
    {
      path: '/users',
      components: {
        default: UsersList,
        footer: UsersFooter,
      },
      beforeEnter(to, from, next) { // beforeEnter
        console.log('users beforeEnter');
        console.log(to, from);
        next();
      },
    },
  ],
});

router.beforeEach(function (to, from, next) {
  console.log('Global beforeEach');
  console.log(to, from);
  next();
});

const app = createApp(App);
```
라우트가 하나일 때 beforeEach를 쓰지 않고 beforeEnter를 쓴다.<br>
beforeEach와 마찬가지로 인수로 to, from, next가 필요하다.<br><br>

콘솔에서 Global beforeEach의 실행을 볼 수 있는데,<br>
이 가드는 네비게이션 액션이 있을 때마다 실행되므로 당연한 일이다.<br><br>

콘솔 중간에는 users beforeEnter와 to, from이 출력된다.<br><br>

### beforeRouteEnter 메서드
만일 훅(beforeEach, beforeEnter)을 라우트 수준이나 라우트 구성에 등록하고 싶지 않으면<br>
컴포넌트에 새로운 훅이나 메서드를 추가하는 것도 가능하다.<br><br>
```js
// UserList.vue
import UserItem from './UserItem.vue';

export default {
  components: {
    UserItem,
  },
  inject: ['users'],
  methods: {
    confirmInput() {
      this.$router.push('/teams');
    },
  },
  beforeRouteEnter(to, from, next) { // beforeRouteEnter
    console.log('UsersList Cmp beforeRouteEnter');
    console.log(to, from);
    next();
  },
};
```
UserList.vue 파일의 컴포넌트 구성 객체에<br>
created나 mounted 같은 Vue 생명 주기 메서드나<br>
beforeRouteEnter 메서드를 추가할 수 있다.<br><br>

Vue 라우터를 사용하면 메서드가 먼저 호출된 후 이 컴포넌트로의 이동이 승인된다.<br>
beforeRouteEnter 메서드에는 to, from, next가 들어가니 이전과 똑같은 작업을 하면 된다.<br><br>

![image](https://github.com/user-attachments/assets/4437df0a-6828-4276-985a-d9f5c8dca6a2)<br>
이 순서대로 네비게이션 가드가 실행된다.<br>
언제나 전역 가드가 먼저 실행되고<br>
라우트 구성수준<br>
컴포넌트 수준이다.<br><br>

이동이 승인되기 전에 훅이 모두 실행되기 때문에<br>
next를 호출할 수 있고 실제로 호출해서<br>
작업 이동을 승인/거부하거나 다른 곳으로 리디렉션한다.<br><br>

### beforeRouteUpdate 메서드
Vue는 라우트가 바뀌어서 새로운 데이터를 가지고 이 컴포넌트를 재사용해야 할 때마다 beforeRouteUpdate 메서드를 호출한다.
beforeRouteUpdate 메서드에도 to, from, next가 필요하고
마찬가지로 next를 사용해서 이동을 승인하거나 거부할 수 있다.
```js
// TeamMembers.vue
import UserItem from '../users/UserItem.vue';

export default {
  inject: ['users', 'teams'],
  props: ['teamId'],
  components: {
    UserItem,
  },
  data() {
    return {
      teamName: '',
      members: [],
    };
  },
  methods: {
    (생략)
  },
  created() {
    (생략)
  },
  beforeRouteUpdate(to, from, next) { // beforeRouteUpdate
    console.log('TeamMembers Cmp beforeRouteUpdate');
    next();
  },
  watch: {
    (생략)
  },
};
```

## afterEach
```js
// main.js
router.beforeEach(function (to, from, next) {
  (생략)
});

router.afterEach(function (to, from) {
  // sending analytics data
  console.log('Global afterEach');
  console.log(to, from);
});

const app = createApp(App);
```
router에 추가할 수 있는 전역 가드가 하나 더 있는데 바로 afterEach 가드이다.<br>
afterEach에는 함수가 필요하며 함수는 화살표 함수나 어떤 식으로 정의해도 괜찮다.<br>
afterEach는 to와 from을 인수로 취하지만, 한 번 실행되면 이동이 승인되기 때문에 next 함수는 필요하지 않다.<br><br>

afterEach는 이동을 거부하도록 변경할 수 없다.<br>
거부는 before 훅이나 가드로만 가능하다.<br>
대신 afterEach 가드는 서버에 분석 데이터를 보내는 데에 유용하다.<br>
요컨데 이동 액션이나 사용자의 페이지 변경을 로그로 남기는 것을 afterEach로 수행할 수 있다.<br><br>

이동이 승인된 뒤라 사용자가 화면에서 볼 내용 등은 제어할 수 없고<br>
console.log로 to와 from을 출력하거나 서버로 데이터를 보내는 정도가 끝이다.<br><br>

![image](https://github.com/user-attachments/assets/56fe3d77-49fd-49d5-b393-b2273c2d91f7)<br>
모든 이동 액션 끝에 Global afterEach가 있다.<br><br>

## 라우트 Leave 가드
사용자가 페이지를 떠나려 할 때 호출되는 유용한 가드<br>
사용자가 실수로 입력 데이터를 날리는 것을 방지할 때 필요하다.<br>
떠나기 직전에 기존 컴포넌트에서 페이지를 떠나는 액션을 확인하고 거부하여 사용자 경험을 개선할 수 있다.<br><br>


컴포넌트를 떠날 때는 Vue가 인식하는 unmounted 생명 주기 훅을 쓰면 된다.<br>
unmounted를 콘솔에 출력하도록 하면 사용자 페이지를 떠날 때마다 출력된다.<br>
그러나 훅이 실행되고 나서(이동이 승인된 후에) 실행되어서 이동을 취소할 수는 없다.<br><br>

Vue 라우터를 이용 중이라면 beforeRouteLeave 가드를 이용할 수 있다.<br>
(호출 순서: beforeRouteLeave → beforeEach → beforeEnter)<br>
![image](https://github.com/user-attachments/assets/53e6ef56-2cbc-4eae-85ed-789d1213ee92)<br><br>


이 때 가장 중요한 것은 next를 사용해서<br>
이동을 승인하거나 특정한 경우에만 확인하게 할 수 있다는 점이다.<br>
```js
// UsersList.vue
export default {
  components: {
    UserItem,
  },
  inject: ['users'],
  data() {
    return {
      changesSaved: false,
    };
  },
  methods: {
    confirmInput() {
      this.$router.push('/teams');
    },
    saveChanged() {
      this.changesSaved = true;
    },
  },
  beforeRouteEnter(to, from, next) {
    console.log('UsersList Cmp beforeRouteEnter');
    console.log(to, from);
    next();
  },
  beforeRouteLeave(to, from, next) { // beforeRouteLeave
    console.log('UsersList Cmp beforeRouteLeave');
    console.log(to, from);

    if (this.changesSaved) {
      next();
    } else {
      const userWantsToLeave = confirm('정말 나갈거야? 아직 저장 안 함');
      next(userWantsToLeave);
    }
  },
  unmounted() {
    console.log('unmounted');
  },
};
```

## 라우트 메타데이터 활용하기
어떤 라우트에도 라우트 구성에 메타(meta) 프로퍼티를 추가할 수 있다.<br>
메타에는 객체 또는 다양한 값을 넣을 수 있다.<br>
예를들어 needsAuth를 추가하고 참(true)으로 설정할 수 있다.<br><br>

메타 프로퍼티가 유용한 것은<br>
바로 라우트 객체나 $route 객체가 있는 곳 모두에서 메타 필드에 엑세스할 수 있어서이다.<br>
컴포넌트 내부에서도 사용할 수 있고<br>
라우트에 로드된 컴포넌트에 데이터를 전달할 수도 있고<br>
네비게이션 가드는 to와 from 객체에 액세스할 수 있기 때문에 네비게이션 가드에도 사용할 수 있다.<br><br>

메타 프로퍼티를 이렇게 추가해서 이 라우트에 인증이 필요하다고 표시할 수 있고<br>
전역 beforeEach 라우트에 가서 사용자가 가려는 라우트의 메타 필드 needsAuth가 참(truthy)인지 if 검사를 할 수 있다.<br>
(사용자의 인증 여부 확인 가능)<br>

이렇게 하면 모든 라우트에 실행되는 전역 네비게이션 가드를 사용하면서도<br>
개별 라우트에 첨부된 메타 데이터를 기반으로 다른 동작을 실행할 수 있다.<br>
라우트에 첨부된 메타 데이터를 기반으로 다른 작업을 하게 해주므로<br>
세련되게 전역 네비게이션 가드를 사용하는 방법이라고 할 수 있다.<br><br>

```js
// main.js
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/', redirect: '/teams' },
    {
      name: 'teams',
      path: '/teams',
      meta: { // meta
        needsAuth: true,
      },
      components: {
        default: TeamsList,
        footer: TeamsFooter,
      },
      children: [
        {
          name: 'team-members',
          path: ':teamId',
          component: TeamMembers,
          props: true,
        },
      ],
    },
    {
      path: '/users',
      components: {
        default: UsersList,
        footer: UsersFooter,
      },
      beforeEnter(to, from, next) {
        console.log('users beforeEnter');
        console.log(to, from);
        next();
      },
    },
    { path: '/:notFound(.*)', component: NotFound },
  ],
  linkActiveClass: 'active',
  linkExactActiveClass: 'exact-active',
  scrollBehavior(to, from, savedPosition) {
    if (savedPosition) {
      return savedPosition;
    }

    return { left: 0, top: 0 };
  },
});

router.beforeEach(function (to, from, next) {
  console.log('Global beforeEach');
  console.log(to, from);
  if (to.meta.needsAuth) { // meta
    console.log('Needs auth!');
    next();
  } else {
    next();
  }
});

```
