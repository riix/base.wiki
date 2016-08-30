### Step

#### HTML
```html
<!-- step-a -->
<div class="section-step step-a">
    <div class="step step-1 in">
        <div class="core">
            <div class="desc">
                <p class="subject">Shipping</p>
                <p>Choose your shipping options</p>
            </div>
        </div>
    </div>
    <div class="step step-2 is-last disabled">
        <div class="core">
            <div class="desc">
                <p class="subject">Confirm Order</p>
                <p>Verify order details Verify order details</p>
            </div>
        </div>
    </div>
</div>

<!-- is-four -->
<div class="section-step step-a is-four">
    <div class="step step-1 complete"><!-- complete -->
        <div class="core">
            <i class="icon"><em>step 1</em></i>
            <div class="desc">
                <p class="subject">본인인증</p>
            </div>
        </div>
    </div>
    <div class="step step-2 in">
        <div class="core">
            <i class="icon"><em>step 2</em></i>
            <div class="desc">
                <p class="subject">약관동의</p>
            </div>
        </div>
    </div>
    <div class="step step-3 disabled"><!-- disabled -->
        <div class="core">
            <i class="icon"><em>step 3</em></i>
            <div class="desc">
                <p class="subject">정보입력</p>
            </div>
        </div>
    </div>
    <div class="step step-4 is-last disabled"><!-- is-last disabled -->
        <div class="core">
            <i class="icon"><em>step 4</em></i>
            <div class="desc">
                <p class="subject">가입완료</p>
            </div>
        </div>
    </div>
</div>

<!-- is-vertical -->
<div class="section-step step-a is-vertical">
    <div class="step step-1 complete">
        <div class="core">
            <i class="icon"><em>step 1</em></i>
            <div class="desc">
                <p class="subject">Shipping</p>
                <p>Choose your shipping options</p>
            </div>
        </div>
    </div>
    <div class="step step-2 in">
        <div class="core">
            <i class="icon"><em>step 2</em></i>
            <div class="desc">
                <p class="subject">Billing</p>
                <p>Enter billing information</p>
            </div>
        </div>
    </div>
    <div class="step step-3 is-last">
        <div class="core">
            <i class="icon"><em>step 3</em></i>
            <div class="desc">
                <p class="subject">Confirm Order</p>
                <p>
                    Verify order details<br />
                    step by step
                </p>
            </div>
        </div>
    </div>
</div>

```

#### Class
```less
.set-step(@type: a) when (@type = a){
	.step {
		height: 120px;
		border: 1px solid #e0e0e0;
		border-left-width: 0px;
		background-color: #fff;
		&.step-1 {
			border-left-width: 1px;
			.icon { .img('temp/icon_step_1'); }
		}
		&.step-2 {
			.icon { .img('temp/icon_step_2'); }
		}
		&.step-3 {
			.icon { .img('temp/icon_step_3'); }
		}
		&.step-4 {
			.icon { .img('temp/icon_step_4'); }
		}
		&.step-5 {
			.icon { .img('temp/icon_step_5'); }
		}
		&.complete {
			.icon { .img('temp/icon_complete'); }
		}
		&.in {
			background-color: #f3f4f5;
			&:after {
				background-color: #f3f4f5;
			}
			.desc {
				.subject {
					color: #4183c4;
				}
			}
		}
		&:after {
			width: 20px;
			height: 20px;
			border-width: 0 1px 1px 0;
			border-style: solid;
			border-color: #e0e0e0;
			background-color: #fff;
			-webkit-transform: translateY(-50%) translateX(50%) rotate(-45deg);
            		transform: translateY(-50%) translateX(50%) rotate(-45deg);
		}
	}

	.icon {
		width: 50px;
		height: 50px;
	}
}

.set-step(@type: b) when (@type = b){
	.step {
		height: 100px;
		background-color: #fff;
		&.in {
			background-color: @secondary;
			.desc {
				color: #fff;
				.subject {
					color: @primary;
				}
			}
		}
		&:after {
			top: 0;
			right: -50px;
			width: 0px;
			height: 0px;
			border-top: 50px solid transparent;
			border-bottom: 50px solid transparent;
			border-left: 50px solid @secondary;
		}
	}
	.core {
		padding: 0 50px;
	}
}

.section-step {
	.clearfix();	
	overflow: hidden;
	.step {
		position: relative;
		float: left;
		display: table;
		table-layout: fixed;
		.box-sizing(border-box);
		&:after {
			content:'';
			display: block;
			position: absolute;
			top: 50%;
			right: 0;
			z-index: 2;
		}
		&:first-child {
			border-radius: 10px 0 0 10px;
		}
		&.is-last {
			border-radius: 0 10px 10px 0 ;
			&:after {
				display: none;
			}
		}
	}
	.core {
		display: table-cell;
		width: 100%;
		height: 100%;
		padding: 0 30px;
		vertical-align: middle;
		text-align: center;
	}
	.desc {
		display: inline-block;
		margin-left: 10px;
		vertical-align: middle;
		text-align: left;
		p {
			.reset();
			font-size: 12px;
			&.subject {
				font-weight: bold;
				font-size: 16px;
				margin-bottom: 5px;
			}
		}
	}

	// disabled
	.disabled {
		opacity: 1;
		.core {
			opacity: 0.5;
		}
	}

	// direction
	&.is-vertical {
		width: 300px;
		overflow: visible;
		.step {
			float: none;
			width: 100%;
			border-top-width: 0 !important;
			border-left-width: 1px !important;
			&:after {
				display: none;
			}
			&:first-child {
				border-top-width: 1px !important;
				border-radius: 10px 10px 0 0 !important;
			}
			&.is-last {
				border-radius: 0 0 10px 10px !important;
			}
			&.in:after {
				display: block;
			}
		}
		.core {
			padding-left: 30px;
			text-align: left;
			border-right-width: 0;	
		}
	}

	// size
	&.is-two {
		.step {
			.col(1, 2);
		}
	}
	&.is-three {
		.step {
			.col(1, 3);
		}
	}
	&.is-four {
		.step {
			.col(1, 4);
		}
	}
	&.is-five {
		.step {
			.col(1, 5);
		}
	}
}

```

#### Less
```less
.section-step {
	&.step-a {
		.set-step(a);
	}
	&.step-b {
		.set-step(b);
	}
}

```