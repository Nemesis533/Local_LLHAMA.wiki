# Documentation for `ollama_embeddings.py`

## Function `__init__`

**Parameters:**

- `host`: Ollama server URL
- `model`: Embedding model name (default: nomic-embed-text)
- `pg_client`: PostgreSQLClient instance for storing embeddings

## Function `_embedding_worker`


## Function `_get_embedding_from_ollama`

**Parameters:**

- `text`: Text to embed

## Function `queue_embedding`

**Parameters:**

- `message_id`: ID of the message being embedded
- `text`: Text content to embed

## Function `queue_messages`

**Parameters:**

- `batch`: Dictionary with keys:

## Function `get_embedding`

**Parameters:**

- `message_id`: ID of the message to retrieve embedding for
- `timeout`: Maximum seconds to wait for result

## Function `shutdown`


