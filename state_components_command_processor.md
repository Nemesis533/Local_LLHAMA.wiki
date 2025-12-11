# Documentation for `command_processor.py`

## Function `parse_transcription`

**Parameters:**

- `transcription`: The text to parse
- `from_webui`: Boolean indicating if request came from WebUI (True) or STT (False)
- `client_id`: Optional client identifier for WebUI requests

## Function `process_command_result`

**Description:**

Process command execution results and prepare response.

**Parameters:**

- `command_result`: Result dictionary from command execution
- `language`: Language code for response generation

