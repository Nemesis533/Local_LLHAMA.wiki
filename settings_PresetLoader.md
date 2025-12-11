# Documentation for `PresetLoader.py`

## Function `__init__`

**Description:**

Initialize the preset loader.

**Parameters:**

- `base_path`: Base path of the application (the local_llhama directory itself).

## Function `list_presets`

**Description:**

List all available presets with their metadata.


## Function `load_preset`

**Description:**

Load a specific preset by its ID.

**Parameters:**

- `preset_id`: The preset identifier (filename without extension).

## Function `apply_preset`

**Description:**

Apply a preset by merging it with existing settings and saving to file.

**Parameters:**

- `preset_id`: The preset identifier to apply.
- `target_settings_file`: Path to the settings file to update.

## Function `_merge_settings`

**Description:**

Deep merge two settings dictionaries, with overlay taking precedence.

**Parameters:**

- `base`: Base settings dictionary.
- `overlay`: Settings to overlay on top of base.

## Function `get_preset_info`

**Description:**

Get detailed information about a specific preset without fully loading it.

**Parameters:**

- `preset_id`: The preset identifier.

## Function `validate_preset`

**Description:**

Validate a preset's structure and required fields.

**Parameters:**

- `preset_id`: The preset identifier to validate.

## Function `create_preset`

**Description:**

Create a new preset file from provided data.

**Parameters:**

- `preset_data`: Dictionary containing preset configuration.

