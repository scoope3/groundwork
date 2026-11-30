# GitHub lure repos on aged batch-made accounts, and the information stealer one of their download chains delivers

Category: infrastructure-setup-patterns  
Published: 2026-11-20  
Write-up: https://github.com/scoope3/groundwork/tree/main/cases/windows-defender-cc-lure-repos

## Summary

Someone looking for a free copy of paid software finds a GitHub repository that appears to offer it. The README is dressed as a "pre-activated" release and tells the reader to paste one command. That command is written to download and run a script from one of the delivery hosts listed in this case. On the hosts where the chain was run here, it ends in a program built to steal data, although it was never observed stealing anything. This case lists the repositories carrying that lure and the hosts behind them.

## What the victim runs

On the Windows hosts tested here, the pasted command fetched a PowerShell loader script. For `devtools8[.]lol` (with `toolget2[.]lol`) and for `quickrun31[.]cc` the chain was run end to end in a public Windows sandbox. The chain went from the loader to a password-protected archive and an unpacker, and then to the program inside. For `ps-ps[.]cc`, `power-shell[.]cc`, `git-software[.]cc` and `windows-defender[.]cc` the scripts were never retrieved here, so what those lures deliver was not verified. Those hosts served nothing or no longer resolved on 2026-11-20. Other researchers report a different chain for `git-software[.]cc` (HiLleywyn/ward) and for an earlier host with the same script path (Zero-winter, 2026-09-04). `monolit[.]sbs` takes its archive from a file-sharing link and was not run on Windows.

Three lures from 2026-11-17 also carry a macOS command for `appget29[.]tools`. In a public macOS sandbox the file it downloads profiled the machine and showed a fake "System Settings" password prompt. Its family and what it takes afterwards are not known.

## What the program does

What this section says applies only to the hosts whose chain was run. The program is an information stealer that can also download and run further tasks. It exited within seconds in the sandbox and was never observed stealing anything. What it is built to do was read statically from its unpacked code. The unpacked code checks for virtual machines, analysis tools and ten interface languages. It is built to take browser data, wallets, password-manager and messenger data and developer secrets. It decrypts its server address from a value built into the program, from a telegra[.]ph page and from a Polygon smart contract. For the first build that address is `meta3[.]grovestack[.]one:443`, and the server was never contacted.

A second build, delivered from `quickrun31[.]cc` on 2026-11-20, has its own key, page and contract and decrypts its server address to `log[.]travelvault[.]today:443`. Those values were reported by a separate static-analysis session, whose reading is also the basis for calling the two builds one family. The three decryptions were repeated here, and that server was never contacted either.

