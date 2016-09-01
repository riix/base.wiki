### 실제 출판되어 게시되는 Javascript 파일 산출물
```
min/app.min.js - 웹사이트 애플리케이션, 모든 기능의 핵심을 담당.
min/module.min.js - 모듈 요소들의 집합체
min/plugin.min.js - 외부 오픈 소스 플러그인 집합체
```

*.min.js 는 이미 압축과 병합을 마친 출판용 산출물입니다. 
원시코드는 *.js 입니다.

이하 파일들은 압축, 병합 전 원시코드입니다.

### app.js

아래 장치들을 이용해 작성된 모든 웹자원들을 애플리케이션화 합니다.

```html
./app/_core.js // Core
./app/_util.js // 유틸리티
./app/_extension.js // jQuery Extenstion

./app/_onboot.js // 이벤트 형태별 변수 설정
./app/_ondomready.js
./app/_onload.js
./app/_onajaxload.js
./app/_onscroll.js
./app/_onresize.js
./app/_onclick.js
./app/_defer.js

./app/_bind.js // 설정된 이벤트 할당 처리
```

### module.js

BASE 의 부가 기능들을 담당하는 장치들입니다.
필요할 경우에만 선별하여 탑재합니다.

```html
./module/_alert.js // alertify
./module/_helper.notify.js // alertify helper
./module/_sticky.js // sticky
./module/_tooltip.js // tooltip
./module/_modal.js // layer popup
./module/_fxSlidr.js // css animation slider
./module/_tabSlidr.js // multi tab slider
./module/_productViewr.js // mall product image viewe
./module/_datepickr.js // datepicker ui
```

### plugin.js

오픈 소스 플러그인 탑재를 위한 장치들입니다.
필요할 경우에만 선별하여 탑재합니다.

```html
./plugin/imagesloaded.js
./plugin/alertify.custom-0.3.11.js
./plugin/jRespond.js
./plugin/jquery.backstretch.js
./plugin/bideo.js
./plugin/jquery.dotdotdot.js
./plugin/jquery.fittext.js
./plugin/jquery.bxslider.js
./plugin/jquery.rwdImageMaps.js
./plugin/modaal.js
./plugin/swipe.js
```