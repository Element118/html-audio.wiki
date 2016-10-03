AudioContext allows us to construct GainNodes and OscillatorNodes. GainNodes store the volume and OscillatorNodes store the frequency and waveforms.

OscillatorNodes are super efficient and they dispose of themselves when they are done playing. The PlayableNote wrapper object type would construct OscillatorNodes and GainNodes to play notes.

The PlayableMusic class is a collection of PlayableNotes, which gets help from the MusicPlayer class to play itself. The MusicPlayer is probably the class you would use most of the methods of, the other classes you probably would not touch at all.

This structure allows us to deal with volume changes, BPM changes, notes which are less than one beat and polyphonic music easily.

The entire song is placed into several strings, making it easier to input. One string would be very cluttered, so each instrument is given different strings. The melody and bass can be separated into different strings.
