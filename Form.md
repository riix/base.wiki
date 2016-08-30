### Form

Form 요소 관련

#### HTML

```html
<table class="table-row is-fixed" cellspacing="0">
<caption>정보입력 테이블</caption>
<colgroup>
    <col style="width: auto;" />
</colgroup>
<tbody>
    <tr><!-- row -->
        <th scope="row">
            <label for="userid"><i class="icon require"><em>필수 입력</em></i>아이디</label>
        </th>
        <td>
            <p>띄어쓰기 없이 영문, 숫자 2가지를 조합하여 6~12자로 입력해 주세요.</p>
            <input type="text" class="text large" id="userid" />
            <a href="javascript:;" class="button large"><span>중복체크</span></a>
        </td>
    </tr>
    <tr><!-- row -->
        <th scope="row">
            <label for="password1"><i class="icon require"><em>필수 입력</em></i>비밀번호</label>
        </th>
        <td>
            <p>
                띄어쓰기 없이 영문, 숫자 2가지를 조합하여 6~12자로 입력해 주세요.<br />
                아이디와 동일한 비밀번호는 사용할 수 없습니다.
            </p>
            <input type="password" class="text large" id="password1" />
        </td>
    </tr>
    <tr><!-- row -->
        <th scope="row">
            <label for="password2"><i class="icon require"><em>필수 입력</em></i>비밀번호 재입력</label>
        </th>
        <td>
            <p>비밀번호 확인을 위해 다시 한번 입력해주세요.</p>
            <input type="password" class="text large" id="password2" />
        </td>
    </tr>
    <tr><!-- row -->
        <th scope="row">
            <label for="name"><i class="icon require"><em>필수 입력</em></i>이름</label>
        </th>
        <td>
            <input type="password" class="text large" id="name" />
        </td>
    </tr>
    <tr><!-- row -->
        <th scope="row">
            <label for="nickname"><i class="icon require"><em>필수 입력</em></i>닉네임</label>
        </th>
        <td>
            <p>한글/영문 6자 이내(특수문자 제외, 한번 선택한 닉네임은 변경불가)</p>
            <input type="password" class="text large" id="nickname" />
            <a href="javascript:;" class="button large"><span>중복체크</span></a>
        </td>
    </tr>
    <tr><!-- row -->
        <th scope="row">
            <label for="email1"><i class="icon require"><em>필수 입력</em></i>이메일</label>
        </th>
        <td>
            <input id="email1" type="text" class="text email" title="이메일 주소 아이디" />
            @
            <input id="email2" type="text" class="text email" title="이메일 주소 도메인" />
            &nbsp;
            <select id="email3" class="select" title="이메일 주소 도메인 선택">
                <option value="">직접입력</option>
            </select>
        </td>
    </tr>
    <tr><!-- row -->
        <th scope="row"><label for="tel1"><i class="icon require"><em>필수 입력</em></i>휴대폰번호</label></th>
        <td>
            <!-- <p class="message in">안내 메세지</p> -->
            <select name="tel1" id="tel1" class="select tel" title="연락처 앞자리">
                <option value="">010</option>
            </select>
            -
            <input id="tel2" type="text" class="text tel" maxlength="4" title="연락처 중간자리" />
            -
            <input id="tel3" type="text" class="text tel" maxlength="4" title="연락처 뒷자리" />
        </td>
    </tr>
    <tr><!-- row -->
        <th scope="row">
            <span><i class="icon require"><em>필수 입력</em></i>수신여부</span>
        </th>
        <td>
            <p>
                이벤트 및 다양한 정보를 받으실 수 있습니다.<br />
                수신 동의와 상관없이 공지사항, 비밀번호 찾기, 상품 주문 관련 SMS/메일은 발송 됩니다.
            </p>

            <input type="checkbox" class="checkbox" id="smsReceive" />
            <label for="smsReceive" class="mr10">SMS 수신</label>

            <input type="checkbox" class="checkbox" id="emailReceive" />
            <label for="emailReceive">이메일 수신</label>
        </td>
    </tr>
    <tr><!-- row -->
        <th scope="row">
            <span>첨부파일 basic</span>
        </th>
        <td>
            <input type="file" class="file" />
        </td>
    </tr>
    <tr><!-- row -->
        <th scope="row">
            <span>첨부파일 fake-a</span>
        </th>
        <td>    
            <div class="file-fake fake-a">
                <label for="fileSelectA">파일선택</label>
                <input type="file" class="file" id="fileSelectA" />
            </div>
        </td>
    </tr>
    <tr><!-- row -->
        <th scope="row">
            <span>첨부파일 fake-b</span>
        </th>
        <td>    
            <div class="file-fake fake-b">
                <label for="fileSelectB">
                    <i class="icon"><em>파일 선택</em></i>
                    <input type="file" class="file" id="fileSelectB" />
                </label>
            </div>
        </td>
    </tr>
</tbody>
</table>

```

