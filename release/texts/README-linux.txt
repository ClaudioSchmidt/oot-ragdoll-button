Ragdoll Button 1.2.1 for Linux - a button that turns Link into a physics ragdoll, Ocarina of Time (Switch 2), game 1.1.1
For a PC port's native Linux build (Hookshot, Triforce, Longshot). Needs HSML 2.1 for Linux: https://gamebanana.com/tools/25276
Tested in WSL with a software renderer (Hookshot v2.3.2, Triforce v0.8.3, Longshot v3.2.0): the mod loads. Not played yet.
It runs from its settings file, mods/Ragdoll Button/oot_ragdoll.txt (the same file and words as on Windows; copy yours
over). With HSML's Mod Menu for Linux (hsml/libhsml-ui.so, in HSML 2.1's Linux zip) its page and its menu key work as on Windows. Without it they do nothing; its log, ragdoll.log in
the game folder, then says "settings page: none".

INSTALL
Extract the zip into the port's folder (the one holding bin/): gives mods/Ragdoll Button/. Start the game with HSML
(its README: sh hsml/hsml-start.sh). hsml.log lists the mod as "loaded".
Uninstall: delete the mod folder.

CONTROLS (defaults; change them in oot_ragdoll.txt)
R ........................ ragdoll; while down, every press kicks him again
Hold R ................... push him (camera and left stick aim)
B ........................ get up (hold 1.5 s: at once)
D-pad Down twice ......... next force level (Player, Light, Medium, Strong, Mighty)

LINKS
Page:   https://gamebanana.com/mods/740650
Source: https://github.com/ClaudioSchmidt/oot-ragdoll-button (GPL-2.0, see LICENSE)
