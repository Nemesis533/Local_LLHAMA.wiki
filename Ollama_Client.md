# Documentation for `Ollama_Client.py`

## Function `__init__`

**Description:**

Initialize Ollama client with connection details.

**Parameters:**

- `ha_client`: HomeAssistantClient instance for device context.
- `host`: Ollama server URL.
- `model`: Model name to use on Ollama server.
- `system_prompt`: Optional system prompt override.

## Function `_generate_simple_functions_context`

**Description:**

Generate description of available simple functions from command schema.


## Function `set_model`

**Description:**

Change the model used for inference.

**Parameters:**

- `model_name`: New model name.

## Function `set_system_prompt`

**Description:**

Override the system prompt.

**Parameters:**

- `prompt`: New system prompt.

## Function `send_message`

**Description:**

Send message to Ollama for processing.

**Parameters:**

- `user_message`: The message to process.
- `temperature`: Sampling temperature.
- `top_p`: Nucleus sampling parameter.
- `max_tokens`: Maximum tokens to generate.
- `message_type`: Either "command" for command parsing or "response" for processing function results.
- `from_chat`: Whether this command originates from chat (tracked for response processing).