```html
/* 복수의 radio/checkbox는 label로 감싸서 표현 */
<div>
    <label>
        <input type="radio" id="" name="multiradio" class="radio" />
        MultiradioA
    </label>
    <label>
        <input type="radio" id="" name="multiradio" class="radio" />
        MultiradioB
    </label>
    <label>
        <input type="radio" id="" name="multiradio" class="radio" />
        MultiradioC
    </label>
    <label>
        <input type="radio" id="" name="multiradio" class="radio" />
        MultiradioD
    </label>
    <label>
        <input type="radio" id="" name="multiradio" class="radio" />
        MultiradioE
    </label>
    <label>
        <input type="radio" id="" name="multiradio" class="radio" />
        MultiradioF
    </label>
    <label>
        <input type="radio" id="" name="multiradio" class="radio" />
        MultiradioG
    </label>
    <label>
        <input type="radio" id="" name="multiradio" class="radio" />
        MultiradioH
    </label>
    <label>
        <input type="radio" id="" name="multiradio" class="radio" />
        MultiradioI
    </label>
</div>

```
#### Var
```less
// Forms
@theme-input-padding                  : @base-input-padding;
@theme-input-width                    : @base-input-width;
@theme-input-height                   : @base-input-height;
@theme-select-box-height              : @base-select-box-height;
@theme-input-color                    : @base-input-color;
@theme-input-placeholder-color        : @base-input-placeholder-color;
@theme-input-background-color         : @base-input-background-color;
@theme-input-background-focus-color   : @base-input-background-focus-color;
@theme-input-border-color             : @theme-border-color;
@theme-input-border-focus-color       : @base-input-border-focus-color;
@theme-input-disabled-background-color: @base-input-disabled-background-color;
@theme-input-disabled-color           : @base-input-disabled-color;
@theme-input-width-xsmall             : @base-input-width-xsmall;
@theme-input-width-small              : @base-input-width-small;
@theme-input-width-large              : @base-input-width-large;
@theme-input-width-half               : @base-input-width-half;
@theme-input-width-xlarge             : @base-input-width-xlarge;
```

