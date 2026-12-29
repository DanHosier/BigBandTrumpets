# Big Band Trumpets Sound Font
This project is an SFZ sound font intended to be used by arrangers writing for a Big Band Trumpet section.
There are multiple trumpet setups (2 lead, 2 jazz) in the base open sounds, a flugel sound, various mutes 
and various effects used by a big band trumpet section. It is not intended to be a production ready sound
font appropriate for recording setups. Currently, all samples are from an amateur musician.

# Demos

* Mutes Demo:  https://github.com/user-attachments/assets/37a95d2b-1051-43ff-88ec-497fb9687866
* Effects Demo:  https://github.com/user-attachments/assets/73827663-0613-488a-9285-669738da7584

**About the SFZ Format**
This library uses the SFZ format, an open, text-based standard for virtual instruments. Unlike .sf2 SoundFonts
which bundle everything into a single binary file—an SFZ library splits the instrument into two parts:
1. .sfz definition files. Lightweight text files containing the mapping rules, keyswitches, velocity layers, and playback settings.
1. Audio sample folders. Uncompressed .wav (or .flac) recordings that the .sfz file references.


## Usage
This SFZ sound font uses keyswitches (Lower than the trumpet range (E3) to control mute, instrument
and effect changes.

Installation

To use this SFZ instrument, you need to download both the instrument mapping files (Source code) and the audio samples (samples.zip) from the latest release.

1. Download the files

Go to the Releases page and download the following two files from the Assets section:
• Source code (zip) (or Source code (tar.gz) on Linux/macOS) — contains the .sfz instrument files.
• samples.zip — contains the .flac audio samples.

2. Extract and combine the folders

1. Extract Source code (zip) to the folder where you keep your SFZ instruments. This will create a folder named BigBandTrumpets-<version> containing the .sfz file(s).
2. Extract samples.zip directly into that same BigBandTrumpets-<version> folder.
3. Verify that your folder structure looks like this:
text
BigBandTrumpets-<version>/
├── README.md
├── LICENSE
├── voices/   (your .sfz file(s)) (Use .sfz from the base of this directory and let it include the appropriate files)
└── samples/               (extracted from samples.zip)
    └── ... (.flac audio files)
Use code with caution.
Important: The samples/ folder must sit right next to the .sfz file(s), not nested inside an extra samples/samples/ subfolder.

3. Load the instrument

Open your preferred SFZ player (such as sfizz, Sforzando, or LinuxSampler) in your DAW, music notation software or standalone host, and load the .sfz file from the extracted folder.

### KeySwitch Tables
#### Color Voices
| Voice | Note (Concert) | Note (Bb) | MIDI Number | Notes |
| ----- | ----- | ----- | ----- | ----- |
| Unassigned | Eb3 | F3 | 51 | | 
| Unassigned | D3 | E3 | 50 | | 
| Flugel | Db3 | Eb3 | 49 | Yamaha 631 with Bach 3FL |
| Open Trumpet | C3 | D3 | 48 | |
| Soft Cup | B2 | Db3 | 47 | Humes & Berg |
| Unassigned | Bb2 | C3 | 46 | |
| Bucket Mute | A2 | B2 | 45 | Humes & Berg |
| Harmon | Ab2 | Bb2 | 44 | Jo-Ral (NO STEM!!!) |
| Unassigned | G2 | A2 | 43 | |
| Unassigned | Gb2 | Ab2 | 42 | |
| Bright Straight Mute | F2 | G2 |  41 | Denis Wick |
| In Stand (deep in) | E2 | Gb2 | 40 | Not Implemented |
| Plunger (closed) | Eb2 | F2 | 39 |  Standard sink plunger with hole drilled out |
| Plunger (wah) | D2 | E2 | 38 | Plunger with a wah effect |
| Harmon Stem | Db2 | Eb2 | 37 | Jo-Ral (with stem) |
| Hat (deep in) | C2 | D2 | 36 | Not Implemented |
#### Effects Voices
| Effect | Note (Concert) | Note (Bb) | MIDI Number | Notes |
| ------ | -------------- | --------- | ----------- | ----- | 
| Daht | B1 | Db2 | 35 | See MuseScore Integration --> Playback Notes --> Double Effects |
| Doit | Bb1 | C2 | 34 | See MuseScore Integration --> Playback Notes --> After Note Effects |
| rip | A1 | B1 | 33 | See MuseScore Integration --> Playback Notes --> Before Note Effects |
| fall | Ab1 | Bb1 | 32 | See MuseScore Integration --> Playback Notes --> After Note Effects |
| long fall | G1 | A1 | 31 | See MuseScore Integration --> Playback Notes --> After Note Effects |
| bend | Gb1 | Ab1 | 30 | |
| shake | F1 | G1 | 29 |  |
| half-valve  | E1 | Gb1 | 28 |  |
| wide vibrato | Eb1 | F1 | 27 | | 
| Unassigned  | D1 | E1 | 26 | |
| Unassigned | Db1 | Eb1 | 25 | |
| Unassigned | C1 | D1 | 24 | |
#### Dynamics (Single Note) Voices
| Effect | Note (Concert) | Note (Bb) | MIDI Number | Notes |
| ------ | -------------- | --------- | ----------- | ----- | 
| fp | B0 | Db1 | 23 | Not Implemented |
| fp cresc quick | Bb0 | C1 | 22 |  |
| fp cresc slow | A0 | B0 | 21 |  |
| cresc | Ab0 | Bb0 | 20 | Not Implemented |
| decresc | G0 | A0 | 19 | Not Implemented | 
| swell ( <> ) | Gb0 | Ab0 | 18 | Not Implemented | 


# MuseScore Integration
## Dependencies
You'll need an SFZ player of some sort.  
- Linux: sfizz is the recommended player.
   -  In Fedora Linux sfizz gets installed in /usr/lib64.  By default, MuseScore looks in /usr/lib
     - As of MuseScore 4.7.7, folder mapping for the VST3 plugin does not appear to be functional, so I had to symlink the libs from /usr/lib64 into /usr/lib to get this to work.
## Recommended Configuration
1. Increase the Audio Buffer setting in MuseScore to a higher setting.   This will resolve an issue where multiple voice changes results in a lot of static noise.
1. In your score, having a "control staff" attached to each trumpet part allows you to control the playback and leave the normal printable staff alone.  You can use this for instrument switching as well as for inputting playback specific notes.
    1. View -> Layout
    1.  For each of your trumpet parts, Expand  the instrument and click "Add Staff"
    1.  (Optional) Use the gear menu of the new staff to change to a small staff
    1.  (Optional) Using the Clef palette, change the control staff to bass clef
    1.  When it's time to print, use the Layout view to hide the control staff
## Playback Notes
### After Note Effects
Some effects happen after the normal value of a note.   For example, a fall often does not occur until after the 
normal note duration.   For these cases, in the normal printable staff, for the note properties, uncheck "play"
then in the control staff, input the note but with a longer duration.
### Before Note Effects
Some effects actually start before the assigned note.  For example, a rip starts before the note and lands on the 
intended note at the note's written start.  (If you rip into a note on beat 1, it starts before beat 1 then lands on
the pitch right on beat 1)   For these cases, in the normal printable staff, in the note properties, uncheck "play"
then in the control staff, insert the note, a bit early.   1/16 note before the note is close for common tempos. 
### Double Effects
MuseScore already applies some playback expression to various articulation markings.   It may be a good idea to uncheck "play" 
in the properties for the expression markings when you use an effect voice to avoid getting a duplicated playback
marking.   For example the Daht expression ( ^ ) is played with a heavy accent full value  by default in MuseScore.

