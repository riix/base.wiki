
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