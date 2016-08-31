### Media


#### Alignment

이미지와 텍스트의 정렬에 사용합니다.
![이미지](/riix/base/blob/master/snapshot/media.png )

##### HTML

이미지의 위치에 따라 `.image`의 마크업 위치도 변경합니다.
`.vtop | .vmiddle | .vbottom` class로 수직정렬을 지정할 수 있습니다.

```html
<div class="alignment"><!-- alignment -->
    <div class="image left">
        <img src=".." alt="" />
    </div>
    <div class="body">
        <h4 class="head">Title</h4>
        <div class="description">
             ...이미지가 왼쪽에 위치합니다..
        </div>
    </div>
</div><!-- //alignment -->

<div class="alignmen vbottom"><!-- alignment -->
    <div class="body">
        <h4 class="head">Title</h4>
        <div class="description">
             ...이미지가 오른쪽에 위치합니다...
        </div>
    </div>
    <div class="image right">
        <img src=".." alt="" />
    </div>
</div><!-- //alignment -->
```

##### CLASS
```less
.set-alignment(@type:a) when (@type = a) {
    overflow: hidden;
    zoom: 1;
    margin: 10px 0;
    .image, .head, .body {
        display: table-cell;
        vertical-align: top;
        word-wrap:break-word;
    }
    &:after {
        display: block;
        content: " ";
        height: 0;
        clear: both;
    }
    .image {
        img {
            max-width: initial;
        }
    }
}

```

##### LESS
```less
.alignment {
    .set-alignment(a);
    .head {
        display: block;
        margin: 0 0 10px;
        font-weight: bold;
    }
    .body {
        overflow: hidden;
        zoom: 1;
        word-break: break-all;
        margin: 0 0 10px;
    }
    .left {
        padding-right: @theme-grid-gutter;
    }
    .right {
        padding-left: @theme-grid-gutter;
    }
    &.vtop * {
        vertical-align: top;
    }
    &.vmiddle * {
        vertical-align: middle;
    }
    &.vbottom * {
        vertical-align: bottom;
    }
}
```

