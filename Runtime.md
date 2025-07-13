# Documentation for `Runtime.py`

## Function `monitor_messages`

**Description:**

Monitor and process messages from the queue including logs and commands.


## Function `setup_logging`

**Description:**

Configure logging with optional message queue handler.

**Parameters:**

- `message_queue`: Optional multiprocessing queue for remote logging.

## Function `resolve_base_path`

**Description:**

Determine absolute base path for the system.

**Parameters:**

- `base_path`: Custom base path or empty string to use script path.

## Function `start_local_web_service_process`

**Description:**

Start the local web dashboard in a separate process.

**Parameters:**

- `message_queue`: Queue used to send logs to web interface.
- `loader`: Settings loader used to share data with the web service.

## Function `log_duration`

**Description:**

Helper to time a function execution and print duration.

**Parameters:**

- `message`: Description of what is being measured.
- `func`: Callable function with no arguments.

## Function `main`

**Description:**

Main entry point for initializing and running the full Local LLHAMA system.