#### Class
```less
.set-border-radius(@border: @theme-border-radius) {
    border-radius: @border;
}

// placeholder text
.set-placeholder(@color:@theme-input-placeholder-color) {
    &:-moz-placeholder {
        color: @color;
    }
    // Firefox 4-18
    &::-moz-placeholder {
        // Firefox 19+
        opacity: 1;
        color: @color;
    }
    // See https://github.com/twbs/bootstrap/pull/11526
    &:-ms-input-placeholder {
        color: @color;
    }
    // Internet Explorer 10+
    &::-webkit-input-placeholder {
        color: @color;
    }
    // Safari and Chrome
    &.set-placeholder {
        color: @color;
    }
}

label {
    cursor: pointer;
    input[type="radio"],
    input[type="checkbox"] {
        margin-right: 3px;
        vertical-align: middle;
        cursor: pointer;
    }
}
input {
    .set-placeholder();
    [type="checkbox"],
    [type="radio"] {
        margin-right: 3px;
        vertical-align: middle;
        cursor: pointer;
    }
    // placeholder, transition
    &[type="date"],
    &[type="date"]:hover,
    &[type="number"],
    &[type="password"],
    &[type="search"],
    &[type="tel"],
    &[type="text"],
    &.eng {
        .set-border-radius(@theme-border-radius);
        border: solid 1px @theme-input-border-color;
        max-width: 100%;
        background-color: #fff;
        appearance: none;
        -moz-appearance: none;
        -webkit-appearance: none;
        appearance: textfield;
        -moz-appearance: textfield;
        -webkit-appearance: textfield;
        &::-webkit-inner-spin-button {
            -webkit-appearance: none;
        }
    }
    // ime-mode
    &.number, &.spinner, &.tel, &[type="number"] {
        ime-mode: disabled;
    }
    &.spinner {
        -moz-appearance: button;
        -webkit-appearance: button;
        width: 80px;
        &::-webkit-inner-spin-button {
            -webkit-appearance: button;
        }
    }
}
input:invalid,
textarea:invalid {
    background-color: #f0dddd;
}
input[type="date"],
input[type="number"],
input[type="password"],
input[type="search"],
input[type="tel"],
input[type="text"],
select,
textarea {
    & when (@theme-mode-mobile = true) { // 모바일 사이트일 때
        display: block;
        width: 100%;
        padding: @theme-input-padding ;
        height: @theme-input-height;
        line-height: @theme-input-height;
    }
    & when (@theme-mode-mobile = false) {  // PC 전용 사이트일 때
        padding: 0 @theme-input-padding;
        width: @theme-input-width;
        height: @theme-input-height;
        line-height: @theme-input-height;
        &.xsmall { width: @theme-input-width-xsmall; }
        &.small { width: @theme-input-width-small; }
        &.large { width: @theme-input-width-large; }
        &.half { width: @theme-input-width-half; }
        &.xlarge { width: @theme-input-width-xlarge; }
        &.tel { width: 80px; }
    }
    .set-placeholder();
}

input, select, optgroup, textarea {
    color: @base-input-color;
    font: inherit;
    margin: 0;
    .set-focus-shadow();
    &.disabled {
        background-color: @theme-input-disabled-background-color;
        color: @theme-input-disabled-color;
    }
}

// input[type="file"]
.set-fly() {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    opacity: 0;
}
```

#### LESS
```less
.file-fake {
    input[type="file"] {
        .set-fly();
    }
    &.fake-a {
        position: relative;
        display: table;
        width: 100px;
        height: 30px;
        background-color: #333;
        label {
            display: table-cell;
            width: 100%;
            height: 100%;
            text-align: center;
            vertical-align: middle;
            color: #fff;
        }
        input[type="file"] {
            visibility: hidden;
        }
    }
    &.fake-b {
        label {
            position: relative;
            display: block;
            width: 50px;
            height: 50px;
            font-size: 0;
        }
        .icon {
            .set-icon(50px, 50px, 'temp/icon_file');
            width: 50px;
            height: 50px;
            border-radius: @base-border-radius;
            background-repeat: no-repeat;
            background-size: 100% auto;
        }
        input[type="file"] {
            cursor: pointer;
        }
    }
}

```


### Rating

`.set-rating(비활성화 색상, 활성화 색상)` 형식으로 클래스를 사용합니다.
기본 색상은 회색/노란색 입니다.

#### HTML
```html
<span class="rating">
    <input id="rating5" type="radio" name="rating" value="5">
    <label for="rating5">5</label>
    <input id="rating4" type="radio" name="rating" value="4">
    <label for="rating4">4</label>
    <input id="rating3" type="radio" name="rating" value="3">
    <label for="rating3">3</label>
    <input id="rating2" type="radio" name="rating" value="2" checked="checked">
    <label for="rating2">2</label>
    <input id="rating1" type="radio" name="rating" value="1">
    <label for="rating1">1</label>
</span>
```

#### LESS

```less
.set-rating(@color1: @disabled, @color2: @warning){
    overflow: hidden;
    display: inline-block;
    width: auto;
    height: 20px;
    input {
        margin-left: -999px;
    }
    label {
        position: relative;
        display: block;
        float: right;
        &:before {
            display: block;
            font-family: "fontium";
            content: "\e247";
            color: @color1;
            font-size: @theme-font-size-large;
            width: 20px;
            height: 20px;
            transition: opacity 0.2s linear;
        }
        &:hover:before, 
        &:hover ~ :before {
            content: "\e125";
            color: @color2;
        }
    }
    &:not(:hover) > :checked ~ label:before {
        content: "\e125";
        color: @color2;
    }
}
```

#### CSS
```less
 .rating{
    .set-rating();
    // .set-rating(비활성화 색상, 활성화);
}
```
