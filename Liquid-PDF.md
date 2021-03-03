Almost any page can be turned into a PDF simply by appending ".pdf" to the url.

By default this is equivalent to simply printing the page to a pdf but there are features to make it more adapted to the PDF format.

First the `request` drop has the "format" property. This can be used to hide or show parts of the page based on the format requested. Normally the format is "html", which means that `request.format.html?` is true; if the request is for a pdf `request.format.pdf?` will be true.

For instance to hide the shopping cart in pdf-files:

```
{% unless request.format.pdf? %}
  <a href="/shop">Varukorg</a>
{% endunless %}
```

### Pages

Pages can have an entirely different template for pdf; simply name a template the same as the template for the page and append ".pdf" .

### Products

Products require a specific pdf template, just select the "pdf" option for the shop template.

### Lists

Most PDF files get their name from the url and so do list rows. However since list row may not have that column it can also be specifically set with the column "pdf_file_name".

### Debug mode

By appending the parameter "debug-pdf", id est going to the url "https://your-pdf-page.pdf?debug-pdf", you can see the raw html used to generate the pdf.

### More control

You can embed parameters in the html itself. You do this by adding a meta-elements. Available parameters are:

| property         | example content  |    |
|------------------|------------------|----|
| orientation      | Landscape        |    |
| page_size        | A4, Letter       |    |
| pdf              | yellow-blue      | This is the file name the pdf will get.   |
| page_height      | 100mm            |    |
| page_width       | 20cm             |    |
| margin.top       | 10mm             |    |
| margin.bottom    | 10mm             |    |
| margin.left      | 10mm             |    |
| margin.right     | 10mm             |    |
| header.selector  | #header          |    |
| footer.selector  | #footer          |    |

```
<meta name="wm3:pdf" property="page_width" content="100mm">
<meta name="wm3:pdf" property="page_height" content="100mm">
```

The meta properties will override all other means of control. Right now that only applies to the file name.

Note that while meta-elements technically must be in the head, neither wm3 nor most browsers actually care.

Some of the properties may conflict with each other, for instance setting `page_height` at the same tile as `footer.selector` will break the pdf. 

#### Header and footer

wikedpdf can be directed to add headers and footers to the pages of the pdf. The way to use this functionality is to set a css-selector in the appropriate meta-element, "header.selector" or "footer.selector".

The header and footer of a page are implemented as completely independent html documents in the pdf-generator but they are still part of the same template in WM3.

When WM3 creates a pdf, it will remove the selected element from the document and put it in it's own html5 document.

In the header and footer there is some extra utility.

Any element with the class "frompage", "topage", "page", "webpage", "section", "subsection" or "subsubsection" will have its content replaced with that value; `<span class="page"></span>` will be filled with the page number for instance.

The body of the document will get the class "page-x", where `x` is the page number. This could be used to hide the footers on "page-1" with some simple css for instance.

If anything more than that needs to be done, there is always the option to include JavaScript in the header or footer. The values for page number et cetera can be read by calling the `readValues()` function. The simplest way to see what values are available is to add a script to show them in the header or footer:

    <script>
        document.write(“<pre>“)
        document.write(JSON.stringify(readValues(), null, 2))
        document.write(“</pre>“)
    </script>

##### Footer example

    <!-- Direct WM3 to use #footer for the pdf footer. -->
    <meta name="wm3:pdf" property="footer.selector" content="#footer">
    <!-- #footer will not be in the final pdf, so ensure it is not in the html version either. -->
    <div style="display:none">
        <div id="footer">
            <style>
                /* Dont show the footer on the first page. */
                body.page-1 { display: none; }

                /* Make the page numbers bold. */
                #footer .page, #footer .topage { font-weight: bold; }
            </style>
            Page <span class="page"></span> of <span class="topage"></span>
        </div>
    </div>


It's a bit awkward to add css as an inline style element; this will affect the whole page in the html version as it is _not_ removed there. Make sure you only use styles that will only affect the pdf.

