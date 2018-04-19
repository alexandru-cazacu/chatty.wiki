**POST Chat**
----
  Returns json data about a single user.

* **URL**

  /users/chats

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   ``

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : 12, name : "Michael Bloom" }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{}`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{}`
