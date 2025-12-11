# Documentation for `message_handler.py`

## Function `send_to_web_server`

**Description:**

Send a message to the web server queue.

**Parameters:**

- `message`: Message data to send
- `client_id`: Optional client identifier for routing

## Function `send_streaming_chunk`

**Description:**

Send a streaming chunk to the web server queue.

**Parameters:**

- `chunk_text`: Partial text chunk to send
- `client_id`: Optional client identifier for routing
- `is_complete`: Whether this is the final chunk

## Function `check_incoming_messages`

**Description:**

Check for and return any incoming messages from the action queue.


