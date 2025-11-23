# Documentation for `auth_manager.py`

## Function `__init__`

**Parameters:**

- `db_path:`: Path to SQLite database file. If None, uses default location.

## Function `verify_credentials`

**Parameters:**

- `username:`: Username to verify.
- `password:`: Password to verify.

## Function `get_user_by_id`

**Parameters:**

- `user_id:`: User ID to look up.

## Function `validate_password_strength`

**Parameters:**

- `password:`: Password to validate.

## Function `change_password`

**Parameters:**

- `username:`: Username for password change.
- `old_password:`: Current password for verification.
- `new_password:`: New password to set.

