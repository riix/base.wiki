## TEXT

### Heading

#### HTML
```html
<h1 class="title">h1<small>small tag</small></h1>

<h1 class="title">h1</h1>
<h2 class="title">h2</h2>
<h3 class="title">h3</h3>
<h4 class="title">h4</h4>
<h5 class="title">h5</h5>
<h6 class="title">h6</h6>
```

#### Var
```less
// Headings
@theme-heading-font-family            : sans-serif;
@theme-heading-color                  : @base-heading-color;
@theme-h1-color                       : @base-heading-color;
@theme-h2-color                       : @base-heading-color;
@theme-h3-color                       : @base-heading-color;
@theme-h4-color                       : @base-heading-color;
@theme-h5-color                       : @base-heading-color;
@theme-h6-color                       : @base-heading-color;
@theme-h1-line-height                 : @base-heading-line-height;
@theme-h2-line-height                 : @base-heading-line-height;
@theme-h3-line-height                 : @base-heading-line-height;
@theme-h4-line-height                 : @base-heading-line-height;
@theme-h5-line-height                 : @base-heading-line-height;
@theme-h6-line-height                 : @base-heading-line-height;
@theme-h1-font-weight                 : @base-heading-font-weight;
@theme-h2-font-weight                 : @base-heading-font-weight;
@theme-h3-font-weight                 : @base-heading-font-weight;
@theme-h4-font-weight                 : @base-heading-font-weight;
@theme-h5-font-weight                 : @base-heading-font-weight;
@theme-h6-font-weight                 : @base-heading-font-weight;
@theme-h1-font-size                   : 32px;
@theme-h2-font-size                   : 26px;
@theme-h3-font-size                   : 22px;
@theme-h4-font-size                   : 18px;
@theme-h5-font-size                   : 16px;
@theme-h6-font-size                   : 14px;
```

#### CLASS
```less
.set-heading(@font-size: @theme-h1-font-size, @font-weight: @theme-h1-font-weight, @line-height: @theme-h1-line-height, @color: @theme-h1-color){
    font-size: @font-size;
    font-weight: @font-weight;
    line-height: @line-height;
    color: @color;
}
```

#### LESS
```less
h1, h2, h3, h4, h5, h6 {
    font-family: @theme-heading-font-family;
    .small,
    small {
        font-size: @theme-font-size-small;
        font-weight: @theme-font-weight;
    }
    &.title {
        margin: 0;
        padding: 0;
    }
}

h1.title {
    .set-heading(@theme-h1-font-size, @theme-h1-font-weight, @theme-h1-line-height, @theme-h1-color);
    margin: 25px 0 15px;
}
h2.title {
    .set-heading(@theme-h2-font-size, @theme-h2-font-weight, @theme-h2-line-height, @theme-h2-color);
    margin: 20px 0 10px;
}
h3.title {
    .set-heading(@theme-h3-font-size, @theme-h3-font-weight, @theme-h3-line-height, @theme-h3-color);
    margin: 15px 0 10px;
}
h4.title {
    .set-heading(@theme-h4-font-size, @theme-h4-font-weight, @theme-h4-line-height, @theme-h4-color);
    margin: 10px 0 10px;
}
h5.title {
    .set-heading(@theme-h5-font-size, @theme-h5-font-weight, @theme-h5-line-height, @theme-h5-color);
    margin: 10px 0 5px;
}
h6.title {
    .set-heading(@theme-h6-font-size, @theme-h6-font-weight, @theme-h6-line-height, @theme-h6-color);
    margin: 5px 0 5px;
}
```

### Anchor

#### HTML
```html
<a class="link" href="http://www.google.com" target="_blank">link</a>
<a class="tel" href="tel:01012345678">Tel</a>
```

#### Var
```less
@theme-link-color                     : @base-link-color;
@theme-link-hover-color               : @base-link-hover-color;
```

#### LESS
```less
a {
    color: @theme-link-color;
    text-decoration: none;
    background-color: transparent;
    -webkit-text-decoration-skip: objects;
    outline-width: 0;

    &:link { text-decoration: none; color: @theme-link-color; }
    &:visited { text-decoration: none; color: @theme-link-color; }
    &:hover { text-decoration: underline; color: @theme-link-hover-color; outline-width: 0; }
    &:active { text-decoration: none; color: @theme-link-hover-color; outline-width: 0; }
    &:hover .link { text-decoration: underline; }

    // 전화번호 링크
    &[href*="tel:"] {
        cursor: default;
        &:hover {
            text-decoration: none;
        }
        @media only screen and (min-width: @theme-breakpoint-md) {
            cursor: pointer;
            &:hover {
                text-decoration: underline;
            }
        }
    }
}
```


