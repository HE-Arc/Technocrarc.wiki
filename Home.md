# Technocrarc

## Description

Web app to edit music.

## Specifications

### Main Specifications

* Import/export a sound
* AI to split - based on the frequencies - a sound in multiple channels (backend)
* Different tracks (each track with its effect configurations)
 * Add a new track and import a sound in it
* Audio player (with timeline cursor and loops)
* Track edition
 * Effects list (each effect has its own panel configuration)
 * Some effects, like volume, BPM, pitch, reverb, chorus, channel EQ, ...

### Optional Specifications

* Customisable layout (with drag & drop)
* Integrated keyboard to create sounds (MIDI)

### Bonus Specifications (Technocrarc++)

* Stereo
* Sound board
 * Import the edited sounds
 * Customisable layout

### Database

* Effects
* Project configuration

## Dependencies

* [Django](https://www.djangoproject.com/)
* [p5.sound](https://p5js.org/reference/#/libraries/p5.sound)
* [deezer/spleeter](https://github.com/deezer/spleeter)
