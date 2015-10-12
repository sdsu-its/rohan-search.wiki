Search for files whose name matches those in the DB

* **URL**

  rest/search

* **Method:**

  `POST`
  
*  **URL Params**

  None.

* **Data Params**

  One of the following is required, if both are provided, the query will have priority.

  Encode the payload as a "x-www-form-urlencoded".  

  `query` is the Exact File Name, must match exactly the file name in the DB to be returned.

  `title` is the File Title, must match a part (separated by a space or comma) of the file name.

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

```
[
    {
    "file_name": "4d_Martha_and_the_Vandellas.mp4",
    "file_path": "/nas/streaming/faculty/ondemand/user/yeager_bill/mp4/4d_Martha_and_the_Vandellas.mp4",
    "file_size": "16.17 MB",
    "public_link": "http://video.sdsu.edu/nas/user/yeager_bill/mp4/4d_Martha_and_the_Vandellas.mp4",
    "ticket_link": "/ticket?path=/nas/streaming/faculty/ondemand/user/yeager_bill/mp4/4d_Martha_and_the_Vandellas.mp4&name=4d_Martha_and_the_Vandellas.mp4"
    }
  ]
```

 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `[]`