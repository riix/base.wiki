# BASE Frontend Framework

![logo](https://github.com/riix/base/blob/master/snapshot/logo.png)

## 소개

웹서비스 로직 비중이 점차 클라이언트로 이동함에 따라 
프론트엔드 자원은 점차 거대화되고 코드는 복잡해지고 있습니다.

많은 UI로직은 모듈화가 필수불가결한 현상에 이르렀지만
특히 자바스크립트는 태생적으로 모듈 시스템을 지원하지 않기에,

[EPASS C&I](http://epasscni.com) UI개발팀은 
이 한계를 극복하고자 자체 프레임워크를 개발하고 꾸준히 보강하고 있습니다.

대부분의 프로젝트에 적용될 수 있는 웹자원 환경을 신속히 구성하고
모든 디바이스에 대응할 수 있도록 하는 것이 제작 원칙입니다.

따라서 컴포넌트와 모듈 등 모든 자원들은 서로의 서비스에 영향을 주지 않도록 
느슨한 결합도를 유지하도록 설계되었습니다.

CSS 운용은 LESS 문법으로 작성하여 출판시 전처리기를 통해 컴파일합니다.
또한, 고객사 납품 후 수정 운영이 원할하도록한 장치도 포함되어 있습니다.

*업무효율을 위해 nodeJS 기반의 프론트엔드 개발툴을 사용하는 대신 
윈도우 애플리케이션을 통한 패키징으로 구성합니다.
(Bundle, Optimizing 효과는 동일합니다.)

## 개발 목표
* Full Features Frontend Framework
* 신속한 프론트엔드 개발 환경 설정
* 거대하고 복잡한 코드 애플리케이션화
* UI 로직 통합, 메모리 누수 방지를 고려한 쾌적한 사용자 브라우징 환경 제공
* 일정 품질 이상을 보장하는 기초 애플리케이션 내장
* 국내 산업용 웹사이트 환경과 사용자 UX를 고려한 고효율의 현실적 한국형 UI로 차별화
* 크로스브라우징 환경 보장
* 거의 모든 디바이스에 대한 대응
* 협업과 유지 보수를 고려한 읽기쉬운 자바스크립트 코딩에 대한 고민 (Maintanable Javascript)
* 꾸준한 버전 관리

## 브라우저 호환성(Cross-Browsing)
Microsoft Internet Explorer 9+, Modern Browsers (Chrome, FF, Opera, Safari)

## 원시 의존 자원

[jQuery](https://jquery.com/), [Modernizr](https://modernizr.com/), [Normalize](https://necolas.github.io/normalize.css/), [Fontium](https://fontium.koism.com/)

## 디렉토리 및 파일 구성

* [디렉토리 구성](%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC-%EA%B5%AC%EC%84%B1)
* [Javascript Files](Javascript-Files)
* [LESS Files](LESS-Files)
* [CSS Files](CSS-Files)
* [HTML Files (실물예제)](HTML-Files)

## 기능 구성

BASE 의 기능 조각은 Component 와 Module 로 나눠집니다.
각 기능은 HTML, LESS, Javascript 로 구성됩니다.

### Component
정적인 UI를 구성하는 웹요소를 편의상 `컴포넌트(Component)`로 칭합니다.
이 자원들은 Javascript의 의존성이 없거나 매우 낮습니다.

* [Badge](Badge) - 문자/숫자 추가 표시 정보 [미리보기](http://ui.epasscni.com/base/html_snippet/_badge.html)
* [Breadcrumb](Breadcrumb) - 사용자 브라우징 현재 위치 표기
* [Button](Button) - 버튼 요소 [미리보기](http://ui.epasscni.com/base/html_snippet/_button.html)
* [Comment](Comment) - 댓글 입력양식과 목록 [미리보기](http://ui.epasscni.com/base/html_snippet/_comment.html)
* [Divider](Divider) - 블록 엘리먼트 구획 나누기 [미리보기](http://ui.epasscni.com/base/html_snippet/_divider.html)
* [Form](Form) - 입력 양식 객체와 폼 [미리보기](http://ui.epasscni.com/base/html_snippet/_form.html)
* [Frame](Frame) - 안내문이나 주의사항 등을 표현하는 단 블록 요소 [미리보기](http://ui.epasscni.com/base/html_snippet/_frame.html)
* [Grid](Grid) - 단 나눔, 그리드 시스템 [미리보기](http://ui.epasscni.com/base/html_snippet/_grid.html)
* [Hover](Hover) - 마우스 오버 효과 [미리보기](http://ui.epasscni.com/base/html_snippet/_hover.html)
* [Icon](Icon) - 아이콘
* [Label](Label) - 레이블(라벨) [미리보기](http://ui.epasscni.com/base/html_snippet/_label.html)
* [Layout](Layout) - 레이아웃 정의
* [Media](Media) - 미디어 요소 [미리보기](http://ui.epasscni.com/base/html_snippet/_media.html)
* [Pagination](Pagination) - 페이징 요소 [미리보기](http://ui.epasscni.com/base/html_snippet/_pagination.html)
* [Progress](Progress) - 프로그레스 바 [미리보기](http://ui.epasscni.com/base/html_snippet/_progress.html)
* [Step](Step) - 단계 표시, 스텝 위자드 [미리보기](http://ui.epasscni.com/base/html_snippet/_step.html)
* [Tab](Tab) - 탭 [미리보기](http://ui.epasscni.com/base/html_snippet/_tab.html)
* [Table](Table) - 테이블
* [Text](Text) - 기본 텍스트 속성 정의 [미리보기](http://ui.epasscni.com/base/html_snippet/_text.html)
* [Thumbnail](Thumbnail) - 썸네일 [미리보기](http://ui.epasscni.com/base/html_snippet/_thumbnail.html)
* [Transition](Transition) - CSS 트랜지션 효과 [미리보기](http://ui.epasscni.com/base/html_snippet/_transition.html)

### Module
동적 UI를 구성하는 웹요소를 편의상 `모듈(Module)`로 칭합니다. 
이 자원들은 Javascript의 의존성이 높습니다.

#### Module 일반

* [Datepickr](Datepickr) - 날짜 선택 UI [미리보기](http://ui.epasscni.com/base/html_snippet/_datepickr.html)
* [fxSlidr](fxSlidr) - CSS3 애니메이션 슬라이더 [미리보기](http://ui.epasscni.com/base/html_snippet/_fxSlidr.html)
* [Modalr](Modalr) - 레이어 팝업 구현 [미리보기](http://ui.epasscni.com/base/html_snippet/_modal.html)
* [Inview](Inview) - Viewport Inview Revel 효과 [미리보기](http://ui.epasscni.com/base/html_snippet/_inview.html)
* [Parallax](Parallax) - 시차 스크롤 Parallax 효과 [미리보기](http://ui.epasscni.com/base/html_snippet/_parallax.html)
* [ProductViewr](ProductViewr) - 쇼핑몰 제품 이미지 보기 [미리보기](http://ui.epasscni.com/base/html_snippet/_productViewr.html)
* [Sticky](Sticky) - 플로팅 객체 스티키 기능 구현 [미리보기](http://ui.epasscni.com/base/html_snippet/_sticky.html)
* [TabSlidr](TabSlidr) - 다중 탭 슬라이더 [미리보기](http://ui.epasscni.com/base/html_snippet/_tabSlidr.html)
* [Tooltip](Tooltip) - 툴팁 구현 [미리보기](http://ui.epasscni.com/base/html_snippet/_tooltip.html)

#### 오픈 소스 Plug-In/API Helper

* [Map](Map) - DAUM Map API Helper, 지도 정보 표현 [미리보기](http://ui.epasscni.com/base/html_snippet/_map.html)
* [Notify](Notify) - Alertify Helper, 알림 툴팁/메시지 표현 [미리보기](http://ui.epasscni.com/base/html_snippet/_notify.html)

## 수정요구

* Datepickr 수정 max, min date 버그
* innerWrapper, content 고정 너비값 수정
* Datepickr 예제 추가
* Rating 기능
* Toggle Class
* Tab Toggle
* Lazy Load
* Combobox
* Mobile Tab Dropdown
* Mobile Navigation
* Collapsing Board
* All Check

## 작업내역

* 매뉴얼 초안 완성 - 2016-09-01