### Daum API Map

Daum에서 제공하는 API를 이용하여 지도를 삽입합니다.
자세한 설명은 [Daum Maps API](http://apis.map.daum.net/web/sample/ "다음 지도 API 샘플") 페이지를 참조합니다.

#### Screenshot

![img](https://github.com/riix/base/blob/master/snapshot/map.png)

#### HTML

CSS로 지도의 크기를 지정합니다.

```html
<div id="map" style="width:750px;height:350px;"></div>
```


#### Marker Option

지도에 표시할 이미지를 설정합니다.

```javascript
var _markerOpts = {
    url: 'http://i1.daumcdn.net/localimg/localimages/07/2012/img/marker_p.png', // 마커이미지의 주소
    size: new daum.maps.Size(40, 42), // 마커의 이미지 사이즈
    opts: {
        offset: new daum.maps.Point(13, 13) // 마커의 좌표와 일치시킬 이미지 안에서의 좌표를 설정.
    }
}

```


#### Custom Overlay Option

지도 위에 레이어를 띄웁니다.
필요에 따라 마크업은 _html 에 추가/수정 할 수 있습니다.
(위치 정보를 표시할 수 있는 방법은 [인포윈도우](http://apis.map.daum.net/web/sample/markerWithInfoWindow/ "인포윈도우 코드 샘플")와 [커스텀 오버레이](http://apis.map.daum.net/web/sample/removableCustomOverlay/ "커스텀 오버레이 코드 샘플")가 있다.)

```javascript
var _html = [
    '<div class="map-custom-overlay" title="' + _data.title + ' ">',
    _data.title,
    '<div class="close"><a href="javascript:;" class="md-close"><i>X</i></a></div>',
    '</div>'
];
...
customOverlay = new daum.maps.CustomOverlay({
    map: map,
    clickable: true, // 커스텀 오버레이 클릭 시 지도에 이벤트를 전파하지 않도록 설정한다
    content: _html,
    position: _data.position, // 커스텀 오버레이를 표시할 좌표
    xAnchor: 0.5, // 컨텐츠의 x 위치. 0_1 사이의 값을 가진다.
    yAnchor: 1 // 컨텐츠의 y 위치. 0_1 사이의 값을 가진다.
});
```
