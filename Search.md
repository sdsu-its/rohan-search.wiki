**Search**
----
  Search for files whose name matches those in the DB

* **URL**

  rest/search

* **Method:**

  `GET`
  
*  **URL Params**
 
  One of the following is required.

   `q=[string]` 

   `t=[string]` 

* **Data Params**

  `q` is the Exact File Name, must match exactly the filename in the DB to be returned.

  `t` is the File Title, must match a part (separated by a space or comma) of the file name.

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[{ id : 12, name : "Michael Bloom" }]`

 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `No files found!`