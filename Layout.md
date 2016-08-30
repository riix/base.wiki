### 기본 레이아웃 구성 HTML

#### Head

```html
<!DOCTYPE html><html lang="ko" class="no-js">
<head>
<meta charset="utf-8" />
<meta http-equiv="X-UA-Compatible" content="IE=edge" />
<meta http-equiv="content-language" content="kr" />
<meta http-equiv="imagetoolbar" content="no" />
<meta name="viewport" content="width=1024" />
<!-- meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no" / -->
<meta name="format-detection" content="telephone=no" />
<meta name="title" content="{{ 웹사이트이름 }}" />
<meta name="description" content="{{ 웹사이트설명 }}" />
<meta name="copyright" content="{{ 웹사이트저작권정보 }}" />
<title>BASE</title>
<link rel="publisher" href="http://epasscni.com" />
<link rel="stylesheet" href="../css/normalize-4.1.1.custom.css" />
<link rel="stylesheet" href="../css/fontium.css" />
<link rel="stylesheet" href="../css/module.css" /><!-- less compiled css -->
<link rel="stylesheet" href="../css/plugin.css" />
<link rel="stylesheet" href="../css/style.css" /><!-- less compiled css -->
<link rel="stylesheet" href="../css/additional.css" />
<script>document.documentElement.className = document.documentElement.className.replace(/\bno-js\b/,'js');</script>
<script src="../js/lib/modernizr-custom.js"></script>
<!--[if (gte IE 6)&(lte IE 8)]>
    <script src="../js/lib/jquery-1.11.2.min.js"></script>
<![endif]-->
<!--[if (gt IE 8)|!(IE)]> <!--> <script src="../js/lib/jquery-2.1.3.min.js"></script> <!--<![endif]-->
<script>window.jQuery || document.write('<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js"><\/script>')</script>
<style type="text/css">
<!--
-->
</style>
</head>
```

#### Body

```html
<body class="page-default">
<div id="skipToContent"><a href="#content"><span>본문으로 건너뛰기</span></a></div>

<h1 class="sr-only">{{ 웹사이트 이름 }}</h1>

<div id="container"><!-- container -->

    <div id="header"></div><!-- // header -->

    <div id="wrapper"><!-- wrapper -->

        <div id="innerWrapper"><!-- innerWrapper -->

            <div id="aside"><!-- aside -->

                <h2 class="sr-only">{{ 헤더 영역 }}</h2>

                <div id="lnb"><!-- lnb -->
                    lnb
                </div><!-- // lnb -->

            </div><!-- // aside -->

            <div id="content"><!-- content -->

                <h2 class="sr-only">{{ 본문 영역 }}</h2>

                <div id="inner"><!-- inner -->

                    <br />

                    <a href="#!" class="js-test"><span>test</span></a>

                    <div class="bottom-spacer" aria-hidden="true"></div>

                </div><!-- // inner -->

            </div><!-- // content -->

            <div id="skyscraper"></div><!-- // skyscraper -->

        </div><!-- // innerWrapper -->

    </div><!-- // wrapper -->

    <div id="footer"></div><!-- // footer -->
    
</div>

<script src="../js/min/plugin.min.js"></script>
<script src="../js/min/app.min.js"></script>
<script src="../js/min/module.min.js"></script>
<script>
// independent script
(function($){

    var $document = $(document);

    $document.ready(function(){

    });

})(window.jQuery);
</script>
</body>
</html>
```
