### Table

#### HTML
```html
<!-- table-col -->
<table cellspacing="0" class="table-col is-fixed">
    <colgroup>
        <col style="width: auto;" />
    </colgroup>
    <thead>
        <tr>
            <th scope="col"><span>col title</span></th>
            <th scope="col"><span>col title</span></th>
            <th scope="col"><span>col title</span></th>
            <th scope="col"><span>col title</span></th>
            <th scope="col"><span>col title</span></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>col contents</td>
            <td>col contents</td>
            <td>col contents</td>
            <td>col contents</td>
            <td>col contents</td>
        </tr>
    </tbody>
</table>

<!-- table-row -->
<table cellspacing="0" class="table-row is-fixed">
    <colgroup>
        <col style="width: 50%;" />
    </colgroup>
    <tbody>
        <tr>
            <th scope="row"><span>row title</span></th>
            <td>row contents</td>
        </tr>
        <tr>
            <th scope="row"><span>row title</span></th>
            <td>row contents</td>
        </tr>
    </tbody>
</table>

```

#### Var
```less
@theme-table-padding-x                : @base-table-padding-x;
@theme-table-padding-y                : @base-table-padding-y;
@theme-table-font-size                : @base-table-font-size;
@theme-table-th-font-weight           : @base-table-th-font-weight;
@theme-table-th-background-color      : @base-table-th-background-color;
@theme-table-th-color                 : @base-table-th-color ;
@theme-table-td-background-color      : @base-table-td-background-color;
@theme-table-td-hover-background-color: @base-table-td-hover-background-color;
@theme-table-td-color                 : @base-table-td-color ;
@theme-table-border-color             : @base-table-border-color;
```

#### Less
```less
table {
    border-spacing: 0;
    font-size: inherit;
    width: 100%;
    margin: 0;
    border-collapse: separate;
    &.collapse { border-collapse: collapse; }
    &.fixed { table-layout: fixed; }
    caption { display: none; }
    img, select, input, button, optgroup, textarea, .button {
        vertical-align: middle;
    }
}
table {
    &.table-col,
    &.table-row {
        width: 100%;
        th, td {
            line-height: @theme-line-height;
        }
        th {
            position: relative;
            vertical-align: top;
            label,
            span {
                display: inline-block;
                white-space: nowrap;
                font-weight: normal;
            }
        }
        td {
            vertical-align: middle;
        }
        p {
            margin: 5px 0;
            padding: 0;
            &:first-child {
                margin-top: 0;
            }
        }
    }
    &.table-row {
        th, td {
            text-align: left;
        }
        th {
            label,
            span {
                display: inline-block;
            }
        }
    }
    &.table-col {
        th,
        td {
            text-align: center;
        }
    }
    &.text-center {
        th, td {
            text-align: center;
        }
    }
    &.text-left {
        td {
            text-align: left;
        }
    }
    // hover 효과
    &.has-hover {
        td {
            transition: background-color .2s;
        }
        tr:hover td {
            background-color: @theme-table-td-hover-background-color;
        }
    }
}

table {
    &.table-col,
    &.table-row {
        th {
            background-color: @theme-table-th-background-color;
            label,
            span {
                color: @theme-table-th-color;
            }
        }
        td {
            background-color: @theme-table-td-color;
        }
    }
    &.table-row {
        th {
            background-color: @theme-table-th-background-color;
            label,
            span {
                display: inline-block;
                margin-top: @theme-table-padding-y;
                margin-bottom: @theme-table-padding-y;
                margin-left: @theme-table-padding-x;
                margin-right: @theme-table-padding-x;
            }
        }
        td {
            padding: @theme-table-padding-x @theme-table-padding-y; // 기본 여백
        }
    }
    &.table-col {
        th,
        td {
            padding: @theme-table-padding-x @theme-table-padding-y;
        }
    }
}
```