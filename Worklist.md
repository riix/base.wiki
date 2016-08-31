<!-- $theme: default -->

### Worklist

프로젝트 진행 시 worklist를 작성할 때 사용합니다. 

`/js/module/min/epass.worklist-0.1.min.js` : 추가된 파일의 정보를 ajax 배열로 선언합니다.

`/js/module/epass.worklist-0.1.js` : ajax data 로딩, html구조를 생성합니다.

```javascript
$.json.pc = {
    "name": null,
    "src": null,
    "child": [{
        "code": "MAIN",
        "name": "메인",
        "src": "index.html",
        "percent": 100, // 작업 진행률
        "day": 10 // 페이지 작업시 걸린 날수
    },{
        "code": "a00",
        "name": "depth1",
        "src": "",
        "percent": null,
        "day": 0,
        "child":[{
            "code": "a01",
            "name": "gnb1_1",
            "src": "a01.filename.html",
            "percent": 0,
            "start": '08-29', // 페이지 시작 날짜
            "end": '' // 페이지 종료 날짜
        }, {
            "code": "a02",
            "name": "gnb1_2",
            "src": "a02.filename.html",
            "percent": 0,
            "start": '08-29',
            "end": ''
        }]
    }, {
        ...
    }]
}
```
