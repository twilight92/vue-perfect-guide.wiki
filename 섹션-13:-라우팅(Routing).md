```js
// main.js
import { createRouter, createWebHistory } from 'vue-router';

const router = createRouter({
  history: createWebHistory(), // 라우팅 히스토리 관리 방법
  routes: []
});
```
## history 설정
history는 라우팅 히스토리 관리 방법이다.<br>

### createWebHistory 함수
이전에는 브라우저에서 JS를 이용하여 사용자가 어느 페이지에 있고, 어디서 왔는지 브라우저의 메모리를 조작하는 것이 항상 가능하지는 않았다.<br>
따라서 이전에는 라우터가 이 동작을 emulate 해야했다.<br>
내장 브라우저 히스토리를 사용하지도 않았다.<br><br>
하지만 지난 몇 년 전부터 createWebHistory 함수를 호출하여 라우터에게 사용자가 어디로부터 왔는지에  대한 정보 등을 알려 주는 데에 아무 문제가 없어서 브라우저 내장 메커니즘을 사용하게 되었다.<br>
이로 인해 지금처럼 라우터에게 내장 브라우저 지원 기능을 사용하라고 지정하면 되는 것이다.<br><br><br>

## routes 설정
routes 배열에는 JS 객체를 전달해야한다.<br>
모든 객체는 하나의 라우트에 해당하며 라우트에 대한 구성이 있어야 한다.<br>

### path
모든 라우트에 대해 설정하는 중요한 옵션으로는 경로(path) 옵션이 있다.<br>
path는 URL에서 도메인의 뒷부분에 해당하며 라우터가 어떤 컴포넌트를 로드해야 하는지 알려주는 역할을 한다.<br>

### componenet
가령 /terms에 대해 특정 컴포넌트가 로드된다고 하면, 로드되어야 하는 컴포넌트가 있는데<br>
두 번째 옵션인 컴포넌트(componenet) 옵션이 등장한다.<br>
path에 해당하는 경로의 도메인을 방문했을 때 Vue 라우터가 어떤 컴포넌트를 로드해야 하는지 정의