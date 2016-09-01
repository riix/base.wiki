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

```
./app/_core.js
./app/_util.js
./app/_extension.js
./app/_onboot.js
./app/_ondomready.js
./app/_onload.js
./app/_onajaxload.js
./app/_onscroll.js
./app/_onresize.js
./app/_onclick.js
./app/_defer.js
./app/_bind.js
```

### module.js
```
./module/_alert.js
./module/_helper.notify.js
./module/_sticky.js
./module/_tooltip.js
./module/_modal.js
./module/_fxSlidr.js
./module/_tabSlidr.js
./module/_productViewr.js
./module/_datepickr.js
```

### plugin.js
```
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