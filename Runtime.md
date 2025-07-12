# Documentation for `Runtime.py`

## Function `monitor_messages`

**Description:**

Monitor and process messages from the queue including logs and commands.

**Parameters:**

- `queue`: The multiprocessing queue used for inter-process communication.
- `loader`: The settings loader instance.
- `ha_client`: The Home Assistant client instance.
- `state_machine`: The state machine instance used to run automation.

## Function `check_mic_volume`

**Description:**

Display current microphone volume using pactl (PulseAudio).


## Function `setup_logging`

**Description:**

Configure logging with optional message queue handler.

**Parameters:**

- `message_queue`: Optional multiprocessing queue for remote logging.

## Function `resolve_base_path`

**Description:**

Determine absolute base path for the system.

**Parameters:**

- `base_path`: Custom base path or empty string to use script path.

## Function `setup_settings`

**Description:**

Load application settings from file.

**Parameters:**

- `base_path`: The base directory where settings are located.

## Function `start_local_web_service_process`

**Description:**

Start the local web dashboard in a separate process.

**Parameters:**

- `message_queue`: Queue used to send logs to web interface.
- `loader`: Settings loader used to share data with the web service.

## Function `log_duration`

**Description:**

Helper to time a function execution and print duration.

**Parameters:**

- `message`: Description of what is being measured.
- `func`: Callable function with no arguments.

## Function `setup_home_assistant`

**Description:**

Initialize the Home Assistant client.

**Parameters:**

- `loader`: The settings loader.

## Function `load_llm_models`

**Description:**

Load LLM models from disk or remote config.

**Parameters:**

- `loader`: The settings loader.
- `ha_client`: The Home Assistant client.

## Function `setup_state_machine`

**Description:**

Setup the core automation state machine.

**Parameters:**

- `loader`: Settings loader instance.
- `llm`: The language model used for command processing.
- `ha_client`: Home Assistant client.
- `logger`: Logger instance.
- `base_path`: Application base path.

## Function `setup_audio`

**Description:**

Configure microphone input volume via PulseAudio.


## Function `apply_additional_settings`

**Description:**

Apply runtime configuration to state machine components.

**Parameters:**

- `loader`: The settings loader.
- `state_machine`: The state machine instance.

## Function `run_state_machine`

**Description:**

Start the state machine's execution loop.

**Parameters:**

- `state_machine`: The state machine instance.

## Function `main`

**Description:**

Main entry point for initializing and running the full Local LLHAMA system.


