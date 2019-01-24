[이지스퍼블리싱 Vue.js 입문(저자 : 장기효)](http://www.easyspub.co.kr/20_Menu/BookView/A001/185/PUB)을 보고 스터디한 내용을 정리한 것입니다. 

# 04 상용 웹 앱을 개발하기 위한 필수 기술들 - 라우터 & HTTP 통신
## 04-1 뷰 라우터
### 라우팅이란?
   - 웹 페이지 간의 이동 방법
   - 싱글 페이지 애플리케이션(SPA, Single Page Application)에서 주로 사용
      - 페이지를 이동할 때마다 서버에 웹 페이지를 요청하여 새로 갱신하는 것이 아니라 미리 해당 페이지들을 받아 놓고 페이지 이동 시에 클라이언트의 라우팅을 이용하여 화면을 갱신하는 패턴을 적용한 어플리케이션
   - 리액트와 앵귤러도 라우팅 사용
   - 일반 HTML 파일들로도 라우팅 자바스크립트 라이브러리를 이용하여 라우팅 방식의 페이지 이동을 구현 가능
      - [router.js](https://github.com/tildeio/router.js/), [navigo.js](https://github.com/krasimir/navigo)
### 뷰 라우터
   - 뷰에서 라우팅 기능을 구현할 수 있도록 지원하는 공식 라이브러리
   - 뷰 라우터를 이용하여 뷰로 만든 페이지 간에 자유롭게 이동 가능
   - 태그와 기능
      - <router-link to="URL 값"> : 페이지 이동 태그. 화면에서는 <a> 태그로 표시되며 클릭하면 to에 지정한 URL로 이동
      - <router-view> : 페이지 표시 태그. 변경되는 URL에 따라 해당 컴포넌트를 뿌려주는 영역
### 네스티스 라우터(Nested Router)
   - 라우터로 페이지를 이동할 때 최소 2개 이상의 컴포넌트를 화면에 나타낼 수 있음
   - 최상위 컴포넌트에도 <router-view>가 있고, 하위 컴포넌트에도 <router-view>를 두고 URL에 따라 내용을 바꾸는 것
   - 컴포넌트 수가 적을 때는 유용하지만 한 번에 더 많은 컴포넌트를 표시하는 데는 한계가 있음. 네임드 뷰를 통해 해결.
### 네임드 뷰(Named View)
   - 특정 페이지로 이동했을 때 여러 개의 컴포넌트를 동시에 표시하는 라우팅 방식
   - 같은 레벨에서 여러 개의 컴포넌트를 한 번에 표시
## 04-2 뷰 HTTP 통신
### 웹 앱의 HTTP 통신 방법
   - 웹 앱에서 서버에 데이터를 요청하는 HTTP(HyperText Transfer Protocol) 통신은 필수 구현 기능
   - 제이쿼리(jQuery)의 ajax가 웹 앱 HTTP 통신의 대표적인 사례
   - .ajax는 서버에서 받아온 데이터를 표시할 때 화면 전체를 갱신하지 않고 화면 일부분만 변경할 수 있게 하는 자바 스크립트 기법
   - 리액트, 앵귤러 등에서도 활발하게 사용
### 뷰 리소스(resource)
   - 초기 코어 팀에서 공식적으로 권하는 라이브러리였으나 2016년 말에 공식적인 지원 중단 결정
   - [https://www.npmjs.com/package/vue-resource](https://www.npmjs.com/package/vue-resource)
### 액시오스(Axios)
   - 현재(2019.01) 뷰 커뮤니티에서 가장 많이 사용되는 HTTP 통신 라이브러리
   - Promise 기반의 API 형식이 다양하게 제공
      - Promise란 서버에 데이터를 요청하여 받아오는 동작과 같은 비동기 처리에 유용한 자바스크립트 객체
      - 자바스크립트는 단일 스레드(thread)로 코드를 처리하기 때문에, 데이터를 요청하고 받아올 때까지 기다렸다가 화면에 나타내는 로직을 실행해야 할 때 주로 Promise를 활용
      - 데이터를 받아왔을 때 Promise로 데이터를 화면에 표시하거나 연산을 수행하는 등 특정 로직을 수행
   - [https://github.com/axios/axios](https://github.com/axios/axios)
   - API 유형과 처리 결과
      - axios.get('URL 주소').then().catch() : 해당 URL 주소에 대해 HTTP GET 요청을 보냄. 서버에서 보낸 데이터를 정상적으로 받아오면 then() 안에 정의한 로직이 실행되고, 데이터를 받아올 때 오류가 발생하면 catch()에 정의한 로직이 수행.
      - axios.post('URL 주소').then().catch() : 해당 URL 주소에 대해 HTTP POST 요청을 보냄.
      - axios({ 옵션 설정 }) : HTTP 요청에 대해 자세한 속성들을 직접 정의하여 보낼 수 있음. 데이터 요청을 보낼 URL, HTTP 요청 방식, 보내는 데이터 유형, 기타 등등
   - 액시오스의 response 객체는 data 속성이 일반 문자열이 아니라 객체 형태이므로, JSON.parse()로 객체 변환이 필요 없음.