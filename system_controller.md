# Documentation for `system_controller.py`

## Function `setup_settings`

**Description:**

Load application settings from file.

**Parameters:**

- `base_path`: The base directory where settings are located.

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

## Function `check_mic_volume`

**Description:**

Display current microphone volume using pactl (PulseAudio).


## Function `setup_audio`

**Description:**

Configure microphone input volume via PulseAudio.


## Function `start_system`

**Parameters:**

- `ctx`: A SystemContext object containing shared runtime state.

