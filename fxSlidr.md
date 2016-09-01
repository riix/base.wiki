### fxSlidr

주로 메인, 서브메인 페이지의 Jumbotron 영역에 사용되는 슬라이더입니다.
CSS 애니메이션 기능이 포함되어 입체적인 효과가 표현됩니다.

### Options

```javascript
animEndEventNames: 'animationend webkitAnimationEnd oAnimationEnd MSAnimationEnd', //
css3animation: true, // css3animation 효과 적용 유무
autoPlay: true, // 자동실행
fx: 'random', // 슬라이더 전환 효과
prev: null, // 이전 버튼
next: null, // 다음 버튼
pager: null, // 페이저 셀렉터
pagerWizard: true, // ?
nav: null, // ?
hover: true, // 마우스 hover시 슬라이딩 stop
infinite: true, // 무한 슬라이딩
reverse: false,
mouse: true, // mouse event
mousewheel: false, // mousewheel event
imagesLoaded: false, // imagesLoaded 를 활용한 인디케이터 생성
width: '100%', // 슬라이더 너비
height: '100%', // 슬라이더 높이
fitWidthEl: ['.itemwrap', '.item'], // 고정 슬라이더 너비?
fitHeightEl: ['.itemwrap', '.item', '.bg'], // 고정 슬라이더 높이?
indicatorURL: $.indicatorURL, // preloader 이미지 위치
baseZindex: 10, // 기본 z-index값
delay: 3000, // 자동실행 지연시간
duration: 300, // animation 지속 시간
mode: null, // ?
onAfter: function() {}, // 슬라이더 생성 직후 실행되는 event
onResize: function(base) {}, // 리사이징 후 실행되는 event
onSlide: function(base) {}, // 슬라이딩 후 실행되는 event
kenBurns: true, // ken burns bg effect
typho: { // 슬라이더 내부 대상에 적용되는 효과
    el: '.typho', // 대상
    delay: 0, // 지연 시간
    duration: '.7s', // 지속 시간
    transformFrom: 'translate3d(0, 0, 0) scale(1, 1) rotate(0deg)', // transform 끝 효과
    transformTo: 'translate3d(-20px, 0, 0) scale(1, 1) rotate(0deg)' // transform 시작 효과
}
```


### HTML

```html
<div class="section-jumbotron"><!-- jumbotron -->
    <div class="slider-util"><!-- slider util -->
        <a href="javascript:;" class="nav prev"><i><em>이전 슬라이드</em></i></a>
        <a href="javascript:;" class="nav next"><i><em>다음 슬라이드</em></i></a>
        <div class="pager">
            <div class="inner">
                <a href="javascript:;"><i><span>1</span><em>번째 슬라이드</em></i></a>
            </div>
        </div>
    </div><!-- // slider util -->

    <div id="jumbotron" class="jumbotron fxSlidr fullwidth">
        <div class="itemwrap">
            <div class="item">
                <img src="../img/temp/jumbo_submain.png" alt="{{이미지설명}}" />
            </div>
            <div class="item">
                <img src="../img/temp/jumbo_submain.png" alt="{{이미지설명}}" />
            </div>
            <div class="item">
                <img src="../img/temp/jumbo_submain.png" alt="{{이미지설명}}" />
            </div>
        </div>
    </div>
</div><!-- // jumbotron -->
```

### Javascript

```javascript
$('#jumbotron').fxSlidr({
    // fx: 'fxSlide',
    // fx: 'fxCrossFade',
    // fx: _fxSliderFx,
    // fx: 'fxFall',
    // fx: 'fxStickIt',
    /// fx: 'fxCrossFade',
    // fx: 'fxCliffDiving',
    // fx: 'fxPushReveal',
    fx: 'fxFadeSlide',
    autoPlay: true,
    css3animation: true,
    prev: '.section-jumbotron a.prev',
    next: '.section-jumbotron a.next',
    pager: '.section-jumbotron .pager',
    height: 350,
    delay: 5000, //_delay,
    duration: 1000,
    onAfter: function() {},
    onResize: function(base) {},
    onSlide: function(base) {},
    kenBurns: false
});

```