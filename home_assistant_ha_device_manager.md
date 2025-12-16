# Documentation for `ha_device_manager.py`

## Function `__init__`

**Parameters:**

- `core_client`: HAClientCore instance for API access
- `allowed_domains`: List of allowed device domains
- `exclusion_dict`: Dictionary of friendly name substrings to exclude
- `allowed_entities`: List of entity_ids to allow
- `class_prefix_message`: Logging prefix

## Function `initialize`

**Parameters:**

- `allow_internet_searches`: Enable internet searches in simple functions
- `pg_client`: PostgreSQL client for simple functions
- `ha_client`: HomeAssistantClient instance for ollama config
- `settings_loader`: SettingLoaderClass instance for web search config

## Function `fetch_domain_actions`


## Function `fetch_entity_map`

**Parameters:**

- `exclusion_dict`: Dictionary of friendly name substrings to exclude
- `filter_mode`: Filter mode: 'domain', 'entity', or 'none'
- `allowed_entities`: List of entity_ids to allow if filter_mode=='entity'

## Function `get_service_info`

**Parameters:**

- `domain`: Domain name (e.g., 'light')
- `action`: Action name (e.g., 'turn_on')

## Function `generate_devices_prompt_fragment`


## Function `get_home_location`


