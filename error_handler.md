# Documentation for `error_handler.py`

## Function `log_error`

**Parameters:**

- `prefix`: Log prefix (e.g., "[MyClass]")
- `error`: Exception instance
- `level`: LogLevel for the message
- `context`: Additional context description

## Function `handle_with_log`

**Parameters:**

- `prefix`: Log prefix for error messages
- `level`: LogLevel for error logging
- `context`: Additional context description
- `reraise`: If True, re-raises exception after logging
- `exceptions`: Tuple of exception types to catch

## Function `handle_with_fallback`

**Parameters:**

- `prefix`: Log prefix for error messages
- `fallback`: Value to return on exception
- `level`: LogLevel for error logging
- `context`: Additional context description
- `exceptions`: Tuple of exception types to catch

## Function `handle_with_callback`

**Parameters:**

- `prefix`: Log prefix for error messages
- `callback`: Function to call on exception (receives exception as arg)
- `level`: LogLevel for error logging
- `context`: Additional context description
- `exceptions`: Tuple of exception types to catch

## Function `catch_and_log`

**Parameters:**

- `prefix`: Log prefix for error messages
- `level`: LogLevel for error logging
- `context`: Additional context description
- `suppress`: If True, suppresses exception; if False, re-raises
- `exceptions`: Tuple of exception types to catch

## Function `handle_route`

**Parameters:**

- `success_status`: HTTP status code for successful responses
- `error_status`: HTTP status code for error responses
- `log_prefix`: Log prefix for error messages

## Function `retry_with_backoff`

**Parameters:**

- `max_retries`: Maximum number of retry attempts
- `initial_delay`: Initial delay between retries (seconds)
- `backoff_factor`: Multiplier for delay on each retry
- `prefix`: Log prefix for retry messages
- `exceptions`: Tuple of exception types that trigger retry

