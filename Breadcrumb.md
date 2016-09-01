### Breadcrumb

사용자가 브라우징하는 현재 페이지 위치 상태(Location)를 표기하는 요소 (일명 빵부스러기)

#### Screenshot

![capture](http://github.com/riix/base/raw/master/snapshot/breadcrumb.png)

#### HTML
```html
<div id="breadcrumb" class="breadcrumb"><!-- breadcrumb -->
    <div class="inner">
        <a href="javascript:;"><span>홈</span></a>
        <i>&gt;</i>
        <a href="javascript:;"><span>고객센터</span></a>
        <i>&gt;</i>
        <strong>상품Q&amp;A</strong>
    </div>
</div><!-- // breadcrumb -->
```

#### Var
```less
@breadcrumb-width         : @theme-wrap-width / 2;
@breadcrumb-color         : @theme-font-color;
@breadcrumb-color-lighten : lighten(@breadcrumb-color, 20%);
```

#### Class
```less
.set-breadcrumb(@type: a) when (@type = a){

    clear: both;
    margin: 0 auto;

    .inner {
        &:extend(.ellipsis);
        width: @breadcrumb-width;
        display: block;
        cursor: default;
        float: left;
        text-align: left;
    }

    strong, a {
        color: @breadcrumb-color;
        font-weight: normal;
    }

    i, a:hover {
        color: @breadcrumb-color-lighten;
        text-decoration: none;
        font-style: normal;
    }

}
```

#### LESS
````less
.breadcrumb {

    .set-breadcrumb(a);

    // 왼쪽 정렬
    .inner {
        float: left;
        text-align: left;
    }
}
````