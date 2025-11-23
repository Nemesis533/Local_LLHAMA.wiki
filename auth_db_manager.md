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


