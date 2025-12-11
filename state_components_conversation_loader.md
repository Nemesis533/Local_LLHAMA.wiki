# Documentation for `conversation_loader.py`

## Function `to_dict`

**Description:**

Convert message to dictionary for JSON serialization.


## Function `add_message`

**Description:**

Add a message to the conversation.

**Parameters:**

- `message`: ConversationMessage object to add

## Function `get_last_n_words`

**Parameters:**

- `n_words`: Maximum number of words to include

## Function `to_dict`

**Description:**

Convert conversation to dictionary for JSON serialization.

**Parameters:**

- `include_messages`: Whether to include full message list

## Function `__init__`

**Parameters:**

- `pg_client`: PostgreSQL client instance. If None, creates new one.

## Function `load_conversation`

**Parameters:**

- `conversation_id`: UUID of the conversation to load

## Function `get_user_conversations_with_limit`

**Parameters:**

- `user_id`: User ID
- `limit`: Maximum number of conversations to return
- `full_message_limit`: Number of recent conversations to load with full messages

## Function `get_conversation_context_for_llm`

**Parameters:**

- `conversation_id`: Conversation UUID
- `max_words`: Maximum words to include

