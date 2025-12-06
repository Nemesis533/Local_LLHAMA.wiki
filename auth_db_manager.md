# Documentation for `db_manager.py`

## Function `__init__`

**Parameters:**

- `db_path:`: Path to SQLite database file. If None, uses default location.

## Function `_get_connection`


## Function `_init_database`


## Function `get_user_by_username`

**Parameters:**

- `username:`: Username to look up.

## Function `get_user_by_id`

**Parameters:**

- `user_id:`: User ID to look up.

## Function `update_last_login`

**Parameters:**

- `username:`: Username to update.

## Function `update_password`

**Parameters:**

- `username:`: Username to update.
- `new_password:`: New password (will be hashed).

## Function `check_password_reset_needed`


## Function `get_all_users`


## Function `create_user`

**Parameters:**

- `username:`: Username for new user.
- `password:`: Password (will be hashed).
- `is_admin:`: Whether user has admin privileges.
- `can_access_dashboard:`: Whether user can access dashboard.
- `can_access_chat:`: Whether user can access chat.
- `must_change_password:`: Whether user must change password on next login.

## Function `update_user_permissions`

**Parameters:**

- `username:`: Username to update.
- `is_admin:`: Admin status (None to skip).
- `can_access_dashboard:`: Dashboard access (None to skip).
- `can_access_chat:`: Chat access (None to skip).
- `is_active:`: Active status (None to skip).

## Function `reset_user_password`

**Parameters:**

- `username:`: Username to reset.
- `new_password:`: New password (will be hashed).
- `must_change:`: Whether user must change password on next login.

## Function `clear_password_change_flag`

**Parameters:**

- `username:`: Username to update.

## Function `delete_user`

**Parameters:**

- `username:`: Username to delete.

