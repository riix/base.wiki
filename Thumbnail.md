### Thumbnail


#### HTML
```html
<img class="js-thumb thumb xxsmall" alt="no image" />
<img class="js-thumb thumb xsmall" alt="no image" />
<img class="js-thumb thumb small" alt="no image" />
<img class="js-thumb thumb medium" alt="no image" />
<img class="js-thumb thumb large" alt="no image" />
<img class="js-thumb thumb xlarge" alt="no image" />
<img class="js-thumb thumb xxlarge" alt="no image" />
<img class="js-thumb thumb xxxlarge" alt="no image" />
```

### Generated HTML (Replaced)

```html
<svg class="js-thumb thumb tiny"><image height="100%" width="100%" y="0" x="0" xlink:href="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAA8AAAAMcAQMAAACl5F6MAAAABlBMVEW8vsDn6OnyCdevAAAACXBIWXMAAAsTAAALEwEAmpwYAAAEbUlEQVR4AezBMQEAAADCoPVP7WsIoAcAAAAAAAAAAAAAAAAAAAAAAIydO0iOk4eCAGyVXNEuukF0FB1NHE1H0RG0ZEHRf5A99WYMk1T+Kvolw+vVjBf+CkMLoRCFWQkuqCquB3QOOQKrCpwBKJ1i6Jxk/EzTubaArgAHQOeyjhu8aMEafUrYolLjLRMfLrpw5cMYadeBnTLcrwN7ZXi+DhyuCi8GG/xy8Gyw3SRe7n7cLzfnajah5z87keFJ//lYf0WAAq+vv+rDX+fir+zpr2Xqr95qrle/ywr9OxX+/nF19fGRmR/yrzCJCudRqNHiNDHhIlquTBgCF2aX3V2BwYT9nUYdNoNojnqjiKJ56q0xiRaok4EsWqQO2EW0RJ3wQbTMvDc6iFaYswEvkx5Hnf8E0Tx1xhcfj3gh1lhOLHVWnx8vLvBq/FAnYpGBhwEElVfjhyETjVjj5bFanATpLrHIcpDkIstpJRdZLmRykaW63CLLMZKLLGeVXGS5jvlFluZKq8k1lnGMXGMZuck1lnsVu8ZydybXWOYj5BrLDIxcY5lz8mrML/JupPIC02osf3tyjeVqY9dYikys8QlTAUIsFovFYrFYLJaIP8hq8D4GG2ywwQYbbLDBBhtssMEGG2ywwQYb3N9+G/ePwQYbbLDBBhtssMEGG5yhA3ugqcARmFXgDKwqcAGgAsu+J1zYy94UXDjIRxosH+crwUm2euHCWX43Fy7YciUYI9N1YIeRavDpsMdIM9jgs+BOh4PBavA3ras6aMFRC06TEpyrLsy/H5emBKOrwvxZpsOsA3ssOk8SQQ9edZ4WI6DzfJwU4Ym/FCE7ofFXfQoJlnUugRsHdl9GTKBzlxRF6vzVW9kngr5eLTB5hT6MUhPgLfdDRhwQCQ79TQXe756tAWcp10XgIuMYF8aWxoedLtz5sB/wzIeDLrzw4QiRqHBSgOvnwLWFCrc7eCLCbnwrXFh2ZMdHKhEOyx3ciHBch8OHE2TtCZ0IZ0wCz1S4jhGTDhc0ecN9IcLja/qEVwIswqwC+/H3zfgMDw7j95cbPBFg+YEKnIaGWyoNzpvmcEujws0rwGX7LnCnwWOgDLhlZsFuaJEP+zFCC7yw4DCAhFtWFhwHl/lwwpeowRMJzlpw+QpXEgwl2O3gxoH9Du4cOOzgmQNHLTjt4OXF4byDVw5csAsHhhLssM/EgD32qQw4aMER+zQtuDPgpAVn7DMz4IJ9FgYMJdgdwSsB9jgKAQ5acDyEJy24ng8nLTgfwu18uBzC/XwYSrA7hmfCeyCHWU6Hw18Gr4R3fY5zOpy04PwEngj/KfYw9WwYSrB7BjfCW4qH6a8Kh2fwTHgF9jDLyXDSgvMzeKW8UX6Uk2Eowe45PL0m7J/D9VQ4aMG/isH/JwYbbLDBBhtssMEGG2ywtz3K/2tvDmQAAAAABvlbn+NbCSQWi8VisVgsFovFYrFYLBYvAQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAEHVJjR5bJLd8AAAAASUVORK5CYII=" xmlns:xlink="http://www.w3.org/1999/xlink"/></svg>
```

#### Var
```less
// thumbnail width height ratio
@thumb-ratio                     : @theme-thumb-ratio; // 0.75, 640x480 비율

// thumbnail size (8 가지)
@thumb-width-xxsmall             : @theme-thumb-width-xxsmall;
@thumb-width-xsmall              : @theme-thumb-width-xsmall;
@thumb-width-small               : @theme-thumb-width-small;
@thumb-width                     : @theme-thumb-width;
@thumb-width-large               : @theme-thumb-width-large;
@thumb-width-xlarge              : @theme-thumb-width-xlarge;
@thumb-width-xxlarge             : @theme-thumb-width-xxlarge;
@thumb-width-xxxlarge            : @theme-thumb-width-xxxlarge;
```

#### CLASS
```less
.set-height-by-ratio(@width, @ratio: 0.75){ // 비율로 height 값을 구함
    height: @width * @ratio;
}
.set-thumb(@type: a) when (@type = a){ // thumbnail 규격 생성

    background-color: #bcbec0;

    &.mini {
        width: @thumb-width-mini;
        .set-height-by-ratio(@thumb-width-mini, @thumb-ratio);
    }
    &.tiny {
        width: @thumb-width-tiny;
        .set-height-by-ratio(@thumb-width-tiny, @thumb-ratio);
    }
    &.small {
        width: @thumb-width-small;
        .set-height-by-ratio(@thumb-width-small, @thumb-ratio);
    }
    &.medium {
        width: @thumb-width-medium;
        .set-height-by-ratio(@thumb-width-medium, @thumb-ratio);
    }
    &.large {
        width: @thumb-width-large;
        .set-height-by-ratio(@thumb-width-large, @thumb-ratio);
    }
    &.big {
        width: @thumb-width-big;
        .set-height-by-ratio(@thumb-width-big, @thumb-ratio);
    }
    &.huge {
        width: @thumb-width-huge;
        .set-height-by-ratio(@thumb-width-huge, @thumb-ratio);
    }
    &.massive {
        width: @thumb-width-massive;
        .set-height-by-ratio(@thumb-width-massive, @thumb-ratio);
    }
}

```

#### LESS
```less
.thumb {
    .set-thumb(a);
}
```

