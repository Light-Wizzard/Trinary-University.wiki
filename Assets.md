# Assets

Trinary University is a Simulation Game based on a University, it has two Blackboards and a Question board, and all the text comes from a .Net 7 MAUI C# application I wrote just for this Game data, so the text files are all in the same folder with the name of the language in it, for example, for English the folder is Content\Movies\Text\en, and files are named as follows, R for the Room number, then the type, which can be Q for Question, A for Answer, BB1L for Blackboard 1 Lesson, BB2L for Blackboard 2 Lesson, and N for Navigation, and all the Audio files a named similar, Room, Type, and Lesson number, for example, Room 1, Lesson 1, has an Audio file for Q, BB1L, and BB2L, so R1BB1L01.wav.

I plan on asking 66 questions, and 792 files and that is just for Level 1, thus I do not want to hard code text or the audio files, and therefore, must access these assets via the file link.

I wrote a C++ interface to read and write files inside UE.

This appears to work fine for Text, but I am having issues with audio using the new Metasound, I have a function that creates the file name, then in blueprints I use a Metasound Source object that takes WaveAsset as an input, so I use Add Audio Component and Set String Parameter, I will show snapshots.

The Metasound Source looks like this

![MMS](https://github.com/Light-Wizzard/Trinary-University/blob/main/images/MSS.png)

The Blueprint play code looks like this
![MMS](https://github.com/Light-Wizzard/Trinary-University/blob/main/images/PlayMSS.png)

Currently, the Audio part does not work, and no sound plays.
