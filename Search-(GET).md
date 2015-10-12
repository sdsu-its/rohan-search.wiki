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
    **Content:**

    ```
<table style="width:100%">
            <tr>
                <td class="column_header">File Name</td>
                <td class="column_header">File Size</td>
                <td class="column_header">Streaming Ticket</td>
            </tr>
            <tr>
                <td>MOSTLY_MARTHA.mp4</td>
                <td>563.16 MB</td>
                <td>
                    <button onclick="getEmail('MOSTLY_MARTHA.mp4', '/nas/streaming/faculty/ondemand/user/rebien_kristin/MOSTLY_MARTHA.mp4')">Email Streaming Ticket</button>
                </td>
            </tr>
        </table>
```

 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `No files found!`