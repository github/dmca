Before disabling any content in relation to this takedown notice, GitHub
- contacted the owners of some or all of the affected repositories to give them an opportunity to [make changes](https://docs.github.com/en/github/site-policy/dmca-takedown-policy#a-how-does-this-actually-work).
- provided information on how to [submit a DMCA Counter Notice](https://docs.github.com/en/articles/guide-to-submitting-a-dmca-counter-notice).

To learn about when and why GitHub may process some notices this way, please visit our [README](https://github.com/github/dmca/blob/master/README.md#anatomy-of-a-takedown-notice).

---

DMCA TAKEDOWN NOTICE  
  
1. Copyright owner  
  
I am the copyright owner. My name is [private]. [private] create and publish web tools at nogard.dev under the name "[private]", including the Minecraft Chibi Skin Maker. [private] wrote the work described below [private], and [private] have never licensed it to anyone.  
  
2. The original copyrighted work  
  
The JavaScript source code of the "Minecraft Live" style renderer in [private] Minecraft Chibi Skin Maker: its rendering functions, the tables written for it (sprite, box, part, profile, plan, camera, turn and material tables), and its internal names.  
  
The tool: https://nogard.dev/tools/minecraft-chibi-skin-maker  
Its program file: [private]  
The file carries [private] notice "Copyright (c) 2026 [private]. All rights reserved." It has been minified since 9 October 2026, so the internal names no longer appear in it, but the tables still do, for example the glossy material preset {sat:1.18,con:1.06,bri:3,top:1.22} and the headTiltFront part row. The copy was made in August 2026 from the readable version [private] served then; I can provide that version on request.  
  
The work is not under an open source license. [private] do not use technological measures to control access to it.  
  
3. The infringing material  
  
Not the entire repositories; these files and release assets:  
  
(a) Repository cl0rex1/quiby.core, directory apps/launcher/src/renderer/src/utils/chibiLive/, added in commit https://github.com/cl0rex1/quiby.core/commit/28efb5ea6f3c58f0e0c0f6191cf0157a591fa7b6 ("v5 add new engine", 25 August 2026) and still on the default branch (main, commit 1df0d62ec7cf1a0f24fa3d3e62f833bef2d148b3):  
https://github.com/cl0rex1/quiby.core/tree/main/apps/launcher/src/renderer/src/utils/chibiLive  
https://github.com/cl0rex1/quiby.core/blob/1df0d62ec7cf1a0f24fa3d3e62f833bef2d148b3/apps/launcher/src/renderer/src/utils/chibiLive/constants.ts  
https://github.com/cl0rex1/quiby.core/blob/1df0d62ec7cf1a0f24fa3d3e62f833bef2d148b3/apps/launcher/src/renderer/src/utils/chibiLive/chibiLiveEngine.ts  
https://github.com/cl0rex1/quiby.core/blob/1df0d62ec7cf1a0f24fa3d3e62f833bef2d148b3/apps/launcher/src/renderer/src/utils/chibiLive/types.ts  
  
(b) Repository cl0rex1/quiby-launcher-releases: six releases whose builds bundle the copied code. All six were published after [private] original notice of 27 October 2026. (Release v1.1.8, named in that notice, has since been removed.)  
https://github.com/cl0rex1/quiby-launcher-releases/releases/tag/v1.1.9 (published 28 October 2026)  
https://github.com/cl0rex1/quiby-launcher-releases/releases/tag/v1.1.10 (30 October 2026)  
https://github.com/cl0rex1/quiby-launcher-releases/releases/tag/v1.1.11 (8 November 2026)  
https://github.com/cl0rex1/quiby-launcher-releases/releases/tag/v1.1.12 (8 November 2026)  
https://github.com/cl0rex1/quiby-launcher-releases/releases/tag/v1.1.13 (10 November 2026)  
https://github.com/cl0rex1/quiby-launcher-releases/releases/tag/v1.1.14 (10 November 2026)  
Each release has six assets, named after its version, for example in v1.1.14: quiby-core-1.1.14-1-x86_64.pkg.tar.zst, quiby-core-1.1.14-1-x86_64.pkg.tar.zst.sha256, quiby.core-Setup-1.1.14.exe, quiby.core-Setup-1.1.14.exe.blockmap, latest.yml and beta.yml.  
  
I unpacked the Linux package of each release. Its bundled renderer (resources/app.asar) contains [private] code:  
- v1.1.9: dist/assets/index-FfHDVU7m.js  
- v1.1.10: dist/assets/index-CtsgCMcR.js  
- v1.1.11: dist/assets/index-B9xfAfnA.js  
- v1.1.12: dist/assets/index-BQXGBaDH.js  
- v1.1.13: dist/assets/index-DYaC--OT.js  
- v1.1.14: dist/assets/index-C_GfH8UX.js  
Each of these files contains 64 of [private] internal names and [private] tables, for example the glossy material preset {sat:1.18,con:1.06,bri:3,top:1.22} and the headTiltFront part row. The Windows installers belong to the same releases; [private] did not unpack them.  
  
4. How the files match [private] source  
  
- mlEdgeColor (chibiLiveEngine.ts line 129) is [private] function statement for statement, using [private] constant names ML_EDGE_V, ML_EDGE_S and ML_EDGE_S_ADD with [private] values 0.46, 1.45 and 0.28; it is only reformatted and typed. symNearest (line 107) likewise.  
- 50 of their 51 table rows are identical to mine character for character, for example constants.ts line 80 (headTiltFront), line 87 (lLegSole), and chibiLiveEngine.ts line 366 (glossy: { sat: 1.18, con: 1.06, bri: 3, top: 1.22 }).  
- 32 of their 35 ML_*/ml* names are [private] code's internal names, which are never shown to users of [private] tool.  
- Their own tasks.md says "Integrated authentic nogard.dev [private] Chibi models" (line 100) and "Extracted Minecraft Live chibi rendering algorithms (ML_PARTS, ML_BOXES, ML_CAMERAS, ML_GROUPS)" (line 160):  
https://github.com/cl0rex1/quiby.core/blob/1df0d62ec7cf1a0f24fa3d3e62f833bef2d148b3/tasks.md#L100  
https://github.com/cl0rex1/quiby.core/blob/1df0d62ec7cf1a0f24fa3d3e62f833bef2d148b3/tasks.md#L160  
  
I can send the unpacked bundles and their SHA-256 hashes on request.  
  
5. Requested remedy  
  
The reported content must be removed: the files listed in 3(a) (in practice the whole chibiLive directory, which exists only to run them) and the code depending on them, from every branch and from the git history; and the release assets listed in 3(b), together with any other build containing this code. Attribution would not remedy it; I do not license this code.  
  
Forks: none (both repositories have 0 forks as of 26 November 2026).  
  
6. Alleged infringer  
  
GitHub user cl0rex1, owner of both repositories. Commit email: [private]  
  
7. Statements  
  
I have a good faith belief that use of the copyrighted materials described above on the infringing web pages is not authorized by the copyright owner, or its agent, or the law.  
  
I have taken fair use into consideration.  
  
I swear, under penalty of perjury, that the information in this notification is accurate and that I am the copyright owner, or am authorized to act on behalf of the owner, of an exclusive right that is allegedly infringed.  
  
I have read and understand GitHub's Guide to Submitting a DMCA Takedown Notice.  
  
8. Contact  
  
[private]  
Email: [private]  
Phone: [private]  
[private] 
  
Signature: [private]  
[private]  
