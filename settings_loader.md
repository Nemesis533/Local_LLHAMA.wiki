# Documentation for `settings_loader.py`

## Function `__init__`

**Description:**

Constructor for SettingLoader.

**Parameters:**

- `json_path`: Path to the JSON file containing configuration data.

## Function `_validate_environment_variables`

**Description:**

Validate that required environment variables are set.


## Function `load`

**Description:**

Loads and parses the JSON file into internal data.


## Function `get_language_models`

**Description:**

Get language-to-TTS-model mapping from settings.


## Function `update_language_models`

**Description:**

Update language-to-TTS-model mapping in settings and save to file.

**Parameters:**

- `language_models:`: Dictionary mapping language codes to TTS model filenames.

## Function `update_assistant_name`

**Description:**

Update assistant name in settings and save to file.

**Parameters:**

- `assistant_name:`: String name for the assistant (e.g., 'LLHAMA', 'Jarvis').

## Function `_load_system_settings`


## Function `_load_web_search_config`


## Function `get_system_settings`


## Function `get_system_setting`

**Parameters:**

- `category:`: The top-level category (e.g., 'safety', 'chat', 'hardware')
- `setting_key:`: The setting key within the category
- `default:`: Default value if setting is not found

## Function `get_cuda_device`


## Function `get_max_full_conversations`


## Function `get_history_exchanges`


## Function `get_ha_allowed_domains`


## Function `get_ha_exclusion_dict`


## Function `get_ha_allowed_entities`


## Function `load_llm_models`

**Description:**

Loads the command LLM model with given Home Assistant client.

**Parameters:**

- `ha_client:`: An instance of HomeAssistantClient to integrate LLM with home automation.

## Function `apply`


## Function `cast_value`

**Description:**

Converts a value to a Python object of the specified type.

**Parameters:**

- `value`: The value to convert (can already be a list, etc.)
- `type_str`: The expected type as a string: "int", "float", "bool", "str", "list".

## Function `list_presets`

**Description:**

List all available configuration presets.


## Function `load_preset`

**Description:**

Load a preset configuration.

**Parameters:**

- `preset_id`: The preset identifier to load.

## Function `apply_preset`

**Description:**

Apply a preset to the current settings file and reload.

**Parameters:**

- `preset_id`: The preset identifier to apply.

## Function `get_preset_info`

**Description:**

Get information about a specific preset.

**Parameters:**

- `preset_id`: The preset identifier.

## Function `validate_preset`

**Description:**

Validate a preset's structure.

**Parameters:**

- `preset_id`: The preset identifier to validate.

## Function `get_setting`

**Description:**

Get a specific setting value from the loaded data.

**Parameters:**

- `section`: The section/class name (e.g., '_system', 'HomeAssistantClient').
- `key`: The setting key within that section.

## Function `get_whisper_model`

**Description:**

Get the configured Whisper model name.


## Function `update_whisper_model`

**Description:**

Update the Whisper model configuration and save to file.

**Parameters:**

- `model_name`: The Whisper model name (e.g., 'turbo', 'medium', 'small').

## Function `get_chat_handler_config`

**Description:**

Get ChatHandler configuration from settings.


