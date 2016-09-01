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

## 원시 의존 자원

[jQuery](https://jquery.com/), [Modernizr](https://modernizr.com/), [Normalize](https://necolas.github.io/normalize.css/), [Fontium](https://fontium.koism.com/)

## 기능 구성

BASE 의 기능 조각은 Component 와 Module 로 나눠집니다.
각 기능은 HTML, LESS, Javascript 로 구성됩니다.

### [Component](Component)
정적인 UI를 구성하는 웹요소를 편의상 [컴포넌트](Component)로 칭합니다.
이 자원들은 Javascript의 의존성이 없거나 매우 낮습니다.
 
### [Module](Module)
동적 UI를 구성하는 웹요소를 편의상 [모듈](Module)로 칭합니다. 
이 자원들은 Javascript의 의존성이 높습니다.

## 브라우저 호환성(Cross-Browsing)
Microsoft Internet Explorer 9+, Modern Browsers (Chrome, FF, Opera, Safari)

## 바로가기

* [디렉토리 구성](https://github.com/riix/base/wiki/%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC-%EA%B5%AC%EC%84%B1)
* [Javascript Files](Javascript-Files)
* [LESS Files](LESS-Files)
* [CSS Files](CSS-Files)
* [HTML Files](HTML-Files)