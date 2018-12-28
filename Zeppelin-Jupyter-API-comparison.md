

|NoteBook operations| [Zeppelin](https://zeppelin.apache.org/docs/0.7.0/rest-api/rest-notebook.html#get-the-status-of-a-single-paragraph)| [Jupyter](https://github.com/jupyter/jupyter/wiki/Jupyter-Notebook-Server-API#Sessions-API)|
|---|---| --- |
|1.List notes| **/api/notebook** <br/><br/>This GET method lists the available notes on your server and returns the name and id of all notes.| **/api/contents/[path]/[file]** <br/><br/>This GET method returns a model for the base directory.<br/>**Note -** It lists the names of all the files and folders in the base directory unlike Zeppelin which lists only the notebooks.|
|2.Create note| **/api/notebook** <br/><br/>This POST method creates a new note using the given name or default name if none given.| **/api/contents/[path]** <br/><br/>This POST method creates a new file with name as "untitled".Name cannot be specified  while creating the file.<br/>**Note -** Instead of creating a note , a blank file without any extension is being created.|
|3.Get existing note information|**/api/notebook/[noteId]**<br/><br/>This GET method retrieves an existing note's information using the given id.|**/api/contents/[file]**<br/><br/>This GET method returns a model for the given file(or .ipynb notebook) in the base directory. |
|4.Delete a note|**/api/notebook/[noteId]**<br/><br/>This DELETE method deletes a note by the given note id.|**/api/contents/[path]/[file]**<br/><br/>Deletes a file or notebook in the given path .
|5.Clone a note|**/api/notebook/[noteId]**<br/><br/>This POST method clones a note by the given id and create a new note using the given name or default name if none given.|**/api/contents/[path]/[file]**<br/><br/>This POST method with body {"copy_from" : "OtherNotebook.ipynb"} creates a copy of other notebook in path.
|6.Create a new paragraph|**/api/notebook/[noteId]/paragraph**<br/><br/>This POST method create a new paragraph using JSON payload and returns id for the created paragraph.|**Nil**|
|7.Get a paragraph information|**/api/notebook/[noteId]/paragraph/[paragraphId]**<br/><br/>This GET method retrieves an existing paragraph's information using the given id.|**Nil**|
|8.Get the status of a single paragraph|**/api/notebook/job/[noteId]/[paragraphId]**<br/><br/>This GET method gets the status of a single paragraph by the given note and paragraph id.|**Nil**|
|9.Run a paragraph asynchronously|**/api/notebook/job/[noteId]/[paragraphId]**<br/><br/>This POST method runs the paragraph asynchronously by given note and paragraph id. This API always return SUCCESS even if the execution of the paragraph fails later because the API is asynchronous.|**Nil**|
|10.Run a paragraph synchronously|**/api/notebook/job/[noteId]/[paragraphId]**<br/><br/>This POST method runs the paragraph synchronously by given note and paragraph id. This API can return SUCCESS or ERROR depending on the outcome of the paragraph execution.|**Nil**|

**References**

* Zeppelin - https://zeppelin.apache.org/docs/0.7.0/rest-api/rest-notebook.html#apache-zeppelin-notebook-rest-api
* Jupyter - https://github.com/jupyter/jupyter/wiki/Jupyter-Notebook-Server-API#architecture-of-jupyter-notebook

