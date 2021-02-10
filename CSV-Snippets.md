We don't have any WM3 native way to handle Excel, but it is easy to implement a JavaScript solution.

    # This function takes a file input and returns a Promise that contains a workbook from
    # https://github.com/sheetjs/sheetjs
    #
    # In testing the following cdn was used:
    # <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.14.2/xlsx.full.min.js" integrity="sha512-s9HUjkRt5sfoQUZsrkZdlGcAZObw5w8jvEMwospDQvj3t3Z+x3jUgsSrBWZKX3fQioMfaDlPH4ZoxnqP5lIKnQ==" crossorigin="anonymous"></script>
    # Note that verion 0.14.2 is used here, as the latest version appeared to have a bug.
    readFile = (fileElement) ->
      new Promise((resolve) ->
    # Read the file from the input, common HTML5 file api
        files = fileElement.files
        f = files[0]
        reader = new FileReader()
        reader.onload = (e) ->
          data = new Uint8Array(e.target.result)
          # Convert the file to the in browser version of a spread sheet
          workbook = XLSX.read(data, {type: "array"})
    
          # Do something with workbook here
          resolve(workbook)
    
        reader.readAsArrayBuffer(f)
      )
    
    # Small helper function so that the same name can be used in both following functions.
    sheetKeyFor = (name) ->
      "#{name}_sheet"
    
    # Excel; and other formats; have more than one sheet. Let's give the user the option to select which sheet to use.
    # First add an event listener for the inputs we are interested in.
    $(document).on("change", "input[data-excel-upload]", (e) ->
      target = e.target
      # Now the user has uploaded a file.
      # The attribute data-excel-buttons is set to the id of the element we want the sheet selector to appear in.
      buttonEl = $("#" + target.dataset.excelButtons)
      if buttonEl
    # Parse the file
        readFile(target).then((workbook) ->
          buttonEl.show() # Sheet selector starts out hidden and empty.
          buttonEl.empty() # empty it anyway, in case a new file is uploaded.
          tableContainer = document.createElement("div") # Let's show the data to the user.
          # Create a radio button for each sheet name in the book
          workbook.SheetNames.forEach(
            (sheetName) ->
              newButton = $("""
                  <label>#{sheetName}: <input type="radio" name="#{sheetKeyFor(target.name)}" value="#{sheetName}"></label>
              """)
              # When the user selects a sheet, show the data.
              newButton.on("change", (e) ->
                tableContainer.innerHTML = XLSX.utils.sheet_to_html(workbook.Sheets[sheetName])
              )
              buttonEl.append(newButton)
          )
          buttonEl.append(tableContainer)
        ))
    
    
    # We need to convert the files to csv before the form is posted.
    $(document).on("submit", "form[data-excel-upload-form]", (event) ->
      # I couldn't find a way to directly update the file inputs, so we need to handle the POST ourselves.
      event.preventDefault()
      # Create a FormData; this is standard HTML/JavaScript
      data = new FormData(this)
      # Any input[data-excel-upload] contains a file we want to convert to csv
      ps = $.makeArray($(event.target).find("input[data-excel-upload]").map((i, el) ->
      # Find the key the file should be POST:es under.
        key = el.name
        readFile(el).then (workbook) ->
          # If we have selected a sheet, use that. Otherwise just use the first sheet.
          sheetName = data.get(sheetKeyFor(key)) || workbook.SheetNames[0]
          # Remove the old "excel" file from the payload.
          data.delete(key)
          # convert the file to csv
          csv_data = XLSX.write(workbook, {bookType: 'csv', bookSST: false, type: 'string', sheet: sheetName})
          # create a Blob for the FormData object
          blob = new Blob([csv_data], {type: 'text/csv'});
          data.append(key, blob, "excel-file-upload.csv")
      ))
      # Wait for all the files to be converted
      Promise.all(ps).then ->
        # Make the post
        $.ajax(
          url: event.target.action,
          type: "POST",
          data: data,
          processData: false,
          contentType: false,
        # Then, you probably want to do something exciting!
        ).then -> document.location = document.location)
