### placeholder 컴포넌트는 무엇인가요?

먼저 ```placeholder```에 대해서 설명합니다.  
```placeholder```는 html5에서 지원하는 속성으로 ```<input>``` 태그에 '무엇'을 입력해야 하는지 힌트 텍스트에 해당합니다.

다음과 같이 태그에 ```placeholder``` 속성을 사용할 수 있습니다.

```html
<input type="text" placeholder="아이디를 입력하세요." />
<input type="password" placeholder="비밀번호를 입력하세요." />
```

IE9 이하에서는 ```placeholder``` 속성을 적용하더라도 화면상에 보여지지 않으며,  
IE10,11에서는 ```placeholder``` 속성을 사용할 수 있지만 태그에 포커싱되면 ```placeholder```에 설정된 내용이 사라지는 이슈가 있습니다.

이러한 문제점들을 해결하기 위해 **placeholder 컴포넌트**가 만들어졌습니다.

이제 IE7~11에서도 ```placeholder```를 사용할 수 있습니다.


### placeholder 컴포넌트는 어떻게 사용하나요?

**Step 1. html 페이지에서 관련 스크립트 파일들을 로드합니다.**
```html
....
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="component-placeholder.js"></script>
....
```

**Step 2. 다음 3가지 방법으로 placeholder를 생성하는 함수를 호출해 생성합니다.**

* 방법 1. Step 1번의 파일들을 로드하고 html이 끝나는 시점에 호출 스크립트를 추가할 수 있습니다.
```html
<html>
   <head></head>
   <body>
      ....
      <script type="text/javascript">
          tui.component.placeholder.generate();
      </script>
   </body>
</html>
```

> 위 방법은 가장 빠르게 placeholder를 생성할 수 있지만 `<input>`에 글자를 입력한 후 페이지 뒤로 가기가 발생하면 입력한 글자와 placeholder가 겹칠 수 있습니다. 이 때 페이지 로드가 끝나는 시점에서 `hideOnInputHavingValue` API를 호출합니다. 아래를 참고하세요. 

```javascript
tui.component.placeholder.generate();
 
$(document).ready(function() {
    tui.component.placeholder.hideOnInputHavingValue();
});
``` 
* 방법 2. 네이티브 자바스크립트를 사용할 경우 페이지 onload 이벤트 완료 시점에서 호출할 수 있습니다.
(이미지 파일까지 모두 로드된 후 placeholder가 생성됩니다)
```javascript
function makePlaceholder() {
    tui.component.placeholder.generate();
}

if (window.addEventListener) { 
    window.addEventListener('load', makePlaceholder, false);
} else if (window.attachEvent) { 
    window.attachEvent('onload', makePlaceholder);
} else if (window.onLoad) {
    window.onload = makePlaceholder;
}
```

* 방법 3. jQuery를 사용할 경우 페이지 로드 함수에서 호출할 수 있습니다.
(2번의 방법보다 빠르고 안정적으로 placeholder를 생성할 수 있습니다)
```javascript
$(document).ready(function() {
    tui.component.placeholder.generate();
});
```

#### 동적으로 생성된 태그에 placeholder를 넣고 싶다면 어떻게 해야되나요?
placeholder를 생성하는 함수의 매개변수로 **동적으로 생성된 태그 리스트**를 넘기면 자동으로 생성됩니다.

그리고 placeholder가 생성된 태그를 삭제할 때 꼭 `tui.component.placeholder.remove()` API를 호출해 placeholder를 지워야 정상 동작합니다.

자세한 사용 방법은 다음 [샘플 페이지](https://nhnent.github.io/tui.component.placeholder/latest/tutorial-sample2.html)를 참고하세요.