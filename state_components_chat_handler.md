# Documentation for `chat_handler.py`

## Function `__init__`

**Parameters:**

- `chat_queue`: Queue for incoming chat messages
- `command_llm`: LLM instance for command parsing
- `ha_client`: Home Assistant client for command execution
- `message_handler`: MessageHandler instance for sending responses
- `log_prefix`: Prefix for log messages
- `max_tokens`: Maximum tokens to generate in LLM responses (default: 4096)
- `default_context_words`: Default context window size in words (default: 400)
- `min_context_words`: Minimum context window size in words (default: 100)
- `context_reduction_factor`: Factor to reduce context on timeout (default: 0.7)
- `history_exchanges`: Number of recent exchanges to keep in memory (default: 3)

## Function `start`

**Description:**

Start the chat handler worker thread.


## Function `stop`

**Description:**

Stop the chat handler worker thread.


## Function `_process_chat_messages`

**Description:**

Worker thread that processes incoming chat messages.


## Function `_handle_chat_message`

**Parameters:**

- `text`: The user's message text
- `client_id`: The client identifier for routing responses
- `passed_conversation_id`: Optional conversation_id from frontend (when continuing existing chat)

## Function `_parse_with_llm`

**Description:**

Parse text with LLM and return structured output.

**Parameters:**

- `text`: User message to parse
- `client_id`: Client identifier
- `conversation_id`: Optional conversation identifier

## Function `_handle_commands`

**Parameters:**

- `structured_output`: Parsed command structure from LLM
- `client_id`: Client identifier for routing
- `conversation_id`: UUID of the conversation

## Function `_handle_simple_function_result`

**Parameters:**

- `command_result`: Results from command execution
- `language`: Target language for response
- `client_id`: Client identifier for routing
- `conversation_id`: UUID of the conversation

## Function `_handle_simple_function_streaming`

**Parameters:**

- `llm_input`: The conversion prompt for the LLM
- `original_user_query`: The original user query
- `client_id`: Client identifier for routing
- `conversation_id`: Conversation identifier

## Function `_stream_nl_response_to_client`

**Parameters:**

- `nl_response`: The natural language response text to stream
- `original_text`: The original user message
- `client_id`: Client identifier for routing

## Function `_handle_nl_response_streaming`

**Parameters:**

- `text`: Original user message
- `client_id`: Client identifier for routing
- `conversation_id`: Conversation identifier

## Function `_handle_nl_response`

**Parameters:**

- `structured_output`: Parsed output containing nl_response
- `client_id`: Client identifier for routing

## Function `_send_error_response`

**Parameters:**

- `error_text`: Error message text
- `client_id`: Client identifier for routing

