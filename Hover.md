### Hover

마우스 오버 효과를 정의합니다.
CSS를 통해 투명도나 스케일 등의 효과가 적용됩니다.

#### HTML
```html
<div class="hover opacity">
    hover opacity
</div>
<div class="hover scale">
    hover scale
</div>
```

##### Reveal

클래스 정의에 따라 mouse over시 cover에 애니메이션 효과를 줄 수 있습니다. 

* `fade-in` : opacity값 변화로 cover가 사라진다.
* `fade-out` : fade-in 반대효과
* `slide-left` : cover가 왼쪽으로 슬라이드 된다.
* `slide-up` : cover가 위로 슬라이드 된다.
* `slide-down` : cover가 아래로 슬라이드 된다.
* `rotate` : cover가 오른쪽 아래를 기준으로 rotate 된다.

```html
<div class="reveal fade-in">
    <img src=".." alt="" />
    <span class="cover"><!-- cover --></span>
</div>

<div class="reveal slide-left">
    <img src=".." alt="" />
    <span class="cover"><!-- cover --></span>
</div>

<div class="reveal rotate">
    <img src=".." alt="" />
    <span class="cover"><!-- cover --></span>
</div>
```


#### Class

```less
.set-hover-opacity(@opacity:0.7, @duration: .2s) {
    opacity: @opacity;
    transition: opacity @duration;
    &:hover {
        opacity: 1;
    }
}
.set-hover-scale(@scale:1.1, @duration: .2s) {
    .scale(1, 1);
    transition: transform @duration;
    -webkit-transition: -webkit-transform @duration;
    &:hover {
        .scale(@scale, @scale);
    }
}

.set-reveal(@effect: fadeIn) when (@effect = fadeIn) {
    .cover {
        //.animation-name(fadeOut);
        .opacity(1); 
    }
    &:hover .cover {
        //.animation-name(fadeIn); 
        .opacity(0);
    }
}
.set-reveal(@effect: fadeIn) when (@effect = fadeOut) {
    .cover {  
        .opacity(0);
    }
    &:hover .cover {
        .opacity(1); 
    }
}
.set-reveal(@effect: fadeIn) when (@effect = slide) {
    .cover {
        left: 0;
    }
    &:hover .cover {
        left: -100%;
    }
}
.set-reveal(@effect: fadeIn) when (@effect = slideUp) {
    .cover {
        top: 0;
    }
    &:hover .cover {
        top: -100%;
    }
}
.set-reveal(@effect: fadeIn) when (@effect = slideDown) {
    .cover {
        top: 0;
    }
    &:hover .cover {
        top: 100%;
    }
}
.set-reveal(@effect: fadeIn) when (@effect = rotate) {
    .set-border-radius(50%);
    .cover {
        .set-border-radius(50%);
        .rotate(0deg);
        .transform-origin(bottom right);
    }
    &:hover .cover {
        .rotate(110deg);
    }
}
```
##### Reveal

```less
.set-reveal(@effect: fadeIn) when (@effect = fadeIn) {
    .cover {
        //.animation-name(fadeOut);
        .opacity(1); 
    }
    &:hover .cover {
        //.animation-name(fadeIn); 
        .opacity(0);
    }
}
.set-reveal(@effect: fadeIn) when (@effect = fadeOut) {
    .cover {  
        .opacity(0);
    }
    &:hover .cover {
        .opacity(1); 
    }
}
.set-reveal(@effect: fadeIn) when (@effect = slide) {
    .cover {
        left: 0;
    }
    &:hover .cover {
        left: -100%;
    }
}
.set-reveal(@effect: fadeIn) when (@effect = slideUp) {
    .cover {
        top: 0;
    }
    &:hover .cover {
        top: -100%;
    }
}
.set-reveal(@effect: fadeIn) when (@effect = slideDown) {
    .cover {
        top: 0;
    }
    &:hover .cover {
        top: 100%;
    }
}
.set-reveal(@effect: fadeIn) when (@effect = rotate) {
    .set-border-radius(50%);
    .cover {
        .set-border-radius(50%);
        .rotate(0deg);
        .transform-origin(bottom right);
    }
    &:hover .cover {
        .rotate(110deg);
    }
}
```

#### LESS
```less
.hover {
    &.opacity {
        .set-hover-opacity(0.7, .2s);
    }
    &.scale {
        .set-hover-scale(1.1, .2s);
    }
}
```

##### Reveal
```less
.reveal {
    overflow: hidden;
    position: relative;
    display: inline-block;
    font-size: 0px;
    .cover {
        position: absolute;
        left: 0;
        top: 0;
        z-index: 2;
        width: 100%;
        height: 100%;
        background-position: center;
        // background-image: url(@base-image-noimage);
        background-image: url('..');
        background-color: rgba(190, 190, 190, 1);
        .transition-duration(.5s)
    };
    &.fade-in {
        .set-reveal(fadeIn);
    } 
    &.fade-out {
        .set-reveal(fadeOut);
    } 
    &.slide-left {
        .set-reveal(slide);
    }
    &.slide-up {
        .set-reveal(slideUp);
    }
    &.slide-down {
        .set-reveal(slideDown);
    }
    &.rotate {
        .set-reveal(rotate);
    }
}
```