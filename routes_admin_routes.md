# Documentation for `admin_routes.py`

## Function `admin_required`

**Description:**

Decorator to require admin privileges.

**Parameters:**

- `f`: Function to decorate

## Function `generate_secure_password`

**Parameters:**

- `length:`: Length of password (default 12).

## Function `admin_panel`

**Description:**

Render the admin panel page.


## Function `get_users`

**Description:**

Get list of all users.


## Function `create_user`

**Description:**

Create a new user.


## Function `reset_password`

**Description:**

Reset user password.

**Parameters:**

- `username`: Username of user to reset password for

## Function `update_permissions`

**Description:**

Update user permissions.

**Parameters:**

- `username`: Username of user to update permissions for

## Function `delete_user`

**Description:**

Delete a user.

**Parameters:**

- `username`: Username of user to delete

