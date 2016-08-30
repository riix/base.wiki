# BASE Frontend Framework

## 소개

웹서비스 로직 비중이 점차 클라이언트로 이동함에 따라 프론트엔드 자원 코드가 점차 거대화되고 복잡해집니다.
많은 UI로직은 모듈화가 필수불가결한 현상에 이르렀으며 특히 자바스크립트는 모듈 시스템을 지원하지 않아 
이 한계를 극복하고자 EPASS C&I UI개발팀은 자체 프레임워크를 개발하게 되었습니다.

컴포넌트와 모듈 등 모든 자원들은 서로의 서비스에 영향을 주지 않도록 느슨한 결합도를 유지해야합니다.

업무효율을 위해 nodeJS 기반의 프론트엔드 개발툴을 사용하는 대신 prepros 윈도우 애플리케이션을 통한 패키징으로 구성합니다.
(Bundle, Optimizing 효과는 동일합니다.)

## 구조

### 기능 구조

#### Component
정적인 UI를 구성하는 디자인 요소를 편의상 컴포넌트로 칭합니다. 이 자원들은 Javascipt 의 의존성이 없거나 낮습니다.

#### Module
동적 UI를 구성하는 디자인 요소를 편의상 모듈로 칭합니다. 이 자원들은 Javascipt 의 의존성이 높습니다.

### 폴더 및 파일 구조


```
base
├── css // 아래 자원들은 less에 의해 컴파일 되어 자동 생성됩니다. 설명은 less 에 연속합니다.
│   additional.css 
│   fontium.css 
│   normalize-4.1.1.custom.css 
│   plugin.css 
│   style.css
│
├── fonts // 글꼴 자원
│   fontium.eot
│   ...
│
├── html // html 웹문서
│   index.html
│   ...
│ 
├── html_snippet // 코드 재사용, 응용을 위한 샘플 코드
│   _fxSlidr.html
│   _modalr.html
│   _notify.html
│   ...
│
├── img // 이미지 자원
│   ├─ common // 매 페이지에 공통으로 쓰이는 이미지
│   ├─ component // 컴포넌트 이미지
│   ├─ custom // 개별 페이지에 쓰이는 이미지
│   ├─ module // 자바스크립트 의존 모듈에 쓰이는 이미지
│   ├─ temp // 임시 이미지
│   └─ thumb // 썸네일 이미지
│
├── js // 자바스크립트
│   ├─ app // 웹사이트 총괄 자원
│   ├─ lib // jQuery 등 주요 라이브러리
│   ├─ min // 압축, 모듈화 자원
│   ├─ module // 모듈
│   └─ plugin // 외부 플러그인
│   app.js // 웹사이트 통합 설정
│   core.js // 
│   module.js // 주요 모듈 통합 설정
│   plugin.js // 외부 플러그인 통합 설정
│
├── less
│   ├─ base // 웹사이트 기본
│   ├─ component // 컴포넌트
│   ├─ import // 설정, 클래스, 함수등 중요 임포트 자원
│   ├─ layout // 레이아웃 관련
│   ├─ module // 자바스크립트 의존 모듈
│   ├─ plugin // 외부 플러그인
│   └─ theme // 웹사이트 개별 테마, 자세한 설명은 테마편에서 연속합니다.
│   additional.less // 고객사 유지보수를 위한 편의 장치
│   fontium.less // 웹 아이콘 폰트, IE8 이상 지원
│   normalize-4.1.1.custom.less // css 노멀라이징
│   plugin.less // 외부 플러그인 스타일링
│   style.less // less 하위 폴더 통합 산출물
│
├── md // 안내을 위한 가이드 문서 (마크다운 포맷)
│   index.html // 본 문서
│   ...

```

### 