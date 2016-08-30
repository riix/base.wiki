### Notify

Overlay Layer Alert과 화면 아래쪽에 로그 메세지를 생성합니다.

#### Parameters

* name: 옵션 생성자 이름
* console: 콘솔 출력유무
* labels: 라벨 변형
* delay: play delay
* buttonReverse: 버튼 순서를 바꿈
* buttonFocus: 버튼 포커스 위치

#### HTML

```html
<a href="javascript:;" class="button small" id="confirm">컨펌</a>
```


#### Javascript

```javascript

$(function(){
	$("#confirm").on('click', function(e) {
	    e.preventDefault(); // 다른 이벤트가 없을때
	    $.notify.reset();
	    $.notify.confirm('삭제하시겠습니까?', function(e) {
	        if (e) {
	            $.notify.success('삭제완료');
	        } else {
	            $.notify.log('취소');
	        }
	    });
	});
});

```
