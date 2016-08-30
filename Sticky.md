### Sticky

Floating 되어 특정 개체 위치를 따라다니는 기능을 합니다.
상/하단 모두 탐지할 수 있습니다.
container, footer 등의 최고, 최저 높이를 설정할 수 있습니다.

#### Parameters

* always: 항상 탐지 대상 객체의 위치를 측정하고 계산할지 설정, Bool 값
* startEl: 상단 탐지 대상
* endEl: 하단 탐지 대상
* position: 상단 0, 중단, 하단 일때 변하는 position 속성
* marginY: 상단, 중단, 하단일때 적용되는 y축 마진 값 설정

#### HTML

skyscraper는 /html/_skyscraper.html 파일에 마크업 합니다.
```html
<div id="skyscraper"></div><!-- // skyscraper -->
```

#### Javascript

```javascript

_sticky($('#skyscraper'), {
    always: true, // 항상 탐지 대상 객체의 위치를 측정하고 계산할지 설정, Bool 값
    startEl: $startEl, // 상단 탐지 대상
    endEl: $('#footer'), // 하단 탐지 대상
    position: ['absolute', 'fixed', 'absolute'], // 상단 0, 중단, 하단 일때 변하는 position 속성
    marginY: [0, 130, 0] // 상단, 중단, 하단일때 적용되는 y축 마진 값 설정
});

```
