### Modalr

Overlay Layer Modal Popup 을 생성합니다.

#### Screenshot
![screenshot](data:image/png;base64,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)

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
