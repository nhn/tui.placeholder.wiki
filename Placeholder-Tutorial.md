# v1.0.0

### Default Use Tutorial
Import script files below html code, auto generate virtual placeholde on browser isn't support native placeholder porperty.

```html
...
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="placeholder.js"></script>
...
```

If you add dynamically created <input> elements and want generate placeholder.

```javascript
var createdElems = document.getElementById('add-area').getElementsByTagName('input');

tui.component.placeholder(createdElems);
```