# Contributing
Whether taking on a mute sound with each effect recorded, a new full open trumpet sound, or a single effect for one or more sounds, contributions are encouraged.

## Process
Software listed in the process is what I use.   If you have other software, feel free to use it.
### Audacity
#### Recording Samples
Use recording software like Audacity to record your samples.
- General Hints
    - Set the gain on your microphone setup low enough that even your loudest notes do not clip.
    - Record all samples the same distance / orientation from your microphone,
    - Record your full range of the instrument playing every minor third. (I use G#, B, D, F written pitches in my samples)
    - Where appropriate, record 3 dynamic levels per note.
        - for effects that are never soft, you can change that to 2 dynamic levels or even down to 1 if the effect is always loud.  
    - Don't record with a tuner, but instead just try to keep a steady pitch.
    - It's sometimes easier to record all the samples at once, then carve out the individual wav files to export during the Editing Samples stage.
    - Record at least 3 seconds for each loopable sample.
        - Examples of non-loopable samples include fall, doit, rip, etc.
#### Editing Samples
1. Label each sample.
    1. Ctrl + B will create the label in Audacity.
        1. Naming Convention  (Gb3_p)
            - Favor flats for enharmonic notes.   Gb, not F#.
            - Use Concert pitch, not written pitch.  (Gb is Gb concert)
            - Include the octave number.   
                - Notes below low C are octave 3.
                - Notes below third line C are octave 4.
                - Notes below the first C above the staff are octave 5.
            - Optionally include _p, _m, _f when multiple dynamics are recorded.
1. Correct pitch on each sample.
    1. **Effect -> Pitch and Tempo -> Change Pitch** in Audacity
        1. Keep **Use high quality stretching (slow)** checked.
        1. Have an external tuner running and click **Preview** then use **Percent Change** until the sample plays in tune
            - a change of 1% is pretty large.
            - you can use decimals
            - you can use negative values to bring the pitch lower.
            - Hint:  in my installation, sometimes I need to adjust the start point in the sample selection in order to be able to edit the **Percent Change**
        1.  Once the pitch is correct, click apply.
1. Adjust the volume on each sample.
    1. We want to normalize the volume level of all the samples so the music playback controls don't double the dynamic differences.
    1.  **Effect -> Volume and Compression -> Amplify** in Audacity
         1. Make sure **Allow clipping** is deselected.
         1. **Amplification** will be automatically selected to the highest value without clipping.   Apply that value.
1. Fine tune the start point on each sample.
    1.  Click on the magnify icon 5 times to get highly granular.  (Audacity icon)   
    1.  Drag the start point to the very first instance the sound starts happening.
    
#### Export all samples as wav files.
1.  **File -> Export Audio** in Audacity
    1.  Create a new folder with a path that works for you.
    1.  Name files **Using Label/Track Names**
    1.  Export
    

### Polyphone (Sound Font Creation Software)
#### Import the samples
1.  In Polyphone, click on the samples icon (looks like a sine wave) and select the samples you want.
1.  If this is a loopable sound, in other words, one that can be sustained, use the toolbox icon to **Auto 
loop** all of your samples.
#### Create the instrument
1.  With all of the samples highlighted, click on the instrument icon (looks like a speaker)
    1. Type the name of the instrument (Ex., half_valve)
    1. Keep **Link selected samples** checked.
1.  Edit the **sample root keys** are correct.  If not, override with the **Root Key** field.
    1. Edit the **Key Ranges** which will typically be the root key plus or minus one.
        1.  For the lowest sample, be sure to set the low range of the Key Range to 52!   Notes below that range will be used to switch presets, and you we don't want those notes to be playable by any of our sounds.
        1.  For the highest note, set the range to 99.
    1. If you have multiple dynamics in your samples, edit the **Velocity Range** as well.
        1.  Guide line:  With 2 dynamics, 1-69 for softer dynamic and 70-127 for louder dynamic.
        2.  Guide line:  With 3 dynamics, split as 1-59, 60-100, 101-127.
#### Create the preset
1.  With the instrument highlighted, click on the preset icon (looks like eighth notes)
    1. Keep the suggested name.
    1. Keep **Link selected instrumets** selected.
#### Export the font
1.  Use the Hamburger menu and  **Export Soundfonts**
