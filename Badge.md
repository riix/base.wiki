### Badge & Sticker


![배지와 스티커](https://github.com/riix/base/raw/master/snapshot/badge.png)

#### HTML

##### Sticker

썸네일, 이미지등 특정 요소 상위에 플로팅되어 문자/숫자 추가 정보를 나타내는 요소

````html
<i class="sticker new"><em>신상품</em></i>
<i class="sticker hot"><em>인기상품</em></i>
<i class="sticker best"><em>베스트상품</em></i>
<i class="sticker md-choice"><em>MD추천</em></i>

<i class="sticker rank"><span>BEST <strong>1</strong></span></i>
<i class="sticker rank"><span>BEST <strong>2</strong></span></i>
<i class="sticker rank"><span>BEST <strong>3</strong></span></i>
...
````

##### Badge

인라인 위치에 문자열 추가 정보를 나타내는 요소

````html
<i class="badge new"><em>신상품</em></i>
<i class="badge hot"><em>인기상품</em></i>
<i class="badge best"><em>베스트상품</em></i>
<i class="badge md-choice"><em>MD추천</em></i>
````

##### Count 

인라인 위치에 수치 추가 정보를 나타내는 요소

````html
<span class="count"><em>1</em></span>


<!-- 버튼, 링크와 함께 쓰일 때 -->
<a href="javascript:;"><span>장바구니</span> <span class="count">1</span></a>
<a href="javascript:;" class="button large warning"><span>장바구니</span> <span class="count">1</span></a>

<button class="warning large">장바구니 <span class="count">100</span></button>
````


#### Var
```less
@sticker-z-index: @theme-z-index-sticker;
```

#### LESS CLASS
````less
// 스티커 설정
.set-sticker(@type: a) when (@type = a){
    position: absolute;
    top: 0;
    left: 0;
    z-index: @sticker-z-index;
    line-height: 1;
    text-align: left;  
    font-style: normal;
    color: #fff;
    width: 45px;
    height: 45px;
    background-position: left top;
    background-image: url("..");
    em {
        &:extend(.sr-only);
    }
}

// 배지 설정
.set-badge(@type: a) when (type = a){
    display: inline-block !important;
    line-height: 1;
    text-align: center;
    font-weight: normal;
    vertical-align: middle;
    vertical-align: baseline;
    white-space: nowrap;
    cursor: default;
    transition: opacity .2s;
    em {
        &:extend(.sr-only);
    }
    &:empty {
        display: none;
    }
    a & {
        cursor: pointer;
    }
    a:hover & {
        text-decoration: none;
    }
}

// count 설정
.set-count(@type:a) when (@type = a) {
    display: inline-block !important;
    line-height: 1;
    text-align: center;
    font-weight: bold;
    vertical-align: middle;
    padding: 3px 7px;
    font-size: 90%;
    text-align: center;
    color: #fff;
    background-color: @info;
    background: linear-gradient(to bottom,@info,@base-button-color-info);
    border: 1px solid @base-button-color-info;
    .set-border-radius(10px);
}
````

#### LESS

##### Sticker 
````less
.sticker {
    .set-badge(a);
    a & {
        opacity: .8;
    }
    a:hover & {
        opacity: 1;
    }
    &.new {
        background-color: @info;
        background: linear-gradient(to bottom,@info,@base-button-color-info);
        border: 1px solid @base-button-color-info;
    }
    &.hot {
        background-color: @warning;
        background: linear-gradient(to bottom,@warning,@base-button-color-warning);
        border: 1px solid @base-button-color-warning;
    }
    &.best {
        background-color: @danger;
        background: linear-gradient(to bottom,@danger,@base-button-color-danger);
        border: 1px solid @base-button-color-danger;
    }
    &.md-choice {
        background-color: @disabled;
        background: linear-gradient(to bottom,@disabled,@base-button-color-disabled);
        border: 1px solid @base-button-color-disabled;
    }
}
````

##### Badge
````less
.sticker {
    .set-sticker(a);
    &.new {
    	// 속성 지정
    }
    &.hot {
    	// 속성 지정
    }
    &.best {
    	// 속성 지정
    }
    &.md-choice {
    	// 속성 지정
    	..
    }
    &.rank {
    	// 속성 지정
    }
}
````
##### Count 
````less
.count {
    .set-count(a);
    button &, .button & {
        background: #fff;
        border: none;
        color: @theme-font-color;
    }
}
````

