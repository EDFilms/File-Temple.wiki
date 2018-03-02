Compiling Scene Track
===

SceneTrack has a number of build scripts based around the Genie Project Builder. It also has batch files and shell script files to automatically build and deploy SceneTrack.

Please note: Make sure the FBX SDK is installed, as per the FBX SDK Instructions. 

To Compile
---

1. Goto the Project folder, then to ``Core/Projects``
2. Double Click on ``vs2015.bat`` or ``xcode.command`` to build for that particular compiler
3. The resulting builds and header files will be in the ``/Build/`` and ``../GCAP.Unity`` folders

To Develop
---

To develop for SceneTrack. The process is very similar.

1. Goto to the Project folder, then to ``Core/Projects``
2. Double Click on ``make_vs2015.bat`` or ``make_xcode.command`` to build project files for that particular compiler
3. The project files will be made in the same directory