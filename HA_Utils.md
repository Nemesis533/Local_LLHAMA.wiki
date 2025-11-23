# Documentation for `HA_Utils.py`

## Function `__init__`

**Description:**

Initialize the request handler with configuration.

**Parameters:**

- `base_url`: Base URL for Home Assistant API
- `token`: Authentication token
- `timeout`: Request timeout in seconds
- `max_retries`: Maximum number of retry attempts
- `retry_delay`: Initial delay between retries in seconds

## Function `retry_request`

**Description:**

Execute HTTP request with retry logic and exponential backoff.

**Parameters:**

- `method`: HTTP method ('GET' or 'POST')
- `url`: The URL to request
- `kwargs`: Additional arguments for requests (json, headers, etc.)

## Function `should_exclude_entity`

**Description:**

Check if an entity should be excluded based on its friendly name.

**Parameters:**

- `friendly_name`: The entity's friendly name
- `exclusion_dict`: Dictionary of exclusion patterns

## Function `should_include_entity`

**Description:**

Check if an entity should be included based on filter mode.

**Parameters:**

- `entity_id`: The entity's ID
- `domain`: The entity's domain
- `filter_mode`: Filter mode: 'domain', 'entity', or 'none'
- `allowed_domains`: List of allowed domains
- `allowed_entities`: List of allowed entity IDs

## Function `generate_devices_prompt_fragment`

**Description:**

Generate JSON fragment describing devices and their actions.

**Parameters:**

- `entity_map`: Dictionary mapping entity names to their information

## Function `format_command_result`

**Description:**

Format a command execution result consistently.

**Parameters:**

- `target`: The target entity
- `action`: The action performed
- `success`: Whether the command succeeded
- `error`: Error message if failed
- `kwargs`: Additional result data

## Function `validate_action_for_entity`

**Description:**

Validate if an action is supported for an entity.

**Parameters:**

- `action`: The action to validate
- `entity_info`: Entity information dictionary

## Function `validate_required_fields`

**Description:**

Validate that all required fields are present for a service call.

**Parameters:**

- `service_info`: Service information from Home Assistant
- `extra_data`: Data provided for the service call

