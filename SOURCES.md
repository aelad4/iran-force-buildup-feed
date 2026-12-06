# Sources

The daily run reads this list at the start of every run, covers every active source, and updates it: new sources that work are added with the date and what they are good for; sources that stop working are marked inactive with the date. See "Growing the source list" in `ANALYST_PROMPT.md`.

Fetch Telegram with `python3 tg_fetch.py [--days N] HANDLE ...`.

## Telegram: Iranian military and IRGC (read in full; Persian)
| Handle | What it is | Status |
|---|---|---|
| sepah | Sepah News, IRGC official news | active |
| defapress_ir | Defa Press, armed forces outlet | active |
| seghal_aja | Artesh (army) public relations | active |
| AeroSpaceTalk | Iranian aerospace/defence talk | active, low volume |
| Iranian_Militarism | Iranian military-enthusiast channel (mostly foreign militaries; Iran items useful) | active |
| jangaavaran1390 | Iranian military-enthusiast channel (mostly foreign militaries) | active |
| BisimchiMedia | Pro-regime military/IRGC-aligned channel | active |
| aja_media | Artesh media (official Artesh videos and statements; overlaps seghal_aja) | stale: last post 2026-11-12 (checked 2026-12-06); keep checking |
| IRANDEZH_ONLINE | Iranian defence-analysis channel (daily explainers on IRGC missiles, cruise missiles, exports, Mi-28 munitions); cited by jangaavaran1390 | active, added 2026-12-02 |
| defence_news | Iranian military-news channel (Hormuz strike imagery, foreign-military explainers); cited by jangaavaran1390 | active, added 2026-12-06 |

## Telegram: Iranian state and semi-official media (keyword filter; Persian)
| Handle | What it is | Status |
|---|---|---|
| farsna | Fars (IRGC-affiliated) | active |
| FarsNewsInt | Fars international desk | active, added 2026-11-28 |
| iribnews | IRIB state broadcaster | active |
| mehrnews | Mehr news agency | active, added 2026-11-28 |
| irna_1313 | IRNA official agency | active, added 2026-11-28 |
| Nournews_ir | Nour News (close to the Supreme National Security Council) | active, added 2026-11-28 |
| Kayhan_online | Kayhan daily | active, added 2026-11-28 |
| PressTV | Press TV (English) | active, added 2026-11-28 |
| JahanTasnim | Tasnim world desk (main `Tasnimnews` has no public preview) | active |
| Tasnimnews_hebrew | Tasnim in Hebrew | active |
| Tasnimnovosti | Tasnim in Russian | active |

## Telegram: opposition and foreign Persian-language media (keyword filter)
| Handle | What it is | Status |
|---|---|---|
| IranintlTV | Iran International | active |
| bbcpersian | BBC Persian | active, added 2026-11-28 |
| radiofarda | Radio Farda (RFE/RL) | active, added 2026-11-28 |
| VahidOnline | Persian news aggregator | active |
| VahidOOnLine | Vahid Online main channel (VahidOnline relays it); citizen reports of launches and air-defence activity | active, added 2026-12-02 |
| hadshotiran | Hebrew-language Iran news | active |
| Indypersian | Independent Persian (VahidOOnLine relays it as "Indypersian"); Persian summaries of NYT/WSJ/Ynet reporting on Iran's military | active, added 2026-12-03 |

## Telegram: OSINT and international (keyword filter; transfers to/from Iran, imagery, launches)
| Handle | What it is | Status |
|---|---|---|
| OSINTWarfare | OSINT aggregator, good on Iranian weapons displays and launches | active, added 2026-11-28 |
| CIG_telegram | Conflict monitoring aggregator (Middle East focus) | active, added 2026-11-28 |
| clashreport | Clash Report, wire-style aggregator (relays FT, WSJ, Reuters) | active, added 2026-11-28 |
| BellumActaNews | Conflict aggregator (relays TheWarReporter) | active, added 2026-11-28 |
| OSINTdefender | OSINT aggregator | active, added 2026-11-28 |
| intelslava | Pro-Russian aggregator; check claims | active, added 2026-11-28 |
| Middle_East_Spectator | Middle East aggregator | active, added 2026-11-28 |
| warmonitors | Aggregator | active, added 2026-11-28, low signal |
| rybar | Russian milblogger (Russia-Iran angle) | active, added 2026-11-28 |
| rian_ru | RIA Novosti (Russian state) | active, added 2026-11-28 |
| tass_agency | TASS (Russian state) | active, added 2026-11-28 |
| kyivindependent_official | Kyiv Independent (Ukraine; Iran-Russia transfers) | active, added 2026-11-28 |
| militarysummary | Military Summary | active, added 2026-11-28, low signal |
| tankertrackers | TankerTrackers (Iranian shipping) | active but last post 2026-11-19, added 2026-11-28 |
| GeoPWatch | Geopolitics aggregator with "exclusive" source claims (e.g. the F-16 loss at Hormuz); low confidence, check claims | active, added 2026-12-05 |
| TheWarReporter | Wire-style conflict aggregator (relays Israeli and US media on Iran; BellumActaNews relays it) | active, added 2026-12-05 |

