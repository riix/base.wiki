### Modalr

Overlay Layer Modal Popup 을 생성합니다.

#### Screenshot
![screenshot](/riix/base/blob/master/snapshot/modalr.png)

#### Options

```
name: 'modalr', // component name
selectorAjaxContainer: '.inner-wrapper', // selector ajax load element's container
console: true, // active console
html: [
    '<div id="modal" class="md-modal"><div class="md-content">',
    '<h3 class="title"><a href="javascript:;">Modal Dialog</a></h3>',
    '<div id="modalInner" class="inner-wrapper popup"></div>',
    '<div class="section-buttons"></div>',
    '<a href="javascript:;" class="md-close close"><span class="icon"><em>닫기</em></span></a>',
    '</div>',
    '</div>'
],
title: 'Modal', // 제목
text: '<p>처리중입니다.</p>', // 내용
buttonSubmit: false, // 확인버튼 출력여부
buttonConfirm: false, // 컨펌버튼 출력여부
buttonCancel: false, // 취소버튼 출력여부
buttonClose: true, // 닫기버튼 출력여부
closeOnSubmit: true, // 확인 클릭 시 닫기
dragAndMove: true, // drag and move 기능
indicator: true, // indicator
labelSubmit: '확인', // 확인버튼 레이블
labelConfirm: '확인', // 컨펌버튼 레이블
labelCancel: '취소', // 취소버튼 레이블
labelClose: '닫기', // 닫기버튼 레이블
messageOnSubmit: '확인을 클릭하시면 저장됩니다.\n실행하시겠습니까?', // 실행전 메시지
onlyOnce: true, // 중복 실행 방지
overlay: true, // overlay 유무
overlayCloser: true, // overlayCloser 유무
perspective: false, // perspective 유무
print: false, // print 기능 유무
position: null, // 'left bottom'
size: null, // '200x500'
sizeMax: '980x600', // max width, max height
focusFormEl: true, // focus to form element
fx: 'fx-9', // effect
fullSize: false, // 전체화면
onInit: function(base) {
    // 생성시 실행
    common.log('init');
},
onComplete: function(base) { // 팝업 완료시 실행
    common.log('complete');
},
onSubmit: function(base) { // 확인 버튼 클릭시 실행
    common.log('submit');
},
onCancel: function(base) { // 취소 버튼 클릭시 실행
    common.log('cancel');
},
progress: true, // progress 동작 유무
initProgress: function() {}, // progress 생성
onProgress: function(base) { // progress 진행시 호출
    if (typeof Nanobar === 'function' && typeof base.progressObj == 'object') {
        base.progressObj.go(base.progress); // percent
    }
}
```

#### Javascript Way

```javascript
$(function(){
    $(document).on('click', '#html', function(e) {
        e.preventDefault();
        $.modal.html(e, {
            title: 'HTML팝업',
            text: '<input type="text" /><p>테스트</p><p>테스트</p><p>테스트</p>',
            buttonSubmit: true,
            buttonCancel: true,
            buttonClose: false,
            labelSubmit: '확인1',
            labelCancel: '취소2',
            closeOnSubmit: false,
            onSubmit: function(base) {
                console.log('submit');
            },
            onCancel: function(base) {
                console.log('cancel');
            }
        });
    });
});
```

### HTML Inline Way

```html
<a href="javascript:;"><span class="js-modal" title="테스트">테스트</span></a>
```
