# Documentation for `thread_manager.py`

## Function `register_thread`

**Description:**

Create and start a new thread.

**Parameters:**

- `name`: Name identifier for the thread
- `target`: Target function to run
- `args`: Arguments to pass to target
- `daemon`: Whether thread is a daemon

## Function `stop_all`

**Description:**

Signal all threads to stop and wait for them.

**Parameters:**

- `log_prefix`: Optional prefix for logging

## Function `is_stopping`

**Description:**

Check if stop has been requested.


## Function `reset`

**Description:**

Reset the stop event for restart.


