Very often, when JSON data contains larger text elements, the text is edited with specialized editors (like [ACE](https://ace.c9.io/)). Especially when you want to use the JSON editor offline and use ACE without internet connectivity, the required editor ACE, font-awesome and JQuery had to be available on your device as well.
This page provides an example to achieve integrate the ACE editor with JSON Editor. All you have to do is:
* assume your JSON editor is installed in  ___json_editor/___
* download [Font Awesome](https://github.com/FortAwesome/Font-Awesome/archive/master.zip)
* unzip folder an store in folder of you JSON editor, e.g. ___json_editor/font-awesome-4.7.0/___
* download [ACE Editor](https://github.com/ajaxorg/ace/archive/master.zip)
* unzip zip-file and copy subdirectory ___lib/ace___ into you JSON editor folder as ___json_editor/ace/___
* embed the libraries and CSS into the header.
* Download [JQuery](https://jquery.com/download/) and uncompress JQuery in the subdirectory of your JSON editor.
* Create a JSON Schema for a JSON with [json2schema.html](https://niebert.github.io/json-editor/doc4json2schema.html)

***

**Example Header:**
```html
    <head>
      <meta charset="utf-8" />
      <title>JSON Editor for ACE</title>
      <!-- JQuery CSS -->
      <link href="../jquery/jquery-ui.css" rel="stylesheet">
      <!-- Bootstrap Core CSS -->
      <link href="css/bootstrap.min.css" rel="stylesheet">
      <!-- Font-Awesome CSS -->
      <link href="font-awesome-4.7.0/css/font-awesome.min.css" rel="stylesheet">

      <script src="ace/src-noconflict/ace.js" type="text/javascript" charset="utf-8"></script>
      <script>
        // Set the default CSS theme and icon library globally
        JSONEditor.defaults.theme = 'bootstrap3';
        JSONEditor.defaults.iconlib = 'fontawesome4';
        JSONEditor.plugins.ace.theme = 'xcode';
      </script>    
    </head>
    ....
```
At the end of the JSON editor import JQuery assuming that you downloaded JQuery and stored the uncompressed ZIP in the subdirectory ___json_editor/jquery/___
```html
        ....
        <script src="jquery/external/jquery/jquery.js" type="text/javascript"></script>
      </body>
    </html>
```