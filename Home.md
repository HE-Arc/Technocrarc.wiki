# Technocrarc

## Description

Split sounds in different tracks via an artificial intelligence.

## Specifications

### MVP

* Import a sound
* Split a sound in different tracks (via [deezer/spleeter AI](https://github.com/deezer/spleeter))
* Display the split tracks in the browser
* Play the track(s)
    * Mute track(s)
* Save sounds and split sounds in the database (by user)

### Main

* Customisable tracks with effects
    * Effects list
    * Save the tracks with their effects and values in the database
* Download split tracks

### Secondary

* Customisable layout (drag & drop)
* Stereo

### Database

* Imported sounds
* Split sounds tracks
* Effects
* Tracks with effects and their values

## Dependencies

* [Django](https://www.djangoproject.com/)
* [deezer/spleeter](https://github.com/deezer/spleeter)
* [p5.sound](https://p5js.org/reference/#/libraries/p5.sound)
