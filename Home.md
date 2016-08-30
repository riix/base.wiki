# BASE Frontend Framework

## 소개

웹서비스 로직 비중이 점차 클라이언트로 이동함에 따라 프론트엔드 자원 코드가 점차 거대화되고 복잡해집니다.
많은 UI로직은 모듈화가 필수불가결한 현상에 이르렀으며 특히 자바스크립트는 모듈 시스템을 지원하지 않아 
이 한계를 극복하고자 [EPASS C&I](http://epasscni.com) UI개발팀은 자체 프레임워크를 개발하게 되었습니다.

컴포넌트와 모듈 등 모든 자원들은 서로의 서비스에 영향을 주지 않도록 느슨한 결합도를 유지해야합니다.

업무효율을 위해 nodeJS 기반의 프론트엔드 개발툴을 사용하는 대신 윈도우 애플리케이션을 통한 패키징으로 구성합니다.
(Bundle, Optimizing 효과는 동일합니다.)

CSS 구성은 LESS 로 기초작성하고 컴파일하여 출판합니다.

## 원시 의존 자원

[jQuery](https://jquery.com/), [Modernizr](https://modernizr.com/), [Normalize](https://necolas.github.io/normalize.css/), [Fontium](https://fontium.koism.com/)

## 기능 구성

### Component
정적인 UI를 구성하는 웹요소를 편의상 컴포넌트로 칭합니다. 
이 자원들은 Javascript의 의존성이 없거나 낮습니다.

### Module
동적 UI를 구성하는 웹요소를 편의상 모듈로 칭합니다. 
이 자원들은 Javascript의 의존성이 높습니다.

## 파일 및 폴더 구성

[파일 및 폴더 구성](https://github.com/riix/base/wiki/File) 문서를 참고해주세요.
