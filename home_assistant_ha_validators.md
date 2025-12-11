# Documentation for `ha_validators.py`

## Function `should_exclude_entity`

**Parameters:**

- `friendly_name`: The entity's friendly name
- `exclusion_dict`: Dictionary of exclusion patterns

## Function `should_include_entity`

**Parameters:**

- `entity_id`: The entity's ID
- `domain`: The entity's domain
- `filter_mode`: Filter mode: 'domain', 'entity', or 'none'
- `allowed_domains`: List of allowed domains
- `allowed_entities`: List of allowed entity IDs

## Function `generate_devices_prompt_fragment`

**Parameters:**

- `entity_map`: Dictionary mapping entity names to their information

## Function `format_command_result`

**Parameters:**

- `target`: The target entity
- `action`: The action performed
- `success`: Whether the command succeeded
- `error`: Error message if failed
- `kwargs`: Additional result data

## Function `validate_action_for_entity`

**Parameters:**

- `action`: The action to validate
- `entity_info`: Entity information dictionary

## Function `validate_required_fields`

**Parameters:**

- `service_info`: Service information from Home Assistant
- `extra_data`: Data provided for the service call

