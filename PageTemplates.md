## AJAX Templates

Pages have a template assigned to them in the edit form and this template (in the following referred to as  page template) is used when rendering the page. However if the page url is access through a JSON or JS request, the server will try to find a template with the page template name plus '.ajax' and use it instead. This can be used to load only partial content of the page. If no such template is found, the page template is used.

Here is an example:    
```
Page template name: 'default', extension/type: 'tpl', final name: 'default.tpl'    
Page ajax template name: 'default.ajax', extension/type: 'tpl', final name: 'default.ajax.tpl'
```