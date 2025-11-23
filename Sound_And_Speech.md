# Documentation for `Sound_And_Speech.py`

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

## Function `init_model`

**Description:**

Loads the Whisper model onto the specified device.

**Parameters:**

- `device:`: The device to load the model on ('cpu', 'cuda', etc.).

## Function `transcribe_audio`

**Description:**

Transcribes the audio from the given file using Whisper.

**Parameters:**

- `filename:`: Path to the audio file to transcribe.

