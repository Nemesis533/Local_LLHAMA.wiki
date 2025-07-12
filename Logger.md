# Documentation for `logger.py`

## Function `__init__`

**Description:**

Initializes the QueueLogger instance.

**Parameters:**

- `message_queue`: Optional queue to which processed log entries will be pushed.

## Function `write`

**Description:**

Processes incoming text message from stdout/stderr.

**Parameters:**

- `message`: The string to be logged.

## Function `flush`

**Description:**

Flushes the buffer and pushes any remaining data as a log entry.


## Function `pop_messages`

**Description:**

Retrieves and clears the internal log message list.


