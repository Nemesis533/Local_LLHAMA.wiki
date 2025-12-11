# API Documentation: `admin_routes.py`

Admin Routes

Handles admin panel functionality including user management,
password resets, and permission management.

---

## `GET` /admin

**Description:** Render the admin panel page.

🔒 **Authentication Required:** Yes (login_required)

**Returns:** Rendered admin template

---

## `GET` /admin/users

**Description:** Get list of all users.

🔒 **Authentication Required:** Yes (login_required)

**Returns:** JSON response with user list or error

---

## `POST` /admin/users

**Description:** Create a new user.

🔒 **Authentication Required:** Yes (login_required)

**Returns:** JSON response with creation result

---

## `DELETE` /admin/users/<username>

**Description:** Delete a user.

🔒 **Authentication Required:** Yes (login_required)

**Parameters:**

- username Username of user to delete

**Returns:** JSON response with deletion result

---

## `POST` /admin/users/<username>/password

**Description:** Reset user password.

🔒 **Authentication Required:** Yes (login_required)

**Parameters:**

- username Username of user to reset password for

**Returns:** JSON response with new password or error

---

## `PUT` /admin/users/<username>/permissions

**Description:** Update user permissions.

🔒 **Authentication Required:** Yes (login_required)

**Parameters:**

- username Username of user to update permissions for

**Returns:** JSON response with update result

---