### 강조
#### HTML
```html
<!-- font color -->
<span class="primary">primary</span>
<span class="secondary">secondary</span>
<span class="info">info</span>
<span class="warning">warning</span>
<span class="danger">danger</span>

<!-- font size -->
<p class="primary large">primary large</p>
<p class="info small">info small</p>

<strong>strong</strong>
<em>em</em>
<small>small</small>

<!-- outline -->
<a href="#!" class="has-outline">has outline</a>
<div class="has-outline">
    <input type="text" class="text" />
</div>
```
#### Var
```less
// brand color
@theme-primary                        : @base-primary;
@theme-secondary                      : @base-secondary;
@theme-info                           : @base-info;
@theme-warning                        : @base-warning;
@theme-danger                         : @base-danger;

// Global Typography
@theme-font-size-small                : @base-font-size-small;
@theme-font-size-large                : @base-font-size-large;
---
@theme-font-weight-bold               : @base-font-weight-bold;
```
#### Class
```less
.set-focus-outline() {
    &:focus {
        outline: 3px solid #D7F07F;
    }
}
```
#### LESS
```less
div, span, strong, em, table, ul, p, small {
    &.primary { color: @theme-primary; }
    &.secondary { color: @theme-secondary; }
    &.warning { color: @theme-warning; }
    &.info { color: @theme-info; }
    &.danger { color: @theme-danger; }
    &.small {
        font-size: @theme-font-size-small;
    }
    &.large {
        font-size: @theme-font-size-large;
    }
}

.strong, b, strong {
    font-weight: @theme-font-weight-bold;
}
.em, em {
    font-style: normal;
}
.small, small {
    font-size: @theme-font-size-small;
}

// outline
a, input, button, textarea {
    &.has-outline {
        .set-focus-outline();
    }
}
.has-outline {
    a, input, button, textarea {
        .set-focus-outline();
    }
}
```
### Pipe / Request 

#### HTML 

```html
회사소개 <i class="pipe"><em>|</em></i> 이용약관
회사소개 <i class="pipe dot"><em>|</em></i> 이용약관

<i class="icon require"><em>필수입력</em></i>
```

#### LESS

```less
.set-pipe(@type: a) when (@type = a){
    display: inline-block;
    line-height: 1;
    width: 1px;
    height: @base-font-size;
    font-size: 100%;
    margin: 0 10px;
    vertical-align: middle;
    border-right: 1px solid #333;
}
.set-pipe(@type: a) when (@type = b){
    display: inline-block;
    line-height: 1;
    width: 1px;
    height: @base-font-size;
    margin: 0 10px;
    vertical-align: middle;
    border-right: 1px dotted #333;
}
```

#### CSS
```less
.pipe {
    .set-pipe(a);
    &.dot {
        .set-pipe(b);
    } 
    em {
        &:extend(.sr-only);
    }
}
```



### 필수입력(asterisk)

#### HTML
```html
<i class="icon require"><em>필수입력</em></i>
```

#### LESS *(/less/base/_icon.less)*

```less
i.require {
    &:extend(.icon);
    text-align: center;
    &::after {
        font-family: 'Fontium';
        content: "\e407";
        font-style: normal;
        color: @theme-warning;
        font-size: 6px;
        vertical-align: middle;
    }
}
```


### etc

#### HTML
```html
<p class="line-height">line-height: 1.4<br />line-height: 1.4</p>
<p class="line-height-reset">line-height: 1<br />line-height: 1</p>
<p class="line-height-large">line-height: 1.6<br />line-height: 1.6</p>

<p class="light">Text Light</p>
<p class="normal">Text Normal</p>
<p class="bold">Text Bold</p>
<p class="thin">Text Thin(extend.light)</p>
<p class="thick">Text Thick(extend.bold)</p>
<p class="strike">Text Strike</p>
<p class="underline">Text underline</p>

<p class="pre-line">Text Pre-line Text Pre-line Text Pre-line Text Pre-line Text Pre-line Text Pre-line Text Pre-line Text Pre-line Text Pre-line Text Pre-line Text Pre-line Text Pre-line </p>
<p class="pre">Text pre Text pre Text pre Text pre Text pre Text pre Text pre Text pre Text pre Text pre Text pre Text pre Text pre Text pre Text pre Text pre Text pre Text pre Text pre</p>
<p class="break-all">Text Break-all Text Break-all Text Break-all Text Break-all Text Break-all Text Break-all Text Break-all Text Break-all Text Break-all Text Break-all Text Break-all</p>
<p class="ellipsis">Text ellipsis Text ellipsis Text ellipsis Text ellipsis Text ellipsis Text ellipsis Text ellipsis Text ellipsis Text ellipsis Text ellipsis Text ellipsis Text ellipsis</p>
<p class="nowrap">Text nowrap Text nowrap Text nowrap Text nowrap Text nowrap Text nowrap Text nowrap Text nowrap Text nowrap Text nowrap Text nowrap Text nowrap Text nowrap Text nowrap</p>
```
#### Var
```less
// Global Typography
@theme-line-height                    : @base-line-height;
@theme-line-height-reset              : @base-line-height-reset;
@theme-line-height-large              : @base-line-height-large;
@theme-font-weight                    : @base-font-weight;
@theme-font-weight-light              : @base-font-weight-light;
@theme-font-weight-bold               : @base-font-weight-bold;
```

#### LESS
```less
.line-height { line-height: @theme-line-height; } // 1.4
.line-height-reset { line-height: @theme-line-height-reset; } // 1
.line-height-large { line-height: @theme-line-height-large; } // 1.6

.light { font-weight: @theme-font-weight-light; }
.normal { font-weight: @theme-font-weight; }
.bold { font-weight: @theme-font-weight-bold; }

.thin { &:extend(.light); }
.thick { &:extend(.bold); }

.strike {
    text-decoration: strike;
    color: #666;
}

.underline {
    text-decoration: underline;
}

.pre-line {
  white-space: pre-line;
  *white-space: pre;
  word-wrap: break-word;
}

.pre,
.break-all {
  white-space: pre-wrap; // CSS 2.1
  white-space: pre-line; // CSS 3.0
  white-space: -moz-pre-wrap; // Mozilla
  word-wrap: break-word; // IE 5+
}

.ellipsis {
    .set-ellipsis();
}

.nowrap {
    word-wrap: break-word;
    word-break: keep-all;
    white-space: nowrap;
}

.break-all { word-break: break-all; }
```
