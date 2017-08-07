Every Style or Script is added to DOM just one time, the parser does it based on the **tpl** attr `tpl="identifier"`, if the identifier was already used* then it will be skipped

`*` The parser check it up to bottom<br>
`*` If for some reazon you want repeat the same code various times just set the tpl attr equals to "@loop" `tpl="@loop"`

### Append Style
```html
<style tpl="someStyle" tpl-style>
    body { background: red; }
</style>
```
### Append Javascript
```html
<script tpl="someScript" tpl-script>
    console.log('hi')
</script>
```

### Append Javascript URL
```html
<script tpl="someFramework" src="//cdn.com/framework.min.js" tpl-require></script>
```

### Append Style URL
```html
<link tpl="someLibrary" href="//cdn.com/library.min.css" tpl-require>
```