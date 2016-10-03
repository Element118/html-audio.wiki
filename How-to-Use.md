Firstly, you would create a JSON structure which encodes all the information required.
This JSON object can have the following properties:

* `title`: Title of the music, stored as a string.
* `composer`: Composer of the music, stored as a string.
* `arranger`: Arranger of the music, stored as a string.
* `transcriber`: Transcriber of the music, stored as a string.
* `noteMapping`: An object used as a hashtable to store mappings from characters to note numbers. Note number `i` corresponds to a note with frequency `27.5*Math.pow(2, i/12)`.
* `volume`: Optional object to use in volume changes in the music.
 * `characters`: An object with 2 properties, `loud` and `soft`.
 * `mapping`: An object with numerical properties. This maps integers to volume. It is recommended to map 0 to 1.
* `instruments`: An array containing the different types of instruments, as objects. Each object in the array has the following:
 * `type`: Either "sine", "triangle", "square", "sawtooth" or "custom", or any instrument in `PlayableNote.instruments`. If "custom", the `wave` property of this instrument should be used to store a return value from `AudioContext.createPeriodicWave()`.
 * `notes`: A string of notes. (TODO: Update description.)
