Welcome to the smali_tooling wiki!

Take an APK, decompile it with APKtool (`apktool d some.apk -o BASE_DIR`)

Create a git repo in the BASE_DIR, and make a commit, so that the script can revert to it after unsuccesful patching.

Make git.exe accesible in your %PATH%.

Connect your phone with USB debugging enabled

Run `patch_clinit_list.py  -d BASE_DIR  -c smali_classes4/o  [-v] [-f list_of_smalis.txt]`

It will patch whatever it can find, and will run `build.bat`

`build.bat` will try to assemble the apk back, to sign it and install on the phone.

Have fun.