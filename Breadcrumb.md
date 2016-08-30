### Breadcrumb

* 사용자가 브라우징하는 현재 페이지(Location)를 표기하는 요소 (일명 빵부스러기)

#### Screenshot

![capture](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAMQAAAAnCAYAAABQdudHAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAKpSURBVHhe7ddBbhsxDIXh3sl3yv13XqYQAhWvxKNEccaJA/yLD7EoUmLHYKb583w+PwF8YSAAwUAAgoEABAMBCAYCEAwEIBgIQDAQgGAgAMFAAIKBAMTlgXg8Hv9xOe9k1a+u457q1q1067qy+1x8xCpi3W/042+Ij48PG69wX0rk6pTmZJ+juLerGzEn5ug6c+V5qey+VR9ur9L3yFEuZ6rkDNW8U62BmM3suFrnri/Z2fWh+9nnKO6t6lbnqGrecPV5jbuy+1Z9uL1d3yc1Gq+cu8vpuPSGcA11m3zVUFQerH5Wmqc586fL1c9unanmTVffrPoz7k0utqLnzLoYm3b51dpVXkd7IKoNn3jFUJz0qeusbsaz3FiXnRNV81Tnee366/ThVM5Z3b2qr+Z1XH5DOC636u6hyPpxcY3t9nW9qhtrx+1rXdXJ88ruiP3oXlflHJczYrta3a/cc+K2P6rvbKw7FK6HGBvrrFeNuzpda+y0zqnmOZXn1e1jrE9k5zgxJ54xY6t1Fus6HojZdJU7Y+XKG8Ld1+lhOKnT3FhXPafb53e9UaNdXuUczal8duss1nXbG+IOV7/cVz+sjN4R76ve3+nz7mE4sevX7a+eTbbn4o7mXNEaCNeQ42ozd3y58c6sB+0xk9W5uIo5lZqhmjd1n9e4Z6VTM7m6LBb3KvUuZ1rtnWgPhIurkwbv+k1310MZ3Fmd86s13/G8Knd0/91ZTvW8GJtrjbu6abV34scH4lW/6SJ3xoqr6ZwzaB+R5mhN5sovj8odLqdbN409NWOrvBjXn85q78Tb/Jfp3WT9x3+j4+p2unWnYq9Rp2Zytb/NW/1RDfw0BgIQDAQgGAhAMBCAYCAAwUAAgoEABAMBCAYCEAwEIBgIQDAQgGAggH+en38BmilmS+/aiEkAAAAASUVORK5CYII=)

#### HTML
```html
<div id="breadcrumb" class="breadcrumb"><!-- breadcrumb -->
    <div class="inner">
        <a href="javascript:;"><span>홈</span></a>
        <i>&gt;</i>
        <a href="javascript:;"><span>고객센터</span></a>
        <i>&gt;</i>
        <strong>상품Q&amp;A</strong>
    </div>
</div><!-- // breadcrumb -->
```

#### Var
```less
@breadcrumb-width         : @theme-wrap-width / 2;
@breadcrumb-color         : @theme-font-color;
@breadcrumb-color-lighten : lighten(@breadcrumb-color, 20%);
```

#### Class
```less
.set-breadcrumb(@type: a) when (@type = a){

    clear: both;
    margin: 0 auto;

    .inner {
        &:extend(.ellipsis);
        width: @breadcrumb-width;
        display: block;
        cursor: default;
        float: left;
        text-align: left;
    }

    strong, a {
        color: @breadcrumb-color;
        font-weight: normal;
    }

    i, a:hover {
        color: @breadcrumb-color-lighten;
        text-decoration: none;
        font-style: normal;
    }

}
```

#### LESS
````less
.breadcrumb {

    .set-breadcrumb(a);

    // 왼쪽 정렬
    .inner {
        float: left;
        text-align: left;
    }
}
````