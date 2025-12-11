# Documentation for `Web_Server.py`

## Function `_configure_security`

**Description:**

Configure Flask security settings.


## Function `_setup_authentication`

**Description:**

Initialize Flask-Login and authentication manager.


## Function `set_system_controller`

**Description:**

Set the system controller reference for routes that need it.

**Parameters:**

- `system_controller`: SystemController instance

## Function `emit_streaming_chunk`

**Description:**

Emit a streaming response chunk to the WebUI.

**Parameters:**

- `chunk_text`: The partial text chunk to send
- `client_id`: Optional client identifier for routing
- `is_complete`: Whether this is the final chunk

## Function `handle_register_user`


## Function `send_chat_message`


## Function `monitor_messages_lightweight`

**Description:**

Lightweight non-blocking message monitor using SocketIO sleep.


