
# MixinGradle (mainly for Tweaker Clients)
This is a modified version of MixinGradle 0.6 to work on at least Gradle 6.8.3 (and hopefully Gradle 7 in the future).


## The problem: Annotation Processor not working
When forge changed all of their Maven repository, modding broke especially for 1.8.9. Thankfully [asbyth](https://github.com/asbyth/) made [Forge 1.8.9 Modding in 2021](https://gist.github.com/asbyth/ba2cd9b66925f2437bbcfcd884d60af7) to fix most of the issues, but the problem is MixinGradle doesn't run the Annotation Processor because of the forked nature of changing older versions, meaning the annotation processor/mixin won't be included. 

Now the annotation processor itself is not even documented at all on [Sponge Wiki](https://github.com/SpongePowered/Mixin/wiki/), but thanks [SpongeMixins]( https://github.com/TimeConqueror/SpongeMixins) by TimeConqueror, it provides how the Gradle compileTask just needs to change the correct annotation processor. 

## Using
1. Follow [Forge 1.8.9 Modding in 2021](https://gist.github.com/asbyth/ba2cd9b66925f2437bbcfcd884d60af7) then come back here.

2. Change your MixinGradle dependencies from 

```
classpath "com.github.xcfrg:MixinGradle:0.6-SNAPSHOT"  
```
to 
```
classpath "com.github.ImportProgram:MixinGradle:0.6-SNAPSHOT" 
```

3. Download the jar file of mixin-8.0-SNAPSHOT from [here](https://github.com/ImportProgram/SpongeMixins/raw/master/mixin-0.8-SNAPSHOT.jar). DONT CHANGE THE NAME!

4. Place the jar in the root project directory (aka same folder as build.gradle file for your project)

5. Now you have proper refmap generation for MixinGradle 0.6 with ForgeGradle 2.1 and Gradle 6.8.3+

## Todo
- ~~Fix debugging, it's a mess~~
- ~Fix setting the mixin processor location, it will just overwrite it during compileTask most likely~
- Maybe not require the user to put the mixin jar file in the root directory? (ideas welcome for a fix)