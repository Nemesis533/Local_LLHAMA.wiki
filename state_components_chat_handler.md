# Documentation for `chat_handler.py`

## Function `__init__`

**Parameters:**

- `chat_queue`: Queue for incoming chat messages
- `command_llm`: LLM instance for command parsing
- `ha_client`: Home Assistant client for command execution
- `message_handler`: MessageHandler instance for sending responses
- `log_prefix`: Prefix for log messages

## Function `start`


## Function `stop`


## Function `_process_chat_messages`


## Function `_handle_chat_message`

**Parameters:**

- `text`: The user's message text
- `client_id`: The client identifier for routing responses

## Function `_parse_with_llm`


## Function `_handle_commands`

**Parameters:**

- `structured_output`: Parsed command structure from LLM
- `client_id`: Client identifier for routing

## Function `_handle_simple_function_result`

**Parameters:**

- `command_result`: Results from command execution
- `language`: Target language for response
- `client_id`: Client identifier for routing

## Function `_handle_nl_response`

**Parameters:**

- `structured_output`: Parsed output containing nl_response
- `client_id`: Client identifier for routing

## Function `_send_error_response`

**Parameters:**

- `error_text`: Error message text
- `client_id`: Client identifier for routing

## Function `_add_to_history`

**Parameters:**

- `client_id`: Client identifier
- `user_text`: User's message
- `assistant_text`: Assistant's response

