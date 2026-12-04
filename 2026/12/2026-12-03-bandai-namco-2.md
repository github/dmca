Before disabling any content in relation to this takedown notice, GitHub
- contacted the owners of some or all of the affected repositories to give them an opportunity to [make changes](https://docs.github.com/en/github/site-policy/dmca-takedown-policy#a-how-does-this-actually-work).
- provided information on how to [submit a DMCA Counter Notice](https://docs.github.com/en/articles/guide-to-submitting-a-dmca-counter-notice).

To learn about when and why GitHub may process some notices this way, please visit our [README](https://github.com/github/dmca/blob/master/README.md#anatomy-of-a-takedown-notice).

---

Note: Because the parent repository was actively being forked when this DMCA takedown notice was received, and there were no known forks at the time they submitted the takedown notice, GitHub processed the takedown notice against the entire network of 46 repositories, inclusive of the parent repository.

---

Dear GitHub Trust & Safety:

 

Thank you for disabling [invalid] and for your prior action on the [invalid] account.

In response to your request, we are attaching a second DMCA takedown notice that supplements our prior notice.  Additionally, per your request, we provide below, for each remaining repository, (1) an identification of the specific files and release assets that contain Bandai Namco Entertainment Inc.’s (“Bandai Namco”) copyrighted material, and (2) where applicable, a description of the technological protection measures that the repository’s contents circumvent. This message supplements our notice dated October 23, 2026, and the statements and attestations in that notice apply equally to the information below.

 

For reference, TEKKEN 6’s Xbox 360 title ID is 4E4D07FC and its main executable is Default.xex. Its PlayStation 3 product code is BLUS30359, and its main executable is EBOOT.BIN.

 

1. https://github.com/Ekspym/Tekken6-native-online

 

This repository distributes files that enable members of the public to create unauthorized derivative versions of the video game TEKKEN 6.  The files tekken6_native_online.zip and tekken6_native_online_patch.zip are attached to every release from v2.7.0 through v3.1.5 (e.g., https://github.com/Ekspym/Tekken6-native-online/releases/download/v3.1.5/tekken6_native_online.zip). These assets contain the following:

 

Unauthorized Copies of TEKKEN 6 artwork. The executable “Tekken6 Native Online.exe” (included in both v3.1.5 assets) embeds, as Qt resources (“:/ranks/NN.png” and “G00.png” through “G40.png”), more than 80 image files that reproduce TEKKEN 6’s rank emblem artwork (e.g., “8th kyu,” “2nd dan,” “Champion,” “Fujin,” “Dragon Lord,” “Tekken Lord,” “Tekken Emperor”). The project’s own source code confirms the origin of these images. Its file widgets.cpp describes them as “cut from the game’s rank graphics,” and its tools/rank_icons.py script exists to cut them “out of a picture of the game’s rank graphics.”
 

Copied TEKKEN 6 program code. The file tools/shader_cache/4E4D07FC.xsh (1,033,160 bytes) is a shader storage file containing TEKKEN 6’s own graphics shader programs (Xbox 360 GPU microcode), recorded as the Game ran. The project’s tools/shader_cache.py describes this file as containing the guest (i.e., TEKKEN 6) shaders the game “met” during play. The accompanying file tools/shader_cache/4E4D07FC.rov.d3d12.xpso contains pipeline descriptions derived from those shaders.
 

Circumvention tool. The file builder/bin/rexglue.exe decrypts TEKKEN 6’s encrypted executable. See Section 5 below.
 

Derivative code. The files builder/lib/libt6prebuilt.a, builder/project/tekken6_config.toml, and builder/project/tools/*.py consist of compiled code and scripts that hook into, call, replace, and rewrite functions of the translated TEKKEN 6 program. They are described in Section 2 below.
 

2. https://github.com/Ekspym/tekken6-native-online-source

 

Per the README of the repository above, this repository contains the source for every release, including the following:

 

builder/project/tekken6_config.toml and tekken6_manifest.toml. These files configure the translation of TEKKEN 6’s Default.xex into C++. They identify, by address, internal functions of the Game’s executable and the points within it where the project’s code is inserted.
builder/project/tools/pagemap_patch.py, rawstore_patch.py, sndcall_patch.py, and faststore_patch.py (duplicated under tools/). Each of these scripts opens the translated TEKKEN 6 program code (generated/default/tekken6_recomp.*.cpp) and rewrites it. They have no function other than modifying Bandai Namco’s code.
src/t6_hooks.cpp, src/t6_frame_data.cpp, and the other src/t6_*.cpp files. This code hooks the Game’s main loop at address 0x82219900. It wraps and replaces Game functions (e.g., sub_82267058) and directly invokes translated Game functions, such as sub_82285FC0, which the file itself calls “the game’s own requirement check.” The code can only compile and run when linked with a translated copy of TEKKEN 6.
tools/rank_icons.py, tools/shader_cache.py, and tools/make_package.py. These are the tools used to extract the Game artwork and to package the Game shader file described in Section 1.
 

These files are adaptations of TEKKEN 6’s program code that exist only to generate and modify an unauthorized version of the Game. See Micro Star v. FormGen Inc., 154 F.3d 1107 (9th Cir. 1998).

 

3. https://github.com/Ekspym/Tekken6-rollback

 

The files tekken6_rollback.zip and tekken6_rollback_patch.zip (v1.0 through v1.2.5) contain the following:

 

Icons\game_icons\BLUS30359\shortcut.ico. This file reproduces the TEKKEN 6 logo artwork from the PS3 version of the Game.
rpcs3.exe and builder\build_native.py. According to the script’s own description, the build process first decrypts TEKKEN 6’s EBOOT.BIN using the bundled modified rpcs3.exe (“decrypt EBOOT.BIN (this RPCS3, RB_DECRYPT)”). It then converts the Game’s program code into C++ (builder\ps3recomp\ppu_lifter.py) and compiles it, along with the files under builder\recomp, into a modified version of the Game. See Section 5 below.
 

4. https://github.com/mahmoud-mess/tekken6-recomp

 

Release “Iterate,” asset Tekken6-Builder-Windows-0.9.4.zip. The archive builder/project.zip contains third_party/rexglue-sdk/src/system/xex_module.cpp. That file includes the Xbox 360 retail XEX decryption key (“xe_xex2_retail_key”) and the code that applies it to decrypt the Game’s executable. The builder accepts only TEKKEN 6. tools/build_from_iso.py verifies the input executable’s SHA-256 hash against a list of supported TEKKEN 6 versions and rejects all others.
Repository files tekken6_config.toml, tekken6_manifest.toml, src/, patches/rexglue/0001-tekken6-runtime.patch, and tools/build_from_iso.py. These are the configuration, runtime hooks, and tooling that direct the decryption, translation, and modification of TEKKEN 6’s Default.xex. They serve the same function as the files described in Section 2.
 

5. Circumvention of technological protection measures (17 U.S.C. § 1201)

 

Xbox 360 (Sections 1, 2, and 4). TEKKEN 6’s program code is distributed in Default.xex in the XEX2 format. The code is encrypted (AES-128) and digitally signed. On a retail console, it can be decrypted only by the console’s security system, using a key that has never been released to the public. Without that key, the program code cannot be read, copied, or translated. The encryption therefore effectively controls access to Bandai Namco’s copyrighted program code. The builders distributed in these repositories decrypt Default.xex using the retail key without authorization, as the first step in translating the Game into a new executable. These are rexglue.exe in the Ekspym/Tekken6-native-online release assets and the ReXGlue source, with the embedded key, in the mahmoud-mess/tekken6-recomp release. As packaged here, each builder checks that the input is TEKKEN 6 and refuses any other title. Its only function is therefore to circumvent the protection on TEKKEN 6.

 

PlayStation 3 (Section 3). TEKKEN 6’s PS3 executable, EBOOT.BIN, is distributed as an encrypted, signed SELF file. It can be decrypted only by the PS3’s security system using keys that are not publicly released, and that encryption effectively controls access to the Game’s program code. The Tekken6-rollback release circumvents this measure. Its build script uses the bundled modified rpcs3.exe to decrypt EBOOT.BIN, so that the Game’s code can be extracted, converted into C++, and recompiled.

Accordingly, these repositories also contain technology that is primarily designed to circumvent technological measures that control access to TEKKEN 6, in violation of 17 U.S.C. § 1201(a)(2).

 

We have a good faith belief that use of the copyrighted materials described above is not authorized by the copyright owner, its agent, or the law. I have taken fair use into consideration. I swear, under penalty of perjury, that the information in this notification is accurate and that I am authorized to act on behalf of the owner of an exclusive right that is allegedly infringed.

 

We request that GitHub disable access to the four repositories identified above, including all of their releases. Please let us know if you need anything further.

Nothing herein constitutes a waiver of any of Bandai Namco’s rights, claims, or remedies, all of which are expressly reserved.

 

Sincerely,

/s/ [private]  
[private]  
A Professional Corporation of Mitchell Silberberg & Knupp LLP  
2049 Century Park East, 18th Floor, Los Angeles, CA 90067  
[private] | [private]
