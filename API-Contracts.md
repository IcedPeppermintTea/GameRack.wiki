## login route (/)
This endpoint handles user authentication. Submit credentials via a `POST` request with form-data to log in.

**URL:** `http://127.0.0.1:5000/`
**Method:** `POST`

---

### Request Body (form-data)

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `username` | text | The user's username | `Arlen1` |
| `password` | text | The user's password | `Arlen13!` |

---

### Response

- **Status:** `200 OK`
- **Content-Type:** HTML page

The response returns an HTML page indicating the result of the login attempt:

- **Success:** The user is authenticated and redirected or shown a success page.
- **Failure:** An error message is displayed within the HTML, e.g.:
  ```
  <p>The Password entered is incorrect</p>
  ```

## signup route 
Creates a new user account on the GamesRack platform.

**Method:** `POST`  
**URL:** `http://127.0.0.1:5000/signup`

---

### Request Body (form-data)

| Key                | Type   | Required | Description                                      |
|--------------------|--------|----------|--------------------------------------------------|
| `username`         | text   | Yes      | The desired username for the new account.        |
| `password`         | text   | Yes      | The password for the new account.                |
| `confirmed_password` | text | Yes      | Must match `password` to confirm the new account.|

---

### Responses

| Status | Description                                                                 |
|--------|-----------------------------------------------------------------------------|
| `200`  | Registration successful. Returns an HTML page welcoming the new user.       |

---

### Notes

- On success, the user is redirected to the GamesRack home page and greeted by their username.
- The `password` and `confirmed_password` fields must match for registration to succeed.