# Documentation for `queue_manager.py`

## Function `get_queue`

**Description:**

Get a specific queue by name.

**Parameters:**

- `name`: Queue name identifier

## Function `clear_queue`

**Description:**

Safely clear all items from a queue.

**Parameters:**

- `queue`: Queue to clear
- `log_prefix`: Optional prefix for logging

## Function `put_safe`

**Description:**

Safely put an item into a queue with error handling.

**Parameters:**

- `queue`: Queue to put item in
- `item`: Item to queue
- `timeout`: Timeout for the operation
- `log_prefix`: Optional prefix for logging

## Function `get_safe`

**Description:**

Safely get an item from a queue with error handling.

**Parameters:**

- `queue`: Queue to get item from
- `timeout`: Timeout for the operation
- `log_prefix`: Optional prefix for logging

