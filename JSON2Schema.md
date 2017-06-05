The JSON-Editor written by Jeremy Dorn needs a JSON Schema to define the required valid input for the JSON file processed with the editor. The tool ___json2schema.html___ runs entirely in the browser and creates a JSON schema.
* You can start the JSON2Schema tool directly via [https://niebert.github.io/json-editor/dbedit/json2schema.html](https://niebert.github.io/json-editor/dbedit/json2schema.html) or
*  you can populate the JSON input via a [HTML form submission](https://niebert.github.io/json-editor/doc4json2schema.html) to the URL

      	<form action="plugins/json2schema.html" method="get" target="_blank">
           <textarea name="jsoninput" rows="5" cols="85">
                   {
                      "name":"John Miller",
                      "color":"#3412AB",
                      "age": 35,
                      "male": true
                   }
           </textarea>
           <br>
           <input type="submit">
      	</form>
 