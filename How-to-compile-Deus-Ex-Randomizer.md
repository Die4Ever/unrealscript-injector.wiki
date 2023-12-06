You'll need to clone 3 repos

1. https://github.com/Die4Ever/deus-ex-randomizer
1. https://github.com/LayDDentonProject/Lay-D-Denton-Project
1. https://github.com/Die4Ever/unrealscript-injector

* You'll also need the [Deus Ex SDK](https://github.com/Defaultplayer001/Deus-Ex-Universe-Community-Update-/raw/master/%5B1.0%5D%20Deus%20Ex%20-%20Windows-Linux-macOS-Android/CommunityUpdateFileArchiveDXPC/Official%20SDK/DeusExSDK1112f.exe) installed into the `out_dir` System folder (see below)
* And the `msvbvm50.dll` file in the same folder, or install the whole Msvbvm50.exe
    * [download here](http://download.microsoft.com/download/vb50pro/utility/1/win98/EN-US/Msvbvm50.exe)
    * (you can open `Msvbvm50.exe` with something like 7zip to get the individual `msvbvm50.dll` file)

----------

In the `deus-ex-randomizer` folder, copy the file `compiler_settings.example.json` to `compiler_settings.json` and modify the paths. You really only need to mess with the `"default"` profile

* `"out_dir"` will be the output directory, initially you will need to make this as a full copy of the game. The System folder in this copy of the game needs to have UCC.exe in it. This is where you will play your builds.
  * Extract the code by using UnrealEd to Export All Classes, or I think UCC can do it with `ucc batchexport`, and copy the resulting code to `source_path`
* `"source_path"` will be your unmodified game code (don't need the whole game just the code, so it doesn't need the Maps, Music, or System folders)

-----------

From within the `deus-ex-randomizer` folder (the current working directory is important because this is how it finds the `compiler_settings.json` and `compiler_settings.default.json` files)
* Run the command `python ..\unrealscript-injector\compiler.py` (again, the `..\` is important)
* Type in `default` to compile that profile (the vanilla version of DXRando)