# Documentation for `chat_context_manager.py`

## Function `__init__`

**Parameters:**

- `pg_client`: PostgreSQL client for database operations
- `conversation_loader`: ConversationLoader instance for loading history
- `log_prefix`: Prefix for log messages
- `default_context_words`: Default context window size in words
- `min_context_words`: Minimum context window size in words
- `context_reduction_factor`: Factor to reduce context on timeout
- `history_exchanges`: Number of recent exchanges to keep in memory

## Function `ensure_conversation_exists`

**Parameters:**

- `client_id`: The client identifier
- `passed_conversation_id`: Optional conversation_id from frontend

## Function `get_context_for_prompt`

**Parameters:**

- `client_id`: The client identifier
- `text`: Current user message

## Function `add_to_history`

**Parameters:**

- `client_id`: Client identifier
- `user_text`: User's message
- `assistant_text`: Assistant's response

## Function `reduce_context_window`

**Parameters:**

- `client_id`: Client identifier

## Function `clear_client_data`

**Parameters:**

- `client_id`: Client identifier

