### tab

#### HTML
```html
<div class="tab-wrap">
    <ul class="tab-list tab-a is-two">
        <li class="in"><a href="#!"><span>Tab 1</span></a></li>
        <li><a href="#!"><span>Tab 2</span></a></li>
    </ul>
</div>

<!-- has-gap -->
<div class="tab-wrap">
    <ul class="tab-list tab-b has-gap">
        <li><a href="#!"><span>Looooooong Tab 1</span></a></li>
        <li><a href="#!"><span>Tab 2</span></a></li>
        <li><a href="#!"><span>Tab 3</span></a></li>
        <li class="in"><a href="#!"><span>Tab 4</span></a></li>
    </ul>
</div>

<!-- is-vertical -->
<div class="tab-wrap">
    <ul class="tab-list tab-e is-three is-vertical">
        <li class="in"><a href="#!"><span>Looooooong Tab 1</span></a></li>
        <li><a href="#!"><span>Tab 2</span></a></li>
        <li><a href="#!"><span>Tab 3</span></a></li>
    </ul>
</div>
```

#### Var
```less
@theme-tab-height                   : 50px;
@theme-tab-padder-horizon           : 20px;
@theme-tab-text-color               : #333;
@theme-tab-text-color-active        : @primary;	
@theme-tab-line-border-color        : #e0e0e0;
@theme-tab-line-border-color-active : @primary;
@theme-tab-line-bg-color            : #fff;

@tab-height                         : @theme-tab-height;
@tab-padder-horizon                 : @theme-tab-padder-horizon;
@tab-text-color                     : @theme-tab-text-color;
@tab-text-color-active              : @theme-tab-text-color-active;
@tab-line-border-color              : @theme-tab-line-border-color;
@tab-line-border-color-active       : @theme-tab-line-border-color-active;
@tab-line-bg-color                  : @theme-tab-line-bg-color;
```

#### Class
```less
.set-tab(){
    clear: both;
    display: block;
}

// has line
.set-line(){
	li {
		&:hover,
		&.in {
			a {
				border-color: @tab-line-border-color-active;
				border-bottom-color: @tab-line-bg-color;
			}
		}
	}
	a {
		border-style: solid;
		border-width: 1px;
		border-color: @tab-line-border-color;
		border-bottom-width: 2px;
		border-bottom-color: @tab-line-border-color-active;
		background-color: @tab-line-bg-color;
	}
}

// has bg
.set-bg(){
	li {
		&:hover,
		&.in {
			a {
				background-color: #ddd;
				color: #333;
			}
		}
		&:first-child {
			a { 
				border-left-width: 0;
			}
		}
	}
	a {
		margin-left: 0;
		color: #fff;
		border-width: 0;
		border-left-width: 1px;
		border-style: solid;
		border-color: @tab-line-border-color;
		background-color: #333;		
	}
}

// full width
.set-full(){
	li {
		&:hover,
		&.in {
			span { font-weight: bold; }
		}
	}
}

.set-tab(@type: a) when (@type = a){
	.set-line();
	.set-full();
}

.set-tab(@type: b) when (@type = b){
	.set-line();
	border-bottom: 2px solid @tab-line-border-color-active;
	li {
		margin-bottom: -2px;
	}
}

.set-tab(@type: c) when (@type = c){
	.set-bg();
	.set-full();
}

.set-tab(@type: d) when (@type = d){
	.set-bg();
}

.set-tab(@type: e) when (@type = e){
	.set-full();
	li {
		&:hover,
		&.in {
			a {
				border-color: @tab-line-border-color-active;
				background-color: transparent;
			}
		}
	}
	a {
		color: #fff;
		border-style: solid;
		border-width: 1px;
		border-color: #333;
		background-color: #333;
	}
}

ul.tab {
    .reset();
    .clearfix();
    *zoom: 1;
    > li {
        float: left;
    }
}

.tab-list {
	position: relative;
	z-index: 1;
	li {
		display: table;
		table-layout: fixed;
		height: @tab-height;
		margin-left: -1px;
		&:hover,
		&.in {
			a {
				z-index: 2;
				color: @tab-text-color-active;
			}
		}
		&:hover {
			a {
				text-decoration: none;
			}
		}
		&:first-child {
			a { margin-left: 0; }
		}
	}
	a {
		position: relative;
		z-index: 1;
		display: table-cell;
		width: 100%;
		padding: 0 @tab-padder-horizon;
		text-align: center;
		vertical-align: middle;
		color: @tab-text-color;
		.transition(~'all .1s');
	}

	// gap
	&.has-gap {
		li {
			margin-left: 5px;
			&:first-child {
				margin-left: 0;
			}
		}
	}
	// size
	&.is-two {
		li {
			.col(1, 2);
		}
	}
	&.is-three {
		li {
			.col(1, 3);
		}
	}
	&.is-four {
		li {
			.col(1, 4);
		}
	}
	&.is-five {
		li {
			.col(1, 5);
		}
	}

	// direction
	&.is-vertical {
		li {
			float: none;
			margin-bottom: -1px;
		}
	}
}
```

#### LESS
```less
.tab-list {
    &.tab-a {
    	.set-tab(a);
    }
    &.tab-b {
    	.set-tab(b);
    }
    &.tab-c {
    	.set-tab(c);
    }
    &.tab-d {
    	.set-tab(d);
    }
    &.tab-e {
    	.set-tab(e);
    }
}

```