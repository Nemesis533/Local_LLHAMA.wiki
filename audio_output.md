# Documentation for `audio_output.py`

## Function `__init__`

**Description:**

Initialize the pygame mixer, volume, sound cache, and sound file mappings.


## Function `load_sound`

**Description:**

Load a sound by name if not already loaded.

**Parameters:**

- `sound_name`: The name key of the sound (matching sounds_dictionary keys).

## Function `play`

**Description:**

Play a sound with optional volume and blocking until done.

**Parameters:**

- `sound_to_play`: SoundActions enum member specifying which sound to play.
- `volume`: Playback volume between 0.0 and 1.0.
- `wait_for_finish`: Whether to block execution until sound playback completes.

## Function `stop`

**Description:**

Immediately stop all currently playing sounds.


## Function `set_volume`

**Description:**

Set the global playback volume and update currently playing sounds.

**Parameters:**

- `volume`: Volume level between 0.0 and 1.0.

## Function `__init__`

**Description:**

Initialize TextToSpeech with configurable language-to-model mappings.

**Parameters:**

- `voice_dir`: Directory containing .onnx voice model files.
- `language_models`: Dictionary mapping language codes to model filenames (e.g., {'en': 'en_US-amy-medium.onnx'}).

## Function `preprocess_text`

**Description:**

Preprocess text for better TTS pronunciation.


## Function `select_voice_by_lang`

**Description:**

Select and load a voice for the specified language with caching and error handling.


