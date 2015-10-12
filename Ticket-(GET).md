Download Streaming Ticket

* **URL**

  rest/search

* **Method:**

  `GET`
  
*  **URL Params**
 
  One of the following is required.

   **Required:**

   `path=[string]` 
 
   `name=[string]`

* **Data Params**

  `path` is the absolute file path to the file, used to generate the streaming ticket.

  `name` is the name of the file, used to generate the streaming ticket.

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** Streaming Ticket (HTML)