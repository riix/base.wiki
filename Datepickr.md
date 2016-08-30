### datapickr

달력에서 날짜를 선택하는 팝업입니다.

`.js-datepickr` 클래스를 삽입하면 datapicker를 호출 할 수 있습니다.
최대 10글자로 제한하며, 입력형식은  `yyy-mm-dd`으로 입력되지 않으면 오류메시지가 출력됩니다.

### Options

```javascript
shortDate: false, // yyyy-mm-dd 형식으로 출력. false일 경우, dd-mm-yyyy 형식으로 출력한다.
appendAfter: true // 클릭한 객체의 다음 요소로 삽입할 것인지 선택. false일 경우, datepicker는 하단에 생성된다.
```


### HTML


```html
<a href="#!" class="js-datepickr"><i class="icon"><em>날짜선택</em></i></a>
<input type="text" class="text" readonly="readonly" data-min="2016-08-20" data-max="2017-08-20" /> 
```

### Javascript

```javascript

```