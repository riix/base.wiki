## Import

모든 LESS 자원에 반드시 포함되어야할 LESS 자원

```
./import/_mixins.less // LESS Mixins
./import/_mixins_crossbrowser.less // 크로스브라우징 처리
./import/_mixins_responsive.less // 반응형 웹 처리
./import/_helpers_non_responsive.less // CSS 헬퍼
./import/_helpers_responsive.less // 반응형 웹 CSS 헬퍼
./import/_base.less // 사이트 기본 설정
```

## Theme

추후 테마 역할로 기능하기 위한 장치

```
// 테마 설정
// _base.less 를 기본값으로 인정하고 필요에 따라 변형
./theme/_theme_default.less
```

## Base

기초 CSS 자원

```
./base/_font.less // 글꼴 설정
./base/_reset.less // HTML 기본 속성 초기화, WYZWIG 환경을 고려해 최소의 기능만 작동
./base/_grid.less // CSS Grid System
./base/_responsive.less // 반응형 웹 대응
./base/_common.less // 공통 요소
./base/_device.less // 장치에 따른 분기 설정
./base/_ie.less // MS IE 오래된 브라우저 대응
./base/_mobile.less // 모바일 기기 대응
./base/_print.less // 인쇄화면
./base/_text.less // 기본 텍스트 요소 설정
```
## Layout

전체 레이아웃에 영향을 기치는 요소들에 대한 CSS 자원

```
./layout/_layout.less // 레이아웃 기본
./layout/_navigation.less // 네비게이션 관련
```

## Plugin

```
./plugin/_alertify.less // 플러그인 
```

## Component
```
./component/_badge.less
./component/_bbs.less
./component/_breadcrumb.less
./component/_button.less
./component/_close.less
./component/_code.less
./component/_comment.less
./component/_devider.less
./component/_form.less
./component/_frame.less
./component/_hover.less
./component/_icon.less
./component/_jumbotron.less
./component/_label.less
./component/_list.less
./component/_media.less
./component/_pagination.less
./component/_progress.less
./component/_step.less
./component/_tab.less
./component/_table.less
./component/_thumbnail.less
./component/_transition.less
```

## Module
```
./module/_overlay.less
./module/_datepickr.less
./module/_tooltip.less
./module/_indicator.less
./module/_parallax.less
./module/_notify.less
./module/_modalr.less
./module/_modalr.fx.less
./module/_fxSlidr.fx.less
./module/_fxSlidr.less
./module/_tabSlidr.less
./module/_productViewr.less
```