The contract was created by a wallet that has created many contracts of nearly identical size since 2026-10-08. That all of them are resolvers of this kind is an inference from their size and pattern, and only three are tied to a malware build. A sibling build from the same download host was analysed first by Ethan Kawley ([Ethan-Ka/toolget2-malware-analysis](https://github.com/Ethan-Ka/toolget2-malware-analysis), 2026-11-03). Its contract comes from the same wallet, and its server is listed below as his finding. Much of the reported behaviour overlaps Elastic Security Labs' description of REVSTEALER, with differences, and Elastic's detection rule does not match this sample, so the family is an inference.

## How the lures are set up

The lure repositories sit on GitHub accounts that were created in batches in June, August and September 2026. Each account got one placeholder repository and was then left alone. From 2026-10-01 at the latest those accounts began carrying the lure README. More than 400 lure repositories are listed in this case's indicator file, and more are added as they are found. Accounts of the same make, one of them from a creation batch shared with this case's owners, were also seen carrying a different lure kit on other hosts. Whose lure a repository holds is therefore shown by the host in the command and not by the shape or batch of the account.

## How the lures collect stars

Between 15 and 24 November 2026, dozens of the lure repositories received their stars in bursts. Within each of two groups, the same accounts appeared on one lure after another on the same day, and the larger group had at least 296 accounts. For one group I could still read the accounts, and the few stars still visible on them were all lures on record. I read that as a sign the accounts are kept for starring lures, and it remains an inference. No account is named here, because an account is suspected only by how it behaved. I do not know whether one operator runs both groups, who controls the accounts, or whether the stars were bought from a service. The counts are lower bounds, and they rest on captures of stars dated 15 to 24 November.

## Reading the indicators

- `lure_delivery_domain`, `next_stage_host`, `stealer_c2`: hosts. Five of the delivery hosts (`windows-defender[.]cc`, `power-shell[.]cc`, `powershell[.]lat`, `ps-ps[.]cc`, `git-software[.]cc`) are known only from README text; their scripts were never retrieved.
- `lure_repo`: the GitHub repositories carrying the lure, live when checked. They are evidence and a takedown list, not a claim about who owns the accounts.
- `dead_drop`, `resolver_contract`: a page on a public publishing service and a contract on a public blockchain. Block the specific page or watch for the specific call; do not block the services.
- `deployer_wallet`: kit scope. Whether the wallet belongs to one operator or to a service used by many is not known.
- `third_party_c2`: reported by another researcher and credited to him; not re-derived here.
- Files, in the order listed below: the loader script served at `devtools8[.]lol/j2sj9blzc` (PowerShell, 14,841 bytes, same hash in three sandbox runs); the loader script served at `monolit[.]sbs` (PowerShell, 4,819 bytes, retrieved 2026-11-18); the password-protected archive `67q65idtq.rar` served by `toolget2[.]lol` (3,286,078 bytes); and the stealer as delivered, `bh3xm14ke1.exe` (packed, self-signed, 3,460,200 bytes; hash reported by two analysis sessions). Then the second build as delivered from `quickrun31[.]cc`, `pt12owjk2s.exe` (packed, 2,622,928 bytes); its archive `l1d2va.rar` as served on 2026-11-20; and the macOS program served by `appget29[.]tools` (universal Mach-O, 811,040 bytes). The unpacker the loader downloads is reported to be a genuine UnRAR build and is deliberately not listed.

Nothing in this case is attributed to a person or group.

## Indicators

The scope and evidence type of each row are in [indicators.csv](indicators.csv).

| Type | Indicator | What it is |
| --- | --- | --- |
| domain | `windows-defender.cc` | Domain that lure repository READMEs named as the place to download from |
| domain | `monolit.sbs` | Domain that lure repository READMEs named as the place to download from |
| domain | `devtools8.lol` | Domain that lure repository READMEs named as the place to download from |
| domain | `toolget2.lol` | Domain that lure repository READMEs named as the place to download from \| Host the first-stage script fetched its next stage from |
| domain | `power-shell.cc` | Domain that lure repository READMEs named as the place to download from |
| domain | `powershell.lat` | Domain that lure repository READMEs named as the place to download from |
| domain | `meta3.grovestack.one` | Command-and-control host recovered by decrypting a value stored in the sample |
| url | `https://telegra.ph/Clear-ridge-11-10` | Public page holding an encrypted pointer to the command-and-control host in linked_to |
| contract_address | `0x1ee6A331881102B84d2DebdD5eefd2E591a65f14` | Smart contract holding an encrypted pointer to a command-and-control host |
| crypto_address | `0x8bAddf058D11005360900a0542484eE446F2d494` | Wallet recorded as the deployer of a dead-drop smart contract |
| domain | `scheduler.echoform32.club` | Reported in a third-party publication; not verified here |
| url | `https://github.com/dreamtherapistcrypt/Chaos-Enscape-Collection-Free-Professional-3D-Rendering` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/petacockatooblock/Chaos-Corona-Collection-Free-Professional-Architectural-Rendering` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Blizzardteawning/IK-Multimedia-AmpliTube-5-MAX-v2-Free-Guitar-Bass-Modeling` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Pondshoreproduce/Celemony-Melodyne-5-Studio-Free-Professional-Vocal-Tuning` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Scalarbatturn/Serato-DJ-Suite-Free-Professional-DJ-Software` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ChromePheasant/Neural-DSP-Plugins-Free-Professional-Guitar-Bass-Production` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Wayvontitle2/Autodesk-Revit-2027-Free-Professional-BIM-Software` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/magentacrabsoul/Native-Instruments-Traktor-Pro-4-Free-Professional-DJ-Software` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/RestrictionCarpenter/iZotope-RX-12-Advanced-Free-Professional-Audio-Restoration` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ratequeenask/Native-Instruments-Guitar-Rig-7-Pro-Free-Guitar-Amp-Effects` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Gloryfromcall/Steinberg-SpectraLayers-Pro-13-Free-AI-Audio-Editing` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/gpujouninravine/rekordbox-Professional-7-Free-Professional-DJ-Software` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MinotaurByteBond10/Twinmotion-2026-Free-Professional-Architectural-Visualization` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SkyGeomancer/Chaos-V-Ray-Collection-Free-Professional-3D-Rendering` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Galaxyeitriumph/Graphisoft-Archicad-29-Collaborate-Free-Professional-BIM-Design` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/spirebossrescue/D5-Render-Teams-3.1.1-Free-Professional-3D-Rendering` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SheetMythStretch/Vectorworks-Architect-2027-Free-Professional-BIM-Design` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/existenceblazecanyon/SOLIDWORKS-Design-Ultimate-2026-Free-Professional-3D-CAD` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/LavaDeerHook/Autodesk-Inventor-Professional-2027-Free-3D-CAD-Design` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/AnalystSucceed/HWID-Testing-Utility-Free-Hardware-ID-Management` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/CoalSmokeMake/voicemod` | GitHub repository accepted as a lure of this case |
| url | `https://github.com/PulverizeFrogFigure/voicemod` | GitHub repository accepted as a lure of this case |
| url | `https://github.com/FloodChemistQuilt/voicemod` | GitHub repository accepted as a lure of this case |
| url | `https://github.com/cliffmotormanvolt38/winutilits` | GitHub repository accepted as a lure of this case |
| url | `https://github.com/PeakEconomicFetter/Filmora16-Ai-Editor-Plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/limetempodemodulator/Microsoft-Power-BI-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ColorsSwanFlare/After-Effects` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/AreaCounselorFurnace/EaseUS-Todo-Backup` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ForestBladesmith/Adobe-Audition-PC` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Modernlavilla/GTA6-PC` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SolarMistSay/REAPER-7.84-Free-Professional-Audio-Production` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/beatlarkknow/Foundry-Nuke-Studio-Free-Download-VFX-Software` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Entityoverregister/FL-Studio-Free-Download-Modified-Edition` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/creekspiderwrench/Neat-Video-Professional-Video-Noise-Reduction` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/marblecashierdeflate/Adobe-After-Effects-Modified-Edition` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SoundCourier/Steinberg-Cubase-Music-Production-Software` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Sandglodepot35/Boris-FX-Suite-VFX-Motion-Graphics` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/RetroDukeGrasp/CapCut-Pro-Advanced-Video-Editing-Software` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Goliathvubarrier/VEGAS-Pro-Professional-Video-Editing-Software` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/AttorneyPrime/DVDFab-Enlarger-AI-Free-AI-Video-Upscaling` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Celestialdenlure/DaVinci-Resolve-Studio-Video-Editing-Color-Grading` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/beingtyrantdescribe/Wondershare-Filmora-Premium-Video-Editing-Software` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/LovebirdQuest/Mocha-Pro-Free-Download-Motion-Tracking-VFX` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SpikeEmissary/Avid-Pro-Tools-Ultimate-Free-Professional-Audio-Production` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/HighwayPixel/Avid-Media-Composer-Professional-Video-Editing` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SageSpanner84/Cavalry-Free-2D-Animation-Motion-Graphics-Software` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/GlazeFighter9/Maschine-3-Bundle-Free-Beat-Making-Music-Production` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/opencolonelswell/Bitwig-Studio-6-Free-Professional-Music-Production` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Capturebrifence/Adobe-Audition-26.5-Professional-Audio-Editing` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ChauffeurMoon91/FilmLight-Baselight-v7-Free-Professional-Color-Grading` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PanelLocksmithSquare/Blackmagic-Fusion-Studio-21-Free-Professional-VFX` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/handcuffrajarepair/Adobe-Premiere-Pro-Free-Professional-Video-Editing` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/macrosergeantsquare/Native-Instruments-Massive-X-1.7-Free-Professional-Synthesizer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/RealRegionKind/iZotope-Ozone-12-Advanced-Free-Professional-Audio-Mastering` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Psycheoftrim36/Spitfire-Audio-BBC-Symphony-Orchestra-Professional-Free` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Torrentdreinferno/EastWest-ComposerCloud-Free-Premium-Virtual-Instruments` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Slowgrerhythm/Xfer-Serum-2-Free-Professional-Wavetable-Synthesizer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/LusterJouninAtone25/Spectrasonics-Omnisphere-3-Free-Professional-Synthesizer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BreezeFlamingoGorge/Sound-Forge-Plus-2026-Free-Professional-Audio-Editing` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ComponentSupplier/Waves-Ultimate-V17-Free-Professional-Audio-Plugins` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/dreamcyclevoyage/Plugin-Alliance-PRO-Free-Professional-Audio-Plugins` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/RouteShelter/Arturia-Pigments-7-Free-Professional-Synthesizer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Shellfespiral/Native-Instruments-Kontakt-8-Full-Free-Professional-Sampler` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PointAirRecover56/Wise-Care` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Rhythmtrualter/Wise-Registrity` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/silverindustrialgap/Auslogics` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/RopemakerCoil/Burning-Studio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/sandsheriffbeat/Cinebench` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SegmentWarden/Data-Grip` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/squareswimmeryell/Easy-Worship` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SplendorCooper/ExitLag` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/StylistMultiplexer/HitFilm` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/symboladvocateshaft/KeyShot-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/VaultAssurance/PHP-Storm` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/wellflashalter/RX-11-Audio-Editor` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/vortexlakecanal/Rufus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Wyrmfosafeguard/Sylenth-1` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/yarnvoicedesignate/ultra-Iso` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MediatorRevive/CCleaner-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Attodreslicer/drphone-data-recovery` | GitHub repository accepted as a lure of this case |
| url | `https://github.com/56411952/aion-2-enhancement-suite` | GitHub repository accepted as a lure of this case |
| url | `https://github.com/foursixity001-hub/aion-2-enhancement-suite` | GitHub repository accepted as a lure of this case |
| url | `https://github.com/joaopedro903/delta-executor-desktop-toolkit` | GitHub repository accepted as a lure of this case |
| url | `https://github.com/GpiceQ/inventor-desktop-installer` | GitHub repository accepted as a lure of this case |
| url | `https://github.com/Hubkrereanimate/Secure-PDF-Workstation` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Omegaofidolize/ableton-live-12` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/phantomsociallook/auslogics` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Pointyodemolish/bloxshade-for-roblox` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PlanetCraneInterface/autodesk-revit` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/platooncaptainmarket/better-discord` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/QuakeAdmiral/crash-plan` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ShackleCosmetologist/genesis-scanner` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/shalecorporatelabel/grayket` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SmokeObliterate/imyfone` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SphereMagistrate39/metatrader` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/TerminusPotter/quant-trading-bot` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/VillageExecutive/ultra-edit` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/VolcanoBaseCock/voicechanger` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/WeaponsmithPray/winutilits` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/WeaveSeekerJinx/wise-care` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Falsetervitalize/discord-server-raider` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/gripdiplomatendure1/melodyne-5` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/gryphonduckdefend/microsoft-office` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Grottoflachain/microsoft-365` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/hopegiraffestride/movavi-video-editor-plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/JumperCrater/pump-fun` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MechanicClaim/total-commander` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/mortalswanstrait/wise-care` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/DeimosPhobos666/office-suite-validator` | GitHub repository accepted as a lure of this case |
| url | `https://github.com/rimoharp/melodyne-5` | GitHub repository accepted as a lure of this case |
| domain | `ps-ps.cc` | Domain that lure repository READMEs named as the place to download from |
| domain | `git-software.cc` | Domain that lure repository READMEs named as the place to download from |
| domain | `quickrun31.cc` | Domain that lure repository READMEs named as the place to download from |
| domain | `appget29.tools` | Domain that lure repository READMEs named as the place to download from |
| domain | `log.travelvault.today` | Command-and-control host recovered by decrypting a value stored in the sample |
| url | `https://telegra.ph/Canvas-grove-11-19` | Public page holding an encrypted pointer to the command-and-control host in linked_to |
| contract_address | `0x45a7B8fAec623508bd68be535Cc7618f283ddB48` | Smart contract holding an encrypted pointer to a command-and-control host |
| url | `https://github.com/Unitphisignify/xswodvro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/driftcuttlefishjump/Serato-DJ-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/armorsurgeonstill7/Clion` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PlotOtokageRespect/GrayKet` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ceilingforemanrank/CapCut-for-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BowyerSqueeze/Avid-Media-Composer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/fuserainday80/AOMEI-Backupper` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Sandstonetenoutfit/Cinebench` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Crestchadome/VoiceChanger` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Ninjaclaplunder36/AnyDesk` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/rainfrogrectifier41/Avid-Media-Composer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/rainfrogrectifier41/Autodesk-3ds-MAX` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/LimestoneCaptain/FabFilter-Total` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PinkTrackDesignate/Movavi-Video-Editor-Plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ApparitionElkCorrect/Wise-Care` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Colorstoserver/Movavi-Effects` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ShopkeeperConnector/Wise-Registrity` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/frostaxetrough/Designcenter-NX` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/WraithTellerSpout/Autodesk-3ds-MAX` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/LevelSparkRecognize/Ashampoo-WinOptimizer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Flashbylevel/FabFilter-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BlueProvostCrush/Quicken-Deluxe` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Volumetheboutique/Directory-Opus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ViceAdvocate/ArchiCAD` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MajorShaperCultivate/Acronis` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MajorShaperCultivate/Ableton-Live-12` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BottomHeronEradicate/Movavi-Screen-Recorder` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/FollowerPruner/Melodyne-5` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/UnicornShade/PHP-Storm` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Demonsemarvel/Auslogics` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Icechiponder/SoundPad` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MortalGoldsmith40/Autodesk-Revit` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Topunderfeel/Ableton-Live-12` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Topunderfeel/Acronis` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/StoneParakeet/Movavi-Video-Suite-Plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/EastShipperRestore/SonyVegas` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/beastofficerfollow/Movavi-Photo-Editor` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/LizardScissors/Adobe-Acrobat-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/metropolisorioletap/Adobe-InDesign` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/metropolisorioletap/Actual-Multiplie-Monitors` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Lineureliminate/HitFilm` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PillarStreamPipe/Burning-Studio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Matterwithinbastion/Data-Grip` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/GaleVeterinarian/Power-Director` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/DimCommercialFactory/Start11` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/GlueRealmProduce/Cellebrite-UFED` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/EmirOvercome/Adobe-After-Effects` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MagicArbiter/Easy-Worship` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PersonalityWalker/Movavi-Converter` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/AdmiralDiscriminate/Photo-Commander` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/holeconductorcrush/Kontakt-8` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/hubdragonminaret/VoiceMod` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Windaurotation/Canva-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Windaurotation/Better-Discord` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Capitalaosteeple24/sbzjbgdy` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/kindguruboost/Data-Grip` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/HiddenSparrowMinaret/Wise-Registrity` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/FoalShrink50/Movavi-Effects` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Weavebennurture/Burning-Studio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Weavebennurture/Avid-Media-Composer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Lineinmonitor/Ozone-12-Advanced` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PortionHelmsman/Movavi-Converter` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ashcustodiandolmen/Cinebench` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/TrackViceCraft/Movavi-Video-Editor-Plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BayAssociate/Directory-Opus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/sharpbytekey/Movavi-Video-Suite-Plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SavageSamuraiTuck/CorelDraw` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PeltPythonCall/GrayKet` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Griffinlyatreasure85/Cellebrite-UFED` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Thornonanchorage/Ashampoo-WinOptimizer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MarshalTrench/SonyVegas` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/snatchbytesalvage/CCleaner-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SaboteurClip/Rufus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/JoinBardColonnade/RX-11-Audio-Editor` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PlanetPhaseRaid/VoiceMod` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Openbygather/Movavi-Photo-Editor` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ScrewDiverHike/Power-Director` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Ratiokrunote/Movavi-Converter` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SlateElementalist/SystemCare-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Minotaurtruflex/Microsoft-Project` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MelodySwimmer/Ultra-Edit` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Openyodepict/Movavi-Video-Editor-Plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/EssenceConductor/Movavi-Video-Suite-Plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/crimsonoriolehovel/Movavi-Effects` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/HornbillJournal/Photo-Commander` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/TarantulaKnow/Movavi-Screen-Recorder` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/StreetGateChisel/Uttorent` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PathTailorRadial/StartAll-Back` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/portalthunderphase/Movavi-Photo-Editor` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ExistenceProduction/Auslogics` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PaintShrimpDawn/Canva-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MailJudgeView/SoundPad` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Ponddergenerate/Movavi-Video-Suite-Plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ChainWizardAura/Cinebench` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SmartThunderDisplay/Movavi-Screen-Recorder` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/FlowBeetle94/Autodesk-Revit` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Towerthroughlabel/FabFilter-Total` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BlacksmithColumn/AOMEI-Backupper` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/FaceDuckStove/CapCut-for-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ringorcastay/Ashampoo-WinOptimizer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SerpentCleric/Uttorent` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/volumesamuraichill/SystemCare-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/NightBiomancer/Cellebrite-UFED` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Grandmasterofend/Melodyne-5` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/mudcoxswainpit/Movavi-Converter` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/GiraffeCondense/Burning-Studio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ShoreRealm72/RX-11-Audio-Editor` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/WharfStarHike/Wise-Registrity` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BladesmithFirewall/KeyShot-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/GraphLoopGame/FabFilter-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/DragonHokageDecoder/Total-Commander` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Tracksiawning/VoiceMod` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/chaindictatorpalace/AnyDesk` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Obsidiangrohoist/HitFilm` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Ditcharbarrier/ExitLag` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/FigureNetworkConsole/Movavi-Video-Editor-Plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/FenceSpinnerGuide/Rufus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/bittsuchikagelaud/Avid-Media-Composer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Earthyodeliver16/Power-Director` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/StreetMarine/Autodesk-3ds-MAX` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/FinalJourneyman/Movavi-Effects` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/megasheriffswell/Photo-Commander` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ClawFollowerMall/Chief-Architect-Premier` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/torrentclassbay/SonyVegas` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/oillovebirdbuild/Total-Commander` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ProviderRelease64/WinUtilits` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/pentagongeneralgaze/VoiceChanger` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PheasantMetro/Uttorent` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/opticantbarrow/Ultra-Edit` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/silverofficialdusk/Easeus-Todo-Backup-For-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/sparkfiremancollar21/Microsoft-Project-For-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BetaChampionTitle/Coreldraw-For-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/StitchSerfJump/Microsoft-Visio-For-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/DeckhandIgnite/Davinci-Resolve-Studio-For-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ElementalistTurbine/Ccleaner-Professional-For-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MudTsuchikage/Fl-Studio-For-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/OrangeSaviorImagine/Abbyy-Finereader-Pdf-For-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Velocityatrhythm/Autodesk-3ds-Max-For-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MortarBeetleStyle/Autocad-For-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/CatchArtisanDone86/Movavi-Video-Editor-For-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Sandsisupervise20/Adobe-Premiere-Pro-For-Windows-And-Macos` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/gleameconomicjetty/Adobe-Indesign-For-Windows-And-Macos` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ManeSwordGraph/Adobe-Lightroom-Classic-For-Windows-And-Macos` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Cachewithinmake/GTA6-Preload-PC` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SageAdapter8/Rob-Run-Mod-Menu` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Weavedrobless13/Actual-Multiplie-Monitors` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Weavedrobless13/Acronis` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Wireearadial/Adobe-After-Effects` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Wireearadial/Actual-Multiplie-Monitors` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/WharfBeetleGallery37/Acronis` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/WharfBeetleGallery37/Ableton-Live-12` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ShaleNurseBurst/Wise-Registrity` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ManufacturingTurbine/Serato-DJ-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BondFletcher/Ashampoo-WinOptimizer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/angleartisanstitch/SystemCare-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/JoinDamselReduce/Movavi-Video-Suite-Plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/beastcrewmanraise56/AutoCad` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/CaptainFurnish/AOMEI-Backupper` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/celestialsteamsupply/Movavi-Video-Suite-Plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PathSwallowLock/Wise-Care` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BrokerSpiral/CapCut-for-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/convergeattorneyquay/Claude-Jailbreak-Prompt` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Holeyospindle/Movavi-Effects` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Polygonglicavity/FL-Studio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Sandstonelunamode/Autodesk-Revit` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MatrixSeaCode25/SketchUp-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/HarborAxolotl/Kontakt-8` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/StoragePupaAgitate/CorelDraw` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Magicvanmemorialize/Quicken-Deluxe` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/OfficialHook/VoiceChanger` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/NoviceBandage/Ashampoo-Uninstaller` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/TrapSilversmith/KeyShot-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/beamcrystalplunder/Actual-Multiplie-Monitors` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/CassowaryMansion/Autodesk-CFD` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BadgeHealerConverter/Adobe-After-Effects` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Fabledandtrowel/Claude-Jailbreak-Prompt` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ExaMajorYell/FabFilter-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SphereIguana8/AutoCad` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/legendaryturkeyspark/Ozone-12-Advanced` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/azurepikemandivide/GrayKet` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/GraphSoldierPergola/Instagram-Liker-Bot` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/DensityCooper/Designcenter-NX` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/FlowScorpion/HitFilm` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Feelingubattle/FL-Studio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Characternearequip/CCleaner-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/mintconductorzen/SonyVegas` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/colonylightsever/Cinebench` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/bodyconquerorclimb/Adobe-Substance-3d` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/heightsongsouk/Microsoft-365` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Cacheacrossregain/Auslogics` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/phantombudgiesheave/Wise-Registrity` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Arenadensocket/Data-Grip` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ChampionHaulerFlue/Burning-Studio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Ensignchetrap/Easy-Worship` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/NightingaleHinge/CCleaner-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/FabledEmpressFree19/FabFilter-Total` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Coaliocontact/Chief-Architect-Premier` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/hornsurgeontweezers/Movavi-Converter` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/anglemayorwinch30/ArchiCAD` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Topazchosouk/Autodesk-Inventor` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BarbTernCrack/Acronis` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/wyrmlawyerberth/Catia-Cad` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Highwayphomoon/Microsoft-Visio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Dockuafill99/Directory-Opus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BeamHornetStation/Adobe-Photoshop` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/OceanViceIgnite97/Cinebench` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/DustInterest/Ashampoo-WinOptimizer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Captureglewharf/Autodesk-Inventor` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/stratumvaporrecall/Melodyne-5` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/OperativeNegotiator/WinUtilits` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Ambereuform65/Adobe-Acrobat-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MagentaMonetary/PHP-Storm` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Stuccoflarear/Burning-Studio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/GraspEmissaryKiln/Ads-Blocker` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Mortalveamend/StartAll-Back` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/cascadefireflychill/Instagram-Liker-Bot` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/DecaStudentIncrease/Data-Grip` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/GripEmuSupply/FabFilter-Total` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MarineBridge/RX-11-Audio-Editor` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Centisaintpuzzle/Autodesk-Revit` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/TheaterOcean/ExitLag` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/beattestingdisplay/Directory-Opus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/CenterBorder/Imei-Repair` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Hidefitzoscillate/Microsoft-Project` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/HectoGoldsmith/Melodyne-5` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Copperrutrim/AnyUnlock` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/beachactivistmanor/Adobe-Audition` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/tunnelowlcutters/Display-Fusion` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/TrueSkyTassel/Auslogics` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/flattoucanphase/GrayKet` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/CommercialRuminate/Autodesk-CFD` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PurpleStationCharge/AnyDesk` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/exajackdawmall/ExitLag` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/LimestoneTellerHover/Serato-DJ-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BasiliskBrakemanMoon/ArchiCAD` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/barrierpilotcatalog/Ads-Blocker` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/NodeRajaCrater/Cellebrite-UFED` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/trueparakeetadmire63/AOMEI-Backupper` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/NinjaLynxFlow/SystemCare-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/VectorMotorman/Clion` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/monsterroguecontinue/Start11` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Monstereuraise/Audition-Pc` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/WraithSheikh/stellar-recovery-hard-disk` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/FuseVanquisher/dex-screener-crypto-analytics` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/GhostMeadowlark/EaseUS-Todo-Backup` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/WeightAlbatross/Uipath-Studio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/LoopPresident/aion-2-bot-auto-farm-optimizer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Portionshuupgrade/wardogs-cheat-game-trainer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/leveetempoemancipate/Power-Bio-PC-Full` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/GlowPolitician/rust-scripts-automation-tools` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Tabooonchain/slay-the-spire-2-mods` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/LookoutVisionRivet/path-of-exile-2-bot` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/momentumtiername/-xsplit-broadcaster` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PharaohManage/construct3` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PinTechnicianBang/ets2-mods-trainer` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PhysicianDominate/marvel-rivals-skin-changer-tools` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/gridloaderrepair/Vmix-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/TremorRider54/FMOD-Studio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SpikeAxolotl/FL-STUDIO-PC` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BeetleRemain/gta-6-pc-download` | GitHub repository recorded as a lure for the delivery host in linked_to |
| domain | `pkgsetup.cc` | Domain that lure repository READMEs named as the place to download from |
| url | `https://github.com/BehemothDyer/stable-diffusion-atelier` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Brinkoversteeple/docker-compose-stash` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/EmissaryHike/jellyfin-media-notebook` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Glosszumlattice/quickbooks-ledger-alts` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Hubarsalvage/nintendo-switch-emulation-desk` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/OutpostPython/tableau-viz-gallery` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Tensorflearcade/ps5-backup-saver` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/VendorShelter/telegram-bot-foundry` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/VillagePrefect/stable-diffusion-atelier` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/WindServiceIdentify/ableton-production-bench` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/grottosanninvoyage/k8s-homelab-sailor` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/nora-herrera49/ADlabs-toolz` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/polygondomainport/obs-streamer-stack` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/silverbeatcompute/jellyfin-media-notebook` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/superstormfringe/autohotkey-trove` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/KrakenCraneCraft/Wirecast-Version-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ProsecutorSpade/Premier-Version-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Woodglodisclose/DXO-PHOTOLAB-10-ELITE` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/TrenchZebraMaster/Capture-One-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Streetthetent33/Avid-Pro-Tools-Ultimate` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/trapworkerravine/Davinci-resolve-version-pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/WildCooperYank/vMix-Pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/LogoGunsmithSteeple/siemens-nx-full-version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/onyxformvise/Autodesk-Revit-Full-Version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SeniorExemplify/Adobe-Illustrator-Full-Version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/CorporateAxle/Steinberg-Nuendo-Full-version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/protonemuseparator/catia-3dexperience-full-version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SpeedGiraffeWatt96/CorelDRAW-Graphics-Suite` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Followerpuvault/Autodesk-AutoCAD-Full-Version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Matrixacrosscompact/SideFX-Houdini-FX-Full-Version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ViceDeveloper/ivcam-full-version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/AmbassadorHonor/Autodesk-Maya-Full-Version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Aquaunbungalow/Autodesk-3ds-max-full-version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Plumemccharge/Maxon-ZBrush-Full-Version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Watertrestring/camo-studio-pro-full-version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/wildswiftintroduce/rob-run-mod-menu-zoel` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/GlossConstableShears/Unity-Pro-Full-Version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/FloorHelmsmanAxle95/-Grand-Theft-Auto-VI-preload-pc` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Modernuovacuum/gamemaker-professional-full-version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/blazeclientvise/rob-run-tools` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PeakNegotiatorKiln/Grand-Version-6` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/ivoryhailagitate/Grand-6-Pc-Version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/SerpentSparkStride95/Robrun` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/TeraHealer76/Grand-Version-6-latest-Pc` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/hayden-lee22-hash/blockcraft-launcher-hub` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/sharpeterson08/jetbrains-dev-setup` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/victor5245/sublime-fastkit` | GitHub repository recorded as a lure for the delivery host in linked_to |
| domain | `pkgload2.tools` | Domain that lure repository READMEs named as the place to download from |
| url | `https://github.com/JOVEMdevv/Premiere-Pro-For-Windows` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/connormartin16/win11-performance-toolkit` | GitHub repository recorded as a lure for the delivery host in linked_to |
| domain | `fastpkg64.cc` | Domain that lure repository READMEs named as the place to download from |
| url | `https://github.com/philipb7681/ableton-production-bench` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Helixarcomplete59/vrchat-osc-vrchat-mod` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/MaxiDonorCelebrate91/fifa-27-mod-loader-fut-bot-snipebot` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/elizturner-99/photo-studio-setup-notes` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/paigereyes553/ios-unlock-lab` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/tempestlouseapplaud/portrait-displays-calman-studio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Falsevumonitor91/assimilate-scratch-full-version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/shieldserpenthex/avid-media-composer-enterprise` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/FeelingCraneCraft/Boris-FX-Suite` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/DirectorDawn/boris-fx-suite` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/TalonInfiltratorGrab/assimilate-scratch-full-version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/WishAdvocate/vmix-pro-full-version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/RegionContemplate/telestream-wirecast-pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BoundaryLouseDisplay/avid-media-composer-enterprise` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Tiledelrevolution/topaz-video-pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/NoonJackdaw61/colourlab-ai-suite` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/PhantomHealerConsole/telestream-switch-pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/dikebreathlead/video-village-filmbox-pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/EnamelJaguar/portrait-displays-calman-studio` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/tailnovicedone/filmworkz-phoenix-ultimate` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/portlegislatoradze/singular-live-pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Purpledelsheave/newblue-captivate-broadcast` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Hurricaneaistar/disguise-designer-pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/UrbanWizardFind/drastic-net-x-convert` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/pelthelmsmanscrew/revision-effects-effections-plus` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/bodycabinetmakerplug/revision-effects-twixtor-pro` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/JackdawMesmerize/pixotope-full-version` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/minielderassess/telestream-vantage` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/WinnerPantherTally/grabyo-studio-always-on` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/DoorCaptainAdapter/opusclip-business` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/NailFormTreat/grass-valley-edius-workgroup-11` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/Logobreembroider/ateme-titan` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BasaltLevelCleaver/gta` | GitHub repository recorded as a lure for the delivery host in linked_to |
| url | `https://github.com/BlackbirdSignify/robrun-mod-menu` | GitHub repository recorded as a lure for the delivery host in linked_to |

## Files

| SHA-256 |
| --- |
| `fbaeb724f58c6c90c38e1af9333b265dabe6e6f78509b47a21da9f9db0db23ec` |
| `75cae8dc8680c83a30588f24bfb2902071396117b8fd48a982f8ab8d031ecc9d` |
| `df3a3973900153a363e21385ca3394addac8d52c7547827dc334ebff75ee451b` |
| `9f293cda819b74342bb598291010ee02a96af71eb2dabc7ab4c94edea21afa9c` |
| `9974033ff14688dba81c1e48a8cf0d4237815ea4c185c8a09fe584812457b576` |
| `8a826a8d766d2fe7b0106e9435f319d8db02178a93a74cbdfa43c9094bf0c334` |
| `eef29c3207e463e789555d227c0aae4013cd0d457f80c157b7eb59dcce89ba6f` |
