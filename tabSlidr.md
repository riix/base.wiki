### tabSlidr

UI 구성상 탭이 여러개 존재하는 슬라이더 (다중 슬라이더) 구현 시 
메모리 관리 이슈가 적도록 최적화 한 컴포넌트

#### Options

```javascript
json: null, // json 으로 아이템 생성시 사용
formatter: function($item, _idx) {}, // json 호출후 html 포맷팅
indicatorURL: _indicatorURL,
navNext: '.next', // 다음 버튼
navPrev: '.prev', // 이전 버튼
tabEl: '.slidr-header', // 탭 셀렉터 
counter: '.slidr-counter', // 카운터 셀렉터
pager: '.slidr-pager', // 페이저 셀렉터
wrapEl: '.itemwrap', // 래퍼 셀렉터
visibleLength: 5, // 노출 갯수
slideLength: 0, // 한 번에 이동하는 아이템 갯수, 0일대 visibleLength 값
tabsTop: 0, // 탭 y축 위치
delay: 3500, // auto play delay
duration: 600, // animation duration
autoPlay: false, // 자동 실행
tabDelay: 0, // 탭 지연
tabsSemantic: true, // boolean 값에 따라 탭에 'text' : 'icon' 적용
imagesLoaded: true, // imagesLoaded 를 활용한 인디케이터 생성
pauseOnHover: true, // 마우스 오버시 일시 정지
randomActive: true, // 탭 활성화 랜덤 적용
tabsPosition: 'left', // 탭 정렬 기준
sliderHeight: 'auto', // 슬라이더 높이
onInit: null, // 최초 생성 시 실행되는 콜백
onComplete: null, // 생성 완료시 실행되는 콜백
onActiveTab: null, // 탭 활성화시 실행
onSlideStart: null, // 슬라이드 시작시
onSlideEnd: function(base) {}, // 슬라이드 완료시
resizable: false, // 일시정지 대응, 보강 필요
infinite: true, // 무한 슬라이딩, 보강 필요
stopWhenShortage: true, // 노출 개수 보다 적을때 멈춤, 보강 필요
vertical: false // 세로 모드, 보강 필요

```

#### HTML

```html
<div id="tabSlidrA" class="tabslidr" style="margin-top: 30px;">
    <a href="#!" id="tabSlidrPrevA" class="slidr-nav prev"><i class="fonti um-chevron-circle-left"><em>이전</em></i></a>
    <a href="#!" id="tabSlidrNextA" class="slidr-nav next"><i class="fonti um-chevron-circle-right"><em>다음</em></i></a>
    <div id="tabSlidrPagerA" class="slidr-pager" style="top: 200px;"></div>
    <div id="tabSlidrCounterA" class="slidr-counter"></div>
</div>
```

#### Javascript

```javascript
$('#tabSlidrA').tabSlidr({
    json: $.json.slider,
    formatter: function($item, _idx) {
        var _target = ($item.target !== undefined) ? $item.target : '_self';
        var _html = [
            '<li class="item">',
            '<div class="module">',
            '<img src="' + $item.thumb + '" alt="' + $item.alt + '">',
            '<p>',
            '<a href="' + $item.src + '" class="subject" target="' + $item.target + '"><span>' + $item.subject + '</span></a>',
            '</p>',
            '</div>',
            '</li>'
        ];
        _html = _html.join('');
        return _html;
    },
    pager: '#tabSlidrPagerA',
    prev: '#tabSlidrPrevA',
    next: '#tabSlidrNextA',
    counter: '#tabSlidrCounterA',
    visibleLength: 4,
    sliderHeight: '220px'
});
```

#### JSON
```javascript
$.json = [];
$.json.slider = {
    "group": [{
        "subject": "Tab A",
        "link": "javascript:;",
        "items": [{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 1-1",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 1-2",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 1-3",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 1-4",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 1-5",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 1-6",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 1-7",
            "alt": "2",
            "src": "3",
            "target": "_self"
        }]
    }, {
        "subject": "Tab B",
        "link": "javascript:;",
        "items": [{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 2-1",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 2-2",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 2-3",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 2-4",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 2-5",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 2-6",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 2-7",
            "alt": "2",
            "src": "3",
            "target": "_self"
        }]
    }, {
        "subject": "Tab C",
        "link": "javascript:;",
        "items": [{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 3-1",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 3-2",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 3-3",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 3-4",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 3-5",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 3-6",
            "alt": "2",
            "src": "3",
            "target": "_self"
        },{
            "thumb": "../img/thumb/thumb_200x160.png",
            "subject": "test 3-7",
            "alt": "2",
            "src": "3",
            "target": "_self"
        }]
    }]
};
```