```liquid
<script>
  window.i18n = {{ site.translations | jsonify }};
</script>
```

```
i18n['my_key'];
```