# Documentation for `ha_command_executor.py`

## Function `__init__`

**Parameters:**

- `core_client`: HAClientCore instance for API access
- `device_manager`: HADeviceManager instance for device info
- `class_prefix_message`: Logging prefix

## Function `send_commands`

**Parameters:**

- `payload`: Dictionary containing 'commands' list
- `debug`: Enable debug prints
- `user_id`: Optional user ID for calendar/user-specific operations

## Function `_execute_ha_command`

**Parameters:**

- `action`: The action to perform
- `target`: The target entity
- `extra_data`: Additional data for the command
- `debug`: Enable debug prints

## Function `_execute_simple_function`

**Parameters:**

- `simple_action`: The simple function name
- `target`: The target entity
- `action`: The action name
- `extra_data`: Additional data for the function
- `user_id`: Optional user ID for calendar/user-specific operations
- `display_name`: Optional display name for UI

