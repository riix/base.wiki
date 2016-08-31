<!-- $theme: default -->

## productViewr

상품 이미지 thumbnail 영역입니다.

### Markup
#### viewer 영역
![이미지](/riix/base/blob/master/snapshot/productView_01.png "viewer 영역 설명")

```html
<div id="productViewr" class="viewr"><!-- productViewr -->
    <div class="middle">
        <ul id="middle" class="reset"></ul>
    </div>
    <div id="smallNav" class="nav-wrap">
        <a href="javascript:;" class="nav prev"><i class="icon"><em>이전 슬라이드</em></i></a>
        <a href="javascript:;" class="nav next"><i class="icon"><em>다음 슬라이드</em></i></a>
    </div>
    <div class="small">
        <ul id="small" class="tab"></ul>
    </div>
</div><!-- // productViewr -->
```

#### 레이어로 열리는 modal popup 영역
![이미지](../img/temp/@productView_02.png)

```html
<div id="modalLarge" class="viewr-modal"><!-- modalLarge -->
    <div class="wrap">
        <h4 class="subject"><i class="icon"><em>OTHER IMAGES</em></i></h4>
        <div class="nav">
            <ul id="largeNav" class="tab"></ul>
        </div>
        <div class="large">
            <div id="large"></div>
        </div>
        <a href="javascript:;" class="viewr-close"><i class="icon close"><em>닫기</em></i></a>
    </div>
</div><!-- // modalLarge -->
```

### Javascript Way

```javascript
$document.ready(function(){
    $('#productViewr').productViewr({
        json: $.json.productViewr, // json으로 아이템 삽입
        modal: '#modalLarge' // modal 영역 선택
    });
});
```

### JSON

```javascript
$.json.productViewr = {
    "items": [{
        "large": "../img/temp/detail_03.png",
        "middle": "../img/temp/detail_01.png",
        "small": "../img/temp/detail_02.png",
        "alt": "blah blah",
        "desc": "상품 사진 설명이 들어가는 부분 1"
    }, {
        "large": "../img/temp/detail_b03.png",
        "middle": "../img/temp/detail_b01.png",
        "small": "../img/temp/detail_b02.png",
        "alt": "blah blah",
        "desc": "상품 사진 설명이 들어가는 부분 2"
    }, {
        "large": "../img/temp/detail_03.png",
        "middle": "../img/temp/detail_01.png",
        "small": "../img/temp/detail_02.png",
        "alt": "blah blah",
        "desc": "상품 사진 설명이 들어가는 부분 3"
    }]
};
```


### Options

```javascript
json: null,	// json 으로 아이템 생성시 사용
imgsLoad: true,	// 이미지가 로딩 되었는지 체크(_onImagesLoaded 호출)
small: '#small', // thumbnail Navigation
middle: '#middle', // thumbnail 이미지 영역
large: '#large', // modal popup 이미지 영역
largeNav: '#largeNav', // Modal Popup Navigation
largeClose: '.viewr-close',	// Modal Popup 닫기
modal: '#modalLarge', // Modal Popup 영역
classActive: 'active', // 활성화된 item에 추가되는 ClassName
indicatorURL: _indicatorURL, // 이미지 로딩중 표시
smallPadder: 5,	// nav item의 간격 설정. 
 // (smallNav의 width를 계산한다.)
smallNav: '#smallNav', // smallNav 영역
onInit: null,	
onComplete: null,	
onFullsize: null	
```
