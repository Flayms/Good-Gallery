# Changelog

All notable changes to Good Gallery. Versions follow [Semantic Versioning](https://semver.org), entries are generated from [Conventional Commits](https://www.conventionalcommits.org).
## [0.8.0](https://github.com/Flayms/Good-Gallery/releases/tag/v0.8.0) · 2026-11-30

### ✨ Features

- **gallery:** Drag beside the scrollbar where the years are; years cover the tiles below (#316) ([`1eafacb`](https://github.com/Flayms/Good-Gallery/commit/1eafacb11961576b7d94b7d644ef9aa95ff297e2))
- **ui:** Scrollbars show only with the pointer over what they scroll; the sidebar's beside its rows (#317) ([`25f1cd1`](https://github.com/Flayms/Good-Gallery/commit/25f1cd12fc1b616924f3eaba3d5019ebafb0d652))
- **gallery:** Autoscroll draws its own pointer, an arrow the way it scrolls (#318) ([`ec01621`](https://github.com/Flayms/Good-Gallery/commit/ec01621f660e4be32645fce892452d7d296636b9))
- **selection:** Selected tiles shrink, the tick under the pointer, a magnifier opens while selecting (#319) ([`1b85048`](https://github.com/Flayms/Good-Gallery/commit/1b85048fe5b0626342fd4bd624f7c41a0d24beec))
- **edit:** While straightening, what the crop cuts off shows dimmed around it (#320) ([`cebde90`](https://github.com/Flayms/Good-Gallery/commit/cebde90841361623ef47a83ac14770e873a2c07b))
- **faces:** Resting on a face on Unconfirmed faces shows its whole photo beside it (#322) ([`9c96243`](https://github.com/Flayms/Good-Gallery/commit/9c962435a71ab3352e28927c35de87aad897fdce))

### 🐛 Bug fixes

- **sidebar:** Chevrons beside nested icons and names, libraries fold, leaf folders stay closed (#330) ([`53104f8`](https://github.com/Flayms/Good-Gallery/commit/53104f84a2ddaa60635c71b14b79635d615bd2ce))
- **xtask:** Drop split files from the file-size list (#343) ([`143526d`](https://github.com/Flayms/Good-Gallery/commit/143526d02966e9230339afd241b40e005cadbdf3))

### ♻️ Refactoring

- Split domain::edit and app::gallery into modules by concept (#341) ([`6da3f30`](https://github.com/Flayms/Good-Gallery/commit/6da3f3060a0ace219fa598b9d31976cecdbc7dcf))
- **app:** A job's event is what its feature applies (#342) ([`b220f3c`](https://github.com/Flayms/Good-Gallery/commit/b220f3ce531caa7f133cc9f3c3625035c8c10a4f))

### 📝 Documentation

- Fast test loop in AGENTS.md and a new-feature skill (#340) ([`c75f3ad`](https://github.com/Flayms/Good-Gallery/commit/c75f3ad82b9e0d3ae0c880160423bf27787d77f0))
- **README:** Format ([`d21c0b4`](https://github.com/Flayms/Good-Gallery/commit/d21c0b434e09b00a39dba56116f654dc485b83b8))

### 🔧 Maintenance

- A second model reviews pull requests once lint and tests pass (#313) (#314) ([`076b82b`](https://github.com/Flayms/Good-Gallery/commit/076b82bbd8cb9cae9794a4d5e2504307b1596b28))
- The agent review names its model; REQ-014-17 verified (#315) ([`3935a70`](https://github.com/Flayms/Good-Gallery/commit/3935a70ed818e0fa94b11b2422d11ef6770cd73a))
- **edit:** Pin renders of saved recipes so a changed formula can't alter earlier edits unnoticed (#321) ([`811fbbd`](https://github.com/Flayms/Good-Gallery/commit/811fbbd8d0d7b0a795d4e6248c28231c9defc70c))
- **gallery:** Autoscroll snapshot without the scrollbar that now fades in (#324) (#329) ([`a7b4b9c`](https://github.com/Flayms/Good-Gallery/commit/a7b4b9c40fc2f56914fe20d815dddb3b026f938b))
- **xtask:** Check the dependencies between workspace crates (#338) ([`a0936d5`](https://github.com/Flayms/Good-Gallery/commit/a0936d508837fd147f1c189ea0cbd0a0f14236ad))
- **xtask:** Keep source files under 800 lines (#339) ([`66187d6`](https://github.com/Flayms/Good-Gallery/commit/66187d621169042b7aa0af9e5f17de7cfc03a412))
- Fetch every target's crates before the tests (#344) ([`c4cb4b0`](https://github.com/Flayms/Good-Gallery/commit/c4cb4b09cbb7be0da59d49e24766e4c88e5ed1e0))

**Full changelog:** [v0.7.0...v0.8.0](https://github.com/Flayms/Good-Gallery/compare/v0.7.0...v0.8.0)
## [0.7.0](https://github.com/Flayms/Good-Gallery/releases/tag/v0.7.0) · 2026-11-09

### ✨ Features

- **sidebar:** Smart albums keep a search under a name (#201) (#209) ([`1ccd4e1`](https://github.com/Flayms/Good-Gallery/commit/1ccd4e189a549cad831e32fc06daae80d1f0a7e9))
- **edit:** Scale photos down, set the quality, save without a backup (#165) (#213) ([`3f2eb8e`](https://github.com/Flayms/Good-Gallery/commit/3f2eb8ee980c07aa988f352c2dfe4de0952bc965))
- **rename:** Rename a selection with search and replace and placeholders (#163) (#210) ([`5a0154d`](https://github.com/Flayms/Good-Gallery/commit/5a0154dfc1d5e1cf0dc94f53a19b2c88e89d159c))
- **viewer:** The photo sits in the middle, the control bar above it (#211) (#214) ([`7c9cea3`](https://github.com/Flayms/Good-Gallery/commit/7c9cea3d83d73266e2d072025e9f59879da08bf4))
- **faces:** Unconfirmed faces: confirm suggestions, take faces out, see the photo (#212) (#216) ([`efbce3e`](https://github.com/Flayms/Good-Gallery/commit/efbce3edcdc6f5dc836e6f5c250238f8b06568c3))
- **edit:** Lens blur spreads lights into discs (#202) (#217) ([`88db945`](https://github.com/Flayms/Good-Gallery/commit/88db945987ae574576b35a13c7cf860a4e638b4c))
- **content:** Search photos by what they show (#200) (#218) ([`d07049b`](https://github.com/Flayms/Good-Gallery/commit/d07049b8e4f7bf2048d48074ef9396fde2d768d1))
- **gallery:** Years while scrolling, month at the pointer (#228) ([`678a9a9`](https://github.com/Flayms/Good-Gallery/commit/678a9a90c0dc979093bcaa9e5461f2dea0574f99))
- **viewer:** A zoomed photo fills the window (#229) ([`b02ca26`](https://github.com/Flayms/Good-Gallery/commit/b02ca26951708e4ec606f169ee6680b1f86344f2))
- **open-with:** Started with a file, the viewer comes first (#221) (#231) ([`cb9e55a`](https://github.com/Flayms/Good-Gallery/commit/cb9e55a14058393fc74e364037743cae719d2bcd))
- **menu:** Rename, rate and rotate from the context menu (#230) ([`acf86bd`](https://github.com/Flayms/Good-Gallery/commit/acf86bde9e4519787754e3e80e8b7396c800d075))
- **analysis:** Faces and content passes look at several photos at once (#226) ([`118eb23`](https://github.com/Flayms/Good-Gallery/commit/118eb235ad40ad1e20f731c35ee84406e4ebec08))
- **faces:** Every unknown face and the decisions on Unconfirmed faces (#233) ([`502265b`](https://github.com/Flayms/Good-Gallery/commit/502265b32beadd4c397dbb513fe821b4cbd12152))
- **menu:** Delete from the context menu and with the Delete key (#236) ([`739ab11`](https://github.com/Flayms/Good-Gallery/commit/739ab117cc6dbe730421f5991ccf96e08b158af4))
- **dates:** Fix the dates taken of a selection (#234) ([`1843094`](https://github.com/Flayms/Good-Gallery/commit/1843094129063a365adc8652a285264ec5ddd425))
- **albums:** Smart albums from conditions matching all or any (#235) ([`2a2daf6`](https://github.com/Flayms/Good-Gallery/commit/2a2daf6952c5ee8b315e454ca98f19a8e9b317cf))
- **gallery:** A click on the month beside the scrollbar jumps to it (#251) ([`cf6d968`](https://github.com/Flayms/Good-Gallery/commit/cf6d96868f5278a5ffc0b47c20f38e4f192dce6c))
- **faces:** A group to confirm can be someone else, ignored or not faces (#254) ([`c9ac667`](https://github.com/Flayms/Good-Gallery/commit/c9ac667d49fe74d345b0d7a09456f29537c0c6b5))
- **ui:** Buttons answer the pointer, icon-only Filters and View, sparkle for content search (#255) ([`940eb51`](https://github.com/Flayms/Good-Gallery/commit/940eb51c301960a2e47c05ebe82a9df483d278e8))
- **menu:** Copy a photo to the clipboard from its context menu (#257) ([`4bbd631`](https://github.com/Flayms/Good-Gallery/commit/4bbd63124832a74f529b447a08bd71c20e44cc58))
- **edit:** Compare shows the photo as editing started (#258) ([`610e6c4`](https://github.com/Flayms/Good-Gallery/commit/610e6c45fa46b1239d0eb7720a27f85b767709a0))
- **edit:** Version history with a Versions menu and Clear version history (#262) ([`e660b43`](https://github.com/Flayms/Good-Gallery/commit/e660b43e95963a21b6fe1eee8f6f7506582cc8cf))
- **edit:** Straighten by any angle and flip (#265) ([`7b1c8c6`](https://github.com/Flayms/Good-Gallery/commit/7b1c8c6077505f9c9acfdee191db2cd6cb44e197))
- **faces:** Suggest a second person when a face is as like them (#266) ([`4a9ff7a`](https://github.com/Flayms/Good-Gallery/commit/4a9ff7a6ef88c021c469a55b4dbb9c7bebbfcb1a))
- **toolbar:** Filters sit right beside the search bar (#267) ([`e5f9eff`](https://github.com/Flayms/Good-Gallery/commit/e5f9effba19397cb786530779e24dfe979929264))
- **metadata:** Camera, lens and location in the index, info panel and smart albums (#279) ([`26d6d15`](https://github.com/Flayms/Good-Gallery/commit/26d6d153b8dfab7eb5a6ba160c0492c07701d597))
- **filters:** Pick the date range on a calendar with a photo on each day (#280) ([`4f84233`](https://github.com/Flayms/Good-Gallery/commit/4f8423342c4d74d3d29c6a2b0a6442b3dd4b4943))
- **places:** Name the town nearest to a photo's GPS position, offline (#281) ([`9b62892`](https://github.com/Flayms/Good-Gallery/commit/9b62892c1a9227784906d9aaf548b67d37f04eff))
- **edit:** Import .cube LUTs and apply them at a strength (#283) ([`932b266`](https://github.com/Flayms/Good-Gallery/commit/932b26619e03a6c51018ed24c85638a712bca5bd))
- **map:** A world map of the photos with a position (#284) ([`5fe4910`](https://github.com/Flayms/Good-Gallery/commit/5fe4910cd9e640dba841d594fb971fa5a73136d6))
- **places:** Places from positions take the user's name for their country (#289) (#312) ([`b0686e0`](https://github.com/Flayms/Good-Gallery/commit/b0686e0da8a1b5fd39d0008a1ff47f423f1df30c))

### 🐛 Bug fixes

- **sidebar:** Unconfirmed faces lead the People group (#227) ([`a1d8fdf`](https://github.com/Flayms/Good-Gallery/commit/a1d8fdfad51c3b42b987db965dc0bc53c72defda))
- **faces:** Unconfirmed faces keeps its page, shows whole groups, explains decisions (#250) ([`377ae53`](https://github.com/Flayms/Good-Gallery/commit/377ae5330b68129e7e5c1fcd71a6c38b8932ffa1))
- **filters:** The date picker marks no weekends (#268) ([`fdd0c74`](https://github.com/Flayms/Good-Gallery/commit/fdd0c7481be12705652eef21c3e61127a9f45179))
- **toolbar:** The View menu holds still while it is open (#304) ([`8172b22`](https://github.com/Flayms/Good-Gallery/commit/8172b221ebbb3d1a9aee73c203f70ee448cb7d2b))
- **indexing:** Files still being written are read again later, not counted as unreadable (#287) (#305) ([`269ad2f`](https://github.com/Flayms/Good-Gallery/commit/269ad2fe71317718c241860456351658f609d538))
- **map:** Clusters hold still while zooming, never overlap, all one bigger size (#306) ([`d33241b`](https://github.com/Flayms/Good-Gallery/commit/d33241b4d5d5d5dc460be17c0ffe9198240adc28))
- **places:** A place replaces the place in the search (#288) (#308) ([`6a7d386`](https://github.com/Flayms/Good-Gallery/commit/6a7d386d972826dbec466f5fb84b8c5a51a140c3))
- **albums:** Leaving a smart album starts from an empty search (#270) (#309) ([`4ffa976`](https://github.com/Flayms/Good-Gallery/commit/4ffa9767596c92baa8a9d5fba8583b7136d0af44))
- **search:** Chips are one height and stay inside the search bar (#310) ([`9d6e46b`](https://github.com/Flayms/Good-Gallery/commit/9d6e46b459cf8e30f06c6cec26a3f19d63fcd8f4))
- **map:** No bright lines over the land near the poles (#307) ([`1c7f192`](https://github.com/Flayms/Good-Gallery/commit/1c7f19262498254f1123e18c1ffd4623f1270d6b))
- **sidebar:** Places without towns line up with the others (#311) ([`75ea022`](https://github.com/Flayms/Good-Gallery/commit/75ea022a78347f63a77cc52da443ecbe56ca41ce))

### ♻️ Refactoring

- **app:** Move five features out of state.rs into state/ modules (#298) ([`088d74a`](https://github.com/Flayms/Good-Gallery/commit/088d74a36765c4755795f135cac877b2c886ae49))
- **app:** Split edit.rs into an edit/ module (#301) ([`2c40be6`](https://github.com/Flayms/Good-Gallery/commit/2c40be6e3dc8efe1079cb41eca53e6b309a39834))
- **app:** Split viewer.rs into a viewer/ module (#302) ([`b704963`](https://github.com/Flayms/Good-Gallery/commit/b70496384b3075ef5dbaf44991cc6037ecb44616))
- **app:** AppState keeps renaming, date fixing and opening files in their modules (#303) ([`5a7d0e3`](https://github.com/Flayms/Good-Gallery/commit/5a7d0e3e772033a6c4948a7e69849cc510523a6c))

### 📝 Documentation

- Format glossary ([`d4bc735`](https://github.com/Flayms/Good-Gallery/commit/d4bc735cafba27a857e40df1ed20811789394117))
- Say where code goes, drop stale pitfalls, keep domain and meta pure (#290) ([`1af591d`](https://github.com/Flayms/Good-Gallery/commit/1af591d1bcb0d3658f396bdc2fdec13f0e96a849))

### 🔧 Maintenance

- **rename:** Draw the preview before asking for it (#219) ([`1d5802a`](https://github.com/Flayms/Good-Gallery/commit/1d5802a181c9674eb9cb5eca14dcbdc88dd94c9f))
- Render the README screenshots on Windows after each release (#271) ([`82d9608`](https://github.com/Flayms/Good-Gallery/commit/82d960857fdc69752dfeefb00a709977ff63234e))
- **app:** Run the UI tests as one binary (#286) ([`6392bff`](https://github.com/Flayms/Good-Gallery/commit/6392bff7e7b929dbf606f7e874a683adcace7bce))
- Pin today for the UI tests, so the calendar snapshot holds (#300) ([`91fc7ff`](https://github.com/Flayms/Good-Gallery/commit/91fc7ffe16af280ef9afbd1d9a0257cff984e307))

**Full changelog:** [v0.6.0...v0.7.0](https://github.com/Flayms/Good-Gallery/compare/v0.6.0...v0.7.0)
## [0.6.0](https://github.com/Flayms/Good-Gallery/releases/tag/v0.6.0) · 2026-11-05

### ✨ Features

- **viewer:** Zoom a photo with a touchpad's pinch (#168) (#184) ([`ff2f7e0`](https://github.com/Flayms/Good-Gallery/commit/ff2f7e0f159ea092cfd63be2f18f902af6d841ec))
- **selection:** A selected item shows only its ring (#185) ([`704d59c`](https://github.com/Flayms/Good-Gallery/commit/704d59c8ff44d73bad66756ed5b0a6a419b239c4))
- **faces:** Recognize a photo's faces right after finding them (#182) (#189) ([`3a74bca`](https://github.com/Flayms/Good-Gallery/commit/3a74bca6dc75bc6defce2e2bc5691e7fe23bebfe))
- **faces:** Add a model by choosing or dropping a file, no more links (#187) ([`f9fd549`](https://github.com/Flayms/Good-Gallery/commit/f9fd5496040f45e75b91b71b738fb41b9277f1f8))
- **processing:** What's running moves behind an icon (#190) ([`112c74b`](https://github.com/Flayms/Good-Gallery/commit/112c74b2e7e49421a5d9b47a5da11de0a4082118))
- **updates:** Check when the app starts, and with a button (#181) (#197) ([`68c44fd`](https://github.com/Flayms/Good-Gallery/commit/68c44fdbe18b3e9377c8ff129557188c642f2b1b))
- **selection:** A click opens, a circle starts a selection (#191) (#198) ([`563bbb8`](https://github.com/Flayms/Good-Gallery/commit/563bbb8951e55f85aba03e321ef08a8062fa74a6))
- **gallery:** The scrollbar shows years and the month while dragging (#199) (#208) ([`655523b`](https://github.com/Flayms/Good-Gallery/commit/655523ba13c05b28cd4d6d3668cccc0fb7add423))

### 🐛 Bug fixes

- **viewer:** Keep the control bar's buttons apart (#183) ([`7ad1e07`](https://github.com/Flayms/Good-Gallery/commit/7ad1e071ab284dc7337179fe2d640b2ed0a81bbc))
- **faces:** Shorter model descriptions without scores (#186) ([`46ed546`](https://github.com/Flayms/Good-Gallery/commit/46ed54672a85b22e5a79eb0bcd5c6f33e07fdfad))
- **faces:** Show the faces of a group on the People page (#194) (#195) ([`cbd5ef2`](https://github.com/Flayms/Good-Gallery/commit/cbd5ef2e3665e7806edacd6b74571ddeb3a4486b))
- **faces:** Say clearly what the search is doing, from the start (#193, #192) (#196) ([`0852df8`](https://github.com/Flayms/Good-Gallery/commit/0852df8d0f937bc9bb4d945f4d76f1809ec3ec66))

**Full changelog:** [v0.5.1...v0.6.0](https://github.com/Flayms/Good-Gallery/compare/v0.5.1...v0.6.0)
## [0.5.1](https://github.com/Flayms/Good-Gallery/releases/tag/v0.5.1) · 2026-11-05

### 🔧 Maintenance

- **faces:** Keep the version out of the settings snapshot (#180) ([`77d6731`](https://github.com/Flayms/Good-Gallery/commit/77d6731090dacd647abe5256ad9a7f647a5756a6))

**Full changelog:** [v0.5.0...v0.5.1](https://github.com/Flayms/Good-Gallery/compare/v0.5.0...v0.5.1)
## [0.5.0](https://github.com/Flayms/Good-Gallery/releases/tag/v0.5.0) · 2026-11-04

### ✨ Features

- **updates:** Show a newer version and install it from a button (#160) ([`709cbbf`](https://github.com/Flayms/Good-Gallery/commit/709cbbfafda56a7b6478305d9e15cc168e82023f))
- **faces:** Find and recognize faces with models the user picks (#166) ([`a27ebc6`](https://github.com/Flayms/Good-Gallery/commit/a27ebc6e5d151ff8be846536b5b9ba23e0c8d956))
- **selection:** A click selects, a double-click opens (#164) (#170) ([`77f9681`](https://github.com/Flayms/Good-Gallery/commit/77f968145c9357e0ec351f0c946a603e797e9f90))
- **installer:** Choose shortcuts and Open with, switch Open with in the settings (#161) (#172) ([`3ab631b`](https://github.com/Flayms/Good-Gallery/commit/3ab631b1ddf8f11236537f8f8c6a1ef029b3ccd6))
- **open-with:** Show files outside libraries without indexing them (#162) (#171) ([`f2e137b`](https://github.com/Flayms/Good-Gallery/commit/f2e137b054ea7b27794b328324e42f800d8ccd90))
- **faces:** Recommended models, charts, a status line and looking again (#178) ([`78f2c1e`](https://github.com/Flayms/Good-Gallery/commit/78f2c1e4f9c454b0929c0a67070229f2c349c5ce))

### 🐛 Bug fixes

- **open-with:** Index an opened file ahead of other scans (#162) (#169) ([`80c70c8`](https://github.com/Flayms/Good-Gallery/commit/80c70c8be502bb02580d771220529f7be6cb4cab))

### 📝 Documentation

- **agents.md:** Improve worktree storage usage ([`77a3f0c`](https://github.com/Flayms/Good-Gallery/commit/77a3f0c9701c42c6a6ce6aa6c6d11aaa30888dba))
- Improve face-models text ([`c0d28b8`](https://github.com/Flayms/Good-Gallery/commit/c0d28b88357d780a91da4253284d860c6dc847b6))

### 🔧 Maintenance

- **release:** Build side by side, from a cache main keeps warm (#157) (#159) ([`147625c`](https://github.com/Flayms/Good-Gallery/commit/147625c9a792e838965f37741622518b0b447252))

**Full changelog:** [v0.4.0...v0.5.0](https://github.com/Flayms/Good-Gallery/compare/v0.4.0...v0.5.0)
## [0.4.0](https://github.com/Flayms/Good-Gallery/releases/tag/v0.4.0) · 2026-11-03

### ✨ Features

- **design:** Fill the stars of a rating (#92) ([`2ec8e8d`](https://github.com/Flayms/Good-Gallery/commit/2ec8e8d1a204ce51eb17fe6394f7e61097c17a94))
- **viewer:** Show embedded face regions on the photo (#93) ([`93a9c25`](https://github.com/Flayms/Good-Gallery/commit/93a9c2583809a5e86940bdf3be8f760cf905f068))
- **linux:** Follow the desktop's caption button layout (#95) ([`2415ee4`](https://github.com/Flayms/Good-Gallery/commit/2415ee4ee559b0d6435533688ac10227f3466a78))
- **video:** Time video to the measured display rate on Linux (#97) ([`7af502c`](https://github.com/Flayms/Good-Gallery/commit/7af502ce95f44c4c036dba7eb889de4624110d56))
- **indexing:** Read unreadable files again and list them in the toolbar (#105) ([`d717705`](https://github.com/Flayms/Good-Gallery/commit/d7177056ff15752170f22ae5792d85c4656414ae))
- **viewer:** Keep the titles of details an item lacks in the info panel (#114) ([`572bc65`](https://github.com/Flayms/Good-Gallery/commit/572bc65601df92040c8b92b1f024fd0effb9a22c))
- **edit:** Add a hue slider to the color section (#115) ([`44563f2`](https://github.com/Flayms/Good-Gallery/commit/44563f22b92ac9be3ea884ebc8ab77a00e55e5c8))
- **viewer:** Rate items with 1–5 and the info panel's stars (#120) ([`46a06a6`](https://github.com/Flayms/Good-Gallery/commit/46a06a66e299363a33fbef349fe46e23f92e0f31))
- **gallery:** Select several items and rate them at once (#123) ([`dc5b67a`](https://github.com/Flayms/Good-Gallery/commit/dc5b67af7102153cf2862b7b09859935901eec03))
- **viewer:** Add and remove tags, People and Places in the info views (#124) ([`1bdf52b`](https://github.com/Flayms/Good-Gallery/commit/1bdf52be81583581d3608b2c3213a083acdc0f63))
- **gallery:** Tag the selection (#125) ([`88c0de6`](https://github.com/Flayms/Good-Gallery/commit/88c0de6c848b6f0ada4b54b1f63f2687badc25b2))
- **web:** Fit the layout to narrow screens such as phones (#127) ([`5ddbcaa`](https://github.com/Flayms/Good-Gallery/commit/5ddbcaacf8e07ddb08b26cbe083486f906030aaa))
- **app:** Open photos and videos with Good Gallery from the file manager (#129) ([`3a83457`](https://github.com/Flayms/Good-Gallery/commit/3a83457e8930145a552561568a9957bcfd837c00))
- **edit:** Film looks with strength and grain (#131) ([`df88120`](https://github.com/Flayms/Good-Gallery/commit/df8812058d5210a5bffd6aee5b6527e154834e12))
- **web:** Attach the page to releases as a zip for self-hosting (#132) ([`71ea63c`](https://github.com/Flayms/Good-Gallery/commit/71ea63c0d29e815d59e6b1ce834a49da8ebd5437))
- **settings:** Add a Reduce transparency setting (#133) ([`3a7508f`](https://github.com/Flayms/Good-Gallery/commit/3a7508f21b1e5bca8a79523d4e28c5532e3dfb7f))
- **edit:** Save crops and quarter turns, with face regions moved along (#134) ([`982c8c3`](https://github.com/Flayms/Good-Gallery/commit/982c8c31c9d7d447afbd368b8dbe9853c861ea9f))
- **linux:** Build .deb and .rpm packages for releases (#135) ([`80620b8`](https://github.com/Flayms/Good-Gallery/commit/80620b8bf85cf1b4564dfa49eb8f8bfb258adfba))
- **edit:** Rotate photos in the editor by quarter turns (#137) ([`31277a5`](https://github.com/Flayms/Good-Gallery/commit/31277a588511456e808808041c451df2445076f1))
- **edit:** Crop photos in the editor with a frame and fixed shapes (#138) ([`b15749d`](https://github.com/Flayms/Good-Gallery/commit/b15749dba00957e48dba8d4e00be233a18825721))
- **settings:** Show the version and a link to the latest release (#141) ([`7678691`](https://github.com/Flayms/Good-Gallery/commit/7678691525f5da92921743d5c557aa7268aa71f1))
- **edit:** Film grain for looks, and a Superia 200 look (#142) ([`a558b85`](https://github.com/Flayms/Good-Gallery/commit/a558b85440a4ce60f7d832a46a0234dfc8c2aefd))
- **xtask:** Measure the glass pass with the viewer open and glass off (#143) ([`de355f5`](https://github.com/Flayms/Good-Gallery/commit/de355f5a07a3330bf4b49363287610f92f820dd6))
- **edit:** Looks change colors per hue (#144) ([`3aea3da`](https://github.com/Flayms/Good-Gallery/commit/3aea3dad9ee5471baf2ae88dcdd00b97faf6a733))
- **edit:** Bright lights glow red in film looks (#145) ([`50d5311`](https://github.com/Flayms/Good-Gallery/commit/50d5311da596ff99fa5a642d535efae3eee0d84a))
- **edit:** Gradient, luminance and color masks (#147) ([`18f2231`](https://github.com/Flayms/Good-Gallery/commit/18f22314041ad18e2b332321cff1a599f65f66cd))
- **edit:** Masks made of several shapes, with the subject among them (#148) ([`a6d094e`](https://github.com/Flayms/Good-Gallery/commit/a6d094e3c121d0a9e7c56c19448bb773ea8889b5))
- **edit:** Brush and freeform masks (#149) ([`132db5d`](https://github.com/Flayms/Good-Gallery/commit/132db5d206355328b7526456153afd532eb50dff))
- **edit:** What to edit comes first, and a mask has one shape (#154) ([`df71f0d`](https://github.com/Flayms/Good-Gallery/commit/df71f0d9235e8b26079a188d1f359ebcca52a334))

### 🐛 Bug fixes

- **release:** List the changes of unpublished versions in the release notes (#82) ([`bc37189`](https://github.com/Flayms/Good-Gallery/commit/bc3718922e4849aec4a95921231ca39102e69a42))
- **indexer:** Give a reconnecting network share time before it counts as offline (#83) ([`42b3d28`](https://github.com/Flayms/Good-Gallery/commit/42b3d28b999912b7471870a06629813ba53ac149))
- **viewer:** Let Tab move focus into the viewer and its filmstrip (#84) ([`42db6b5`](https://github.com/Flayms/Good-Gallery/commit/42db6b5fb2cb22cf2b962d8a433c5fb3cd21316a))
- **metadata:** Turn photos oriented only in XMP upright (#85) ([`4f2d971`](https://github.com/Flayms/Good-Gallery/commit/4f2d97167013a60263baf97c70f6d50f0d4186ab))
- **thumbnails:** Retry renames on Windows while Defender holds the file (#86) ([`071fd9e`](https://github.com/Flayms/Good-Gallery/commit/071fd9e7086d184284205729ffdf7b7111db90e8))
- **design:** Make the date picker popups glass (#87) ([`92ea2de`](https://github.com/Flayms/Good-Gallery/commit/92ea2de288c89e9890d4a90a0b0e521bf231bccc))
- **viewer:** Blur the photo under the viewer's chrome and menus (#88) ([`fc6cca8`](https://github.com/Flayms/Good-Gallery/commit/fc6cca8cc7bc4c8c9ac6aaeda05f137342a3fdaf))
- **dist:** Replace downloads that another process still holds (#119) ([`29b98e9`](https://github.com/Flayms/Good-Gallery/commit/29b98e9c7831eae7d0cca2d0d712b38126f7d76b))
- **video:** Keep libmpv loaded, and wait out a toast in the web test (#122) ([`de65299`](https://github.com/Flayms/Good-Gallery/commit/de652992482de741621b80a286b53891f5d3de18))
- **media:** Never rename over a library file, and read writes back (#140) (#146) ([`ec8ebf7`](https://github.com/Flayms/Good-Gallery/commit/ec8ebf77bbba9e6b718ffff32d3a806d580d608f))
- **viewer:** Keep showing an item that leaves the search (#150) (#153) ([`bc49670`](https://github.com/Flayms/Good-Gallery/commit/bc4967035e4ecebbfbea192037c46cc81b7726cd))
- **edit:** Show the saved file until the subject is found again (#151) (#156) ([`557cc8a`](https://github.com/Flayms/Good-Gallery/commit/557cc8aaa4114b494a320fa59a927437023bd6c7))

### ⚡ Performance

- **search:** Drive broad tag and file name searches by their matches (#89) ([`c205bb0`](https://github.com/Flayms/Good-Gallery/commit/c205bb0f0c94982f125ea10f0e5fac6a562d1fb9))
- **search:** Meet the search speed budget, with its own for broad results (#94) ([`9b38540`](https://github.com/Flayms/Good-Gallery/commit/9b38540318b339bb931f82c954c0995c5005a6b3))
- **thumbnails:** Render thumbnails below the UI's priority (#106) ([`3b657d4`](https://github.com/Flayms/Good-Gallery/commit/3b657d421f9bfe470341df9f66201dc0a3882785))
- **edit:** Open editing at once with the viewer's original (#113) ([`018395c`](https://github.com/Flayms/Good-Gallery/commit/018395c18cf6a8e4c7d77d880be603ac4bfba4e9))

### 📝 Documentation

- Tidy up the known pitfalls (#104) ([`4e24672`](https://github.com/Flayms/Good-Gallery/commit/4e2467287f64f51e4b6d398ba270d8be15b08dfc))
- Sort the known pitfalls into notes and issues to fix (#111) ([`461f920`](https://github.com/Flayms/Good-Gallery/commit/461f920de5e0b0a283596c953ba72b75e33b21e5))
- Rewrite the architecture as an overview, decisions into the plans (#128) ([`1cd36fe`](https://github.com/Flayms/Good-Gallery/commit/1cd36fe4c92d00472e4f1421eacc99ff93807d76))
- Record the glass pass cost and the ICC profile count (#14, #22) (#155) ([`77cab66`](https://github.com/Flayms/Good-Gallery/commit/77cab660c6f2decb88132858117474d0ff34d717))

### 🔧 Maintenance

- **indexing:** Cover folders that can't be listed (REQ-002-11) (#91) ([`da0f57f`](https://github.com/Flayms/Good-Gallery/commit/da0f57ffd55ad7b3973633b0d6a1ff1c8bcfb100))
- **xtask:** Add cargo xtask icons (#100) ([`11c3d56`](https://github.com/Flayms/Good-Gallery/commit/11c3d560818ed9a64bf05089b1a9bc7ddc501f46))
- Rebuild workspace crates when another worktree built into the shared target (#112) ([`cab2f11`](https://github.com/Flayms/Good-Gallery/commit/cab2f11150c5f6b581f1b462fc348c5edfa4d9aa))
- **startup:** Start once on an empty data folder (#116) ([`b2876af`](https://github.com/Flayms/Good-Gallery/commit/b2876af50358cefbc97230e209f8365a6360c96f))
- **ui:** Keep fixture folders under /tmp whatever TMPDIR is (#117) ([`6d36ee8`](https://github.com/Flayms/Good-Gallery/commit/6d36ee8ee48fa6a59c0862c5a8f840bc32ea5e3f))
- **helpers:** Find fetched helpers in development builds (#118) ([`9317653`](https://github.com/Flayms/Good-Gallery/commit/93176531d1edd5031a689fe7837f3837b2cf88de))
- **ui:** Line up the Linux caption buttons in snapshots as in the app (#126) ([`3f739f3`](https://github.com/Flayms/Good-Gallery/commit/3f739f30ea8221503cf9e12be7df0ddb4cf714a3))
- **web:** Update the narrow-screen snapshots for the whole-window harness (#130) ([`8ae51b8`](https://github.com/Flayms/Good-Gallery/commit/8ae51b88d7bb4d5bc16b6eb952228a6c9dad7544))

**Full changelog:** [v0.3.0...v0.4.0](https://github.com/Flayms/Good-Gallery/compare/v0.3.0...v0.4.0)
## [0.3.0](https://github.com/Flayms/Good-Gallery/releases/tag/v0.3.0) · 2026-10-31

### ✨ Features

- **sidebar:** Hide and show the sidebar ([`1a388d4`](https://github.com/Flayms/Good-Gallery/commit/1a388d4d8e747b8530d0aef845f47010ab023ca3))
- **release:** Name downloads after the system and architecture ([`247ec27`](https://github.com/Flayms/Good-Gallery/commit/247ec2780b405a6ceb4f5989bd71f7c8cd43f8bf))
- **gallery:** Autoscroll with the middle mouse button ([`296ae99`](https://github.com/Flayms/Good-Gallery/commit/296ae997bce85408bea42c4a3ace278716153fc1))
- Light mode ([`455c956`](https://github.com/Flayms/Good-Gallery/commit/455c956aa622d8ecc7e7175f961a7604f47edfe9))
- **viewer:** Edit photos with light, curves, color and effects (#67) ([`ecd62c5`](https://github.com/Flayms/Good-Gallery/commit/ecd62c5d1cbfccf7f87c14aef6912cbc6eb22a75))
- Order and hide the sidebar groups in the settings (#66) ([`5d61b1e`](https://github.com/Flayms/Good-Gallery/commit/5d61b1e4f5c521f2467a2220c03d9a55c9f4e9bf))
- **viewer:** Brightness, histogram, and subject and background editing (#78) ([`3b4797a`](https://github.com/Flayms/Good-Gallery/commit/3b4797aa125d0165bfa1e607dda4d7fa7f4d9f9a))
- **viewer:** Blur behind the subject, tilt-shift and radial blur (#80) ([`f21c69e`](https://github.com/Flayms/Good-Gallery/commit/f21c69e0ffd8cb008984237a95722fcf36ca7c03))

### 🐛 Bug fixes

- **gallery:** Make autoscroll feel like a browser's ([`402ed89`](https://github.com/Flayms/Good-Gallery/commit/402ed8922b4b41f909dd7479ec3ad7b6d0be4e66))
- Keep the window controls dark over the viewer in light mode ([`b9c08b8`](https://github.com/Flayms/Good-Gallery/commit/b9c08b811c33253af973af2ad56b166efdd5d1a6))
- **viewer:** Don't crash when discarding an edit (#73) ([`d120e9d`](https://github.com/Flayms/Good-Gallery/commit/d120e9d303e686a5c0bae93eb05ce58298b2c1bc))

### 📝 Documentation

- **pitfalls:** Worktrees sharing a target dir test each other's code ([`1151b1d`](https://github.com/Flayms/Good-Gallery/commit/1151b1dcf5df08fce52d85a95d411887addb36d7))
- Update agents.md ([`1d132af`](https://github.com/Flayms/Good-Gallery/commit/1d132af6facbe88e5d539cd35b2f536a7666c641))
- **readme:** Split the development requirements by platform and list NSIS ([`ab8b429`](https://github.com/Flayms/Good-Gallery/commit/ab8b4296bca21fb2f9f6e795729a26654dcad413))
- **specs:** Add 020 light mode spec and plan ([`6170645`](https://github.com/Flayms/Good-Gallery/commit/6170645e3d2632e00722b7316c71bc846395ebb1))
- Update README for clarity and add web version link ([`3857b6a`](https://github.com/Flayms/Good-Gallery/commit/3857b6a107d2c7b72e352800e89e14b988671860))
- Update AGENTS.md ([`b95ef95`](https://github.com/Flayms/Good-Gallery/commit/b95ef9568e5fbc1859efa7e073d29789f101f966))
- **readme:** Rewrite it, with editing, shortcuts and a screenshot of the editor (#72) ([`568a26d`](https://github.com/Flayms/Good-Gallery/commit/568a26dab28909ec715ec9805b84251cd6aeb3b5))

### 🔧 Maintenance

- **web:** Update screenshots for the Hide sidebar button ([`f8ca7df`](https://github.com/Flayms/Good-Gallery/commit/f8ca7df74b2d82e3b09fa98f6a093c615805f9af))
- Upload new snapshot renders with the diffs ([`fca770f`](https://github.com/Flayms/Good-Gallery/commit/fca770f1070a8c9495d4fff3dc527078ef70b900))
- **web:** Screenshots with the Appearance setting, and in light ([`ae7f847`](https://github.com/Flayms/Good-Gallery/commit/ae7f8472540061aeb8b66a51845c288c8ca47201))
- Windows snapshots for light mode and the Appearance setting ([`1da615a`](https://github.com/Flayms/Good-Gallery/commit/1da615a95ac2aae9600af31909e9e53493f98444))
- Add vscode debugging ([`06c1f78`](https://github.com/Flayms/Good-Gallery/commit/06c1f789e992e15d7557316843b64dcdb5b1e138))
- Improve launch configuration ([`9757560`](https://github.com/Flayms/Good-Gallery/commit/9757560835c23f64189516c74c3803bd3724ac08))
- Run the tests with nextest and save the Rust cache only on main (#79) ([`38d3596`](https://github.com/Flayms/Good-Gallery/commit/38d3596614fa73d8d095e9f0a820a3c6d7a0f976))

**Full changelog:** [v0.2.1...v0.3.0](https://github.com/Flayms/Good-Gallery/compare/v0.2.1...v0.3.0)
## [0.2.1](https://github.com/Flayms/Good-Gallery/releases/tag/v0.2.1) · 2026-10-29

### 📝 Documentation

- **AGENTS:** Add note to text created by agents ([`469b174`](https://github.com/Flayms/Good-Gallery/commit/469b1747fd99971b5c53b31c25a1ebe34f3f0005))

### 🔧 Maintenance

- **web:** Wait for tag suggestions before searching ([`7932792`](https://github.com/Flayms/Good-Gallery/commit/79327922554a3e363a8796f13d8956872d1d91b2))

**Full changelog:** [v0.2.0...v0.2.1](https://github.com/Flayms/Good-Gallery/compare/v0.2.0...v0.2.1)
## [0.2.0](https://github.com/Flayms/Good-Gallery/releases/tag/v0.2.0) · 2026-10-29

### ✨ Features

- Linux support ([`812cc1a`](https://github.com/Flayms/Good-Gallery/commit/812cc1ad7f2c98e67573e22415c2824cdd060f67))
- **meta:** Read EXIF, IPTC, XMP and MP4 metadata without exiftool ([`4d3e6b1`](https://github.com/Flayms/Good-Gallery/commit/4d3e6b115d7b0ef6eb36734cabe1e94e1d7fd861))
- **web:** Build the app for the browser ([`5665ef4`](https://github.com/Flayms/Good-Gallery/commit/5665ef4761ced9c69b1d2643802070095cc484c5))

### 🐛 Bug fixes

- **web:** Link SQLite's host services and log scan and thumbnail progress ([`f735a09`](https://github.com/Flayms/Good-Gallery/commit/f735a09402cccb3ffdee7128343fb55cfc660f06))
- **meta:** Reconcile IPTC and XMP keywords as exiftool's MWG mode does ([`974487e`](https://github.com/Flayms/Good-Gallery/commit/974487e0afd1146a4d42a3c4f4110acb4ba99007))
- **web:** Show libraries without folder access as needing access ([`37affe2`](https://github.com/Flayms/Good-Gallery/commit/37affe292b19cc492c6334596fc9a4b096875e9f))

### 📝 Documentation

- **specs:** Record the ruleset behind REQ-014-02 ([`ba9f763`](https://github.com/Flayms/Good-Gallery/commit/ba9f76350ff3f558666267e5982b9f07b23d7c92))
- **agents:** A PR is done when it is green, not when it is opened ([`f3d9ce5`](https://github.com/Flayms/Good-Gallery/commit/f3d9ce5db68421494832ef741e108173d53b72bd))
- **agents:** Shorten ([`c3390cc`](https://github.com/Flayms/Good-Gallery/commit/c3390cc68a4aca4e734906db4903dd15f4fa8bd6))
- **specs:** REQ-014-02 is partly tested by the workflow test ([`2ea18f0`](https://github.com/Flayms/Good-Gallery/commit/2ea18f090ff8e460405512b4ce80982241ff98f5))
- Move the roadmap to GitHub issues, add issue templates ([`fef9833`](https://github.com/Flayms/Good-Gallery/commit/fef9833776a013523647ada6fa088c947e1dbd0e))
- **AGENTS:** Update issue handling guidelines and definition of done ([`e5b0e54`](https://github.com/Flayms/Good-Gallery/commit/e5b0e542dedb39bfdf265da7a89019dd94dbe00e))
- **specs:** 019 web spec and plan (draft) ([`a9628c9`](https://github.com/Flayms/Good-Gallery/commit/a9628c9f5e1234e610f380d10aed2ed5e634eea1))
- **web:** Plan as built, verification, architecture, README and pitfalls ([`0f4ee45`](https://github.com/Flayms/Good-Gallery/commit/0f4ee45e417507ddf4f1f1a4877a2ef4a7b343ca))
- **web:** #45 closes with the PR ([`b4083a5`](https://github.com/Flayms/Good-Gallery/commit/b4083a53127e118178ee448ac27f1d50adbcb603))

### 🔧 Maintenance

- Skip CI on release commits pushed to main ([`29f9a70`](https://github.com/Flayms/Good-Gallery/commit/29f9a70671efa23f77fc3a1483eed9d753c2bbf8))
- Tidy merged worktrees at session start ([`f7c590f`](https://github.com/Flayms/Good-Gallery/commit/f7c590f3194e6ced7c0495026b19fb7262be0054))
- **titlebar:** Run the Linux window chrome tests on Linux only ([`fcdddc7`](https://github.com/Flayms/Good-Gallery/commit/fcdddc7d224b557b3e2eb99ebd952b0969c457b6))
- Report the required Lint and Test checks for all platforms ([`f8369aa`](https://github.com/Flayms/Good-Gallery/commit/f8369aa4aa92f70ac60f49015303062143e891c1))
- **thumbnails:** Make the full-cache eviction check independent of mtime ties ([`7bcaa72`](https://github.com/Flayms/Good-Gallery/commit/7bcaa728d5b26505116f3bbdd593109c45729f6c))
- **web:** Page shell and cargo xtask web ([`945f574`](https://github.com/Flayms/Good-Gallery/commit/945f5748584e6c4b380c9a84eb9bee306b4cb06c))
- **web:** End-to-end browser tests and no-network checks ([`4b26c72`](https://github.com/Flayms/Good-Gallery/commit/4b26c72dca192da3e23a71275575f87b3f3c8d00))
- **web:** Test the page on pull requests, publish it to GitHub Pages on release ([`51b5fd7`](https://github.com/Flayms/Good-Gallery/commit/51b5fd70eb3ba96e69a0af79153084e4d1606880))
- **web:** Cover picking again, rescans and removing a library ([`31eb41e`](https://github.com/Flayms/Good-Gallery/commit/31eb41ed2781c0f3cdd4f889b8f20b51b4ac6193))
- **web:** Wait out the access toast before the settings screenshot ([`18230f7`](https://github.com/Flayms/Good-Gallery/commit/18230f748d9dfba9d5bde0e79a04fb3b8521d75c))

**Full changelog:** [v0.1.2...v0.2.0](https://github.com/Flayms/Good-Gallery/compare/v0.1.2...v0.2.0)
## [0.1.2](https://github.com/Flayms/Good-Gallery/releases/tag/v0.1.2) · 2026-10-28

### 🐛 Bug fixes

- **ci:** Install NSIS before building the installer (#7) ([`3ac5b06`](https://github.com/Flayms/Good-Gallery/commit/3ac5b06938abd2185501bfe260853aa35b307194))

### 🔧 Maintenance

- Run checks on pushes to main and pull requests only (#6) ([`afe1ff5`](https://github.com/Flayms/Good-Gallery/commit/afe1ff5125bea40a607006fd5eafd9bba8393907))

**Full changelog:** [v0.1.1...v0.1.2](https://github.com/Flayms/Good-Gallery/compare/v0.1.1...v0.1.2)
## [0.1.1](https://github.com/Flayms/Good-Gallery/releases/tag/v0.1.1) · 2026-10-28

### 🐛 Bug fixes

- **thumbnails:** Keep temp files of writes in progress during the startup walk ([`37c22f5`](https://github.com/Flayms/Good-Gallery/commit/37c22f531aff53a3146e2a1a8231021295f9f603))

### 🔧 Maintenance

- Pin the time zone so snapshots match on every machine ([`490833f`](https://github.com/Flayms/Good-Gallery/commit/490833f0e0f52c4bdbd62fb07fd197dc6faa2152))
- Mask the whole location row in viewer snapshots ([`03a7e00`](https://github.com/Flayms/Good-Gallery/commit/03a7e009454dc151a7221b38e1f4196a395c81c2))
- Shrink dev debug info, remove merged worktrees ([`ecb95f1`](https://github.com/Flayms/Good-Gallery/commit/ecb95f172956befc8b40b82f3c4e84e720d57b28))

**Full changelog:** [v0.1.0...v0.1.1](https://github.com/Flayms/Good-Gallery/compare/v0.1.0...v0.1.1)
## [0.1.0](https://github.com/Flayms/Good-Gallery/releases/tag/v0.1.0) · 2026-10-28

### ✨ Features

- Add M0a grid and look spike ([`84e3d5e`](https://github.com/Flayms/Good-Gallery/commit/84e3d5efd0a6ec2b41c602bb0cad1d581bd0d896))
- Add M0b video spike (libmpv, software render, display-synced) ([`8041b84`](https://github.com/Flayms/Good-Gallery/commit/8041b840ca3a4398f842dd6089266f768a3b7a58))
- M1 foundation (workspace, check-specs, themed app shell) ([`993f782`](https://github.com/Flayms/Good-Gallery/commit/993f782cfd8518db96a6aee8feba768050251a7f))
- M3 database and libraries ([`efe9d5e`](https://github.com/Flayms/Good-Gallery/commit/efe9d5ed2288632e8f32bdc704e3e1c6e918d9ac))
- M4a indexing metadata (exiftool, extraction, index writer) ([`9f60aab`](https://github.com/Flayms/Good-Gallery/commit/9f60aab3e34010737f8619f463286ea93a3b22d3))
- M4b indexing scanning (walk, scans, scan queue, app progress) ([`7fbe734`](https://github.com/Flayms/Good-Gallery/commit/7fbe73493d39925afd49ecb952911dd9c89c45e4))
- M4c ([`cb83428`](https://github.com/Flayms/Good-Gallery/commit/cb834282789214f7389884df4b7ed731d48711da))
- M5 thumbnails ([`53c0578`](https://github.com/Flayms/Good-Gallery/commit/53c0578eef4ddb1bd6d2269f7d9fc65b60a23141))
- M6a gallery tiles ([`4fe8bb5`](https://github.com/Flayms/Good-Gallery/commit/4fe8bb5dfa1957fc609f20df68e1f02c283ebd7d))
- M6b gallery views and toolbar ([`40b7752`](https://github.com/Flayms/Good-Gallery/commit/40b77521019e440233c2da8ac32f8e1c5b9bba6a))
- M7a search model and queries ([`678133f`](https://github.com/Flayms/Good-Gallery/commit/678133fff5bf7ade739e50d789e71411df37bd4e))
- M7b search bar, filters and sidebar ([`9710948`](https://github.com/Flayms/Good-Gallery/commit/97109480441b57165eefeeb488269ec16604128d))
- M8a viewer core ([`384c6ab`](https://github.com/Flayms/Good-Gallery/commit/384c6abb872cc3f6729b03fb8ad64cd066fd1c59))
- M8b viewer panels and filmstrip ([`5d1f404`](https://github.com/Flayms/Good-Gallery/commit/5d1f4045bdd3f88de45fc48587649947765a0d84))
- M9 video ([`32ed00f`](https://github.com/Flayms/Good-Gallery/commit/32ed00f9faadb80d683c39e3a966a4e36a109fdf))
- M10 settings, design polish, glass ([`7501ccb`](https://github.com/Flayms/Good-Gallery/commit/7501ccbd3a165882585381dd43dbb23f6068ac95))
- M11 packaging and release ([`435f7b5`](https://github.com/Flayms/Good-Gallery/commit/435f7b5fe73b0fcd6b7cccb9ef8590a107f63408))

### 📝 Documentation

- M2 spec audit for the Rust rewrite ([`89093bd`](https://github.com/Flayms/Good-Gallery/commit/89093bde1e0877750f69543b51e6866c4eaec391))
- Fix progress log formatting ([`99a301f`](https://github.com/Flayms/Good-Gallery/commit/99a301fd90a79067a203d3c39b71506615c95615))
- Record the M11 release dry run ([`8e42ec3`](https://github.com/Flayms/Good-Gallery/commit/8e42ec32ffc422690640935d6aeec35d6e8e7e39))
- Finish the migration, move milestone plans into spec plans ([`469dfa5`](https://github.com/Flayms/Good-Gallery/commit/469dfa5234478b506f9c5e09b4bda0cf0abbeed4))
- List git-cliff as a release prerequisite ([`afdc9fe`](https://github.com/Flayms/Good-Gallery/commit/afdc9fe9b3702229f29238df840e10d051fe3723))

