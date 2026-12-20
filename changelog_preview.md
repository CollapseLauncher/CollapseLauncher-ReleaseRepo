![UpdateIsAvailable-Campaign-Columbina](https://github.com/user-attachments/assets/e7043018-4d49-48f2-adf1-3c846fd3c3e4)

# Preview 1.84.11 (Codename: Columbina) - What's new?
- **[Fix][ZZZ Game Repair]** [Fix repair failing on files listed by both manifests](https://github.com/CollapseLauncher/Collapse/commit/d9a26984af8cd9a331ea24755c794a5bb67be884), by @shatyuka
- **[Imp][ZZZ]** [Decouple log tail watcher and Watch for the game engine logs](https://github.com/CollapseLauncher/Collapse/commit/4f470105e5c85eab9e00a90b1ed1bb1ca3616cf9), by @neon-nyan 
- **[Imp]** [Allow the game to bring its window to the front when run under explorer](https://github.com/CollapseLauncher/Collapse/commit/d3569077c4dc0f28b12655906a65d4b259d31b02), by @shatyuka 
- **[Imp]** Improves font rendering for Chinese Characters, by @shatyuka 
  - [Apply the launcher language to text rendering](https://github.com/CollapseLauncher/Collapse/commit/0217003955a44cf98416531a3435ce8382ce10fd)
  - [Compress punctuation only for Chinese](https://github.com/CollapseLauncher/Collapse/commit/557216263a79475799f3a8742800608018f05fdb)
- **[Imp][Docs]** Documentation improvements, by @alphan3231 
  - [docs: add accessible names for download links and UI overview](https://github.com/CollapseLauncher/Collapse/commit/ebedceb4d287342ba745bf53cfc69ac82941204b)
  - [docs: fix ZstdNet repository and license links](https://github.com/CollapseLauncher/Collapse/commit/e06122fd6e94249f5613110b9811156c80b4db7d)
  - [docs: explain submodule setup for existing clones](https://github.com/CollapseLauncher/Collapse/commit/75d094955541c65162c96ab3d090dcf16fca3cfe)
- **[Imp]** Update Hi3Helper.Throttle Service to V2 Spec, by @neon-nyan 
- **[Fix/Imp]** Statically Linked Hi3Helper.Throttle to fix False-Positive detection by Microsoft Defender, by @neon-nyan
- **[Imp][DBHandler]** [Normalize database URL scheme to avoid Unsupported scheme](https://github.com/CollapseLauncher/Collapse/commit/6e2b5fd952cd28b12487f7e0603fc17482923094), by @shatyuka 
- **[Imp][SteamTool]** Steam Library Reader Improvements, by @shatyuka 
  - [Remove appinfo.vdf parsing that crashes on a missing Steam cache](https://github.com/CollapseLauncher/Collapse/commit/c418e7d940c2b383f3c644d8b336958098e21915)
  - [Replace line-based regex parsing with a text KeyValues parser](https://github.com/CollapseLauncher/Collapse/commit/d050c883c5455c248ba3f3d48c9870287aa6f6d4)
  - [Drop the reference comment for the removed regex parsing](https://github.com/CollapseLauncher/Collapse/commit/e1e20df6edf6f685992988f34556a17f48939be6)
- **[Fix][Logger]** [Fix console allocation failing when the process is already attached](https://github.com/CollapseLauncher/Collapse/commit/8490c24f88198c8c8abe6e62ee0e5395286b462c), by @shatyuka 
- **[Fix/Imp]** Minor UI Improvements and Fixes, by @neon-nyan 
  - [Fix text wrapping on Homepage QR Frame](https://github.com/CollapseLauncher/Collapse/commit/574d6afe99681a512778471ab27076a2d6a53460)
  - [Cache Carousel Images](https://github.com/CollapseLauncher/Collapse/commit/8a77b53d90a0a54e51ec1a7a3fe98f0a08aa2c50)
  - [Fix Plugin-based Games Install routines updates the UI too frequent, causing UI to hang](https://github.com/CollapseLauncher/Collapse/commit/ef6d299f7455c316ca143c9d4c7b730233bf01b8)
- **[Fix]** [Fix WebView2 user data got reset](https://github.com/CollapseLauncher/Collapse/commit/2da15e45d8d198fd304a8fba509c6d8636528efb), by @neon-nyan 
- **[Imp]** [Adding Discord Presence ID for upcoming HoYoverse/miHoYo games](https://github.com/CollapseLauncher/Collapse/pull/946/commits/d0a1419327cfd26fdbfd86088ab9c457d92d7320), by @neon-nyan 

**Full Changelog**: https://github.com/CollapseLauncher/Collapse/compare/CL-v1.84.10-pre...CL-v1.84.11-pre

# Preview 1.84.10 (Codename: Columbina) - What's new?
## **[New]** Adding Support for New Title: Petit Planet
We welcomed HoYo's new "Cozy galactic Life Simulation" game called Petit Planet, released on December 4th 2026. You can now download and play this game through Collapse Launcher.

Although, the game unfortunately won't be shipped with this release, however, we are planning to bring this game to Collapse via Metadata Update on December 6th 2026. Therefore, the following regions will be supported by Collapse:
- Global
- Mainland China

Unfortunately, due to the state of how the game launched, the Google Play Server version will not be available. Though, Bilibili server version will be added later on so..., stay tuned!

<img width="1500" height="500" alt="image" src="https://github.com/user-attachments/assets/68216e25-83d2-40ae-9813-aa8ac22a61ca" />

## **[New]** Asynchronous Direct3D Video Background Renderer Option, by @neon-nyan
We are adding Asynchronous Direct3D Swap-chain Renderer for rendering the Video Background. Swap-chain works by swapping the rendering buffer while frames being drawn and then displaying the drawn frames directly to your window. This renderer can be run outside of the UI Thread completely, thus greatly reducing stutters and frame skips while you're navigating through the UI.

However, some XAML-composite effects like Acrylic Effects used broadly by the UI might not work while this renderer is used. We recommend you to turn off the "Use Acrylic Blur Effect" option while using this renderer.

<img width="305" height="154" alt="image" src="https://github.com/user-attachments/assets/41a89c1b-9a12-4cd1-bbc5-48579105028b" />

## **[Imp]** Removing Legacy ZIP API for New Game Installation/Update, by @neon-nyan 
Collapse has been shipping this method of installation since before HoYoPlay and Sophon era. Before that, each games has its own launcher and also come with Zip-based package files. Since HoYoPlay became a thing, Zip-based packages are left behind and becoming obsolete overtime. Since HoYo no longer provides the endpoint to allow the installation via Zip-based packages and it no longer works, which causing some Collapse functionalities went broken, we decided to completely get rid out of it.

However, the options to disable Sophon on the App Settings still exist. But, you might expect that it won't do any effect since any Zip-based packages functions are no longer exists. This option will be removed in the future release of Collapse later.

# Other Notable Changes
- **[Imp]** [Disable FoldIdenticalMethodBodies](https://github.com/CollapseLauncher/Collapse/commit/2f7e47179fa0b843990021ee0aa403bc6753d936) to greatly reduce compilation time, by @neon-nyan 
- **[Imp]** Performance Improvements on Image Background Features
  - [Fix memory leak due to double loading](https://github.com/CollapseLauncher/Collapse/commit/f575ffa9ea6456cac38f4a795f312375e3eb9672)
  - [Use single storyboard on transition](https://github.com/CollapseLauncher/Collapse/commit/e3e9df49a68ab2d95fb989d2a98f9c9f3a2c4ff9)
- **[Fix]** [Skip scans when the game is not installed](https://github.com/CollapseLauncher/Collapse/commit/584c2fd845b79d30c89f354ce7e66a9f0bc4d66c), by @Aegisir 
- **[Fix]** Fix #925 [and Importer enhancement](https://github.com/CollapseLauncher/Collapse/commit/a879660e3296f47e5791393ddc851c214016364f), by @neon-nyan 
- **[Imp]** [Unify tray menus with WinUI on Windows 10 and 11](https://github.com/CollapseLauncher/Collapse/commit/27c1570c8cbe85f6a6538a35945b6462c34b621a), by @Aegisir 
- **[New][Hi3CacheUpdate]** [Reduce Cache Update size by using patch whenever possible](https://github.com/CollapseLauncher/Collapse/commit/32bfb622db4fb720fe506fea6c44064a57027b2a), by @neon-nyan 
- **[Fix][Hi3GameRepair]** [Fix Game Repair went broken due to DaftarPustakaV3's wrong pre-seed value on non-AOT build](https://github.com/CollapseLauncher/Collapse/commit/b362886f7908158549baecf202772d9c8a2b5b89)

**Full Changelog**: https://github.com/CollapseLauncher/Collapse/compare/CL-v1.84.8-pre...CL-v1.84.10-pre

# Preview 1.84.8 (Codename: Columbina) - What's new?
## **[Fix]** Stutters While Switching Image/Video Backgrounds, by @neon-nyan
The presenter frame of the Image and Video Background previously stutters while transitioning from the previous to the current one, noticeable especially on high-refresh rate monitors. This issue should be fixed now and the fade transitions should be a lot smoother.

> [!NOTE]
> The video was recorded in 240 FPS. To illustrate the comparison better, please try to reduce the playback speed to 0.5x or lower.

[2026-10-27 00-38-19.webm](https://github.com/user-attachments/assets/5e4a511e-6e79-487b-9e2a-3fc086d4a739)

## **[New]** https://github.com/CollapseLauncher/Collapse/issues/889 https://github.com/CollapseLauncher/Collapse/issues/906 [Add toggle to force static image on dynamic background](https://github.com/CollapseLauncher/Collapse/pull/920/commits/4767fb3f7e81b09a9dc159f55626a74d27e13f42)
The new "Force Static Image over Dynamic Background" has been added under the "Video Background Settings" section. While enabled, the dynamic background will use static image and video background will be disabled. However, if the background has only video file in it, the video will be kept playing. This setting is disabled by default.

<img width="320" alt="image" src="https://github.com/user-attachments/assets/fd8d8e14-5381-4bb4-8221-d087d4bf36f3" />

# Other Notable Changes
- **[Fix]** https://github.com/CollapseLauncher/Collapse/issues/917 [Background state went blank while restored/minimized from tray](https://github.com/CollapseLauncher/Collapse/pull/920/commits/f337d68ed98101080fec4bbf72574ca874a414b8), by @neon-nyan 
- **[Fix]** https://github.com/CollapseLauncher/Collapse/issues/918 [Maximized window not restored when disabling maximize](https://github.com/CollapseLauncher/Collapse/pull/920/commits/f0a1318ee71dfcf0f484ae60db7b14e60e81348f), by @shatyuka 
- **[Fix]** https://github.com/CollapseLauncher/Collapse/issues/910 Honkai: Star Rail Game Repair and Cache Update went Broken after v4.6 Update, by @neon-nyan 
- **[Fix]** Honkai Impact 3rd Game Repair went Broken after Back-end Metadata Format Migration to V3, by @neon-nyan 
- **[Fix]** Several HEIF/HEIC/AVIF Encoded Image Cannot be Read, by @neon-nyan

**Full Changelog**: https://github.com/CollapseLauncher/Collapse/compare/CL-v1.84.7-pre...CL-v1.84.8-pre

# Preview 1.84.7 (Codename: Columbina) - What's new?
## **[Fix]** Property Assignment Race Condition on Game Update State, by @neon-nyan 
This bug caused some issues in some game update mechanisms (in this example: Zenless Zone Zero Update 3.3.0), where it was previously unable to recognize the update and caused the game to be left erroneously on the previous version. The bug caused certain values for the game version from the Sophon API to go missing due to a race condition and false assignments on the loader properties, causing a domino effect which resulted the game version being null and assigning a version from a deprecated ZIP API.

## **[Imp]** Memory Allocation Optimization on Sophon and SharpHPatchZ Submodules
Thanks to the [SharpHPatchZ (formerly SharpHDiffPatch)](https://github.com/CollapseLauncher/SharpHDiffPatch.Core) rewrite (V3), the library provides significant improvements primarily in Memory Allocation and in supporting real multi-threading processing. These improvements are mainly targeted at Sophon, as it primarily uses SharpHPatchZ to update each file to its newer version. Instead of allocating more than 2 GB, the memory allocation is now around **400-700 MB** (as tested in 16-thread systems). You can check out [**this PR**](https://github.com/CollapseLauncher/SharpHDiffPatch.Core/pull/11) for more of that juicy info! :eyes:.

## **[New]** [Game Settings Subsystem Support for Plugin-based Games](https://github.com/CollapseLauncher/Collapse/pull/900), by @Cryotechnic 
We have implemented a new Update 6 extension for the v1 API Standard. The plugin developer can now add customizations to the game into Collapse Launcher. To see the example of the implementation, see the source code of our Wuthering Waves plugin [here](https://github.com/CollapseLauncher/Hi3Helper.Plugin.Wuwa/tree/main/Hi3Helper.Plugin.Wuwa/Management/Settings).

<img width="962" height="541" alt="image" src="https://github.com/user-attachments/assets/1f668111-fbf7-445a-b90c-70c1693ba87b" />

## **[Imp]** [Optimizing Background Video/Image Renderer](https://github.com/CollapseLauncher/Collapse/pull/915), by @neon-nyan 
Optimized the Background Video/Image Load routines which provides better memory allocation after dispose/use of each frame. This release also provides major improvements on the frame renderer for background video playback, including direct GPU draw calls to the frame's IDirect3DTexture outside of the UI thread, which reduces the VRAM usage and (hopefully) stutters.

### Video Background Playing (Honkai Impact 3rd - Mainland China - Picture 2 1080p)
| Mem: Current Release | Mem: This PR | VRAM: Current Release | VRAM: This PR |
|----|----|----|----|
| ![](https://github.com/user-attachments/assets/571431d9-aebc-438b-b2de-6386eb91654f) | ![](https://github.com/user-attachments/assets/81a8c619-c29c-44cf-b35a-c17b92399c4a) | ![](https://github.com/user-attachments/assets/29a3d4b7-fc4d-4e2c-9795-793d089efde9) | ![](https://github.com/user-attachments/assets/455d75ae-bba1-4b73-aa0b-350114b6227b) |
### Video Background On-Pause/Window minimized (Custom Video 2160p)
| Mem: Current Release | Mem: This PR | VRAM: Current Release | VRAM: This PR |
|----|----|----|----|
| ![](https://github.com/user-attachments/assets/8894a3f4-f67c-4d17-a008-189ad2299a75) | ![](https://github.com/user-attachments/assets/4da743c4-ba44-4859-bd8f-b080bd61038b) | ![](https://github.com/user-attachments/assets/1f1dcb14-5998-4ec3-b967-bd4cc2a1bd0f) | ![](https://github.com/user-attachments/assets/a5101117-eb56-41c5-84da-ca28f1d02fcf) |

# Other Notable Changes
- **[Imp]** Migrating our Game Files Indexing System "Daftar-Pustaka" from V2 to V3, by @neon-nyan 
- **[Fix]** Race Conditions in Sophon API Loader causing Available Game Version to be reverted to Deprecated ZIP API, by @neon-nyan 
- **[New]** Sync game settings to database by @bagusnl, @neon-nyan 
  - Now users with DB subsystem set-up can back up their game settings to the configured DB endpoint. Uses Collapse' way of saving registry so storage shouldn't be a problem.
  - Guide on setting Collapse' DB subsystem is here https://collapselauncher.com/feature/database.html
- **[Imp]** DiscordRPC fixes and stability improvements by @neon-nyan 
- **[Imp]** Improved Collapse settings loading time by initializing Waifu2x at startup by @neon-nyan 
- **[Imp]** Improved video background playback by reducing animation in carousel by @neon-nyan 
  - Should be smoother and less prone to frame skipping now
- **[Imp]** Background CPU and Memory utilizations by @neon-nyan 
  - CPU utilization should be next to 0 when Collapse is minimized (and to tray) by hiding WinUI elements.
  - Memory utilization is improved by running more aggressive garbage-collections
- **[Fix]** Region without static images uses last loaded region background resources by @neon-nyan 

**Full Changelog**: https://github.com/CollapseLauncher/Collapse/compare/CL-v1.84.6-pre...CL-v1.84.7-pre

# [EMERGENCY HOTFIX] Preview 1.84.6 (Codename: Columbina) - What's new?
- **[Fix]** Fix Game Update might redownload all the files instead of using preload, by @neon-nyan.

**Full Changelog**: https://github.com/CollapseLauncher/Collapse/compare/CL-v1.84.5-pre...CL-v1.84.6-pre

# Preview 1.84.5 (Codename: Columbina) - What's new?
- **[Imp]** [Optimize background image load](https://github.com/CollapseLauncher/Collapse/pull/891), by @shatyuka 
- **[Imp]** [Cache background URLs for instant background on game switch](https://github.com/CollapseLauncher/Collapse/pull/896), by @shatyuka 
- **[Imp]** [Fix drag mechanism in Plugin Management Menu](https://github.com/CollapseLauncher/Collapse/pull/894), by @Cryotechnic 
- **[Misc]** [docs: fix broken links in Thai localized README](https://github.com/CollapseLauncher/Collapse/pull/898), by @latent-9 
- **[Imp]** [Reconciling progress state](https://github.com/CollapseLauncher/Collapse/commit/5103e5dc58fd7654bf894ddd37349b92fded9987), by @Cryotechnic 
- **[Imp]** [Use Async API for Honkai Impact 3rd's Game Repair](https://github.com/CollapseLauncher/Collapse/commit/6cecd09afdc9e2eda721b0337686ee40cf69a049)
- **[Fix]** #895 [Fix False "insufficient space" error on NTFS volume mount points](https://github.com/CollapseLauncher/Collapse/commit/0d472e9bddbe1a0898a06d7cb13039daabd9d0e6), by @shatyuka 
- **[Imp]** [Skip cps value validation](https://github.com/CollapseLauncher/Collapse/commit/63f7d7c553ab26750ea1478f53a0b55981bf5c7b), by @shatyuka 
- **[Fix][Imp]** Bunch of Windows App SDK fixes and improvements, by @shatyuka and @neon-nyan 
  - [Fix maximize disable not working after AOT](https://github.com/CollapseLauncher/Collapse/commit/257916040c72c0c77aefcc1ca3370a4a6072dcf7)
  - [Fix trim in non-AOT mode](https://github.com/CollapseLauncher/Collapse/commit/5f6273f39f0ad5f64e5be12631ad6262ec6dba53)
  - [Fix NativeAOT Debug build freeze](https://github.com/CollapseLauncher/Collapse/commit/5d610db3360211afc840930c6366f69d86a449a3)
  - [Enable Windows App SDK experimental optimizations](https://github.com/CollapseLauncher/Collapse/commit/46a82415a5bb267e7ccc898699cba82cfd6afb9b), [See Microsoft Documentation here](https://github.com/sundaramramaswamy/microsoft-ui-xaml/blob/069fbc9683b3b07df5549961e00251439a6916cd/specs/XamlOptionalChanges/XamlOptionalChanges-Spec.md#xamlchangeid-enum) for more info.
  - [Fix crash due to unnecessary assertion in generated code](https://github.com/CollapseLauncher/Collapse/commit/6474dd8fd8a7f4e0735aa6a6acb5b00db1881a89)
- **[Fix]** [Fix preload package detection](https://github.com/CollapseLauncher/Collapse/commit/d1d9f70514ef6865ee33f12f2e4116fc43e00aea), by @neon-nyan 
- **[Fix]** [Fix Sophon force redirect logic](https://github.com/CollapseLauncher/Collapse/commit/92f49beb69a9e09fef91b0433e8e5e0b4d0febb5), by @neon-nyan
- **[Imp]** Upgrade FFmpeg to 8.x + Includes in-house, LGPLv2.1 compliance library with the build, by @neon-nyan 
- **[Imp]** CI/CD Workflows and Pipelines, by @bagusnl

**Full Changelog**: https://github.com/CollapseLauncher/Collapse/compare/CL-v1.84.4...CL-v1.84.5

# Preview 1.84.4 (Codename: Columbina) - What's new?
### Aggressive Cache Mode is Now Enabled by Default for HTTP-related Calls
This feature has been introduced since 1.83. Although, the aggressive cache mode isn't enabled by default. This release bring the feature enabled by default if you haven't change the related settings from the settings. It enables the launcher to re-use API call response which have been written and cached from the disk for certain amount of duration, thus making the HTTP-related calls duration shorter.

If you happened to changed the related settings before, you might need to re-enable it by simply going to the App Settings page -> Search for "**HTTP Cache Settings**" and make sure to enable both "**Cache Mode**" and "**Aggressive Cache Mode**".

<img width="400" height="Auto" alt="image" src="https://github.com/user-attachments/assets/8ada93ef-dd9e-426d-9346-32ad94e0ef7a" />

### New Options for "Advanced Graphics Settings" for Zenless Zone Zero.
In this v3.0 update, ZZZ Team has introduced "Frame Generation" and "Super Scaling" technology for both **DLSS** and **FSR**, adding "Ultra" quality option for the **Ray Tracing** feature and also giving two new option: "Ultra Performance" and "DLAA" for **Super Scaling Priority**. And so in this release, we are also adding those necessary feature to the Game Settings.

[Screen Recording 2026-06-21 201212.webm](https://github.com/user-attachments/assets/c9c6ae7f-5216-4ed2-87c1-cb07c3d431ff)

## Other Changes - 1.84.4-preview
- **[Imp]** [Update NuGet, Submodules and Bump Version](https://github.com/CollapseLauncher/Collapse/commit/a427a4fcca9c9957bc5988410207b34d05fdaa53)
- **[Fix][Hi3 Game Settings]** [Throw while saving empty game settings](https://github.com/CollapseLauncher/Collapse/commit/ddcb0254133964cdb6dff62338ce4f50a9cc8a95), by @neon-nyan 
- **[Fix][Hi3 Game Repair]** [Audio_Default.pck keeps getting redownloaded after game repair](https://github.com/CollapseLauncher/Collapse/commit/fff9820b87e0f9cd45991f9d3c982d27ae7da2b7), by @neon-nyan 
- **[Fix][Hi3 Game Repair]** [Data hash calculation based on `MhyMurmurHash264B` (like Blocks and Audio files) sometimes causes exception if data length doesn't match](https://github.com/CollapseLauncher/Collapse/commit/b549b810d21448100f32915cb3e2d547488b4b3d), by @neon-nyan 
- **[Imp][Hi3 Game Repair]** [Use Hardware/SIMD-based (AVX2) on addition operation for BSDiff patching (for Block and Audio files)](https://github.com/CollapseLauncher/Collapse/commit/ef59be01018f319d9ac6581abb244845b1c9d9c0), by @neon-nyan 
  > It will fallback to scalar method if no AVX2 support is present.
- **[Fix][Hi3 Game Repair]** [HTTP 404 (Not Found) error for some present CGs (including Birthday and In-game cutscenes)](https://github.com/CollapseLauncher/Collapse/commit/9a5de6f5db7224ce2fa23a0e351e165e26decc97), by @neon-nyan 
- **[Fix]** [Preload progress not updating to 100% on Sophon method](https://github.com/CollapseLauncher/Collapse/commit/a569e0fcb257b22a9832bef26a4f7c72230db747), by @neon-nyan 
- **[Fix][HSR Game Repair]** Honkai: Star Rail v4.3 Broke Game Repair and Cache Updates due to changes on Internal Game Struct format., by @neon-nyan 
  - [[HSR 4.3] Adjustment on data struct (DesignDataV)](https://github.com/CollapseLauncher/Collapse/commit/fba6eb25be68e28819088588fc784f5e92b9dd4e)
  - [[HSR 4.3] Adjustment on data struct (IFixV)](https://github.com/CollapseLauncher/Collapse/commit/5b89dfd2595d1087add22b89cdcd62c28a7aeecb)
- **[Fix][Hi3 Game Repair]** [Wrong VA files getting downloaded on Mainland China Servers](https://github.com/CollapseLauncher/Collapse/commit/d089ad1a34674d89b31c615317f1ad60ff2e33a3), by @neon-nyan 
- **[Imp][Perf]** [Moving to -O2 for AOT compilation](https://github.com/CollapseLauncher/Collapse/commit/28ef47501b15af4329376d4d74e3a8c3e03b2187), by @neon-nyan 
- **[Imp][Perf]** Internal COM Marshalling Improvements and Fixes, by @neon-nyan 
  - [Fix COM Marshalling + Memory Leaks](https://github.com/CollapseLauncher/Collapse/commit/a266cc0d40c63dcefc39751e66e347be75f2cda4)
  - [Fix early release of Plugin's COM object](https://github.com/CollapseLauncher/Collapse/commit/2af63f648f30107c0e37064453d826c04d4aadfb)
  - [Remove finalizer on custom controls](https://github.com/CollapseLauncher/Collapse/commit/ba50086703d8d5213a1ff4b3743d9046c8b6d6b0)
  - [Refactor COM Marshal](https://github.com/CollapseLauncher/Collapse/commit/3bd0796fda8a41fef46fa59299c239d53bad354d)
- **[Fix][Game Settings]** [Early reload due to RegistryMonitor events](https://github.com/CollapseLauncher/Collapse/commit/c39aae987f10bb99c99225876bb1a896d2b1a25f), by @neon-nyan 
- **[Imp][Perf]** [Use Storyboard on Carousel's Slideshow ticker](https://github.com/CollapseLauncher/Collapse/commit/4a32388b74a3e8cede9e8c0a07bf7078947bc9da), by @neon-nyan 
  Switching from Timer + Background Thread based to Storyboard. This to avoiding UI Thread overhead due to frequent DispatcherQueue.TryEnqueue calls.
- **[Imp][UI]** Minor adjustment on News Carousel Image Panel, by @neon-nyan 
  - Adjust piper and previous-next button styles
  - Make carousel height adjusted automatically based on Image's height.
- **[Fix][ImageEx]** Double-event fired for ImageOpened., by @neon-nyan 
- **[Fix]** [Speed limiter doesn't work on Sophon-related download routine](https://github.com/CollapseLauncher/Collapse/pull/881/commits/38b1dfaa1f7318891f3d83a30cc7fc18be75dc99), by @neon-nyan 
- **[Imp]** Localization updates, by localizers 🥳
  - de-DE - German (Progress: 100%)
  - es-419 - Spanish (Latin America)(Progress: 100%)
  - fr-FR - French (Progress: 98%)
  - id-ID - Bahasa Indonesia (Progress: 100%)
  - it-IT - Italian (Progress: 44%)
  - ja-JP - Japanese (Progress: 100%)
  - ko-KR - Korean (Progress: 87%)
  - nl-NL - Dutch (Progress: 99%)
  - pl-PL - Polish (Progress: 55%)
  - pt-BR - Portuguese (Brazil)(Progress: 72%)
  - pt-PT - Portuguese (Portugal)(Progress: 65%)
  - ru-RU - Russian (Progress: 100%)
  - th-TH - Thai (Progress: 94%)
  - uk-UA - Ukrainian (Progress: 83%)
  - zh-CN - Simplified Chinese (Progress: 100%)
  - zh-TW - Traditional Chinese (Progress: 60%)

## Known Issue
Unfortunately, there are some known issues that didn't make into this release and still under our investigation, including:
- Fresh Installation and updates in some games might fail with: "System.FormatException: Unable to guess the format automatically" error if Sophon Download Mode is not enabled.
  - We suggest to re-enable Sophon Download Mode under the App Settings at the moment while we still investigate the issue. 

# Preview 1.84.3 - Emergency Hotfix (Codename: Columbina) - What's new?
- **[Fix]** [Fix crash when started with other arguments](https://github.com/CollapseLauncher/Collapse/commit/87be59ac155610a3a57fabd7a101ef376e1e9190), by @neon-nyan
- **[Fix][Background Image]** [Crash if WIC Codec is unavailable](https://github.com/CollapseLauncher/Collapse/pull/877/changes/f1491e1be2d9d72043e52a7b95ea6598b4ec10ab), by @neon-nyan 
  - Removing the use of WIC Codec on MagicScaler (External image decoder)
- **[Fix][Hi3 Game Repair]** [Fix Audio_Default_Manifest.m always get detected as broken asset](https://github.com/CollapseLauncher/Collapse/pull/877/changes/5d407b0acb3fc63e3847324707243185db7d2642), by @neon-nyan 
- **[Imp][Hi3 Game Repair]** [Verbose error report on game repair for `HttpRequestException`](https://github.com/CollapseLauncher/Collapse/commit/f804cb16def5424d269c5cb0bfb00ab54ef57f65), by @neon-nyan 
- **[Fix][Hi3 Game Repair]** [Game Asset URL reporting invalid `streamingasb:80` URL while downloading in some cases](https://github.com/CollapseLauncher/Collapse/pull/877/commits/9113085eaba10b329b56c9717179e62ad9ff3963), by @neon-nyan 
- **[Imp]** Localization updates, by localizers 🥳
  - de-DE - German (Progress: 99%)
  - es-419 - Spanish (Latin America)(Progress: 99%)
  - fr-FR - French (Progress: 98%)
  - id-ID - Bahasa Indonesia (Progress: 100%)
  - it-IT - Italian (Progress: 44%)
  - ja-JP - Japanese (Progress: 100%)
  - ko-KR - Korean (Progress: 90%)
  - nl-NL - Dutch (Progress: 99%)
  - pl-PL - Polish (Progress: 55%)
  - pt-BR - Portuguese (Brazil)(Progress: 72%)
  - pt-PT - Portuguese (Portugal)(Progress: 65%)
  - ru-RU - Russian (Progress: 75%)
  - th-TH - Thai (Progress: 94%)
  - uk-UA - Ukrainian (Progress: 84%)
  - zh-CN - Chinese Simplified (Progress: 100%)
  - zh-TW - Chinese Traditional (Progress: 60%)

# Preview 1.84.2 (Codename: Columbina) - What's new?
- **[Fix]** [ImageCropper crash for small image](https://github.com/CollapseLauncher/Collapse/commit/d35a4fcaf2358acdb2bc1f6b00c6f95e253ec614), by @shatyuka 
- **[Imp]** [Update tooling version requirements](https://github.com/CollapseLauncher/Collapse/commit/fdc8215d6e34ca194cd907a9678725450c618b07), by @Cryotechnic 
- **[Imp+Fix]** [Background image system improvements](https://github.com/CollapseLauncher/Collapse/commit/9e6905c8bbd95ff26492c085ab580b74b19300e1), by @neon-nyan 
  - Applies fading transition while pausing background to static image
  - Reduce UI thread overhead while transitioning between backgrounds
  - [Fix seeking on pause causing background position to reset](https://github.com/CollapseLauncher/Collapse/commit/dd6f624dfc8e057116b671b35bb9910c41fc64fc)
  - [Fix 0x8001010E Exception on ImageBackgroundManager.CanOpenCropOverlay](https://github.com/CollapseLauncher/Collapse/commit/beed30bbe280b1ac9b32fe96c56b332475f24a4b)
- **[Fix]** XAML Binding warnings, by @neon-nyan 
  - [Fix binding on FFmpeg decoding mode settings](https://github.com/CollapseLauncher/Collapse/commit/af44646de28673ae33e835c5e20757b0eac260d6)
  - [Fix binding on Image Event icon](https://github.com/CollapseLauncher/Collapse/commit/b8a59155b8a0f2d2bcb086e64173a85ab0270c80)
  - [Fix bind conversion warning on SettingsPage](https://github.com/CollapseLauncher/Collapse/commit/f997f32ac216aa88f9addf2b27e161d1e2bf8519)
- **[Fix]** [Manual Game Switching doesn't reload the page](https://github.com/CollapseLauncher/Collapse/commit/a04d41f9ad7311bbffe125b7c7e1b58abddc24b7), by @neon-nyan 
- **[Fix]** [Disable system media transport controls](https://github.com/CollapseLauncher/Collapse/commit/1b3f5dcd71a16b91f9a6ae6ba5b0c5cc8979d809), by @shatyuka 
- **[Fix]** [Crash due to missing Contrast brushes on Contrast-enabled theme](https://github.com/CollapseLauncher/Collapse/commit/41479dcaeee13b177302c0eb72920cbfe05db260), by @Cryotechnic 
- **[HSR][Fix]** Crash due to Missing URLs on Audio and Video files while performing Game Repair, by @neon-nyan 
- **[Plugin][Fix]** File URL formatting and ensure successful HTTP response in plugin, by @Cryotechnic  
- **[Sophon][Fix]** Excessive File Package Size on Preload, by @Cryotechnic  
- **[Sophon][Fix]** Incorrect state display based on preload status, by @Cryotechnic  
- **[Imp]** Update WindowsAppSDK from v1.8 to v2.0 build
- **[Imp]** [Deprecating x86-64-v2 compile target](https://github.com/CollapseLauncher/Collapse/commit/9a60396b65a45972e904e2a65a19bec0b25699f9), by @neon-nyan 
  As per this release, we are going to set target build to x86-64-v4 or native. This means, the ILC could possibly support latest intrinsics like AVX2 and AVX512, allowing some code to run better due to wide vectorization.
  Some static libraries which utilizes BMI and AVX intrinsics (like ZStandard library) might not run properly on an old machine without AVX or BMI intrinsics support.
- **[Imp]** Localization updates, by localizers 🥳
  - de-DE - German (Progress: 99%)
  - es-419 - Spanish (Latin America)(Progress: 99%)
  - fr-FR - French (Progress: 98%)
  - id-ID - Bahasa Indonesia (Progress: 100%)
  - it-IT - Italian (Progress: 44%)
  - ja-JP - Japanese (Progress: 99%)
  - ko-KR - Korean (Progress: 90%)
  - nl-NL - Dutch (Progress: 99%)
  - pl-PL - Polish (Progress: 55%)
  - pt-BR - Portuguese (Brazil)(Progress: 72%)
  - pt-PT - Portuguese (Portugal)(Progress: 65%)
  - ru-RU - Russian (Progress: 75%)
  - th-TH - Thai (Progress: 94%)
  - uk-UA - Ukrainian (Progress: 84%)
  - zh-CN - Chinese Simplified (Progress: 100%)
  - zh-TW - Chinese Traditional (Progress: 60%)

# Preview 1.84.1 (Codename: Columbina) - What's new?
## Reworked Background System
Since months, HoYoverse has updated HoYoPlay to support multiple background display, including static image and dynamic background ones. This has been our backlog since this release as due to "spaghetti-code" nature of our entire codebase, this made us harder to adapt the changes and thus making Collapse still only support one static background image.

Thanks to [this massive rework](https://github.com/CollapseLauncher/Collapse/pull/862), we are now able to pull-off this feature by splitting the parts of the code into its own element, making it more easier and more manageable for the change and for incoming improvements.

We are also moving to [**FFmpeg**](https://www.ffmpeg.org/) as our secondary library for background video decoder if no built-in codec is present. You will be prompted to install the FFmpeg library if none of the required built-in Windows Media Foundation codec for VP9 or any codec is present.

> [**FFmpeg**](https://www.ffmpeg.org/legal.html) is licensed and distributed under [GNU Lesser General Public License, version 2.1 **(LGPLv2.1)**](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). All rights reserved.

[2026-06-21 18-35-13.webm](https://github.com/user-attachments/assets/47311425-b36a-4ae0-816e-821db9d21a3f)

## Reworked Localization System #861 
This is more like development-experience improvement rather than user focused ones. Previously in order to implement the localization for new elements, we have to manually map each class properties to represented JSON entries. Thanks to newly source-generated class mapper, every JSON entries will be mapped automatically. Each class properties can now be bind into UI element directly, making the UI able to update the visual itself rather than being told manually, one-by-one (which is expensive).

## Reworked Download Speed Limiter #859 
The feature has been long broken since last 1.83.x release due to inconsistency and changes to other download-related libraries. Even though if you're enabling this feature, you might experience that the download speed "isn't actually being limited" and noticing that your bandwidth is still being fully utilized. This feature should now be fully fixed by decentralizing the code of the feature into its own library and making it easier to maintain.

This feature could also be applied for any game plugins whose have v1-update4 API standard fully implemented.

[2026-06-21 19-33-07.webm](https://github.com/user-attachments/assets/be51f149-03a5-4e89-96c3-19ea0615c481)

## Minor UI Adjustments
Not so noticeable UI changes at all. But it's worth to mention here.
### 1. News Carousel Design
<img width="640" height="Auto" alt="image" src="https://github.com/user-attachments/assets/3f3df571-63b5-42d5-9d54-6b6e005a8b83" />

### 2. About Card
<img width="640" height="Auto" alt="image" src="https://github.com/user-attachments/assets/66b826b0-219d-4733-ba49-8a600705ede1" />

### 3. New Options for "Advanced Graphics Settings" for Zenless Zone Zero.
In this v3.0 update, ZZZ Team has introduced "Frame Generation" and "Super Scaling" technology for both **DLSS** and **FSR**, adding "Ultra" quality option for the **Ray Tracing** feature and also giving two new option: "Ultra Performance" and "DLAA" for **Super Scaling Priority**. And so in this release, we are also adding those necessary feature to the Game Settings.

[Screen Recording 2026-06-21 201212.webm](https://github.com/user-attachments/assets/c9c6ae7f-5216-4ed2-87c1-cb07c3d431ff)

## Other Changes
- **[New]** Adding Files Clean-up Button to the Menu Bar, by @bagusnl 
<img width="334" height="139" alt="image" src="https://github.com/user-attachments/assets/50869299-c0dc-4888-9a5b-1819f05bed99" />

- **[Imp]** Switching Static Libraries Compiler from MSVC 19 to Clang 20.1, by @neon-nyan
- **[Imp]** Caching Page Loading, by @neon-nyan 
- **[Imp]** Detach SDK Loading (for Sentry, Libsql.Client), by @neon-nyan 
- **[Imp]** Add Plugin Details (Breadcrumbs) to Sentry Reports, by @bagusnl 
- **[Imp]** Update overlay mask according to UI changes, by @shatyuka 
- **[New]** Implement async preload download with per-file progress callbacks #865, by @Cryotechnic 
- **[Fix]** Remove ZZZ Game Settings Resolution Limit, by @shatyuka 
- **[Fix]** Invalid Encoding while saving ZZZ Game Settings Profile (GENERAL_DATA.bin), by @shatyuka 
- **[Fix]** Deleted assets still getting downloaded while updating Honkai: Star Rail and Zenless Zone Zero, by @neon-nyan
  This caused by the filtering of the asset is still being redirected to FilterSophonPatchAssetList, which is unused rather than to FilterAssetList. This causes the supposedly deleted assets to get included, causing files to be redownloaded if not exist.
- **[Fix]** Fix Honkai Impact 3rd cutscene detection on Game Repair, by @neon-nyan 
- **[Imp]** Localization updates, by localizers 🥳
  - de-DE - German (Progress: 100%)
  - es-419 - Spanish (Latin America)(Progress: 100%)
  - fr-FR - French (Progress: 98%)
  - id-ID - Bahasa Indonesia (Progress: 100%)
  - it-IT - Italian (Progress: 45%)
  - ja-JP - Japanese (Progress: 100%)
  - ko-KR - Korean (Progress: 87%)
  - nl-NL - Dutch (Progress: 100%)
  - pl-PL - Polish (Progress: 55%)
  - pt-BR - Portuguese (Brazil)(Progress: 72%)
  - pt-PT - Portuguese (Portugal)(Progress: 65%)
  - ru-RU - Russian (Progress: 76%)
  - th-TH - Thai (Progress: 95%)
  - uk-UA - Ukranian (Progress: 84%)
  - zh-CN - Chinese Simplified (Progress: 100%)
  - zh-TW - Chinese Traditional (Progress: 61%)

**Full Changelog**: https://github.com/CollapseLauncher/Collapse/compare/v1.83.14-pre...CL-v1.84.1-pre
