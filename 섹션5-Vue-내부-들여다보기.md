# Vue 반응성 심층 분석
## Proxy란?
[공식 문서](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Proxy)<br>
모던 JavaScript에 내장된 생성자 함수로<br>
Proxy 객체를 사용하면 한 객체에 대한 기본 작업을 가로채고 재정의하는 프록시를 만들 수 있다.<br><br>
Proxy 객체를 사용하면 원래 Object 대신 사용할 수 있는 객체를 만들지만,<br>
이 객체의 속성 가져오기, 설정 및 정의와 같은 기본 객체 작업을 재정의할 수 있다.<br><br>

### 예제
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

### 출력 결과
![image](https://github.com/user-attachments/assets/f1a1b79d-9f9e-46b1-bd4e-1e3b9656e1a1)<br>
- 첫 번째 target은 래핑된 객체
- 두 번째 key는 message → 방금 새로운 값을 설정한 프로퍼티
- 세 번째 value는 설정한 값 Hello!!!!!