## Telegram: Quds Force and Axis of Resistance (keyword filter; Arabic, English, Hebrew)
Read for the Quds Force / Axis track (see `ANALYST_PROMPT.md`). Partner and pro-Axis channels are propaganda: treat their claims as claims; the IDF channel is the other side's claims.
| Handle | What it is | Status |
|---|---|---|
| almanarnews | Al-Manar (Hezbollah), Arabic | active, added 2026-12-06 |
| C_Military1 | Lebanese pro-Hezbollah military/political channel, Arabic; mixed signal | active, added 2026-12-06 |
| army21ye | Houthi armed forces (Yahya Saree statements: weapons used, strike claims), Arabic | active, added 2026-12-06 |
| AnsarAllahMC | Ansar Allah media centre, Arabic | active, added 2026-12-06 |
| TheCradleMedia | The Cradle, pro-Axis English outlet (Iraq, Lebanon, Yemen) | active, added 2026-12-06 |
| idfofficial | IDF official (English): strikes on Hezbollah/Iranian networks, interdicted shipments, eliminations | active, added 2026-12-06 |
| alnujaba | Nujaba (Iraqi militia) Persian-language channel: Axis framing, Iraq/Gaza/Lebanon | active, added 2026-12-06 |
| alkhanadeq | Al-Khanadeq (Hezbollah-affiliated analysis site), Arabic; Axis commentary, Houthi statements | active, added 2026-12-06 |
| ElamHarbi | Iraqi "resistance" military media, Arabic; daily monitoring of US/coalition flights over Iraq | active, added 2026-12-06 |

## Telegram: no public preview or dead (do not retry every run)
Tasnimnews, Partizan_ir, isna_news, Javan_online, Defapress (use defapress_ir), militarnyi, Abu_Ali_Express, sabereenpaltelegram, kurdistan24, alalam_arabia, Intel_Sky, ShipTracker_ru, BeamTracker (no messages; BeamTracker checked 2026-12-02); manoto_news, mashreghnews, IranObserver0, IranWireFarsi, IranMilitaryNews, AuroraIntel, iranintl_en (stale; iranintl_en last post 2023, checked 2026-11-30); AkhbarTelFori (only an invite link, checked 2026-11-30); almayadeen and DDGeopolitics (preview works but no Iran-military value); alahednews, almasirahbreaking, moqavemat_ir, Akhbar_Moqavemat, mehwar_almuqawama, HezbollahWatch, IntelRepublic, yemenmilitary, IraqiMilitia (no preview or no such channel, checked 2026-12-06); sabreenS1 (no military posts, last 2026-11-30) and Tura313 (stale since 2026-10-01), checked 2026-12-06. Also checked 2026-12-06, no preview or stale: sabreennews, Sabereen_News (stale 2025), kataibhezbollah (stale 2024), KataibHezbollah1, nujaba_media, Tasnimarabic (last post 2026-11-21), tasnimnewsar, alalamnews, AlAhedNews, alahed_news, mayadeen_tv, almayadeennews, IraqiResistance1, mukawama_iraq, hashd_alshaabi, pmf_iq, ShehabAgency, yemen_saba, sabanews, alkhandaq, IrakResistance, Hezbollah_official (stale 2022), FatemiyounMedia; qudsn works but is Gaza news with little military value.

## Websites reachable from this environment
| Host | What it is |
|---|---|
| criticalthreats.org | CTP-ISW daily Iran Update (`/analysis/iran-update-<month>-<day>-<year>`) |
| iranintl.com | Iran International (English `/en/` and Persian article IDs) |
| navalnews.com | Naval News |
| news.usni.org | USNI News (homepage 200; `/category/...` pages return 403 from the site, checked 2026-12-03) |
| cna.org | CNA |
| missilethreat.csis.org | CSIS Missile Threat |

## Websites blocked by this environment's network policy (checked 2026-11-28)
Proxy answers "CONNECT tunnel failed, response 403". Do not retry or route around; reach their content when an allowed source quotes them.
hisutton.com, twz.com, reuters.com, apnews.com, defensenews.com, breakingdefense.com, al-monitor.com, amwaj.media, longwarjournal.org, fdd.org, washingtoninstitute.org, timesofisrael.com, jpost.com, ynetnews.com, middleeasteye.net, aljazeera.com, theguardian.com, bbc.com, radiofarda.com, rferl.org, kyivindependent.com, mil.in.ua, militarnyi.com, oryxspioenkop.com, nknews.org, 38north.org, armyrecognition.com, militaryleak.com, janes.com, wsj.com, ft.com, bloomberg.com, economist.com, atlanticcouncil.org, csis.org (main site), globalsecurity.org, defense-update.com, israeldefense.co.il, maariv.co.il, inss.org.il, armscontrolwonk.com, news.google.com, clashreport.com (checked 2026-12-02), nournews.ir, independentpersian.com, intellinews.com (checked 2026-12-04), lloydslist.com (checked 2026-12-05), thecradle.co, english.almanar.com.lb, almasirah.net, english.aawsat.com, memri.org, jcpa.org, jns.org, idf.il, i24news.tv, iranwire.com, alhurra.com, newarab.com, defensepost.com, militarytimes.com (checked 2026-12-06). iiss.org and iranwatch.org return 403 from the site itself. understandingwar.org is unreachable (CTP's mirror on criticalthreats.org works).
State-media websites (tasnimnews, farsnews, mehrnews, defapress, kayhan, mashregh) refuse connections: use their Telegram channels.
