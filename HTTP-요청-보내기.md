## HTTP 요청을 보내는 방법과 보내지 않는 방법
[Axios](https://www.npmjs.com/package/axios)와 fetch는 둘 다 내부에서 HTTP 요청을 보낸다.<br>
즉 페이지를 새로 고침 하지 않고 애플리케이션을 종료하지도 재시작하지도 않는다.<br>
Vue 애플리케이션은 계속 실행되고 HTTP 요청은 내부에서 백엔드로 전송된다.<br>