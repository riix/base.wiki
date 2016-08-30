### Transition

정적인 요소에 애니메이션 효과를 주려면 `.anime(.6s);` 과 같이 선언 해야 합니다.
움직이고자 하는 객체에 클래스를 추가하여 애니메이션 효과를 선택 할 수 있습니다.

1. fade : opacity 조정
2. flip : 상하, 좌우로 뒤집히는 효과
3. scale : object가 1.1배 정도 커졌다 작아짐
4. slide : 상, 하, 좌, 우 로 슬라이드
5. bounce : 위아래로 흔들림
6. tada : 좌우로 흔들림
7. shake : 좌우로 흔들림 (bounce와 비슷)
8. jiggle : 좌우로 당겼다 놓음
9. in/out : 객체가 나타나거나 없어진다. 


#### HTML

##### Fade

```html
<img class="fade in" src=".." alt="" />
<img class="fade out" src=".." alt="" />
<img class="fade in left" src=".." alt="" />
<img class="fade in right" src=".." alt="" />
<img class="fade in up" src=".." alt="" />
<img class="fade in down" src=".." alt="" />
```

##### Flip
1. horizontal : 수직으로 뒤집힘
2. vertical : 수평으로 뒤집힘
3. flip-wrap : 마우스 오버시 앞면과 뒷면을 뒤집는 효과를 줌

```html
<img class="flip horizontal in" src=".." alt="" />
<img class="flip vertical in" src=".." alt="" />
<img class="flip horizontal out" src=".." alt="" />
<img class="flip vertical out" src=".." alt="" />

<div class="flip-wrap">
<div class="inner">
    <span class="front">
        <img src=".." alt="" />
    </span>
    <span class="back">
        <img src=".." alt="" />
    </span>
</div>
</div>
```

##### Scale

```html
<img class="scale in" src=".." alt="" />
<img class="scale out" src=".." alt="" />

<span class="scale big">
    <img src=".." alt="" />
</span>
```


##### Slide

slide 방향을 class로 지정합니다.

```html
<span class="mask">
	<img class="slide hover left" src=".." alt="" /> 
</span>
<span class="mask">
	<img class="slide hover right" src=".." alt="" /> 
</span>
<span class="mask">
	<img class="slide hover up" src=".." alt="" /> 
</span>
<span class="mask">
	<img class="slide hover down" src=".." alt="" /> 
</span>
```

##### Bounce

```html
<img class="bounce" src=".." alt="" />
```

##### Tada

```html
<img class="tada" src=".." alt="" />
```

##### Shake

```html
<img class="shake" src=".." alt="" />
```

##### Jiggle

```html
<img class="jiggle" src=".." alt="" />
```


#### LESS(_transition.less )

각 애니메이션을 `@keyframe`으로 정의, `.animation-name`으로 호출합니다.

```less
.fade {
    .anime(.6s);
    &.in {
        &.left {
            .animation-name(fadeInLeft);
        }
        &.right {
            .animation-name(fadeInRight);
        }
        &.up {
            .animation-name(fadeInUp);
        }
        &.down {
            .animation-name(fadeInDown);
        }
    }
    &.out {
        .animation-name(fadeOut);
        &.left {
            .animation-name(fadeOutLeft);
        }
        &.right {
            .animation-name(fadeOutRight);
        }
        &.up {
            .animation-name(fadeOutUp);
        }
        &.down {
            .animation-name(fadeOutDown);
        }
    }
}


.flip {
    position: absolute;
    .anime(.3s);
    &.in {
        .animation-name(hflipIn);
    }
    &.out {
        .animation-name(hflipOut);
    }
    &.vertical {
        position: relative;
        &.in {
            .animation-name(vflipIn);
        }
        &.out {
            .animation-name(vflipOut);
        }
    }
}

.scale {
    overflow: hidden;
    display: inline-block;
    .anime(.6s);
    &.in {
        .animation-name(scaleIn);
    }
    &.out {
        .animation-name(scaleOut);
    }
    &.big:hover img {
        .anime(.6s);
        .animation-name(scaleBig);
    }
}

.slide {
    position: absolute;
    .anime(.6s);
    &.left {
        .animation-name(slideLeft);
    }
    &.right {
        .animation-name(slideRight);
    }
    &.up {
        .animation-name(slideUp);
    }
    &.down {
        .animation-name(slideDown);
    }
    &.hover:hover {
        &.left {
            .animation-name(slideOutLeft);
        }
        &.right {
            .animation-name(slideOutRight);
        }
        &.up {
            .animation-name(slideOutUp);
        }
        &.down {
            .animation-name(slideOutDown);
        }
    }
}

.tada {
    .anime(.75s);
    .animation-name(tada);
}

.shake {
    .anime(.75s);
    .animation-name(shake);
}

.jiggle {
    .anime(.75s);
    .animation-name(jiggle);
}

.bounce {
    .anime(.75s);
    .animation-name(bounce);
}
```