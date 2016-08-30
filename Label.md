### Label

#### HTML
```html
<span class="label primary">primary</span>
<span class="label secondary">secondary</span>
<span class="label info">info</span>
<span class="label warning">warning</span>
<span class="label danger">danger</span>
<span class="label disabled">disabled</span>
```

#### Var
```less
// component                          : label
@theme-label-border-radius            : @base-label-border-radius; // 3px
```

#### Class
```less
.set-label-variant(@color, @bgcolor, @bordercolor){
    border-color: @bordercolor;
    background-color: @bgcolor;
    color: @color;
    &:hover {
        background-color: lighten(@bgcolor, 10%);
    }
}

.label {
    display: inline-block;
    vertical-align: middle;
    line-height: 1;
    transition: background-color .2s;
    border-radius: @theme-label-border-radius;
    &.primary {
        .set-label-variant(@primary, lighten(@primary, 40%), @primary);
    }
    &.secondary {
        .set-label-variant(@secondary, lighten(@secondary, 40%), @secondary);
    }
    &.info {
        .set-label-variant(@info, lighten(@info, 40%), @info);
    }
    &.warning {
        .set-label-variant(@warning, lighten(@warning, 40%), @warning);
    }
    &.danger {
        .set-label-variant(@danger, lighten(@danger, 40%), @danger);
    }
    &.disabled {
        .set-label-variant(@disabled, lighten(@disabled, 40%), @disabled);
    }
}

```

#### LESS
```less
```