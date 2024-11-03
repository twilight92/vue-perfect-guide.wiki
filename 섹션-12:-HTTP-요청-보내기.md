![image](https://github.com/user-attachments/assets/0482c9b6-7d36-4afd-b5ce-4ae9ea20f789)<br>

## HTTP 요청을 보내는 방법
[Axios](https://www.npmjs.com/package/axios)와 `fetch`는 둘 다 내부에서 HTTP 요청을 보낸다.<br>
즉 페이지를 새로 고침 하지 않고 애플리케이션을 종료하지도 재시작하지도 않는다.<br>
Vue 애플리케이션은 계속 실행되고 HTTP 요청은 내부에서 백엔드로 전송된다.<br><br>

## HTTP 요청 및 HTTP 메서드(동사)
HTTP 요청에는 다양한 종류가 있다.<br>
HTTP 요청에(발신 요청에 대해 정의한 **메서드**를 통해) 첨부된 메서드(`POST`, `GET`, `DELETE` 등)에 따라 구분된다.<br><br>
그리고 이러한 요청을 보내는 서버는 다양한 메서드로 들어오는 요청에 반응하도록 구성된 방식으로 반응할 수 있다.<br><br>
들어오는 POST 요청을 위해 데이터베이스에 데이터를 저장할 수 있고 GET 요청을 위해 데이터를 가져올 수 있다.<br><br>
일반적으로 서버는 **REST API**로 작동하도록 구축된다. 따라서 서버에는 명확하게 정의된 '엔드포인트'(URL + HTTP 메서드 조합)가 있으며 각각 다른 기능을 수행한다.<br><br>

## "fetch()" 대신 Axios 사용
뷰에서 권고하는 HTTP 통신 라이브러리는 액시오스(Axios)이다.<br>
Promise 기반의 HTTP 통신 라이브러리이며 상대적으로 다른 HTTP 통신 라이브러리들에 비해 문서화가 잘되어 있고 API가 다양하다.<br><br>
HTTP 요청을 보내기 위해 네이티브 `fetch()` API를 사용할 수 있다.<br>
이는 브라우저에 내장되어 있기 때문에 이를 사용하기 위해 추가 패키지를 설치할 필요가 없다.<br><br>
Axios와 같은 서드 파티 라이브러리(third-party library: 외부 개발자나 회사에서 제작한 코드 라이브러리)를 선호하는 경우 사용할 수 있다.<br><br>

### fetch()
```js
fetch('https://vue-http-demo-85e9e.firebaseio.com/surveys.json', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    name: this.enteredName,
    rating: this.chosenRating,
  }),
});
```

### Axios
```js
import axios from 'axios'; // at the start of your <script> tag, before you "export default ..."
...
axios.post('https://vue-http-demo-85e9e.firebaseio.com/surveys.json', {
  name: this.enteredName,
  rating: this.chosenRating,
});
```
#### Axios 장점
Axios를 사용하면 코드를 간결하게 할 수 있다.<br>
자동으로 `Content-Type` 헤더를 설정하고 본문 데이터를 JSON으로 자동 변환한다.<br><br>

#### Axios 단점
하지만 추가 패키지를 추가해야 하므로 궁극적으로 출하하는 웹 앱의 크기가 증가한다.

## Promise
fetch 함수는 프로미스를 반환한다.<br>
HTTP 요청을 전송할 때 몇 밀리초에서 몇 초까지 시간이 소요된다.<br>
JavaScript는 이전 코드의 결괏값이 도착할 때까지 코드 실행을 멈추고 기다리는 언어가 아니다.<br>
이것은 장점인데, 코드 실행이 멈춘다는 건 HTTP 요청이 내부에서 모두 완료될 때까지 기다려야 하므로 결국 웹 앱도 멈추는 문제가 있다.<br><br>

이것이 바로 프로미스의 개념이다.<br>
fetch는 데이터가 도착하면 이를 수신할 수 있는 객체를 반환하고<br>
그 후 데이터가 도착했을 때 코드를 설정 및 실행한다.<br><br>

`fetch()`는 프로미스를 반환하므로 `then()`, `catch()` 및 `async`/ `await` 을 사용할 수 있습니다.<br>
Axios의 경우 `Promise`도 반환한다는 점에서 동일합니다.
