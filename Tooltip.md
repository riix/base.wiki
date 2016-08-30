<!-- $theme: default -->

### Tooltip

anchor 객체의 title 속성을 활용해 툴팁을 구현합니다.

#### Parameters

a.js-tooltip 에 핸들러가 적용되며 
a.js-tooltip.has-click 의 경우 클릭해야 반응합니다.

#### Code

```javascript

// mouseleave
$document.on('mouseleave', '.js-tooltip:not(".has-click")', _handlerOff);

// hover
$document.on('mouseover', '.js-tooltip:not(".has-click")', _handlerOn); // set handler

// click
$document.on('click', '.js-tooltip.has-click', _handlerToggle); // set handler click


```

### Options

```javascript
var _setting = {
  name: 'tooltip', // 옵션 생성자 이름
  console: false, // 콘솔 출력유무
  html: [ // 생성 html 코드
    '<div id="tooltip" class="md-tooltip"><div class="md-content">',
    '<h3 class="title">Modal Dialog</h3>',
    '<div id="tooltipInner" class="inner-wrapper"></div>',
    '<a href="javascript:;" class="md-close close"><span class="icon"><em>닫기</em></span></a>',
    '</div>',
    '</div>'
  ],
  className: null, // 추가될 class 이름
  fx: 'fx-10', // fx 효과
  title: null, // 제목
  text: null, // 내용
  size: null, // 출력 크기, '200x500' 형태
  split: false, // split for title
  overlay: false, // overlay 배경 적용 유무
  absolute: false, // position absolute
  labelSubmit: null, // 버튼 생성
  onSubmit: null, // 버튼 클릭시 실행 함수
  onInit: function(base) { // 툴팁 생성시 실행 함수
    // 생성시 실행
    common.log('init');
  }
};
```

### Options - Inline

커스텀 데이터 속성을 활용해 인라인 형태로도 옵션을 설정할 수 있습니다.
기본 형태보다 우선합니다.

```html
<a href="javascript:;" title="툴팁 설명" data-fx="fx-9" data-title="툴팁 제목"><i><em>도움말</em></i></a>
```