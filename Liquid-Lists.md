## Attributes: ##

Below is a list with all the attributes we can use with a lists object:

```liquid
1. lists.list_url.rows (returns an array of list row drops)

```

## Templates ##
The lists object is available in all templates.

See [Lists snippets](Liquid-Lists-Snippets)

## Single rows ##

### Attributes of list object: ###

```liquid
1. list.column_name   # returns the value of that column
2. list.list_name     # returns the name of the list
3. list.rows          # returns an array of list rows
```

### Templates ###

The url for single rows is `/l/:list_url/:id`.

The template hierarchy for single list rows are:

* `lists.{:list_url}.tpl`
* `lists.tpl`

In these templates we have direct access to the list object.

To display current list attributes in template use:

```
{{ list.method_name }}
{{ list.list_name }}
```

See [Lists snippets for examples of accessing row values](Liquid-Lists-Snippets)


## CSV-import ## 

It is possible to upload a csv-file to create several list rows in one go.

The minimal liquid to support this is a POST with the file in `row_file`:

```
{% wm3form lists.enkel.row_upload_path, enctype="multipart/form-data" %}
<label>Fil med rader: <input name="row_file" type="file" accept="text/csv"></label>
<input type="submit" value="Skapa rader">
{% endwm3form %}
```

This requires that the file has a header with the exact same names as the columns to be imported. A template file can be downloaded from `<a href="{{lists.enkel.row_upload_template_path}}">Ladda ner mall</a>`. It will have all writable columns as header and the type of the column in the first row.

For the "enkel" list of these examples:
```
namn,bild,mejl
text,file,text
```

### Column mapping

If the headers of the file doesn't map directly to column names, it is possible to provide a mapping. The list `key` are the headers in the file and `column` are the names of the columns.

```
{% wm3form lists.enkel.row_upload_path, enctype="multipart/form-data" %}
<table>
    {% for column in lists.enkel.columns_writeable %}
    {% assign input_id = column | uuid %}
    <tr>
        <th><label for="{{input_id}}">{{ column }}:</label></th>
        <td><input name="key[]" type="text" id="{{input_id}}" value="{{ column }}">
            <input name="column[]" type="hidden" value="{{ column }}">
        </td>
    </tr>
    {% endfor %}
</table>
<div>
    <label>Fil med rader: <input name="row_file" type="file"
                                                    accept="text/csv"></label>
</div>
<input  type="submit" value="Skapa rader">
{% endwm3form %}
```

If there is no header in the csv file send in the `no_headers` field.

```
<label>Nycklar är index:<input name="no_headers" type="checkbox"></label>
```

In this case the mapping above must be provided, and the keys are the index of the csv column.

If some column needs to be skipped, either set it to a non-existant column or don't include it. Any columns that don't correspond to a writable column are ignored.

### Default

The `default` field provides values where the csv doesn't.

```
{% wm3form lists.enkel.row_upload_path, enctype="multipart/form-data" %}
<input name="default[namn]" type="hidden" value="Ej angett">
<label>Fil med rader: <input name="row_file" type="file" accept="text/csv"></label>
<input type="submit" value="Skapa rader">
{% endwm3form %}
```

Any list row created will have `namn`="Ej angett" if the column in the csv is blank or the column is missing.  

### Required columns

Columns can be required by setting the columns in `require`.

```
{% wm3form lists.enkel.row_upload_path, enctype="multipart/form-data" %}
<input name="require[]" value="namn" type="hidden">
<label>Fil med rader: <input name="row_file" type="file" accept="text/csv"></label>
<input type="submit" value="Skapa rader">
{% endwm3form %}
```

Here any row that doesn't provide a name will be skipped.

### Owners

Owners can be set in the same way as for individually created rows, by setting `owner_ids`.

```
{% wm3form lists.enkel.row_upload_path, enctype="multipart/form-data" %}
<input type="hidden" name="owner_ids[]" value="57286"/>
<label>Fil med rader: <input name="row_file" type="file" accept="text/csv"></label>
<input type="submit" value="Skapa rader">
{% endwm3form %}
```

### Redirect

Normally the request will redirect to the list page but this can be changed with `redirect_to`.

```
{% wm3form lists.enkel.row_upload_path, enctype="multipart/form-data" %}
<input type="hidden" name="redirect_to" value="{{ request.path }}"/>
<label>Fil med rader: <input name="row_file" type="file" accept="text/csv"></label>
<input type="submit" value="Skapa rader">
{% endwm3form %}
```


### Files

Files will be downloaded to the media archive normally.

If for some reason it is preferred to just store the url in the field, set `no_downloads`.   

```
<input name="no_downloads" type="hidden" value="on">
```

### Useful list drop fields 

```liquid
row_upload_path            # The path to POST a csv file for upload
row_upload_template_path   # The path to GET a csv file to use as a template
row_download_path          # The path to GET a csv file of all rows
columns_all                # A list of all columns
columns_readable           # A list of all readable columns
columns_writeable          # A list of all writeable columns
```
