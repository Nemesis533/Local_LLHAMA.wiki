# Documentation for `ollama_core.py`

## Function `__init__`

**Parameters:**

- `ha_client`: HomeAssistantClient instance for device context
- `host`: Ollama server URL
- `model`: Model name to use on Ollama server
- `system_prompt`: Optional system prompt override
- `pg_client`: Optional PostgreSQLClient for storing message embeddings
- `conversation_loader`: Optional ConversationLoader for accessing previous conversations
- `embedding_model`: Embedding model name to use (default: nomic-embed-text)

## Function `_build_extended_prompt`


## Function `set_model`

**Parameters:**

- `model_name`: New model name

## Function `set_system_prompt`

**Parameters:**

- `prompt`: New system prompt

## Function `send_message`

**Parameters:**

- `user_message`: The message to process (may include context for LLM)
- `temperature`: Sampling temperature
- `top_p`: Nucleus sampling parameter
- `max_tokens`: Maximum tokens to generate
- `message_type`: Either "command" for command parsing or "response" for processing function results
- `from_chat`: Whether this command originates from chat (tracked for response processing)
- `conversation_id`: Optional UUID of the conversation for message storage
- `original_text`: The original user text without LLM context (used for storage only)

## Function `send_message_streaming`

**Parameters:**

- `user_message`: The message to process (may include context for LLM)
- `temperature`: Sampling temperature (default 0.8 for more creative NL responses)
- `top_p`: Nucleus sampling parameter
- `max_tokens`: Maximum tokens to generate
- `message_type`: Either "command" for command parsing or "response" for processing function results
- `from_chat`: Whether this command originates from chat (tracked for response processing)
- `conversation_id`: Optional UUID of the conversation for message storage
- `original_text`: The original user text without LLM context (used for storage only)

## Function `_build_prompt_with_context`

**Parameters:**

- `user_message`: The user's message
- `message_type`: Type of message (command/response)
- `from_chat`: Whether from chat interface

## Function `_send_to_ollama`

**Parameters:**

- `prompt`: User prompt
- `system_prompt`: System prompt
- `temperature`: Sampling temperature
- `top_p`: Nucleus sampling
- `max_tokens`: Max tokens to generate
- `stream`: Whether to stream responses (for generators)

## Function `_stream_response`

**Parameters:**

- `response`: The requests Response object with stream=True

## Function `_parse_ollama_response`

**Parameters:**

- `data`: Response data from Ollama

## Function `_handle_post_processing`

**Parameters:**

- `parsed`: Parsed response
- `message_type`: Type of message
- `from_chat`: Whether from chat
- `user_message`: User's message
- `original_text`: Original text without context
- `conversation_id`: Conversation UUID

