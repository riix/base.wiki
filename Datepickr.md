### Datapickr

달력 UI를 통해 날짜를 선택하는 기능입니다.

`.js-datepickr` 클래스를 삽입하면 datapicker를 호출 할 수 있습니다.
최대 10글자로 제한하며, 입력형식은  `yyy-mm-dd`.
선택 오류시 안내 메시지가 출력됩니다.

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

### HTML (기간 선택)
data-target-end 와 data-target-start 로 시작날짜, 끝날짜 엘리먼트를 지정함
```html
<a href="#!" class="js-datepickr"><i class="icon"><em>날짜선택</em></i></a>
<input id="start" type="text" class="text" readonly="readonly" data-min="2016-09-02" data-max="2016-09-29" data-target-end="#end" /> ~ 
<a href="#!" class="js-datepickr"><i class="icon"><em>날짜선택</em></i></a>
<input id="end" type="text" class="text" readonly="readonly" data-min="2016-09-02" data-max="2016-09-29" data-target-start="#start" />
```