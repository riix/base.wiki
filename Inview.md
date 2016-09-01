### Inview

페이지 스크롤 반응을 탐지하여 Inview 구역에 해당하는지 여부를 판단해 원하는 효과를 부여합니다.

`.js-inview` 를 가지고 있는 요소를 자동으로 찾아 스크롤 반응으로 조작할 수 있습니다.
요소가 화면에 보이면 `.in`클래스가 추가되고, 화면에서 지나가면 `.in`클래스가 삭제됩니다.
`data-delay` attribute를 주면, `transition-delay` css속성을 부여합니다.

#### HTML

```html
<div class="js-inview">..</div>
<div class="js-inview"  data-delay="1">..</div>
<div class="js-inview"  data-delay="2">..</div>
```

#### LESS

`/less/module/_parallax.less` 파일에 기본으로 `transition` 속성을 가지고 있습니다.

```less
.js-inview {
    .transition(~'all .3s');
    &.in {
    	.transition(~'all .3s');
    }
}
```