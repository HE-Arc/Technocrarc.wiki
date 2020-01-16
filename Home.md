# Technocrarc

## Description

Web app to edit music.

## Specifications

### Main Specifications

* Import/export a sound
* Sound edition
 * Effects list (each effect has its own panel configuration)
 * Trim, copy, paste, drag & drop (copy paste full track), keyboard shortcuts 
 * Some effects, like volume, BPM, pitch, reverb, chorus, channel EQ, ...
* Different tracks (each track with its effect configurations)
 * Empty track -> import a sound / create with integrated keyboard (opt. specification)
* Audio player (with timeline cursor and loops)

### Optional Specifications

* Integrated keyboard to create sounds (MIDI)
* Customisable layout (with drag & drop)
* AI to split - based on the frequencies - a sound in multiple channels (backend)
* Sound board
 * Import the edited sounds
 * Customisable layout

### Bonus Specifications (Technocrarc++)

* Stereo

## Dependencies

* [Django](https://www.djangoproject.com/)
* [p5.sound](https://p5js.org/reference/#/libraries/p5.sound)
* [deezer/spleeter](https://github.com/deezer/spleeter)
