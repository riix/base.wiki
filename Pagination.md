### Pagination

게시판 등에 쓰이는 페이징 요소
화살표 이미지는 `@theme-pagination-image` 이미지 하나로 sprites 기법을 활용합니다.
`.small` 클래스 추가시 페이지네이션의 사이즈가 50% 줄어들고, 이미지로 처리된 화살표는 `fontium`웹아이콘 폰트로 전환됩니다.

#### HTML

```html
<div class="section-pagination" aria-label="Pagination"><!-- section pagination -->
    <h4 class="sr-only">목록 페이징</h4>
    <div class="wrap"><!-- 개발 시 wrap 이하 모듈 시작 -->
        <a href="javascript:;" class="nav first"><i><em>첫 페이지</em></i></a>
        <a href="javascript:;" class="nav prev"><i><em>이전 페이지</em></i></a>
        <a href="javascript:;" class="num"><span>1</span></a>
        <a href="javascript:;" class="num"><span>2</span></a>
        <strong><em>현재 페이지 -</em><span>3</span></strong>
        <a href="javascript:;" class="num"><span>4</span></a>
        <a href="javascript:;" class="num"><span>5</span></a>
        <a href="javascript:;" class="nav next"><i><em>다음 페이지</em></i></a>
        <a href="javascript:;" class="nav last"><i><em>마지막 페이지</em></i></a>
    </div>
</div><!-- // section pagination -->
```

#### Var
```less
@theme-pagination-width:          30px;
@theme-pagination-height:         30px;
@theme-pagination-bgcolor:        #fff;
@theme-pagination-bgcolor-in:     @primary;
@theme-pagination-border:         #d0d0d0;
@theme-pagination-color:          #555;
@theme-pagination-image:          "data:image/png;base64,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";
```

#### Class
```less
.set-pagination {

    line-height: @theme-line-height-reset;

    .wrap {
        clear: both;
        position: relative;
        text-align: center;
        cursor: default;
    }

    a,
    strong {
        display: inline-block;
        vertical-align: middle;
        transition: all .2s;
        text-align: center;
        margin: 0;
        margin-left: -1px;
        font-size: @theme-font-size;
    }

    em {
        &:extend(.sr-only);
    }

    a {

        &:hover {
            text-decoration: none;
        }

        &.nav {

            i {
                display: inline-block;
                overflow: hidden;
                vertical-align: top;
                background-image: url(@theme-pagination-image);
            }

            &.first i {
                background-position: left top;
            }
            &.prev i {
                background-position: left -@theme-pagination-height;
            }
            &.next i {
                background-position: left -@theme-pagination-height*2;
            }
            &.last i {
                background-position: left -@theme-pagination-height*3;
            }
            &.first:hover i {
                background-position: right top;
            }
            &.prev:hover i {
                background-position: right -@theme-pagination-height;
            }
            &.next:hover i {
                background-position: right -@theme-pagination-height*2;
            }
            &.last:hover i {
                background-position: right -@theme-pagination-height*3;
            }
        }

    }
}
```

#### LESS
```less
.section-pagination {
    .set-pagination();
}
```