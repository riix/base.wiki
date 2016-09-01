### Grid

단 나눔, 그리드 시스템을 정의합니다.
미디어쿼리를 통한 설계로 반응형웹을 구현합니다.

#### Screenshot
![screenshot](https://github.com/riix/base/blob/master/snapshot/grid.png)

#### HTML

##### ol-n-12 (권장 방법)

`12분할`을 기본으로 영역을 계산합니다.
`-sm`, `-md`, `-lg`, `-xl` 등으로 화면 크기별 표시형태를 조정합니다.

```html
<div class="grid">
    <div class="col col-1-2-sm col-1-12-md col-6-12-lg col-11-12-xl">
        <div class="module">
            col col-1-2-sm col-1-12-md col-6-12-lg col-11-12-xl
        </div>
    </div>
</div>

<div class="grid">
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-2-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-3-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-6-12">
        <div class="module">
            col-6-12
        </div>
    </div>
</div>

<div class="grid">
    <div class="col col-3-12">
        <div class="module">
            col-3-12
        </div>
    </div>
    <div class="col col-3-12">
        <div class="module">
            col-3-12
        </div>
    </div>
    <div class="col col-3-12">
        <div class="module">
            col-3-12
        </div>
    </div>
    <div class="col col-3-12">
        <div class="module">
            col-3-12
        </div>
    </div>
</div>

<div class="grid">
    <div class="col col-4-12">
        <div class="module">
            col-4-12
        </div>
    </div>
    <div class="col col-4-12">
        <div class="module">
            col-4-12
        </div>
    </div>
    <div class="col col-4-12">
        <div class="module">
            col-4-12
        </div>
    </div>
</div>

<div class="grid">
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
    <div class="col col-1-12">
        <div class="module">
            col-1-12
        </div>
    </div>
</div>
```

##### col-n1-n2 (비율 분할)

`n 분의 n` 기준으로 영역을 계산합니다.
`-sm`, `-md`, `-lg`, `-xl` 등으로 화면 크기별 표시형태를 조정합니다.

*모든 값이 설정되어 있지는 않으니 필요시 추가 정의가 필요할 수 있습니다.

```html
<div class="grid">
    <div class="col col-1-2">
        <div class="module">
            col-1-2
        </div>
    </div>
    <div class="col col-1-2">
        <div class="module">
            col-1-3
        </div>
    </div>
    <div class="col col-1-3">
        <div class="module">
            col-1-3
        </div>
    </div>
    <div class="col col-2-3">
        <div class="module">
            col-2-3
        </div>
    </div>
    <div class="col col-1-5">
        <div class="module">
            col-1-5
        </div>
    </div>
    <div class="col col-4-5">
        <div class="module">
            col-4-5
        </div>
    </div>
    <div class="col col-2-5">
        <div class="module">
            col-2-5
        </div>
    </div>
    <div class="col col-3-5">
        <div class="module">
            col-3-5
        </div>
    </div>
</div>
