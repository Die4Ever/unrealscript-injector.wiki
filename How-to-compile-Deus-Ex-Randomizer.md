# Prereqs

You'll need to clone 3 repos

1. https://github.com/Die4Ever/deus-ex-randomizer
1. https://github.com/LayDDentonProject/Lay-D-Denton-Project
1. https://github.com/Die4Ever/unrealscript-injector

* You'll also need the [Deus Ex SDK](https://github.com/Defaultplayer001/Deus-Ex-Universe-Community-Update-/raw/master/%5B1.0%5D%20Deus%20Ex%20-%20Windows-Linux-macOS-Android/CommunityUpdateFileArchiveDXPC/Official%20SDK/DeusExSDK1112f.exe) installed into the `out_dir` System folder (see below)
* And the `msvbvm50.dll` file in the same folder, or install the whole Msvbvm50.exe
    * [download here](http://download.microsoft.com/download/vb50pro/utility/1/win98/EN-US/Msvbvm50.exe)
    * (you can open `Msvbvm50.exe` with something like 7zip to get the individual `msvbvm50.dll` file)

# Organizing the code

In the `deus-ex-randomizer` folder, copy the file `compiler_settings.example.json` to `compiler_settings.json` and modify the paths. You really only need to mess with the `"default"` profile

* `"out_dir"` will be the output directory, the compiler will modify and delete many files in here so be careful. Initially you will need to make this as a full copy of the game. The System folder in this copy of the game needs to have UCC.exe in it. This is where you will play your builds.
  * On Windows/Bottles:
    * Use UnrealEd to extract original code with "Export All Classes"
    * Copy the resulting source code folders to `source_path`
  * On Linux: (can do this on Windows too, just skip the WINE)
    * Install WINE like: `sudo apt install wine64` or similar
    * Download Hanfling's HTK
      * http://coding.hanfling.de/launch/release/HTK-20160618.zip
      * Mirror: [HTK-20160618.zip](https://github.com/user-attachments/files/21112582/HTK-20160618.zip)
    * Run `wine System/UCC.exe fullbatchexport DeusEx.u "..\tmp"`
    * Copy the resulting source code folders from `../tmp` to `source_path/DeusEx/Classes/`
* `"source_path"` will be your unmodified game code (don't need the whole game just the code, so it doesn't need the Maps, Music, or System folders)

# Compiling

From within the `deus-ex-randomizer\src\` folder (the current working directory is important because this is how it finds the `compiler_settings.json` and `compiler_settings.default.json` files)
* Run the command `python ..\..\unrealscript-injector\compiler.py` (again, the `..\..\` is important)
* Type in `default` to compile that profile (the vanilla version of DXRando)

# Automated test for savegame compatibility (optional)

You will also want the test v3.5.2 save file in your game's Save folder (not SaveDXRando and not in Documents, the tests run with UCC.exe not Kentie's DeusExe or any launcher like that.) [Save0001.zip](https://github.com/user-attachments/files/20598060/Save0001.zip)
