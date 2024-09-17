## 더 나은 개발 환경이 필요한 이유?
- 개발 웹 서버 사용
  - file:// 프로토콜이 아닌 https:// 프로토콜을 사용해야 한다.
    - 페이지를 제공하는 방식과 코드에서 사용할 수 있는 기능에 영향을 준다.
    - 사용자에게 보이는 최종 앱은 서버에서 호스팅 된다.
  - 개발 웹 서버는 컴퓨터에서 로컬로 실행되는 웹 서버로 당장 서버 비용을 지불할 필요가 없으며<br>
컴퓨터에서 모든 것을 로컬로 테스트할 수 있다.
- 개발자의 경험 개선
  - 자동 새로고침 가능
  - IDE(코드 편집기) 기능 제한적(자동 완성/힌트)
  - 복잡한 애플리케이션을 구축하기 제한적(코드 분할/ES 모듈과 같은 모던 JS 기능 사용)
<br><br>

## Vue CLI
[공식 문서](https://cli.vuejs.org/#getting-started)<br>
필수적이지는 않은 부가적인 도구<br>
Vue 개발팀이 관리하는 도구로 프로젝트 생성에 도움을 준다.<br>
<br>

### 어떻게 사용할까?
- Node.js 설치
  - Vue CLI가 내부적으로 Node.js를 사용하기 때문
  - 같이 설치되는 npm(노드 패키지 매니저) 사용
- `npm install -g @vue/cli` 명령어를 통한 전역 설치
- 프로젝트 생성할 장소에 Vue 앱 생성 `vue create 이름`
- 버전 선택 등 몇 가지 질문에 답변하면 설치 완료<br>
![image](https://github.com/user-attachments/assets/93bdcfe1-b419-4f21-a763-37c4fa703112)
- 사전 정의된 스크립트를 실행하는 `npm run server`(개발 서버 가동) 실행
<br>

### VS Code에 "Vetur" 확장 프로그램 추가하기
- Extensions > vetur(비터)
  - 꼭 설치해야 하는 확장자<br>IDE가 App.vue 파일을 인식뿐만 아니라 코드 완성과 같은 전반적인 개발에 도움을 준다. 
  - 설치 전 후 .vue 파일 변화<br>
![image](https://github.com/user-attachments/assets/fa4c2755-59d6-4b55-b2a8-5e46e083d07e)
<br>

## 설정 대안
Vue 생태계의 발전으로 Vue CLI와 Vetur를 대체할 만한 공식 대안이 생겼다.<br>
1. Vue CLI를 설치하고 사용하는 대신 `npm init vue`를 사용
2. Vetur 대신 [Volar](https://marketplace.visualstudio.com/items?itemName=johnsoncodehk.volar) 확장 프로그램을 사용



 