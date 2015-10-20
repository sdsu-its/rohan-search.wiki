Send an Email to the supplied email with the Streaming Ticket attached as well as directions on how to add the file to their Blackboard Course.

* **URL**

  rest/email

* **Method:**

  `GET`
  
*  **URL Params**
 
  **Required:**

   `attach=[string]`   

   `email=[string]` 

   `path=[string]` 
 
   `name=[string]`

* **Data Params**

  `attach` denotes whether or not to attach the original file (if it does not use a streaming ticket) 

  `email` is the Email address to which the email will be sent

  `path` is the absolute file path to the file, used to generate the streaming ticket.

  `name` is the name of the file, used to generate the streaming ticket.

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** ` `

 
* **Error Response:**

  * **Code:** 500 Internal Server Error <br />
    **Content:** ` `