# Documentation for `PostgreSQL_Client.py`

## Function `__init__`

**Description:**

Initialize PostgreSQL connection pool from environment variables.


## Function `_create_sync_pool`

**Description:**

Create psycopg2 connection pool for sync operations.


## Function `get_sync_connection`

**Description:**

Context manager for acquiring and releasing sync connections.


## Function `execute_query`

**Description:**

Execute SELECT query and return all results.

**Parameters:**

- `query`: SQL query string with %s placeholders for parameters.
- `params`: Tuple of parameters for parametric query (prevents SQL injection).

## Function `execute_query_dict`

**Description:**

Execute SELECT query and return results as dictionaries.

**Parameters:**

- `query`: SQL query with %s placeholders for parameters.
- `params`: Tuple of parameters for parametric query.

## Function `execute_one`

**Description:**

Execute query and return single result row.

**Parameters:**

- `query`: SQL query with %s placeholders for parameters.
- `params`: Tuple of parameters for parametric query.

## Function `execute_one_dict`

**Description:**

Execute query and return single result row as dictionary.

**Parameters:**

- `query`: SQL query with %s placeholders for parameters.
- `params`: Tuple of parameters for parametric query.

## Function `execute_write`

**Description:**

Execute INSERT/UPDATE/DELETE query with automatic commit.

**Parameters:**

- `query`: SQL query with %s placeholders for parameters.
- `params`: Tuple of parameters for parametric query.

## Function `execute_write_returning`

**Description:**

Execute INSERT with RETURNING clause and get inserted row.

**Parameters:**

- `query`: SQL query with RETURNING clause and %s placeholders.
- `params`: Tuple of parameters for parametric query.

## Function `execute_write_returning_dict`

**Description:**

Execute INSERT with RETURNING clause and get inserted row as dictionary.

**Parameters:**

- `query`: SQL query with RETURNING clause and %s placeholders.
- `params`: Tuple of parameters for parametric query.

## Function `execute_bulk`

**Description:**

Execute multiple write operations in single transaction.

**Parameters:**

- `query`: SQL query with %s placeholders for parameters.
- `params_list`: List of parameter tuples for each operation.

## Function `insert_message`

**Description:**

Insert a raw message into messages table and return its ID.

**Parameters:**

- `conversation_id`: UUID of the conversation.
- `role`: Message role ('user', 'assistant', 'system').
- `content`: Message content text.

## Function `insert_message_embedding`

**Description:**

Store embedding vector for a message.

**Parameters:**

- `message_id`: ID of the message to embed.
- `vector`: Embedding vector as list of floats.

## Function `create_conversation`

**Description:**

Create a new conversation for a user.

**Parameters:**

- `user_id`: ID of the user starting the conversation.
- `title`: Optional title for the conversation.

## Function `get_conversation`

**Description:**

Get conversation details by ID.

**Parameters:**

- `conversation_id`: UUID of the conversation.

## Function `list_user_conversations`

**Description:**

List all conversations for a user.

**Parameters:**

- `user_id`: ID of the user.
- `limit`: Maximum number of conversations to return (default 50).

## Function `close`

**Description:**

Close all sync connections in the pool.


