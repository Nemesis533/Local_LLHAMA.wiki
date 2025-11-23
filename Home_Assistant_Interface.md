# Documentation for `Home_Assistant_Interface.py`

## Function `__init__`

**Description:**

Initialize the client, fetch domain actions and entity map.


## Function `fetch_domain_actions`

**Description:**

Fetch all available domain actions (services) from Home Assistant.


## Function `fetch_entity_map`

**Description:**

Fetch entities from Home Assistant, optionally filtered and excluded.

**Parameters:**

- `exclusion_dict`: Dictionary of friendly name substrings to exclude.
- `filter_mode`: Filter mode: 'domain' filters by allowed domains,
- `allowed_entities`: List of entity_ids to allow if filter_mode=='entity'.

## Function `send_commands`

**Description:**

Send commands to Home Assistant devices or handle simple functions.

**Parameters:**

- `payload`: Dictionary containing 'commands' list.
- `debug`: Enable debug prints.

## Function `get_service_info`

**Description:**

Retrieve service info for a domain and action from Home Assistant.

**Parameters:**

- `domain`: Domain name (e.g., 'light')
- `action`: Action name (e.g., 'turn_on')

## Function `generate_devices_prompt_fragment`

**Description:**

Generate JSON fragment describing devices and their actions.


## Function `get_home_location`

**Description:**

Retrieve the configured home latitude and longitude from HA config.


