# Documentation for `state_handlers.py`

## Function `__init__`

**Parameters:**

- `state_machine:`: Reference to the StateMachineInstance

## Function `handle_listening`

**Description:**

Handle the LISTENING state.


## Function `handle_recording`

**Description:**

Handle the RECORDING state.


## Function `handle_parsing_voice`

**Description:**

Handle the PARSING_VOICE state.


## Function `handle_send_commands`

**Description:**

Handle the SEND_COMMANDS state.


## Function `handle_speaking`

**Description:**

Handle the SPEAKING state.


## Function `handle_error`

**Description:**

Handle the ERROR state.


## Function `handle_no_commands`

**Description:**

Handle the NO_COMMANDS state.


## Function `_command_worker`

**Description:**

Thread worker that processes transcriptions and parses commands using the LLM.


## Function `_queue_error_message`

**Description:**

Queue an error message to be spoken.

**Parameters:**

- `message`: Error message text
- `from_webui`: Whether the request came from web UI

## Function `_handle_simple_function_result`

**Description:**

Handle results from simple functions by converting to natural language.

**Parameters:**

- `command_result`: Result dictionary from simple function
- `language`: Language code for response

