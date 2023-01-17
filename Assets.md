# Assets

Trinary University is a Simulation Game based on a University, it has two Blackboards and a Question board, and all the text comes from a .Net 7 MAUI C# application I wrote just for this Game data, so the text files are all in the same folder with the name of the language in it, for example, for English the folder is Content\Movies\Text\en, and files are named as follows, R for the Room number, then the type, which can be Q for Question, A for Answer, BB1L for Blackboard 1 Lesson, BB2L for Blackboard 2 Lesson, and N for Navigation, and all the Audio files a named similar, Room, Type, and Lesson number, for example, Room 1, Lesson 1, has an Audio file for Q, BB1L, and BB2L, so R1BB1L01.wav.

I plan on asking 66 questions, and 792 files and that is just for Level 1, thus I do not want to hard code text or the audio files, and therefore, must access these assets via the file link.

I wrote a C++ interface to read and write files inside UE, it also verifies the path is correct and the file exists.

This appears to work fine for Text, but I am having issues with audio using the new Metasound, I have a function that creates the file name, then in blueprints I use a Metasound Source object that takes WaveAsset as an input, so I use Add Audio Component and Set String Parameter, I will show snapshots.

The Metasound Source looks like this

![MMS](https://github.com/Light-Wizzard/Trinary-University/blob/main/images/MSS.png)

The Blueprint code looks like this
![MMS](https://github.com/Light-Wizzard/Trinary-University/blob/main/images/PlayMSS.png)

Currently, the Audio part does not work, and no sound plays.

I am having issues with UE FPaths::ProjectDir() and FPaths::ProjectUserDir(), I use both to try to find the path to Movies, the documentation is [https://unrealcommunity.wiki/revisions/6100e80f9c9d1a89e0c30bb6](https://unrealcommunity.wiki/revisions/6100e80f9c9d1a89e0c30bb6), my code looks like this:

```c
bool UBFL_C_TU::IsFile(FString fileName, FString &textOut)
{
    if (FPlatformFileManager::Get().GetPlatformFile().FileExists(*(FPaths::ProjectDir() + fileName)))
    {
        textOut = FPlatformFileManager::Get().GetPlatformFile().ConvertToAbsolutePathForExternalAppForRead(*(FPaths::ProjectDir() + fileName));
        return true;
    }
    else if (FPlatformFileManager::Get().GetPlatformFile().FileExists(*(FPaths::ProjectUserDir() + fileName)))
    {
        textOut = FPlatformFileManager::Get().GetPlatformFile().ConvertToAbsolutePathForExternalAppForRead(*(FPaths::ProjectUserDir() + fileName));
        return true;
    }
    // Try this
    textOut = FPlatformFileManager::Get().GetPlatformFile().ConvertToAbsolutePathForExternalAppForRead(*fileName);
    if (FPlatformFileManager::Get().GetPlatformFile().FileExists(*textOut))
    {
        return true;
    }
    // Debug it
    FString ProjectDirectory = FPaths::ProjectDir();
    UE_LOG(LogTemp, Error, TEXT("FilePaths: ProjectDirectory: %s"), *ProjectDirectory)
    ProjectDirectory = FPaths::ProjectUserDir();
    UE_LOG(LogTemp, Error, TEXT("FilePaths: ProjectUserDir: %s"), *ProjectDirectory)
    return false;
}
```
It checks to see if the file exists, I use 2 methods to locate the root, but when I package it for shipping, this does not work, and why I am adding log entries to try to figure out how to get the full path you are running, maybe I can use C++ to fix this, but I need to use UE framework to be cross-platform.

I have 2 issues, first is that I cannot seem to pass in the path to Metasound using the above setup, I also tried to plug in the name of the file that UE imported, and it will not play in the same method as above, just remove the input and type in the name manually, and the second one is that the API for getting the folders does not work once it is deployed, which is a huge problem, I have to go to the forum on that one, it might be a bug, why would have this API if it did not work once you package it, but that is what is happening to me now.
