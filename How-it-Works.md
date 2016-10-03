AudioContext allows us to construct GainNodes and OscillatorNodes. GainNodes store the volume and OscillatorNodes store the frequency and waveforms. They are then connected towards the AudioContext instance destination for the sound to be played.

OscillatorNodes are super efficient and they dispose of themselves when they are done playing. The PlayableNote wrapper class would construct OscillatorNodes and GainNodes to play notes. The PlayableNote wrapper class would eventually contain instruments which can be selected.

The PlayableMusic class is a collection of PlayableNotes, which gets help from the MusicPlayer class to time itself correctly. The MusicPlayer class is probably the class you would use most of the methods from, and is how people would most likely interact with the module.

The MusicPlayer class uses AudioContextManager to ensure that the number of AudioContexts is kept to a maximum of 1. It uses the manager to close the AudioContext instance after it is used to play music. The MusicPlayer instance would store an array of PlayableMusic which it can play.

This structure allows us to deal with volume changes, BPM changes, notes which are less than one beat and polyphonic music easily.

The entire song is placed into several strings, making it easier to input. One string would be very cluttered, so each instrument is given different strings. The melody and bass can be separated into different strings.
