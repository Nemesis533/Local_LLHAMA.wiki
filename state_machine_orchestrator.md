# Documentation for `orchestrator.py`

## Function `__init__`

**Parameters:**

- `command_llm`: The LLM instance used for command parsing
- `ha_client`: The Home Assistant client interface
- `base_path`: Base path for audio files
- `action_message_queue`: Queue for action messages
- `web_server_message_queue`: Queue for web server messages
- `chat_message_queue`: Queue for WebUI chat messages (bypasses state machine)
- `preset_response_queue`: Queue for preset API responses
- `system_controller`: Reference to the system controller for restart coordination
- `language_models`: Dictionary mapping language codes to TTS model filenames
- `whisper_model`: Whisper model name to use (e.g., 'turbo', 'medium', 'small')
- `chat_config`: Dictionary with ChatHandler configuration (max_tokens, context parameters)

## Function `_start_worker_threads`


## Function `play_sound`

**Parameters:**

- `sound_action`: SoundActions enum value to play

## Function `get_state`


## Function `transition`

**Parameters:**

- `new_state`: New State to transition to

## Function `stop`


## Function `restart`


## Function `_process_incoming_messages`


## Function `_handle_ollama_command_message`

**Parameters:**

- `message_data`: Message data containing command and metadata

## Function `_handle_restart_system_message`


## Function `_handle_preset_request_message`


## Function `_process_wake_word_detection`


## Function `run`


