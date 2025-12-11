# Documentation for `audio_manager.py`

## Function `__init__`

**Description:**

Initialize audio components manager.

**Parameters:**

- `base_path`: Base path for sound files.
- `voice_dir`: Directory containing TTS voice model files.
- `language_models`: Dictionary mapping language codes to TTS model filenames.
- `whisper_model`: Whisper model name to use (e.g., 'turbo', 'medium', 'small').

## Function `set_noise_floor`

**Description:**

Thread-safe setter for noise floor.

**Parameters:**

- `value`: Noise floor value to set

## Function `get_noise_floor`

**Description:**

Thread-safe getter for noise floor.


## Function `pause_wake_word`

**Description:**

Pause wake word detection and wait for cleanup.


## Function `resume_wake_word`

**Description:**

Resume wake word detection if paused.


## Function `record_and_transcribe`

**Description:**

Record audio and return transcription.


## Function `speak_text`

**Description:**

Convert text to speech and play it.

**Parameters:**

- `text`: Text to speak
- `language`: Language code for TTS

## Function `cleanup`

**Description:**

Clean up audio components.


