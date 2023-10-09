You'll need to clone 3 repos

1. https://github.com/Die4Ever/deus-ex-randomizer
1. https://github.com/LayDDentonProject/Lay-D-Denton-Project
1. https://github.com/Die4Ever/unrealscript-injector

----------

In the `deus-ex-randomizer` folder, copy the file `compiler_settings.example.json` to `compiler_settings.json` and modify the paths. You really only need to mess with the `"default"` profile

* `"source_path"` will be your unmodified game code (don't need the whole game just the code, so it doesn't need the Maps, Music, or System folders)
  * You can get the code by using UnrealEd to Export All Classes, or I think UCC can do it with `ucc batchexport`
* `"out_dir"` will be the output directory. The System folder in this copy of the game needs to have UCC.exe in it.

-----------

From within the `deus-ex-randomizer` folder (the current working directory is important because this is how it finds the `compiler_settings.json` and `compiler_settings.default.json` files)
* Run the command `..\unrealscript-injector\compiler.py` (again, the `..\` is important)
* Type in `default` to compile that profile (the vanilla version of DXRando)