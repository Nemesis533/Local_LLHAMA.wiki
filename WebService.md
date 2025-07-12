# Documentation for `WebService.py`

## Function `__init__`

**Description:**

Constructor for LocalLLHAMA_WebService.

**Parameters:**

- `host`: IP address to bind the Flask app to. Default is '0.0.0.0'.
- `port`: Port number for the Flask app. Default is 5001.
- `message_queue`: Optional queue for receiving log messages asynchronously.

## Function `_register_routes`

**Description:**

Registers all Flask HTTP routes for the web service.


## Function `_is_ip_allowed`

**Description:**

Checks if the given IP address is allowed to access the service.

**Parameters:**

- `ip`: The remote IP address as a string.

## Function `_safe_process`

**Description:**

Validates that process info is accessible without raising exceptions.

**Parameters:**

- `proc`: A psutil.Process instance.

## Function `_start_log_listener`

**Description:**

Starts a background thread that listens for log messages from the queue.


## Function `run`

**Description:**

Starts the Flask web server.


## Function `index`

**Description:**

Serves the main dashboard HTML page.


## Function `get_settings`

**Description:**

Returns the current settings JSON.


## Function `save_settings`

**Description:**

Saves incoming settings JSON to a file.


## Function `check_local_llm`

**Description:**

Checks if a process named 'local_llm' is currently running.


## Function `view_stdout`

**Description:**

Returns current contents of the stdout log buffer.


