* Incomplete wiki
* Used [Dolphin MMJR](https://github.com/Bankaimaster999/Dolphin-MMJR/releases) unless noted
* Personally rated. Some might find games play better or worse than what is noted
* Each game is played around 15~20 mins or up to first boss
* Games might run far worse at certain parts. Keep this in mind

<details>
<summary>Dolphin MMJR Settings Dropdown</summary>

Setting|Sub-Category|Change|Note
:-----:|:-----------|:-----|:----
`General`|CPU Core|JIT ARM64 Recompiler
||Dual Core|Enabled
||Overider CPU Clock Speed|Enabled
||Emulated CPU Clock Speed|100%|Try changing speed up or down to get preferred speed
||Speed Limit|100%
||Sync On Skip Idle|Enabled
||Fast Disc Speed|Disabled
||JIT Follow Branch|Enabled
||Audio Stretching|Disabled
||Stretching Buffer Size|80
||Audio Backend|OpenSLES
`Graphics Setting`|Video Backend|Vulkan|Try OpenGL only when game doesn't work on Vulkan
||Shader Compilation|Skip Drawing|Will reduce stutter but may cause problems
||Compile Shaders Before Starting|Enabled
||Backend Multithreading|Enabled
`Enhancements`|Scaled EFB Copy|Disabled
||Per-Pixel Lighting|Disabled
||Force Texture Filtering|Disabled
||Force 24-bit|Enabled
||Disable Fog|Disabled
||Disable Copy Filter|Disabled
||Arbitry Mipmap Detection|Enabled
||Approximate Logic Op|Enabled
||Widescreen Hack|Up to user
`Hacks`|Skip EFB Access from CPU|Enabled
||Ignore Format Change|Enabled
||Store EFB Copies to Texture Only|Enabled
||Defer EFB Copies to RAM|Enabled
||Defer EFB Cache Invalidation|Enabled
||Texture Cache Accuracy|Low|Change to High if text is garbled
||GPU Texture Decoding|Disabled
||Store XFB Copies to Texture Only|Enabled
||Immediately Present XFB|Enabled
||Skip Presenting Duplicate Frames|Enabled
||Fast Depth Calculation|Enabled
||THEM Cache Emulation|Enabled

</details>

Item|Note|
:---:|:---|
🟩|Playable with little to no issues (Game is enjoyable to play)
🟦|Playable with minor FPS dips, graphical errors, or has issues in non-essential areas. 
🟧|Playable with consistent FPS dips & graphical errors. Some might not find it an enjoyable experience
🟥|Not playable or enjoyable experience

Game Name|Region|Controller|Playable|Fixes/Notes
:--------|:----:|:--------:|:-------:|:---------
Bleach - Shattered Blade|USA|Wii+Nunchuck|🟩|
Bleach - Versus Crusade|Japan|Classic|🟩|
Earth Seeker|Japan|Classic|🟦|`Hacks > Texture Cache Accuracy > High` & `General > Emulated Clock Speed > 75% or Under`. FPS can drop during attacks
Kamen Rider - Dragon Knight|USA|Classic|🟩|

