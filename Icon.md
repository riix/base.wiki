### Icon

[IR 기법](http://darum.daum.net/convention/css/css_ir)을 사용해 [시맨틱](https://ko.wikipedia.org/wiki/%EC%8B%9C%EB%A7%A8%ED%8B%B1_%EC%9B%B9) 정보를 유지하고 이미지 정보를 표현합니다.
경우에 따라 [fontium](https://fontium.koism.com/service/ "아이콘 폰트 사이트")(다양한 아이콘을 제공하는 폰트- IE8 이상 지원)를 사용합니다.

*Fontium 아이콘 조회 (https://fontium.koism.com/example/)

#### HTML
```html
<i class="icon require"><em>필수 입력</em></i> : 기본 아이콘
<i class="icon fonti em-asterisk"><em>필수 입력</em></i> : fonti 제공 아이콘
```

#### Class
```less
.set-icon-size(@x, @y, @retina: true) when (@retina = false) {
  width: @x;
  height: @y;
  background-size: @x @y;
}

.set-icon-size(@x, @y, @retina: true) when (@retina = true) {
  @width: @x / 2;
  @height: @y / 2;
  width: @width;
  height: @height;
  background-size: @width @height;
}

.set-icon(@x, @y, @file, @retina: false, @type: png) {
  .img(@file, @type);
  .set-icon-size(@x, @y, @retina);
}
```

#### LESS
```less
.icon {
    min-width: 18px;
    min-height: 18px; // 행 정렬 이슈로 최소 높이는 18px 로 제한합니다.
    display: inline-block;
    margin: 0;
    padding: 0;
    text-decoration: none;
    background-repeat: no-repeat;
    background-color: transparent;
    background-position: center center;
    line-height: 1;
    vertical-align: middle;
    -webkit-transition: opacity .2s;
    transition: opacity .2s;
    -webkit-backface-visibility: hidden;
    backface-visibility: hidden;
    em {
        &:extend(.sr-only);
    }
    &.has-hover {
        opacity: .9;
        a:hover & {
            opacity: 1;
        }
    }
    &.wedding {
    	.set-icon(20px, 20px, 'common/icon_wedding'); // 예시
    }
}

i {
    em {
        &:extend(.sr-only);
    }
}

i.require {
    &:extend(.icon);
    text-align: center;
    &::after {
        content: "*";
        font-style: normal;
        font-weight: bold;
        color: @theme-warning;
    }
}

```