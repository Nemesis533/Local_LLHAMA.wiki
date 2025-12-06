# Documentation for `State_Machine.py`

## Function `__init__`

**Description:**

Initialize the state machine, threads, queues, and component instances.

**Parameters:**

- `command_llm`: The LLM instance used for command parsing.
- `device`: The computation device (e.g., "cuda" or "cpu").
- `ha_client`: The Home Assistant client interface.
- `chat_message_queue`: Queue for WebUI chat messages (bypasses state machine).
- `system_controller`: Reference to the system controller for restart coordination.

## Function `_start_worker_threads`


## Function `_sound_player_worker`


## Function `_command_worker`


## Function `_calendar_checker_worker`


## Function `play_sound`


## Function `get_state`


## Function `transition`


## Function `stop`


## Function `restart`


## Function `_process_incoming_messages`


## Function `_handle_ollama_command_message`


## Function `_handle_restart_system_message`


## Function `_process_wake_word_detection`


## Function `run`


