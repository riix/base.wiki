### Frame

안내문이나 주의사항 등을 표현하는 단 블록 요소.
주로 실선이나 배경색 등으로 표현됩니다.

#### HTML
```html
<div class="frame frame-a">
    <div class="holder">
        <p>
            BLACKPINK in your area. Been a bad girl I know I am. And I’m so hot I need a fan. I don’t want a boy I need a man. Click-Clack! Badda. bing badda booom!
        </p>
        <p>
            문을 박차면 모두 날 바라봄 굳이 애써 노력 안 해도 모든 남자들은 코피가 팡팡팡 팡팡 파라파라 팡팡팡 지금 날 위한 축배를 짠짠짠 Hands up! 내 손엔 bottle full o’ henny 네가 말로만 듣던 걔가 나야 Jennie 춤추는 불빛은 날 감싸고 도네 Black to the pink 어디서든 특별해 Oh yes 쳐다 보든 말든 I wanna dance Like 따라다라단딴 따라다라단딴 뚜두룹바우 좋아 이 분위기가 좋아 좋아 난 지금 네가 좋아 정말 반했어 오늘 밤 너와 춤추고 싶어 
        </p>
        <p>
            BOOMBAYAH YAH YAH YAH BOOMBAYAH YAH YAH YAH BOOMBAYAH YAH YAH YAH YAH BOOM BOOM BA BOOM BOOM BA 오빠 YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH 오빠 YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH YAH BOOM BOOM BA BOOMBAYAH 
        </p>
    </div>
</div>
```
#### Var
```less
@theme-line-height                    : @base-line-height;
```

#### Class
```less
.set-frame() {
    clear: both;
    position: relative;
    line-height: @theme-line-height;
    :first-child {
    	margin-top: 0px;
    }
    :last-child {
    	margin-bottom: 0px;
    }
    .holder {
    	padding: 20px;
    }
    .upper {
    	padding: 20px;
    	background-color: #efefef;
    	border-bottom: 1px #ddd solid;
    }
    .downer {
    	padding: 20px;
    }
}
```

#### LESS
```less
.frame {
    .set-frame();

    &.frame-a {
    	border: 1px #ddd solid;
    	background-color: #fff;
		box-shadow: 0px 1px 2px 0 rgba(0, 0, 0, 0.15);
    }
}
```