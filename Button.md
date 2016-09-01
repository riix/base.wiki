### Button

버튼 요소를 정의합니다.
정렬 옵션의 경우 section-button 으로 래핑하고 is-left, is-right 등으로 정렬 상태를 조정합니다.

#### Screenshot

![screenshot](http://github.com/riix/base/raw/master/snapshot/button.png)


#### HTML

 ```html
 <a href="javascript:;" class="button"><span>확인</span></a>
 <a href="javascript:;" class="button primary"><span>검색</span></a>
 <a href="javascript:;" class="button secondary"><span>검색</span></a>
 <a href="javascript:;" class="button info"><span>조회</span></a>
 <a href="javascript:;" class="button warning"><span>삭제</span></a>
 <a href="javascript:;" class="button danger"><span>탈퇴</span></a>
 <a href="javascript:;" class="button disabled"><span>처리 중</span></a>

<div class="section-button"><!-- section button, 가운데 정렬 -->
    <div class="wrap">
        <a href="javascript:;" class="button small"><span>확인</span></a>
        <a href="javascript:;" class="button small primary"><span>검색</span></a>
        <a href="javascript:;" class="button small secondary"><span>검색</span></a>
        <a href="javascript:;" class="button small info"><span>조회</span></a>
        <a href="javascript:;" class="button small warning"><span>삭제</span></a>
        <a href="javascript:;" class="button small danger"><span>탈퇴</span></a>
        <a href="javascript:;" class="button small disabled"><span>처리 중</span></a>
    </div>
</div><!-- // section button -->

<div class="section-button is-left"><!-- section button, 좌측 정렬 -->
    <div class="wrap">
        <a href="javascript:;" class="button small"><span>확인</span></a>
        <a href="javascript:;" class="button small primary"><span>검색</span></a>
        <a href="javascript:;" class="button small secondary"><span>검색</span></a>
        <a href="javascript:;" class="button small info"><span>조회</span></a>
        <a href="javascript:;" class="button small warning"><span>삭제</span></a>
        <a href="javascript:;" class="button small danger"><span>탈퇴</span></a>
        <a href="javascript:;" class="button small disabled"><span>처리 중</span></a>
    </div>
</div><!-- // section button -->

<div class="section-button is-right"><!-- section button, 우측 정렬 -->
    <div class="wrap">
        <a href="javascript:;" class="button small"><span>확인</span></a>
        <a href="javascript:;" class="button small primary"><span>검색</span></a>
        <a href="javascript:;" class="button small secondary"><span>검색</span></a>
        <a href="javascript:;" class="button small info"><span>조회</span></a>
        <a href="javascript:;" class="button small warning"><span>삭제</span></a>
        <a href="javascript:;" class="button small danger"><span>탈퇴</span></a>
        <a href="javascript:;" class="button small disabled"><span>처리 중</span></a>
    </div>
</div><!-- // section button -->

<div class="wrap">
    full
    <a href="javascript:;" class="button full"><span>확인</span></a>
</div>

<div class="section-button is-left is-group"><!-- section button, 좌측 정렬, group -->
  <div class="wrap">
    <a href="javascript:;" class="button small"><span>button 1</span></a>
    <a href="javascript:;" class="button small"><span>button 2</span></a>
    <a href="javascript:;" class="button small"><span>button 3</span></a>
  </div>
</div>

<div class="section-button is-right is-group"><!-- section button, 우측 정렬, group -->
  <div class="wrap">
    <a href="javascript:;" class="button small"><span>button 1</span></a>
    <a href="javascript:;" class="button small"><span>button 2</span></a>
    <a href="javascript:;" class="button small"><span>button 3</span></a>
  </div>
</div>

<div class="section-button is-right is-group is-linear"><!-- section button, 우측 정렬, group type2 -->
  <div class="wrap">
    <a href="javascript:;" class="button small"><span>button 1</span></a>
    <a href="javascript:;" class="button small"><span>button 2</span></a>
    <a href="javascript:;" class="button small"><span>button 3</span></a>
  </div>
</div>

<div class="section-button is-left is-group"><!-- section button, 좌측 정렬, group -->
  <div class="wrap">
    <div class="bundle">
      <a href="javascript:;" class="button small"><span>A 1</span></a>
      <a href="javascript:;" class="button small"><span>A 2</span></a>
      <a href="javascript:;" class="button small"><span>A 3</span></a>
    </div>
    <div class="bundle">
      <a href="javascript:;" class="button small"><span>B 1</span></a>
      <a href="javascript:;" class="button small"><span>B 2</span></a>
    </div>
  </div>
</div>

<div class="section-button is-right is-group"><!-- section button, 우측 정렬, group -->
  <div class="wrap">
    <div class="bundle">
      <a href="javascript:;" class="button small"><span>A 1</span></a>
      <a href="javascript:;" class="button small"><span>A 2</span></a>
      <a href="javascript:;" class="button small"><span>A 3</span></a>
    </div>
    <div class="bundle">
      <a href="javascript:;" class="button small"><span>B 1</span></a>
      <a href="javascript:;" class="button small"><span>B 2</span></a>
    </div>
  </div>
</div>

<div class="section-button is-left has-dropdown"><!-- section button, 좌측 정렬, dropdown -->
  <div class="wrap">
    <a href="javascript:;" id="drop" class="button small"><span>Links</span></a>
    <div class="list">
      <a href="http://www.google.com" target="_blank" class="button small"><span>Google</span></a>
      <a href="http://www.naver.com" target="_blank" class="button small"><span>Naver</span></a>
    </div>
  </div>
</div>

 ```
 #### Script
 ```script
 // independent script
(function($){

    var $document = $(document);

    $document.ready(function(){

    	$('#drop').on('click', function(e){
    		e.preventDefault();
    		var $this = $(this);

    		$this.parents('.has-dropdown').toggleClass('active');
    	});

    });

})(window.jQuery);
 ```

 #### Var
 ```less
 // button, overwrite
@theme-button-bgcolor                 : @base-button-bgcolor;
@theme-button-bgcolor-primary         : @primary;
@theme-button-bgcolor-secondary       : @secondary;
@theme-button-bgcolor-info            : @info;
@theme-button-bgcolor-warning         : @warning;
@theme-button-bgcolor-danger          : @danger;
@theme-button-bgcolor-disabled        : @disabled;
@theme-button-color                   : @base-button-color;
@theme-button-color-primary           : #fff;
@theme-button-color-secondary         : lighten(@secondary, 30%);
@theme-button-color-danger            : lighten(@danger, 30%);
@theme-button-color-info              : lighten(@info, 30%);
@theme-button-color-warning           : lighten(@warning, 30%);
@theme-button-color-disabled          : lighten(@disabled, 30%);
@theme-button-border-color                  : @base-button-border-color;
@theme-button-border-color-primary          : darken(@primary, 30%);
@theme-button-border-color-secondary        : darken(@secondary, 30%);
@theme-button-border-color-info             : darken(@info, 30%);
@theme-button-border-color-warning          : darken(@warning, 30%);
@theme-button-border-color-danger           : darken(@danger, 30%);
@theme-button-border-color-disabled         : darken(@disabled, 30%);
@theme-button-border-color-radius           : @theme-border-radius;
@theme-button-height                  : 30px;
@theme-button-height-small            : 30px;
@theme-button-height-large            : 30px;
@theme-button-height-xlarge           : 30px;
@theme-button-height-xxlarge          : 30px;
@theme-button-font-size               : @theme-font-size;
@theme-button-font-size-small         : 12px;
@theme-button-font-size-large         : @theme-font-size;
@theme-button-font-size-xlarge        : @theme-font-size + 2;
@theme-button-font-size-xxlarge       : @theme-font-size + 4;
 ```

 #### Class

 ```less
 .set-button(@type: a) when (@type = a){

    font-size: @theme-button-font-size;
    border-radius: @theme-button-border-color-radius;

    border: 1px solid #d7d7d7;
    background-color: #f3f3f3;

    line-height: normal;
    text-decoration: none;
    text-align: center;
    transition: all 0.2s;
    font-weight: normal;
    cursor: pointer;

    &:active,
    &:hover {
        text-decoration: none;
    }

    em {
        &:extend(.sr-only);
    }

    // not mobile mode
    & when (@theme-mode-mobile = false) {

        display: inline;
        display: inline-block;
        padding-left: 20px;
        padding-right: 20px;

        .small {
            font-size: @theme-button-font-size-small;
        }
        .large {
            font-size: @theme-button-font-size-large;
        }
        .xlarge {
            font-size: @theme-button-font-size-xlarge;
        }
        .xxlarge {
            display: block;
            font-size: @theme-button-font-size-xxlarge;
        }
    }

    // mobile mode
    & when (@theme-mode-mobile = true) {

        display: block;
        padding-left: 0;
        padding-right: 0;
        max-width: 100%;

        .small {
            font-size: @theme-button-font-size;
        }
        .large {
            font-size: @theme-button-font-size;
        }
        .xlarge {
            font-size: @theme-button-font-size-xlarge;
        }
        .xxlarge {
            font-size: @theme-button-font-size-xlarge;
        }
    }

    &.primary {
        .set-button-varient(@theme-button-color-primary, @theme-button-color-primary, @theme-button-border-color-primary);
    }
    &.secondary {
        .set-button-varient(@theme-button-color-secondary, @theme-button-color-secondary, @theme-button-border-color-secondary);
    }
    &.info {
        .set-button-varient(@theme-button-color-info, @theme-button-color-info, @theme-button-border-color-info);
    }
    &.warning {
        .set-button-varient(@theme-button-color-warning, @theme-button-color-warning, @theme-button-border-color-warning);
    }
    &.danger {
        .set-button-varient(@theme-button-color-danger, @theme-button-color-danger, @theme-button-border-color-danger);
    }
    &.disabled {
        .set-button-varient(@theme-button-color-disabled, @theme-button-color-disabled, @theme-button-border-color-disabled);
    }

}

// 버튼 버라이언트
.set-button-varient(@color; @background; @border) {
    &,
    &:link {
        color: @color;
        background-color: @background;
        border-color: @border;
    }
    &.active,
    &:active,
    &:focus,
    &:hover {
        color: darken(@color, 5%);
        background-color: lighten(@background, 8%);
        border-color: lighten(@border, 12%);
    }
}

// 버튼 높이
.set-button-height(@height) {
    min-height: 18px;
    height: @height;
    line-height: @height;
}

// 버튼 영역
.set-section-button(@type: a) when (@type = a){
    .clearfix();
    .button {
        margin-left: 5px;
        &:first-child {
            margin-left: 0;
        }
    }
    .wrap {
        text-align: center;
    }
    &.is-left {
        .button {
            margin-left: 5px;
            &:first-child {
                margin-left: 0;
            }
        }
        .wrap {
            text-align: left;
        }
    }
    &.is-right {
        .button {
            &,
            &:first-child {
                margin-left: 0;
                margin-right: 5px;
            }
            &:last-child {
                margin-right: 0;
            }
        }
        .wrap {
            text-align: right;
        }
    }
    // button group type1
    &.is-group {
        font-size: 0;
        .button {
            margin: 0 !important;
            border-radius: 0;
            &:first-child {
                border-radius: @button-border-color-radius 0 0 @button-border-color-radius;
            }
            &:last-child {
                border-radius: 0 @button-border-color-radius @button-border-color-radius 0;
            }
        }
        // button group bundle
        .bundle {
            display: inline-block;
            margin-left: 10px;
            &:first-child {
                margin-left: 0;
            }
        }
    }
    // button group type2
    &.is-linear {
        .button {
            border-left: 1px solid rgba(255, 255, 255, .2);
            &:first-child {
                border-left: 0;
            }
        }
    }
    // button dropdown
    &.has-dropdown {
        .wrap {
            position: relative;
        }
        .list {
            position: absolute;
            top: 40px;
            left: 0;
            width: auto;
            visibility: hidden;
            opacity: 0;
            height: 0;
            .transition(~'all .2s');
            ul {
                .reset();
                border: 1px solid #e0e0e0;
                border-radius: @button-border-color-radius;
                background-color: #fff;
                li {
                    width: @button-dropdwn-width;
                    border-top: 1px solid #e0e0e0;
                    &:first-child {
                        border-top: 0;
                    }
                }
                a {
                    display: block;
                    padding: 10px 15px;
                    text-align: center;
                }
            }
        }
        &.active {
            .list {
                height: auto;
                visibility: visible;
                opacity: 1;
            }
        }
    }
}
```

#### LESS
```less
.button, button {

    .set-button(a);

}

// 버튼 영역
.section-button {
    .set-section-button(a);
    margin-top: 20px;
    margin-bottom: 30px;
}
```
