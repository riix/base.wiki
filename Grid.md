### Grid

Grid System

#### Screenshot
![screenshot](/riix/base/blob/master/snapshot/grid.png)

#### HTML

##### ol-n-12 : 권장 방법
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

##### col-n1-n2 : 비율 분할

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
