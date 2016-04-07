# v1.0.0

### Import script files below html code
```html
...
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="placeholder.js"></script>
...
```

### If you add dynamically created <input> element and want generate placeholder

```javascript
var createdElems = document.getElementById('add-area').getElementsByTagName('input');

tui.component.placeholder(createdElems);
```
