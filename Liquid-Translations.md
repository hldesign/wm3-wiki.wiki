```liquid
<script>
  window.i18n = {{ site.translations | jsonify }};
</script>
```

```js
i18n['my_key'];
```