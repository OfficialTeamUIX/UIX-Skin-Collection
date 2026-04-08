# UIX Skin Collection

A preserved collection of **233 Xbox dashboard skins** from **34** community authors, originally created for the [User.Interface.X](https://www.xbox-scene.info/) (UIX) dashboard, ported to load directly from raw folders for use with both **UIX Lite** (via a modified XBE) and **Theseus**.

These skins were authored between 2004 and 2007 by the original Xbox modding community. Each one replaces the look of the dashboard with custom backgrounds, materials, icons, DVD player UI, and cell-wall meshes.

## Loader compatibility

| Loader | Skin format |
|---|---|
| Theseus | Raw folder (native) |
| UIX Lite (modified XBE) | Raw folder |
| UIX Lite (stock, patched XBE) | `Skin.xip` archive (legacy) |

Some skins still ship a `Skin.xip` alongside the loose files for backwards compatibility with stock UIX Lite. A `skin.xm` file inside a skin folder is a legacy marker file UIX Lite uses to recognize a XIP-format skin — it is not a 3D mesh and is ignored by Theseus.

## Folder structure

Each skin folder typically contains:

| File | Purpose |
|---|---|
| `<SkinName>.xbx` | Material color configuration (INI-style) |
| `cellwall.xbx` | Cell wall texture |
| `cellwall.xm` | Cell wall mesh |
| `GameHilite_01.xbx` | Game tile highlight |
| `default_icon.xbx` | Default game icon |
| `outline.xbx` | UI outlines |
| `status_gauge.xbx` | Memory / status gauge |
| `texture.xbx` | General UI texture |
| `tubes.xbx` | Tube / connector texture |
| `file.xbx`, `folder.xbx` | File browser icons |
| `dvd_button.xbx`, `DVD_paneltex.xbx`, `dvdstop*.xbx` | DVD player UI |
| `xbox4.xbx`, `xboxlogo*.xbx` | Xbox logos and panel art |
| `background*.xbx` | Background art (variants per skin) |
| `screenshot.xbx` | Optional preview (XPR0 format, see `tools/xbx_convert.py` to convert) |
| `Skin.xip` | Optional legacy archive (UIX Lite stock) |

## Filename mapping (User.Interface.X → modern loaders)

When porting from the original User.Interface.X distributions to Theseus / modified UIX Lite, these renames are needed:

| User.Interface.X | Modern name |
|---|---|
| `shell.xbx` | `cellwall.xbx` |
| `Inner_cell-FACES.xm` | `cellwall.xm` |
| `menu_hilight.xbx` | `GameHilite_01.xbx` |

Note: `OrbCell-FACES.xm` is its own asset (an orb mesh), not a cellwall variant.

## Repository layout

```
UIX Skin Collection/
├── <Skin Name>/         # one folder per skin (320 total)
│   ├── <SkinName>.xbx   # material/color config
│   ├── README.md        # author and metadata
│   └── ...              # textures, meshes, icons
├── assets/              # community-shared mesh and texture packs
│   ├── orbs/
│   ├── cellwalls/
│   └── meshes/
├── tools/
│   ├── xbx_convert.py   # XPR0 .xbx <-> PNG converter
│   └── README.md
└── README.md            # this file
```

## Tools

The repository ships a Python conversion utility for the Xbox XPR0 (`.xbx`) texture format used by skin assets:

```bash
# Decode an .xbx texture to PNG
python3 tools/xbx_convert.py decode "Blue/screenshot.xbx" blue.png

# Encode a PNG to .xbx (default DXT1)
python3 tools/xbx_convert.py encode my_icon.png my_icon.xbx
```

See [`tools/README.md`](tools/README.md) for full format support and details.

## Authors

Skins by author (most prolific first). 233 skins total across 34 attributed authors.

| Author | Skins |
|---|---|
| **Tru@ce** (32) | [Akira](Akira/), [Ayumi](Ayumi/), [Blue Ring](Blue%20Ring/), [Bobble Bubble](Bobble%20Bubble/), [Bruce Lee](Bruce%20Lee/), [ColorS](ColorS/), [Da Matrix](Da%20Matrix/), [Darth Maul](Darth%20Maul/), [Duality](Duality/), [GTA San Andreas](GTA%20San%20Andreas/), [Halo 2](Halo%202/), [Halo 2 (Tru@ce)](Halo%202%20(Tru@ce)/), [MBotv5](MBotv5/), [Metal Cell](Metal%20Cell/), [Metal Cell (Tru@ce)](Metal%20Cell%20(Tru@ce)/), [Moon Lake](Moon%20Lake/), [Moon Lake (Tru@ce)](Moon%20Lake%20(Tru@ce)/), [Ninja Magic](Ninja%20Magic/), [Paris Hilton](Paris%20Hilton/), [Red Dragon](Red%20Dragon/), [Tekken 5](Tekken%205/), [The Punisher](The%20Punisher/), [The Punisher (Tru@ce)](The%20Punisher%20(Tru@ce)/), [Tupac](Tupac/), [Tupac (Tru@ce)](Tupac%20(Tru@ce)/), [Vida Loca](Vida%20Loca/), [Vida Loca (Tru@ce)](Vida%20Loca%20(Tru@ce)/), [Xenosaga](Xenosaga/), [hellspawn](hellspawn/), [hellspawn (Tru@ce)](hellspawn%20(Tru@ce)/), [jenna lite](jenna%20lite/), [jenna lite (Tru@ce)](jenna%20lite%20(Tru@ce)/) |
| **Kermit57** (27) | [0funny](0funny/), [Ange](Ange/), [Aria Giovanni](Aria%20Giovanni/), [Chrissy Moran](Chrissy%20Moran/), [ColourBall](ColourBall/), [Cyclone Season 2](Cyclone%20Season%202/), [Katja Kassin](Katja%20Kassin/), [Kristin Kreuk](Kristin%20Kreuk/), [Lucia Tovar 1](Lucia%20Tovar%201/), [Lucia Tovar 2](Lucia%20Tovar%202/), [Magna Carta](Magna%20Carta/), [Mindy Vegas](Mindy%20Vegas/), [amber arbucci](amber%20arbucci/), [bianca](bianca/), [chrome orange](chrome%20orange/), [crazy blue green](crazy%20blue%20green/), [crazy blue orange](crazy%20blue%20orange/), [crazy blue yellow](crazy%20blue%20yellow/), [crazy blugreen](crazy%20blugreen/), [crazy blured](crazy%20blured/), [crazy bluyellow](crazy%20bluyellow/), [crazy lite blue green](crazy%20lite%20blue%20green/), [crazy purple green](crazy%20purple%20green/), [crazy purple yellow](crazy%20purple%20yellow/), [fractal grey yellow](fractal%20grey%20yellow/), [masuimi max](masuimi%20max/), [mena suvari](mena%20suvari/) |
| **eds234 + irinavb** (24) | [08th](08th/), [Batman](Batman/), [Blood](Blood/), [Break Through](Break%20Through/), [Buffy](Buffy/), [DBZ](DBZ/), [Dragon Ball Z](Dragon%20Ball%20Z/), [GSEED](GSEED/), [Giger](Giger/), [Gundam08](Gundam08/), [Hell Fire](Hell%20Fire/), [Hellsing](Hellsing/), [Macross1](Macross1/), [Monster](Monster/), [Resurrection](Resurrection/), [STsukihime](STsukihime/), [Samurai7](Samurai7/), [Silent Gray](Silent%20Gray/), [Stranger](Stranger/), [bebop](bebop/), [berserk](berserk/), [bleach](bleach/), [gunslinger](gunslinger/), [witchhunter](witchhunter/) |
| **TeamUIX** (23) | [Blue](Blue/), [Blue Cubewall](Blue%20Cubewall/), [Blue Wavewall](Blue%20Wavewall/), [Commemorative Blue](Commemorative%20Blue/), [Commemorative Green](Commemorative%20Green/), [Commemorative Orange](Commemorative%20Orange/), [Commemorative Purple](Commemorative%20Purple/), [Commemorative Red](Commemorative%20Red/), [Commemorative Yellow](Commemorative%20Yellow/), [Fractal Blue](Fractal%20Blue/), [Green Cubewall](Green%20Cubewall/), [Halo_2_Blue](Halo_2_Blue/), [Purple](Purple/), [Red Wolf](Red%20Wolf/), [Underwater](Underwater/), [black (TeamUIX)](black%20(TeamUIX)/), [cyan](cyan/), [green uix](green%20uix/), [lite blue](lite%20blue/), [lite purple](lite%20purple/), [pink](pink/), [purple cubewall](purple%20cubewall/), [white wavewall](white%20wavewall/) |
| **Odb718** (17) | [A.S.S](A.S.S/), [Dirty](Dirty/), [JamiePresley](JamiePresley/), [Lohay Dose](Lohay%20Dose/), [Metroid Start](Metroid%20Start/), [Ryu UIX](Ryu%20UIX/), [Tila Bath](Tila%20Bath/), [Tila Blue](Tila%20Blue/), [VanessaM](VanessaM/), [boondocks](boondocks/), [licky](licky/), [theComb](theComb/), [theCombGreen](theCombGreen/), [theCombOrange](theCombOrange/), [theCombPurple](theCombPurple/), [theCombRed](theCombRed/), [theCombYellow](theCombYellow/) |
| **BiaBia8659** (15) | [Bombshell](Bombshell/), [Carmen](Carmen/), [Chuy](Chuy/), [Donald Duck](Donald%20Duck/), [Eva Mendes](Eva%20Mendes/), [Gia](Gia/), [ICP](ICP/), [Jenna8659](Jenna8659/), [Presly](Presly/), [SCTI](SCTI/), [Spiderman](Spiderman/), [Superman](Superman/), [TMNT](TMNT/), [The Punisher (BiaBia8659)](The%20Punisher%20(BiaBia8659)/), [Venom](Venom/) |
| **MerDeNoms** (10) | [360](360/), [Carbon Fiber](Carbon%20Fiber/), [GreenSteel](GreenSteel/), [Project Mayhem](Project%20Mayhem/), [Project Mayhem II](Project%20Mayhem%20II/), [Project Mayhem III](Project%20Mayhem%20III/), [Rukia](Rukia/), [WTF](WTF/), [Xenia](Xenia/), [YellowShine](YellowShine/) |
| **gas (gasclown)** (9) | [Carbon Fiber-White](Carbon%20Fiber-White/), [Devil~](Devil~/), [GoldandBrown](GoldandBrown/), [Open All Night](Open%20All%20Night/), [White](White/), [White (gasclown)](White%20(gasclown)/), [crazy orangreen](crazy%20orangreen/), [lucy pinder_michelle marsh](lucy%20pinder_michelle%20marsh/), [whitewtf](whitewtf/) |
| **ImOkRuOk** (7) | [BeeN-R](BeeN-R/), [Black2](Black2/), [C-White](C-White/), [Im-BlooD](Im-BlooD/), [Im-Decept](Im-Decept/), [Im-MrFist](Im-MrFist/), [MacHinE](MacHinE/) |
| **Eidan** (5) | [Dark side](Dark%20side/), [TheRing2](TheRing2/), [Toys](Toys/), [VanHelsing](VanHelsing/), [hitman](hitman/) |
| **Inhumano** (4) | [DMC3](DMC3/), [Metroid](Metroid/), [PN03 2](PN03%202/), [Zelda](Zelda/) |
| **Odb718 & gasclown** (4) | [Dead Grievous](Dead%20Grievous/), [MandyColors](MandyColors/), [TilaColors](TilaColors/), [UIX4.xbx](UIX4.xbx/) |
| **ih8ny4ever** (3) | [Dark](Dark/), [Neo](Neo/), [sephiroth](sephiroth/) |
| **Sky** (3) | [SkysAcura](SkysAcura/), [Subzero](Subzero/), [crissy](crissy/) |
| **eds123 + irinavb** (2) | [Cannabis](Cannabis/), [SAC](SAC/) |
| **kanaberra** (2) | [Azarel](Azarel/), [Club Marijuana](Club%20Marijuana/) |
| **SparXter** (2) | [Champloo](Champloo/), [Skull](Skull/) |
| **Steve666** (2) | [DBZ2](DBZ2/), [Ninja Gaiden](Ninja%20Gaiden/) |
| **Toshifumi** (2) | [Homer Simpson](Homer%20Simpson/), [Tiffani](Tiffani/) |
| **William Garth** (2) | [Halo2](Halo2/), [Halo2 (William Garth)](Halo2%20(William%20Garth)/) |
| **XxHimuraHxX** (2) | [Perfect Dark Zero](Perfect%20Dark%20Zero/), [Xbox 360](Xbox%20360/) |
| **XxXboxodXxX** (2) | [Covenant](Covenant/), [Volcom](Volcom/) |
| **Yoda_Dude** (2) | [Marijuana](Marijuana/), [cannabus](cannabus/) |
| **DaBeast77** (1) | [crazy](crazy/) |
| **esd234** (1) | [Ciel](Ciel/) |
| **FREDSTAR** (1) | [sith](sith/) |
| **gasclown** (1) | [UIX_Textures_gas](UIX_Textures_gas/) |
| **kanaberra (rev. kavap)** (1) | [Disgaea](Disgaea/) |
| **Kdodubble** (1) | [Oxyde](Oxyde/) |
| **Kokaz** (1) | [Spider](Spider/) |
| **MW & kanaberra (rev. kavap)** (1) | [Midnight Worlock](Midnight%20Worlock/) |
| **RehXez** (1) | [Nukeyellow](Nukeyellow/) |
| **TeamUIX & gasclown** (1) | [Cubewall](Cubewall/) |
| **TenTen** (1) | [TenTen](TenTen/) |
| **(top-level pack)** (6) | [0a](0a/), [0bug](0bug/), [0red](0red/), [0shine](0shine/), [0sx](0sx/), [0uix](0uix/) |
| **(unknown)** (15) | [0](0/), [ATI](ATI/), [Aweb](Aweb/), [Bianca Gothic](Bianca%20Gothic/), [Black](Black/), [Forza](Forza/), [Lilac](Lilac/), [Orange](Orange/), [Primary Skoolin](Primary%20Skoolin/), [RandomBlue](RandomBlue/), [Red](Red/), [Stock](Stock/), [UIX_Black](UIX_Black/), [Yellow](Yellow/), [Yellow & Blue](Yellow%20&%20Blue/) |

## Tools mentioned by skin authors

Compiled from the `MadeUsing` field in each skin's `[SkinInfo]` block:

| Tool | Skins that used it |
|---|---|
| Photoshop | 132 |
| MCP (Material Color Professional) | 104 |
| Notepad | 73 |
| xbx2dds2img | 49 |
| UIX Bundler | 41 |
| MS Presets | 33 |
| xbx2dds2img (fast variant) | 14 |
| Xbxtools | 5 |
| XBXCreater | 3 |
| ACDSee | 2 |
| Irfanview | 2 |
| MCP 1.3.1 | 2 |
| paint.net | 2 |
| UnleashX | 2 |

## Project background

**UIX (User.Interface.X)** was a popular replacement dashboard for the original Xbox, known for its 3D animated cell wall and customizable skin system. **UIX Lite** is a stripped-down variant that loads skin assets from a patched XBE; this repository's contributors have built a *modified* XBE that loads raw folders instead of the original `Skin.xip` archives. **Theseus** is a separate, modern Xbox dashboard project that natively reads raw folder skins.

This collection ports the original UIX-era skins so they work with both modern loaders, with normalized filenames, fixed metadata, and the legacy User.Interface.X → Theseus rename rules applied throughout.

## Credits

All skins remain the work of their original authors as listed above and in each skin's `README.md`. Special thanks to the entire User.Interface.X / TeamUIX community of 2004–2007 for the original dashboard, the skins, and the asset packs preserved in `assets/`.

## License

This collection exists to preserve and port community-made works to modern open-source Xbox dashboard projects. Original skin assets are credited to their authors. The conversion tooling under `tools/` is original code and may be reused freely.
