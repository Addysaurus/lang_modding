# Changelog

In this document you will find the changelog for this mod documenting every change made in every version. This changelog was started with version 1.08.58, but will be retroactively updated for older versions of the mod, starting with version 1.06.04 since 1.06.03 is the first version to be committed to GitHub and thus differences can only be documented from 1.06.04.

In the case of a weapon name changing, that change will not be listed in the modifications section. Instead, it will be listed in the weapons section with a note saying the modification name was changed accordingly, unless there is a reason for the modification's name to be different, in which case a seperate entry will exist in the modifications section.

In the case of a weapon being renamed in the same patch that its weight or caliber and weapon type tags are added, the list of tag changes will use the renamed version of the weapon.

Some terminology for this changelog:
- Short name: The name that appears for the vehicle card in the tech tree and lineup.
- Statcad name/long name: The name that appears on the statcard or as the longer version of a weapon's name.
- Mid distance name: The name that appears at medium distances from a vehicle.
- Long distance name: The name that appears at long distances from a vehicle.
- Caliber/mass tag: Yellow colored text in front of a weapon's long name denoting its caliber or mass, depending on what is appropriate for the weapon type.
- Type tag: Orange colored text at the end of a weapon's long name denoting the type of weapon in abbreviations.
- Report: A bug report for the mod on the GitHub that is responsible for the listed change.
- Reported: A bug report for the mod that is responsible for the listed change, but is not on the GitHub and was reported through means such as a DM.

All dates are listed in DD-MM-YYYY format.

## 1.20.01 - UNRELEASED
- Updated for the "Spectre 35" major update and the "Dragon Tank" event.

### Vehicles:
- All American **F/A-18**s have been adjusted to **FA-18** to match the mission design series (MDS) in accordance with AF 16-401 and DoD 4120.15-L. Yes this is absolutely gross, but this is technically official, manuals just follow a different standard. We have introduced a new package to return the F/A-18 names for those who want them.
- Added the missing pennant number to **Le Hardi**.
- Added the missing YuRom project name to the **J-22M1A**.
- Corrected the **MiG-29KR** to the **MiG-29K**.
- Corrected the **MiG-35S** to the **MiG-35**.
- Specified more ahistorical modifications for vehicles.
- Updated the class name of **Lyokh'k'ij** to also be **Lyokh'k'ij** instead of **V'ifor**.
- Updated the manufacturer name of the **VBCI MK2 (MCT30)**
- Updated the manufacturer and modifications of the **Typhoon F.G.R. Mk. 4 (ZK355)** to specify that BAE Systems MAI in Wharton modified it.
- Another round of a lot of manufacturer updates.
- Corrected the spacing of the manufacturers of the **DB-LK**'s and **Ar-2**'s manufacturers to not go over the edge.
- Adjusted the **61TK (C) (13 Sen-3)** to use the Japanese comma in the Japanese package.
- Updated the formatting of the **B-52H-140-BW (1979)**'s statcard modification formatting.
- **P113H 380 (NASAMS 3)** → **P113 H 380 (NASAMS MML)**.

### Infantry:
- Updated for the last infantry test (this is insanely late by over a month, but I did it, it adds a bunch of new guns anyway).
- Reworked the formats of a bunch of earlier Russian guns to align with an older format used during their service.

### Weaponry:
- **KOŠAVA 3 TM** → **Košava 3 TM**.
- Updated the transliteration of the **Yāsir** rocket to **Yāser**.
- Updated the transliteration of the Russian **2A46** series guns.
- Updated the transliteration of the Russian **UMPK** bombs.
- Corrected the K/AKK5C accidentally being in Mandarin in the base mod.

### Engines:
- Updated the **DB 605 AM** engine.

### UI:
- Corrected the incorrect display of Indonesia as Venezuela ([report](https://github.com/Addysaurus/lang_modding/issues/198)).

## 1.20.00 - 19-11-2026

### Vehicles:
- Updated for the "Eagle's Shadow" major update and the "Dreams Come True: Mistel 2", "The Great War", and "Coastal Defender" events.
- Implemented the Italian ground tree rework. This reworks every ground vehicle in the Italian tech tree, both Italian and those from other nations.
- Reworked the WWI planes (**D.VII** and **S. XIII**).
- Updated a bunch more manufacturers.
- Finally changed "Âk" back to "Yak". This is not a full implementation of our new Russian transliteration system, but just to finally get rid of "Âk" which was disgusting.
- Removed hyphens from US ship pennant numbers and periods from initials in vessel names to align with SECNAVINST 5030.8. Thank you gszabi99 for sending me down this rabbit hole, and damn you for cursing me with this knowledge I did not want. If you have a problem with this change (like I do), blame gszabi (like I do).
- Revised all roundels in the Hebrew package to be right-to-left.
- Reworked the Panhard **E.B.R.**.
- Reworked the **Garford**.
- Reworked the Spanish **HA-28 Tigre**.
- Corrected the Taiwanese **F-16V-72** to the **F-16V-20**. Block 72 vehicles have different engines and this vehicle is an upgraded one.
- Revised the **MiG-21PFM** (no particular reason, the name "MiG-21PFM (94)" was just annoying me so I fixed it).
- Corrected some missing US naval folders.
- Corrected the **Badger SV** to the **Badger FSV** to reflect the extra ammunition in the rear transport compartment where the troop complement would go.
- Corrected the spelling of **USS Allen M Sumner (DD 692)** (it was accidentally spelled as Allan).
- Updated the spacing of the Dutch Leopards ([report](https://github.com/Addysaurus/lang_modding/issues/194)).

### Weaponry:
- Colored caliber, mass, and type tags have unfortunately been removed. I do not like this, no one does, but Gaijin broke their display in even more places to the point where it has become untenable to keep them. We have a backup of all the colored versions so if Gaijin does ever add working color tags back, we can add them back. Most guns and bombs still have mass and caliber listed in their actual names because that's how countries name things.
- Revised the **130-1 Xíng**'s statcard name.
- Expanded the **A-91**'s statcard name.
- Changed the **AIM-4** Super Falcons to just the Falcon.
- **5"/54, HE-CVT, Mk 68** → **HE-CVT, Mk 68**.
- **AIM-23B** → **AIM-F90**.
- Updated the **Guiraud 100 kg** depth charge to match the format of the new 200 kg one.
- Updated **USS M-92-2**'s flamethrower to be the **Flame Thrower, Mechanized, Main Armament, M10-8**.
- Corrected some spacing errors in Chinese transliteration spacing.
- Corrected the broken display of the **ASM-1** and **ASM-2** missiles in the Japanese package.

### UI:
- Added a bunch of missing countries to the Original Country Names Package and Full Original Country Names Package ([report](https://github.com/Addysaurus/lang_modding/issues/191)).
- Updated the spelling of the Russian Empire to use the pre-reform spelling "Россійская имперія" in the Full Original Country Names package ([report](https://github.com/Addysaurus/lang_modding/issues/193)).

### Miscellaneous:
- Added a bunch of new loading tips. Many of these were suggested by RDXRooster63 ([report](https://github.com/Addysaurus/lang_modding/issues/192)).
- Reworked the Abrams Reactive Armor Tiles.
- Updated the transliteration of Ukrainian ERA tiles.

## 1.19.02 - 22-10-2026

### Vehicles:

- #### Changes:

    - Updated for the "Steel Fury" Battle Pass season and the new Twitch Drop and Thunder League vehicles.
    - Implemented the Swedish ground tree rework. This reworks every Swedish, Finnish, Danish, and Norwegian ground vehicle in the entire game.
    - Reworked Canadian ground vehicles and implemented a new Québécois French package for Canadian vehicles that uses their Québécois French designations.
    - Several more formatting corrections for multiline statcards.
    - Added a new multiline statcard color for ahistorical modifications. A bunch of vehicles have had ahistorical modifications specified in their statcards.
    - Added the new killstreak helicopters.
    - Revised the **AH-64E**s.
    - Revised the **H-34**s.
    - Revised the **Mi-4AV**.
    - Reworked all the **Jagdpanther**s.
    - Reworked the **BT-7M** and **BT-7A**.
    - Reworked all the **Vautour**s (no reason, just felt like it).
    - Reworked the **Narval**.
    - Reworked the **SpPz Luchs**.
    - Reworked all the **M10**s and **M36**s.
    - Specified the modification for the **NF-5A**.
    - Large pass on Russian manufacturers of Chinese vehicles.
    - Corrected the designation of the **Hornet**s.
    - Updated the name of the Italian **PzH 2000**.
    - Updated a bunch of Sherman manufacturers.
    - Updated a bunch of other manufacturers to be more accurate to their legal registrations.
    - Updated a bunch of vehicle's manufacturers and manufacturer names to be accurate to who built them, rather than designed them (and also just corrected some of their dates). We are slowly moving the mod over to a new, unified manufacturer standard where we only list who built them, unless the designer of that variant also has an internal designation for it.
    - Moved all Soviet/Russian manufacturers of Hungarian vehicles over to the new Russian transliteration system.
    - Reworked the Canadair **Sabre**s.
    - **R2Y2-G** → **R2Y2-J**.
    - **G 91 (pre-serie)** → **G 91 (preserie)**.
    - Reworked the **F-15J**s (I hate working on the **F-15J** more than you could ever know, hopefully this is the end of it).
    - Revised the **A.M.X. 50t Surbaissé**.
    - Changed **2SZ1** and **ZSZU** to **2Sz1** and **ZSzU** respectively for Hungarian vehicles.
    - Corrected the French **Lancaster Mk. VII (WU)** (when I was removing the old file entries for the British rework, I deleted the French Lancaster from existence accidentally, it is fixed now).
    - Corrected the display of the **Ki 96 (3 Gō)** in the Japanese package.
    - Corrected the transliteration of the North Korean **F5** in the Mandarin packages.
    - Added the missing WZ index to the **PLZ83**.
    - Revised the **ZSD63 (PG87)**.
    - Reworked all the **Gepard**s.
    - Updated the unit name for the **Leopard 2A4 NL (OTCo)** to the **Leopard 2A4 NL (OTCRij)**.
    - Corrected the model numbers of the **N1K2-J**s.
    - Removed the Jia and Otsu variant designators from the Chinese and Japanese **Ki 43-III**s and updated their manufacturers.

### Weaponry:

- #### Changes:

    - **20 mm Polsten cannon** → **Gun, Machine, Polsten, 20 mm, Mk. I**.
    - **37 mm Psv.K/36 cannon** → **37 mm:n panssarivaunukanuuna mallia 1936**.
    - **Rifle, 106mm, M40A1** → **Cannone da 106 s.r. M40A1**.
    - Corrected the caliber tag color display for the **SU-100M**'s **M-63** cannon.
    - Updated the Taiwanese **T74**, **T74V**, **M32K1**, and **M256** guns.
    - Corrected the caliber tag of the **"Ki 109" Tōsai Hō** from 57 mm to 75 mm (thanks Gszabi99 for pointing this one out).
    - Reworked the **F-32** gun.

### Engines:

- #### Changes:

    - Corrected the nicknames of the **FWS10** engine family from "Tàixíng" to "Tàiháng".

### Sensors:

- #### Changes:

    - Corrected the **APK-9** to not be listed as an agricultural product lmfaooo. How this even happened is beyond me.

## 1.19.01 - 03-10-2026

### Vehicles:

- #### Changes:

    - Updated for the "Desert Predator" event.
    - Updated for the new infantry CBT 3.5 test.
    - Corrected the Australian Hornets to the **AF/A-18A** because that name sadly is real (thx AkizukiXen for sending me the manual cover).
    - Corrected the modification manufacturers for both **Hawk T. Mk. 1A**s.
    - Specified the Sidewinder modification for the Australian and Malaysian **Sabre Mk. 32**s.
    - Corrected the modification manufacturer and added the modification date to the **Tornado G.R. Mk. IV**.
    - Corrected several spelling errors and typos.
    - Corrected the missing multiline for the **Mustang Mk. Ia**.
    - Corrected the incorrect formatting for the **Falcon**.
    - Corrected the **Vickers Mk. 7/2** to the **Vickers Mk. 7**.
    - Changed the **Ob. 416** to the **SU-100M**.
    - Reworked the Panavia Tornados.
    - Reworked all the **G 91**s.
    - Corrected the F.V. number of the **Warrior** from F.V.520 to F.V.510.
    - Changed the manufacturer of the **Lorraine 40t** to Lorraine.
    - Changed the **Lorraine 155 Mle.50** to the **Automoteur de 155 Lorraine (n° 1)** (forgot to do this one in the French ground rework).
    - **Mirage III S C.70** → **Mirage III S (KAWEST 85)**.
    - Corrected the manufacturer designation of the **S 9 C**.
    - Corrected the manufacturer **Devonport Royal Dockyard** to be accurate to the time period.

## 1.19.00 - 21-09-2026

### Vehicles:

- #### Changes:

    - Updated for the "Sky Odyssey" major update and the "Guardian of the Baltic Sea" and "Space Program" events.
    - Implemented multiline statcards. This project has been in the works since March and every vehicle has now been moved over to a new statcard format spanning multiple lines. This will make statcards much more readable and consistent, with no more scrolling or stretching.
    - Implemented the UK tree rework. This is Odican's rework of every single British tree vehicle in the entire game. It has been in the works for nearly a year and has come out to be extremely high quality and one of the best things ever done for this mod.
    - Implemented the French ground rework. This reworks every single French ground vehicle in the entire game (enjoy your S.O.M.U.A. 50t smh my head).
    - Implemented the German naval rework. This reworks every single German naval vehicle in the coastal and bluewater fleet trees.
    - Added new Greek and Greek + Russian packages for the new Greek vehicles. Special thanks to Minna for helping with Greek research and correcting my mistakes since I don't speak Greek.
    - All Belgian vehicles have been reworked. The default mod language is Flemish, and a Walloon addon package has been added so you can choose between Walloon and Flemish for Belgian vehicles since both are equally official.
    - Minor manufacturer pass on earlier Chinese vehicles.
    - Added a giant amount of previous names to vehicles with the new multiline statcards, especially to pre-1988 Chinese ground vehicles.
    - Added a lot of project names to vehicles with the new multiline statcards.
    - Implemented just a huge amount of infantry stuff. It's too many changes to list them all, but nearly every gun has been done now.
    - Corrected the capitalization of all Italian naval vessels.
    - **I.Pz.Kpfw. 750 (e)** → **I.-Pz.Kpfw. 750 (e)**. Statcard name → **Vauxhall Motors | Infanterie-Panzerkampfwagen Mk IV | Infanterie-Panzerkampfwagen 750 (e)**.
    - **D.520** → **D.520-C1**. Statcard name → **Société nationale des constructions aéronautiques du Midi | D.520-C1**.
    - Corrected the Israeli nuke killstreak **F-16C-40L-CF** to an **F-16D-40-CF** and added it to the Hebrew package.
    - **Vautour II A / B** (folder) → **Vautour II B / A** because of the vehicle order.
    - Made the Chinese **SA 342 L** actually display its name correctly.
    - Removed "Akutan Zero" from the statcard name of the captured American **A6M2 (21 Gata)**.
    - Corrected Russian transliteration to remove accents from letters. This is not the introduction of our new WTR-02 Cyrillic transliteration system, that will come soon but not now, but this accent issue was annoying me so I fixed it.
    - **Me 210 V22 (D.B. 601 F)** → **Me 210 V22 (DB 601 F)**. Statcard name → **Messerschmitt / Kawasaki Kōkūki Kōgyō Akashi Kōjō | Me 210 V22 (DB 9-601 F)**.
        - Japanese package: Statcard name → **Messerschmitt / 川崎航空機工業明石工場 | Me 210 V22 (DB 9-601 F)**.
    - Moved all Soviet and Russian infantry guns over to our new Russian transliteration system WTR-02A.
    - **SUB-I-2 (MK 20 DM 6 A1)** → **SUB-I-2 (MK20 Rh202)**. Statcard name → **Mitsubishi Jū Kōgyō | SUB-I-2 (20 mm Automatic Cannon MK20 Rh202)**. The actual weapon for the vehicle uses the German military name because it uses the same file as the **Wiesel 1 A4 MK**, but the vehicle's name is using the gun's export name.
        - Japanese package: Statcard name → **三菱重工業 | SUB-I-2 (20 mm Automatic Cannon MK20 Rh202)**.
    - **Reconnaissance UAV** → **Mavic 2 Enterprise Dual**. Statcard name → **Shēnzhèn Shì Dà Jiāng Chuàngxīn Kējì Youxiàn Gōngsī Model L1DE | Mavic 2 Enterprise Dual**.
    - Added a roundel to the **Leopard 1 A5 BE**.
    - Corrected the manufacturer on the **Jì Mu Xī 10 Lún (M45C)** to **GMC Truck and Coach Division**.
    - Added manufacturers to all **M44**s.
    - Reworked all the **TAM**s.
    - **SK105-A2** (Germany / Argentina) → **VC SK 105**. Statcard name → **Steyr-Werke Typ 4KH-7FA1-JT1/105 | SK 105 A2 | Vehículo de Combate SK 105**.
    - **SK105-A2** (France / Austria) → **JaPzKA2**. Statcard name → **Steyr-Werke Typ 4KH-7FA1-JT1/105 | SK 105 A2 | Jagdpanzer Kürassier A2**.
    - **Me 210/Me 410** (folder) → **Me 210 A-1 / 410 A-1 / B-2**.
    - Reworked all the **SAMP/T**s.
    - Specified **Amagi** as the 1919 plan and not the final 1921 plan.
    - Added a manufacturer name to the **93 Shiki**.
    - Reworked the **Ho Ri**s for the 8000000000th time smh.
    - Reworked the statcard name of the **PLDvK vz. 53/59**.
    - Reworked all the **LVT**s.
    - **F6C (Oct, 1976)** → **F6C (Oct 1976)**.
    - Corrected destroyer **Tade** to be of the Momi-class in the English version of the mod only (Japanese package was already correct).
    - Adjusted the Mutsuki-class destroyers to be F-41E1 instead of F-41E3 in the Japanese package (the base mod was already correct).
    - Adjusted the Hatsuharu-class destroyers to be F-45 instead of F-50 in the Japanese package (Japanese package was already correct).
    - Added the missing EC destroyer **Yugumo** to the Japanese package.
    - Reworked the ZALA scout recon drones. They're still completely screwed up because the performance does not match the model, but they're less screwed up now.
    - Removed the US Army supply catalog from the statcard name of the Japanese **M36B2**.
    - Corrected the Hungarian **Tiger E (spät)**.
    - Removed "N.V." from Dutch manufacturers.
    - Added the modification date and factory to the **15 psv T 50** (tysm Wiggly_Armed_Man).
    - Added the Pakistani modification factory to the **F6C (Oct 1976)**.
    - Changed **Yūgure (DD-184)**'s manufacturer to Charlestown Navy Yard.
    - Corrected the **Ki 200** to the **J8M1**.
    - Removed "4 Gata" from the **A5M4**.
    - Corrected the statcard name of the **A7He1** to use Japanese numerals in the Japanese package.
    - Added the modification manufacturer to the **s.Kpfw. (Beute)**.
    - Corrected the statcard name of the **PzH 2000HU** to say 155 mm instead of 152 mm and the manufacturer to be KNDS Deutschland instead of just KNDS.
    - Changed the manufacturer "Consortium Iveco Oto Melara" to "Consorzio Iveco - Oto Melara".
    - Updated the refit manufacturer for **Commandant Dominé (F 742)**.
    - Added a model number to the **F-104J** and corrected the model numbers for the Chinese F-104s.
    - Corrected the manufacturer of the Israeli **AH-1S (MC) (CN)** in the Hebrew package.
    - Corrected the manufacturer of **USS Z-2**.
    - Fixed several typos.
    - Corrected the grammar and transliteration of the **Mi-35P**.
    - Added the missing refit year to **Yūgure (DD-184)** (it had the refit location but not the year).
    - Reworked the **Su-17**s.
    - Reworked the **B-57**s.
    - Updated the transliteration of the **9K37** vehicles.
    - Corrected all instances of the manufacturer Fore River Shipyard to the appropriate name for it for each vehicle based on the time period.
    - Reworked the **LCM(6)(F) "Zippo"** monitor.

### Weaponry:

- #### Changes:

    - Updated for the "Sky Odyssey" major update.
    - **Rheinmetall Rh202 | MK 20 DM 6 A1** → **Maschinenkanone 20 mm MK 20 DM 6 A1**.
    - **Gun, Q.F., 4.7-inch, Mk. IX** → **Ordnance, Q.F., 4.7-inch, Mk. IX**.
    - **Gun, Q.F., 5.25-inch, Mk. I** → **Ordnance, Q.F., 5.25-inch, Mk. I**.
    - **Gun, B.L., 14-inch, Mk. VII** → **Ordnance, B.L., 14-inch, Mk. VII**.
    - **16 inch/45 BL Mark I cannon** → **Ordnance, B.L., 16-inch, Mk. I**.
    - **16 inch/45 BL Mark I mod.2 cannon** → **Ordnance, B.L., 16-inch, Mk. I**.
    - **37 mm SA18 L/21 cannon** → **Canon de 37 mm semi-automatique modèle 1918**.
    - **Canon de 37 mm SA38 L/33** → **Canon de 37 mm semi-automatique modèle 1938**.
    - **40 mm Mle51 T1 cannon** → **Canon de 40 mm antiaérien modèle 1951 T1**.
    - **47 mm SA37 cannon** → **Canon de 47 mm semi-automatique modèle 1937**.
    - **Canon de 75mm SA 49** → **Canon de 75 mm semi-automatique modèle 1949**.
    - **Canon de 75mm SA 50 L/57** → **Canon de 75 mm semi-automatique modèle 1950**.
    - **Canon de 90mm SA 45** → **Canon de 90 mm semi-automatique modèle 1945**.
    - **Canon de 90mm SA 47** → **Canon de 90 mm semi-automatique modèle 1947**.
    - **105 mm FMk. 4 Modelo 1L cannon** → **Cañón Cal. 105 mm FMK 4 Modelo 1L**.
    - **105 mm PzK M57 cannon** → **10,5 cm Panzerkanone M 57**.
    - **SYLVER A50**: Statcard name → **Système de lancement vertical A50**.
        - Japanese package: **30 mm Ho-155 cannon** → **五式三十粍固定機銃**.
    - **Matériel de 75 mm modèle 1897** → **Canon da 75 mm modèle 1897**.
    - **75 mm Type 88 cannon** → **"Ki 109" Tōsai Hō**.
        - Japanese package: **75 mm Type 88 cannon** → **「キ109」搭載砲**.
    - Corrected the **ZiF-71** accidentally being in Russian.
    - Corrected the capitalization of French ammunition in the Full Ammunition Names package.
    - Reworked German torpedoes.

### Modifications:

- #### Changes:

    - Corrected the **AIM-9P-3** modification to **AIM-9P-1** in line with the weapon ([Report](https://github.com/Addysaurus/lang_modding/issues/177)).

### Engines:

- #### Changes:

    - **DXi 11 Euro 4** → **DXi 11 Euro 5**.

### Loading screens:

- #### Changes:

    - Updated for the "Guardian of the Baltic Sea" event.
    - Updated a bunch of loading screen names for the UK tree rework, French ground rework, and general vehicle names that were updated but had not had their loading screens updated.
    - Corrected the missing **FIAT 6616UB** profile header to **Fiat 6616BM (TC 20) (UB-16-57UMP)** like the loading screen.
    - **Steve Pisanos** (profile picture) → **Steven Nicholas Pisanos**. Also gave the profile picture a full history in its description.

### Miscellaneous:

- #### Changes:

    - Updated the Gaza bombing statistic loading tip to specify that it is not a war, it is a genocide.
    - Added a year to the Italian failed invasion of Ethiopia loading tip.

## 1.18.01 - 24-07-2026

### Vehicles:

- #### Additions:

    - **IAR-81C (DB 605)**
    - **FIAT 6616UB**
    - **Scimitar Mk.2**
    - A bunch of nuke planes (**F-2A** (for some reason), **MiG-29SMT**, and a mountain of **F-16A**s).

- #### Changes:

    - **IAR-81C (DB 605)** → **I.A.R. 81 C (DB 605 A)**. Statcard name → **Industria Aeronautică Română | Avionul I.A.R. 81 C (DB 9-605 A)**. Also omg thank you Violet for finding the site with full I.A.R. 80 technical documentation and manuals so I could finally have proper sources to lang mod Romanian stuff.
    - **FIAT 6616UB** → **Fiat 6616BM (TC 20) (UB-16-57UMP)**. Statcard name → **Fiat + OTO Melara 6616BM (Torreta TC 20) (Univ'ersal'nyj blok UB-16-57UMP)** (yes I know the name length is horrifying). WarTinder soapbox for a moment: this vehicle is incorrectly flagged. It is flagged with the flag of Somalia, even though it belongs to the functionally independent country of Somaliland in the northern part of what Somalia claims as its territory. Gaijin originally said it was a vehicle from Somaliland, then changed the announcement. This should be flagged with Somaliland, and shame on Gaijin for listing it as from Somalia.
    - **Scimitar Mk.2** → **Scimitar, Mk. 2 (TES)**. Statcard name → **Alvis / BAE Systems Land and Armaments, Hadley Castle Works + Defence Support Group, Donnington | F.V.107 | Combat Vehicle, Reconnaissance, Full Tracked, Scimitar, Mk. 2 (Theatre Entry Standard)**. Yes I know the name is horribly long and doesn't match the format of the tech tree **Scimitar**. Multiline and the UK rework of every British thing coming very soon.
    - All the new nuclear bomber planes have been adjusted to match their tech tree counterparts.
    - Romanian air rework (?):
        - **I.A.R.81-C** → **I.A.R. 81 C**. Statcard name → **Industria Aeronautică Română | Avionul I.A.R. 81 C**.
        - **I.A.R.93-B** → **I.A.R. 93 B**. Statcard name → **Avioane Craiova + Soko Vazduhoplovna Industrija, RO Vazduhoplovstvo | Avionul I.A.R. 93 B Vultur**.
        - **I.A.R.316-B** → **I.A.R. 316 B**. Statcard name → **Société Nationale Industrielle Aérospatiale / Industria Aeronautică Română | Elicopterul I.A.R. 316 B**.
        - **S.79-B** (Germany / Romania & Italy / Romania) → **S. 79 B**. Statcard name → **Savoia-Marchetti / Industria Aeronautică Română | Avionul S. 79 B**.
        - **He 112 B-2/U2** (Germany / Romania): Statcard name → **Heinkel Flugzeugwerke | Avionul He 112 B-2/U2**.
        - **He 112 B-1/U2** (Italy / Romania): Statcard name → **Heinkel Flugzeugwerke | Avionul He 112 B-1/U2**.
        - **MiG-29 Sniper** (Italy / Romania): Statcard name → **Mikoân i Guryevič / Aerostar + Elbit Systems MiG-29 Sniper**.
    - **F/A18 C** (Germany / Switzerland) → **F/A-18C (RP 08)**. Statcard name → **McDonnell Douglas Corporation Model 267 / Schweizer Flugzeuge und System | F/A18 C Hornet (Rüstungsprogramm 2008)**.
    - Corrected the spacing of the letter variants in the statcard names of the **Magaḥ**s.
    - **B-29A-45-BN** (nuke) (UK) → **Washington B. Mk. 1**. Statcard name → **Boeing Airplane Company Model 345 | Washington B. Mk. 1**.
    - **Garford**: Statcard name → **Garford Motor Truck Company / Putilovskij zavod | Bronirovannyj 4-tonnyj avtomobil' "Garford"**.
    - **Shin TK 3 Gō (2006)** → **Shin TK 3 Gō (transport)**.
        - Japanese package: **新TK3号 (2006)** → **新TK 3号 (transport)**.
    - **Shin TK 3 Gō (2009)** → **Shin TK 3 Gō**.
        - Japanese package: **新TK3号 (2009)** → **新TK 3号**.
    - **10TK / Shin TK 3 Gō (2009)** (folder) → **10TK / Shin TK 3 Gō**.
        - Japanese package: **10TK / 新TK3号 (2009)** (folder) → **10TK / 新TK 3号**.
    - **T-69 II G** (Bangladesh) → **Ṭi-69 II Ji**. Statcard name → **Nèiménggu Dì Yī Jīxiè Zhìzào Chang / 902 Sēnṭrāl Ōyārkśap IĒmI | Sājōyā Ṭānk Ṭi-69 II Ji**.
        - Mandarin package: Statcard name → **内蒙古第一机械制造厂 / 902 Sēnṭrāl Ōyārkśap IĒmI | Sājōyā Ṭānk Ṭi-69 II Ji**.
    - **VT5** (Bangladesh) → **Bhiṭi-5**. Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | Sājōyā Bhiṭi-5 Lāiṭa Ōyēṭa Mēin Bāṭēl Ṭānk**.
        - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | Sājōyā Bhiṭi-5 Lāiṭa Ōyēṭa Mēin Bāṭēl Ṭānk**.
    - **D3A1**: Statcard name → **Aichi Kōkūki AM-17 | 99 Shiki Kanjō Bakugekiki 11 Gata | D3A1**.
        - Japanese package: Statcard name → **愛知航空機 AM-17 | 九九式艦上爆撃機一一型 | D3A1**.
    - **E13A1**: Statcard name → **Aichi Kōkūki AM-19 | 95 Shiki Suijō Teisatsuki 11 Gata | E13A1**.
        - Japanese package: Statcard name → **愛知航空機 AM-19 | 零式水上偵察機一一型 | E13A1**.
    - **D4Y1**: Statcard name → **Aichi Kōkūki + Kaigun Kōkū Gijutsu Shō | Suisei 11 Gata | D4Y1**. The vehicle is named the D4**Y** for Yokosuka, but Aichi actually did most of the work so they get the primary manufacturer listing, and the Yokosuka arsenal is only now being listed as a secondary manufacturer.
        - Japanese package: Statcard name → **愛知航空機 + 海軍航空技術廠 | 彗星一一型 | D4Y1**.
    - **D4Y2**: Statcard name → **Aichi Kōkūki + Kaigun Kōkū Gijutsu Shō | Suisei 12 Gata | D4Y2**.
        - Japanese package: Statcard name → **愛知航空機 + 海軍航空技術廠 | 彗星一二型 | D4Y2**.
    - **D4Y3 Kō**: Statcard name → **Aichi Kōkūki + Kaigun Kōkū Gijutsu Shō | Suisei 33 Gata Kō | D4Y3 Kō**.
        - Japanese package: Statcard name → **愛知航空機 + 海軍航空技術廠 | 彗星三三型甲 | D4Y3甲**.
    - **B7A1 (NK9C)**: Statcard name → **Aichi Kōkūki AM-23 | Shisei Ryusei | B7A1 (NK9C)**.
        - Japanese package: Statcard name → **愛知航空機 AM-23 | 試製流星 | B7A1 (NK9C)**.
    - **B7A2**: Statcard name → **Aichi Kōkūki AM-23 | Shisei Ryusei | B7A2**.
        - Japanese package: Statcard name → **愛知航空機 AM-23 | 試製流星 | B7A2**.
    - **J7W1**: Statcard name → **Kaigun Kōkū Gijutsu Shō + Kyūshū Hikōki | 18 Shi Otsu Rikujō Sentōki | Shisei Shinden | J7W1**.
    - **R2Y2-G (11 Gata)**: Statcard name → **Kaigun Kōkū Gijutsu Shō | Shisei Keiun Kai 11 Gata | R2Y2-G**.
        - Japanese package: Statcard name → **海軍航空技術廠 | 試製景雲改一一型 | R2Y2-G**.
    - **R2Y2-G (22 Gata)**: Statcard name → **Kaigun Kōkū Gijutsu Shō | Shisei Keiun Kai 22 Gata | R2Y2-G**.
        - Japanese package: Statcard name → **海軍航空技術廠 | 試製景雲改二二型 | R2Y2-G**.
    - **R2Y2-G (32 Gata)**: Statcard name → **Kaigun Kōkū Gijutsu Shō | Shisei Keiun Kai 32 Gata | R2Y2-G**.
        - Japanese package: Statcard name → **海軍航空技術廠 | 試製景雲改三二型 | R2Y2-G**.
    - **Gu'ndiš**: Statcard name → **Mytiŝinskij ordyena Otyečyestvyennoj vojny 1 styepyeni mašinostroityel'nyj zavod | Tomat Nem Z.S.U. 23X4 Gu'ndiš**.
        - Hebrew package: Statcard name → **Mytiŝinskij ordyena Otyečyestvyennoj vojny 1 styepyeni mašinostroityel'nyj zavod | גאנדיש 23 X4 Z.S.U. תומ״ת נ״מ**. I can't get it to appear right in the changelog but pretend that **גאנדיש** comes after **23X4 Z.S.U.**
        - Hebrew + Russian package: Statcard name → **Мытищинский ордена Отечественной войны 1 степени машиностроительный завод | גאנדיש 23 X4 Z.S.U. תומ״ת נ״מ**.
    - **Scimitar/Fox** (folder) → **Scimitar / Fox**.
    - **F-16A** statcard name rework because of all the new nuclear bomb F-16As:
        - **F-16A-15OCU-CF**: Statcard name → **General Dynamics Corporation | F-16A-15OCU-CF Fighting Falcon**.
        - **F-16A-15ADF-CF** (USA & Italy): Statcard name → **General Dynamics Corporation | F-16A-15ADF-CF Fighting Falcon**.
        - **F-16A-15-CF** (France / Belgium): Statcard name → **General Dynamics Corporation / Sociétés Anonyme Belge de Constructions Aéronautiques | F-16A-15-CF Fighting Falcon**.

### Weaponry:

- #### Additions:

    - **S-5KP**
    - **UB-16**
    - **20 mm Rh202 cannon** (for the new **Fiat 6616BM**)
    - **SM-2MR Block 1**

- #### Changes:

    - **S-5KP**: Statcard name → **9-A-608 | Nyeupravlyayemaya av'iatsionnaya rak'eta S-5KP** (the longer version of the name is unused but it exists in the files). This is using our new Russian translit called WTR-02A. It will be implemented to the rest of the mod relatively soon, along with its Ukrainian counterpart WTR-02B.
    - **UB-16** → **UB-16-57UMP**. Statcard name → **Univ'ersal'nyj blok UB-16-57UMP**.
    - **20 mm Rh202 cannon** → **20 mm Automatic Cannon MK20 Rh202**.
    - Added calibers to the short names of Swedish rockets, bombs, and torpedoes.
    - **Ki-148** → **Ki 148**. Statcard name → **I Gō 1 Gata Otsu Musen Yūdōdan | Ki 148**.
        - Japanese package: **Ki-148** → **キ148**. Statcard name → **イ号一型乙無線誘導弾 | キ148**.
    - Added a missing type tag to the **R-77-1** ([Report](https://github.com/Addysaurus/lang_modding/issues/171)).
    - Corrected the caliber tag of the **Flz.Kan. 92** from 30 mm to 20 mm.
    - **SM-2MR Block 1** → **RIM-66C**.
        - Full Ammunition Names package: **SM-2MR Block 1** → **Ship-Launched, Intercept-Aerial, Guided Missile, RIM-66C Standard MR**.

### Engines:

- #### Additions:

    - **6BTA 5.9**
    - **TN15E** (transmission)

- #### Changes:

    - **6BTA 5.9** → **6BTA**.
    - **TN15E** (transmission) → **TN15E+**.
    - **14K II c32** → **Motorul I.A.R. 14 K. II. c. 32**.
    - **IAR-14KIVc32** → **Motorul I.A.R. 14 K. IV. c. 32**.
    - **IAR** (manufacturer) → **Industria Aeronautică Română**.
    - Reworked the format of engines so they do not have an extra newline when they really shouldn't.

### Loading Screens:

- #### Additions:

    - **FIAT 6616UB**

- #### Changes:

    - **FIAT 6616UB** → **Fiat 6616BM (TC 20) (UB-16-57UMP)**.
    - **s.Pz.Haub. 18/1 auf Fgst.Pz.Kpfw. III/IV (Sf.)** → **s.Pz.H. 18/1 a. Fgst.Pz.Kpfw. III/IV (Sf.)**.

### Menu:

- #### Additions:

    - **Somalia**

- #### Changes:

    - **Somalia**
        - Original Country Names & Full Original Country Names package: **Somalia** → **Soomaaliya**.
    - **Israel**
        - Original Country Names package: **Yiśrā'ēl** → **Yisrā'ēl**.
    - **Thailand**
        - Original Country Names package: **Prathet̄hịy** → **Bprathēt Thaiy**. This is in accordance with our new Thai transliteration system. We forgot to move the country name over to it.

### Skins:

- #### Additions:

    - **Parade camouflage** (for the **Fiat 6616BM (TC 20) (UB-16-57UMP)**)

- #### Changes:

    - Reworked the name and description for the **Parade camouflage** for the **Fiat 6616BM (TC 20) (UB-16-57UMP)** to make it clear that the vehicle and camouflage are from Somaliland, not Somalia. Here war War Tinder Incorporated, we support the right to self-determination for people across the world, so we recognize Somaliland as independent.

## 1.18.00 - 03-07-2026

### General

- Added 15 new loading tips:
    - General: 1
    - Air: 4
    - Ground: 7
    - Naval: 3
- A new Serbian package has been added.
- The process of localizing tips about specific vehicles into their respective packages has begun.
- It's not worth mentioning them individually because no one cares about AI slop gooner vehicles but suffice it to say that their skins and body pillows have been renamed too. Happy? Are you happy now with your gooner vehicles? Oh fuck this...

### Vehicles:

- #### Additions:

    - Update "Heavy Cavalry" additions:
        - **F-101C**
        - **F-14D**
        - **M60A1 Predator**
        - **M1A2 (Trophy-HV)**
        - **M1A2 SEPv3**
        - **USS Gridley**
        - **USS Charles F. Adams** (EC)
        - **USS North Carolina**
        - **USS California** (EC)
        - **Fw 189 C**
        - **IA.58A Pucara**
        - **Mi-24D** (Germany)
        - **Hummel**
        - **M44/M55** (folder)
        - **Puma u14**
        - **Lorelei**
        - **Admiral Scheer**
        - **Yak-130**
        - **J-22M1A**
        - **MiG-29K (9-41R)**
        - **T-90M (Arena-M)**
        - **Chernova Ukraina**
        - **Bravy** (EC)
        - **Project 956** (EC)
        - **Welkin F.Mk.I**
        - **Washington B.Mk.I**
        - **M1A1** (UK / Australia)
        - **M1A2** (UK / Australia)
        - **MTB-523**
        - **HMS Egret**
        - **L-39ZA/ART** (Japan / Thailand)
        - **Leopard 2RI** (Japan / Indonesia)
        - **JDS Ujishima (MSC-655)**
        - **JH-7A2**
        - **F-16V** (China / Taiwan)
        - **M-346FA**
        - **Palmaria**
        - **MAS 429**
        - **F-16AM** (France / Belgium)
        - **F-16AM** (France / Netherlands)
        - **Leopard 1A5BE** (France / Belgium)
        - **Jean Bart**
        - **AJS37 (Early)**
        - **NOMADS**
        - **EldE 98/NOMADS** (folder)
        - **MiG-21 2000**
        - **Hunter AFV**
    - **Glaive**
    - **Spitfire Mk Vb (Float)**
    - **Challenger 2 OES** (Senrai Maidens) (*sigh*)
    - **Type 90 (B)** (Senrai Maidens) (*sigh*)
    - **MBT-2000** (Senrai Maidens) (*sigh*)

- #### Changes:

    - Update "Heavy Cavalry" changes:
        - **F-101C** → **F-101C-55-MC**. Statcard name → **McDonnell Aircraft Corporation Model 36W | F-101C-55-MC Voodoo**.
        - **F-14D** → **F-14D-160-GR**. Statcard name → **Grumman Aerospace Corporation G-303 | F-14D-160-GR Tomcat "Super Tomcat"**.
        - **M60A1 Predator** → **M60A1 R/PE «Predator»**. Statcard name → **Detroit Arsenal Tank Plant | Tank, Combat, Full Tracked: 105mm Gun, M60A1 Reliability Improvement of Selected Equipment Passive «Predator»**.
        - **M1A2 (Trophy-HV)** → **M1A2 SEPv2 (Trophy HV)**. Statcard name → **General Dynamics Land Systems | Tank, Combat, Full Tracked: 120mm Gun, M1A2 Abrams, System Enhancement Package Version 2, Tank Urban Survival Kit 2 (Trophy HV)**.
        - **M1A2 SEPv3**: Statcard name → **General Dynamics Land Systems | Tank, Combat, Full Tracked: 120mm Gun, M1A2 Abrams, System Enhancement Package Version 3**.
        - **USS Gridley** → **USS Gridley (DD-380)**. Statcard name → **Fore River Shipyard / U.S. Repair Base, San Diego | Gridley-class Destroyer | USS Gridley (DD-380) (1943)**.
        - **USS Charles F. Adams** (EC): Statcard name → **Charles F. Adams-class Guided Missile Destroyer | USS Charles F. Adams (DDG-2)**.
        - **USS North Carolina** → **USS Gridley (BB-55)**. Statcard name → **Brooklyn Navy Yard | North Carolina-class Battleship | USS North Carolina (BB-55) (1942)**.
        - **USS California** (EC): Statcard name → **California-class Nuclear Guided Missile Cruiser | USS California (CGN-36)**.
        - **Fw 189 C** → **Fw 189 V6**. Statcard name → **Focke-Wulf Flugzeugbau | Fw 189 V6 "Uhu"**.
        - **IA.58A Pucara** → **IA. 58A**. Statcard name → **Fábrica Militar de Aviones | Avión IA. 58A Pucará**.
        - **Mi-24D** (Germany): Statcard name → **Aviaryemontnyj zavod № 116 | Erzeugn. 246 | Hubschrauber Mi-24D**.
        - **Hummel** → **s.Pz.H. 18/1 a. Fgst.Pz.Kpfw. III/IV (Sf.)** (I'm so sorry, but that's the real name). Statcard name → **Deutsche Eisenwerke | schwere Panzerhaubitze 18/1 auf Fahrgestell Panzerkampfwagen III/IV (Selbtstfahrlafette) (Sd.Kfz. 165) "Hummel"**.
        - **Puma u14** → **SPz Puma VJTF (PzGrenBtl 33)**. Statcard name → **Projekt System Management | Schützenpanzer Puma Very High Readiness Joint Task Force (Panzergrenadierbataillon 33)**.
        - **Lorelei** → **K 4**. Statcard name → **Société Anonyme John Cockerill à Seraing (Belgique), Chantier Naval de Hoboken / N.V. Dok en Werf Maatschappij Wilton-Fijenoord, Bau-Nr. 686 | Kanonenboot | K 4 (1943)**.
        - **Admiral Scheer**: Statcard name → **Reichsmarinewerft Wilhelmshaven, Bau-Nr. 123 / Marinehafen Kaseburg | Panzerschiff Deutschland-Klasse | Admiral Scheer (1943)**.
        - **M44/M55** (folder) → **PzH M 44 / 55**.
        - **Yak-130** → **Âk-130**. Statcard name → **Irkutskij aviaczionnyj zavod | Samolyot Âk-130**.
        - **J-22M1A**: Statcard name → **Avioane Craiova + Soko Vazduhoplovna Industrija, RO Vazduhoplovstvo | Avion J-22M1A Orao**.
            - Serbian package: Statcard name → **Avioane Craiova + Soko Vazduhoplovna Industrija, RO Vazduhoplovstvo | Авион Ј-22М1А Орао**.
        - **MiG-29K (9-41R)** → **MiG-29KR**. Statcard name → **Moskovskoye aviaczionnoye proizvodstvyennoye ob"yedinyeniye im. P. V. Dyemyent'yeva | izd. 9-41R | Samolyot MiG-29KR**.
        - **T-90M (Arena-M)** → **T-90M (Aryena-M)**. Statcard name → **Naučno-proizvodstvyennaâ korporacziâ «UralVagonZavod» | Ob"yekt 188M | T-90M obr. 2017 g. "Proryv-3" (Komplyeks aktivnoj zaŝity T09-A6-1 "Aryena-M")**.
        - **Chernova Ukraina** → **Čyervona Ukraina**. Statcard name → **Russkomu sudostroityel'nomu akczionyernomu obŝyestvu «Russud» | Lyegkij kryejsyer tip Admiral Nakhimov | Čyervona Ukraina**.
        - **Bravy** (EC) → **Bravyj**: Statcard name → **Èskadryennyj minonosyecz proyekt 56K | Bravyj (1964)**.
        - **Project 956** (EC) → **Sovryemyennyj**: Statcard name → **Èskadryennyj minonosyecz proyekt 956 | Sovryemyennyj**.
        - **Welkin F.Mk.I** → **Washington F. Mk. I**. Statcard name → **Westland Aircraft | Welkin F. Mk. I**.
        - **Washington B.Mk.I** → **Washington B. Mk. 1**. Statcard name → **Boeing Airplane Company Model 345 | Washington B. Mk. 1**.
        - **M1A1** (UK / Australia) → **M1A1 AIM SA**. Statcard name → **General Dynamics Land Systems | Tank, Combat, Full Tracked: 120mm Gun, M1A1 Abrams, Abrams Integrated Management, Situational Awareness**.
        - **M1A2** (UK / Australia) → **M1A2 SEPv3**. Statcard name → **General Dynamics Land Systems | Tank, Combat, Full Tracked: 120mm Gun, M1A2, System Enhancement Package Version 3**.
        - **MTB-523** → **HMS MTB 523**. Statcard name → **Vosper & Co. | Vosper 73 ft-class | HMS MTB 523**.
        - **HMS Egret** → **HMS Egret (L 75)**. Statcard name → **J. Samuel White & Co. Ltd. / Humber Commercial Shipyard | Egret-class | HMS Egret (L 75) (1943)**.
        - **Leopard 2RI** (Japan / Indonesia): Statcard name → **Krauss-Maffei Wegmann / Rheinmetall Landsysteme | Tank Leopard 2RI**.
        - **L-39ZA/ART** (Japan / Thailand) → **B.KhF.1**. Statcard name → **Aero Vodochody / Elbit Systems L-39ZA/ART | Khērūng Bin Fụk Thī 1**.
            - Japanese package: **L-39ZA/ART** → **บ.ขฝ.๑**. Statcard name → **Aero Vodochody / Elbit Systems L-39ZA/ART | เครื่องบินฝึกที่ ๑**.
        - **JDS Ujishima (MSC-655)** → **Ujishima (MSC-655)**. Statcard name → **Greenport Basin and Construction Company | Ujishima Gata Sōkaitei | Ujishima (MSC-655)**.
            - Japanese package: **JDS Ujishima (MSC-655)** → **うじしま (MSC-655)**. Statcard name → **Greenport Basin and Construction Company | うじしま型掃海艇 | うじしま (MSC-655)**.
        - **JH-7A2** → **JH7A2**. Statcard name → **Xī'ān Fēijī Gōngyè (Jítuán) | JH7A2 Xíng Fēijī ""Fēi Bào"**.
            - Mandarin package: Statcard name → **西安飞机工业 (集团) | JH7A2型飞机 "飞豹"**.
            - Full Mandarin package: **JH-7A2** → **歼轰7A2**. Statcard name → **西安飞机工业 (集团) | 歼轰7A2型飞机 "飞豹"**.
        - **F-16V** (China / Taiwan) → **F-16V-72-CF**. Statcard name → **Lockheed Martin Corporation | F-16V-72-CF Xíng Zhàndòu Jī**.
            - Mandarin package: Statcard name → **Lockheed Martin Corporation | F-16V-72-CF型戰鬥機**.
        - **PGZ88**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī 37 mm Twin-Barrel Self-Propelled Gun | PGZ1988 Shì Shuāng Guan 37 Háomi Lüdài Shì Zì Háng Gāo Pào**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 37 mm Twin-Barrel Self-Propelled Gun | PGZ1988式双管37毫米履带式自行高炮**.
        - **M-346FA**: Statcard name → **Alenia Aermacchi M-346FA Master**.
        - **Palmaria**: Statcard name → **OTO Melara Obice semovente Palmaria 155/41**.
        - **MAS 429**: Statcard name → **Società Veneziana Automobili Navali | Motoscafo Antisommergibili Tipo Autocannionera 1919 | MAS 429**.
        - **F-16AM** (France / Belgium) → **F-16AM-20-CF (1re Esc.)**. Statcard name → **General Dynamics Corporation / Sociétés Anonyme Belge de Constructions Aéronautiques | F-16AM-20-CF Fighting Falcon (1re Escadrille "Stingers")**.
        - **F-16AM** (France / Netherlabnds) → **F-16AM-20-CF**. Statcard name → **General Dynamics Corporation / N.V. Koninklijke Nederlandse Vliegtuigenfabriek Fokker | F-16AM-20-CF Fighting Falcon**.
        - **Leopard 1A5BE** (France / Belgium) → **Leopard 1 A5 BE**. Statcard name → **Krauss-Maffei Wegmann | Leopard 1 A5 BE**.
        - **Jean Bart**: Statcard name → **Ateliers et Chantiers de la Loire + Port de Casablanca + Arsenal de Brest | Cuirassé de la Classe Richelieu | Jean Bart (1955)**.
        - **AJS37 (Early)** → **AJS 37 (F 7)**. Statcard name → **Saab 37 | flygplan typ AJS 37 Viggen (Skaraborgs flygflottilj (F 7))**.
        - **NOMADS**: Statcard name → **Kongsberg Defence & Aerospace National Manoeuvre Air Defence System**.
        - **EldE 98/NOMADS** (folder) → **elde 98 / NOMADS**.
        - **MiG-21 2000**: Statcard name → **Moskovskoye aviaczionnoye proizvodstvyennoye ob""yedinyeniye im. P. V. Dyemyent'yeva / ha-Ta'asiah ha-'Avirit le-Yisra'el + Aerostar MiG-21 2000**.
            - Hebrew package: Statcard name → **MiG-21 2000 Aerostar + התעשייה האווירית לישראל / Moskovskoye aviaczionnoye proizvodstvyennoye ob"yedinyeniye im. P. V. Dyemyent'yeva**.
            - Hebrew + Russian package: Statcard name → **MiG-21 2000 Aerostar + התעשייה האווירית לישראל / Московское авиационное производственное объединение им. П. В. Дементьева**.
        - **Hunter AFV** → **Hunter**. Statcard name → **Defence Science and Technology Agency + ST Engineering | Hunter Armoured Fighting Vehicle**.
    - **Glaive** → **Glaive (P 761)**. Statcard name → **Ateliers et Chantiers C. Auroux / Arsenal de Cherbourg | Patrouilleurs rapides de la classe Trident | Glaive (P 761) (1983)**.
    - **Spitfire Mk Vb (Float)** → **Spitfire F. Mk. Vb (W3760)**. Statcard name → **Supermarine Aviation Works (Vickers) Type 355 / Folland Aircraft Company | Spitfire F. Mk. Vb (W3760) (October, 1942)**.
    - **Challenger 2 OES** (Senrai Maidens) → **Emily's Challenger 2 TES (2H) (2011)**. Statcard name → **Vickers Defence Systems | F.V.4034 | Emily's Tank, Combat, 120mm Gun, Challenger 2 Theater Entry Standard (Dorchester Level 2H) (2011)**. I know this name is different from the identical premium Challenger 2, this is a little bit of a sneek peak at the British rework that's WIP.
    - **Type 90 (B)** (Senrai Maidens) → **Usagi's 90TK (B)**. Statcard name → **Mitsubishi Jū Kōgyō | Usagi's 90 Shiki Sensha B Gata**.
        - Japanese package: **Type 90 (B)** → **うさぎの90TK (B)**. Statcard name → **三菱重工業 | うさぎの90式戦車B型**.
    - **MBT-2000** (Senrai Maidens) → **Ling's MBT-2000**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | BW123A | Líng's MBT-2000 Zhu Zhàn Tankè**.
        - Mandarin package: **MBT-2000** → **玲氏MBT-2000**. Statcard name → **中国兵器工业集团有限公司 | BW123A | 玲氏MBT-2000主战坦克**.
    - **MBT-2000**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | BW123A | MBT-2000 Zhu Zhàn Tankè**.
        - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | BW123A | MBT-2000主战坦克**.
    - **M1A1HC** (Senrai Maidens) → **Kate's M1A1HC**. Statcard name → **General Dynamics Land Systems | Kate's Tank, Combat, Full Tracked: 120mm Gun, M1A1HC Abrams, Heavy Common**.
    - **M1A1AIM SA**→ **M1A1 AIM SA**.
    - **M60A1 R/PE**: Statcard name → **Detroit Arsenal Tank Plant | Tank, Combat, Full Tracked: 105mm Gun, M60A1 Reliability Improvement of Selected Equipment Passive**.
    - **Leopard 2A4M CAN** (Senrai Maidens) → **Kate's Leopard 2A4M CAN**: Statcard name → **KNDS Deutschland | Elsa's Leopard 2A4M CAN**.
    - **T-80U-Ye1** (Senrai Maidens) → **Mariya's T-80U-Ye1**: Statcard name → **Kirovskij zavod / Omskij zavod transportnogo mašinostroyeniâ | Ob"yekt 219AS-1 | Mariya's Tank T-80U-Ye1**.
    - **SAV 20.12.48**: Statcard name → **Bofors SAV 20.12.48**.
    - **ZTZ99A** → **ZTZ99A (2014)**.
    - **ZTZ99 (2 Qí)**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ123B | ZTZ1999 Shì Zhu Zhàn Tankè (2 Qí)**.
        - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WZ123B | ZTZ1999式主战坦克 (二期)**.
    - **ZTZ99 (2 Qí)**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WA3001 | PGZ2009 Shì Shuāng 35 Háomi Zì Háng Gāo Pào**.
        - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WA3001 | PGZ2009式双35毫米自行高炮**.
    - **Ram, Mk. II (O.Q.F., 3.7-inch, Mk. II)**: Statcard name → **Montreal Locomotive Works | Tank, Cruiser, Ram, Mk. II (Gun, O.Q.F., 3.7-inch, Mk. II)**.
    - **SU-85M / ISU-122** (folder) → **SU-85M / ISU-122 / 122S**.
    - **M1A2 / A2 SEP** (folder) → **M1A2 SEPv1 / SEPv2**.
    - **KPz Leopard 2 PSO** → **Leopard 2 PSO**. Statcard name → **KNDS Deutschland Leopard 2 Peace Support Operations**. PSO is a manufacturer designation so the KPz doesn't apply.
    - **SPz Puma S0**: Statcard name → **Projekt System Management | Schützenpanzer Puma S0**.
    - **SPz Puma VJTF**: Statcard name → **Projekt System Management | Schützenpanzer Puma Very High Readiness Joint Task Force**.
    - **Vilkas**: Statcard name → **ARTEC Boxer Infantry Combat Vehicle Samson | Pėstininkų kovos mašina Vilkas**.
    - **HMS Dreadnought (00)**: Statcard name → **Portsmouth Royal Dockyard / Chatham Royal Dockyard | Dreadnought-class | HMS Dreadnought (00) (1917)**.
    - **MAS 441**: Statcard name → **Cantiere Baglietto / Arsenale militare marittimo di Taranto | Motoscafo Antisommergibili Tipo Baglietto 1934 | MAS 441 (1940)**.
    - **U SH (Typ 3Z 8DLa)**: Statcard name → **Landsverk + Unimog SH (8 cm Zwillings-Raketenautomat Oerlikon Typ 3Z 8DLa)**.
    - **SPz 12-3 (LGs M 40 A1)**: Statcard name → **Hispano-Suiza HS.30 / Hannoversche Maschinenbau | Schützenpanzer lang Typ 12-3 mit 106 mm Leichtgeschütz M 40 A1**.
    - **SPz 12-3 (Typ 3Z 8DLA)** → **SPz 12-3 (Typ 3Z 8DLa)**. Statcard name → **Hispano-Suiza HS.30 / Hannoversche Maschinenbau | Erprobungs-Schützenpanzer lang Typ 12-3 mit 8 cm Zwillings-Raketenautomat Oerlikon Typ 3Z 8DLa**.
    - **SPz 12-3 (Typ 3Z 8DLA) / RakJPz 2** (folder) → **SPz 12-3 (Typ 3Z 8DLa) / RakJPz 2**.
    - **Dunkerque**: Statcard name → **Arsenal de Brest | Cuirassé de la classe Dunkerque | Dunkerque (1939)**.
    - **Strasbourg**: Statcard name → **Ateliers et Chantiers de la Loire | Cuirassé de la classe Dunkerque | Strasbourg (1942)**.
    - **Richelieu**: Statcard name → **Arsenal de Brest / Brooklyn Navy Yard | Cuirassé de la classe Richelieu | Richelieu (1943)**.
    - **Clemenceau**: Statcard name → **Arsenal de Brest | Cuirassé de la classe Richelieu | Clemenceau**.
    - **Fw 189 A-1**: Statcard name → **"Focke-Wulf Flugzeugbau | Fw 189 A-1 "Uhu"**.
    - Replaced all instances of "samolyet" with "samolyot" and all instances of "Самолет" with "Самолёт".
    - **Ferdinand** → **Pz.Jgr. Tiger (P)**. Statcard name → **Nibelungenwerk | Panzerjäger Tiger (P) (Sd.KFz. 184) "Ferdinand"**.
    - **Elefant**: Statcard name → **Nibelungenwerk | Panzerjäger Tiger (P) (Sd.KFz. 184) | Elefant**.
    - **Ferdinand / Pz.Jgr. Tiger B** (folder) → **Pz.Jgr. Tiger (P) / B**.
    - **Pz.Jgr. Tiger B**: Statcard name → **Nibelungenwerk | Panzerjäger Tiger Ausf. B (Sd.Kfz. 186)**.
    - **Tiger B (Fgst.Nr. 15)**: Statcard name → **Henschel & Sohn | Panzerkampfwagen Tiger Ausf. B (Sd.Kfz. 182) (Fahrgestellnummer 280015)**.
    - **VK 30.02 (M) Fgst.Nr. V2** → **V.K. 30.02 (M) (Vs.-Fgst.Nr. 2)**. Statcard name → **Maschinenfabrik Augsburg-Nürnberg, Werk Nürnberg | V.K. 30.02 (M) (Versuchs-Fahrgestellnummer 2)**.
    - **VK 45.01 (P)** → **V.K. 45.01 (P)**. Statcard name → **Dr. Ing. h.c. F. Porsche, Konstruktion und Beratung für Motoren- und Fahrzeugbau Typ 101 | V.K. 45.01 (P)**.
    - **B-52H-140-BW (1979)**: Statcard name → **Boeing Airplane Company Model 464-261 | B-52H-140-BW Stratofortress "BUFF" (Project Jolly Well) (Project Rivet Ace) (AN/ASQ-151) (Project Quick Start) (AN/ALT-32 (SALT II-compliant))** (it's... it's so long smh, don't worry, multiline soon).
    - Thai has received a brand new transliteration system. ISO 11940-1:1998 has been replaced with out own, [custom transliteration system called Paiboon-M2](https://docs.google.com/spreadsheets/d/1ZShnZNTtK1ZH1IG5m2Nm3diCefncqoFK_zaXJcM44cE/edit?usp=sharing).
        - **B.Kh.11**: Statcard name → **Curtiss-Wright Corperation Hawk Model 75N | Khērūng Bin Khab Lai Bāeb Thī 11**.
        - **B.J.3**: Statcard name → **Curtiss-Wright Corporation Model 84G | Khērūng Bin Jōmtī Bāeb Thī 3**.
        - **B.Kh.16**: Statcard name → **Republic Aviation Corporation AP-23 | Khērūng Bin Khab Lai Bāeb Thī 16**.
        - **B.J.7 (2004)**: Statcard name → **Avions Marcel Dassault-Breguet Aviation / Dornier Flugzeugwerke | Khērūng Bin Jōmtī Bāeb Thī 7 (2004)**.
        - **B.JT.1K**: Statcard name → **Vought Corporation | Khērūng Bin Jōmtī Bāeb Thī 1K**.
        - **B.KhL.1 (late)**: Statcard name → **Hawker Siddeley Aviation | Khērūng Bin Khab Lai Bāeb Thī 1K (late)**.
            - Thai package: Statcard name → **Hawker Siddeley Aviation | เครื่องบินขับไล่แบบที่ ๑ก (late)** (missing tone marker on the first syllable added).
        - **B.KhL.1 (early)**: Statcard name → **Hawker Siddeley Aviation | Khērūng Bin Khab Lai Bāeb Thī 1K (early)**.
            - Thai package: Statcard name → **Hawker Siddeley Aviation | เครื่องบินขับไล่แบบที่ ๑ก (early)** (missing tone marker on the first syllable added).
        - **B.Kh.18**: Statcard name → **Northrop Corporation N-156F | Khērūng Bin Khab Lai Bāeb Thī 18**.
        - **B.Kh.18Kh (2003)**: Statcard name → **Northrop Corporation F-5-21 / Elbit Systems F-5T Tigris | Khērūng Bin Khab Lai Bāeb Thī 18Kh (2003)**.
        - **B.Kh.18Kh (1988)**: Statcard name → **Northrop Corporation F-5-21 | Khērūng Bin Khab Lai Bāeb Thī 18Kh (1988)**.
        - **B.Kh.18Kh (2014)**: Statcard name → **Northrop Corporation F-5-21 / Elbit Systems F-5TH Super Tigris | Khērūng Bin Khab Lai Bāeb Thī 18Kh (2014)**.
        - **B.Kh.19**: Statcard name → **General Dynamics Corporation | Khērūng Bin Khab Lai Bāeb Thī 19**.
        - **B.Kh.20**: Statcard name → **Saab 39 Gripen C | Khērūng Bin Khab Lai Bāeb Thī 20**.
        - **Ptx. Xěm 163** → **Bpdto. Em 163**. Statcard name → **General Electric Company | Bpūn Dtosū Ākāsyān 20 mm Attā Jōn Bāeb Em 163**.
        - **Bīthīxār 3 Xī 1** → **Rk. Bīthīār 3 Ī 1**. Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova | Rot Kro Lo Yāng Bīthīār 3 Ī 1**.
            - Thai package: **บีทีอาร์ ๓ อี ๑** → **รก. บีทีอาร์ ๓ อี ๑**.
            - Ukrainian package: **Bīthīxār 3 Xī 1** → **Rk. Bīthīār 3 Ī 1**. Statcard name → **Харківське конструкторське бюро з машинобудування ім. О. О. Морозова | Rot Kro Lo Yāng Bīthīār 3 Ī 1**.
            - Thai + Ukrainian package: **บีทีอาร์ ๓ อี ๑** → **รก. บีทีอาร์ ๓ อี ๑**.
        - **Th.Hlạk Xěm 60 Xe 3** → **Th.Lak Em 60 E 3**. Statcard name → **Chrysler Defense Engineering | Rot Thang Lak Em 60 E 3**.
        - **Th.Bao 32**: Statcard name → **Cadillac Gage Stingray | Rot Thang Bao 32**.
        - **Th.Hlạk 57** → **Th.Lak 57**. Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova | Rot Thang Lak 57**.
            - Ukrainian package: **Th.Hlạk 57** → **Th.Lak 57**. Statcard name → **Харківське конструкторське бюро з машинобудування ім. О. О. Морозова | Rot Thang Lak 57**.
    - **s.Pz.Kpfw. 754 (r)**: Statcard name → **Kirovskij zavod | schwerer Panzerkampfwagen KW II | schwerer Panzerkampfwagen 754 (r)**.
    - **Pz.Kpfw. 747 (r) D** → **Pz.Kpfw. 747 (r)**. Statcard name → **Ural'skij tankovyj zavod (Zavod №183) | Panzerkampfwagen T 34 Ausf. D | Panzerkampfwagen 747 (r)**.
    - **s.Pz.Kpfw. 756 (r)**: Statcard name → **Kirovskij zavod Narkomata tankovoj promyšlyennosti v gorodye Čyelâbinskye (Zavod № 100) | schwerer Panzerkampfwagen KW I Ausf. C | schwerer Panzerkampfwagen 756 (r) mit 7,5cm Kw.K. 40**.
    - **Pz.Kpfw. 748 (a) C** → **Pz.Kpfw. 748 (a)**. Statcard name → **General Motors Corporation, Fisher Body Division, Grand Blanc Tank Plant | Panzerkampfwagen M 4 Ausf. C | Panzerkampfwagen 748 (a)**.
    - **Spiṭfayer IX**: Statcard name → **Supermarine Aviation Works (Vickers) Type 361 | Spiṭfayer Degem IX**.
        - Hebrew package: Statcard name → **Supermarine Aviation Works (Vickers) Type 361 | IX ספיטפייר דגם**.
    - **Spiṭfayer IX (KK)**: Statcard name → **Supermarine Aviation Works (Vickers) Type 361 | Spiṭfayer Degem IX (Knef Kṣoṣah)**.
        - Hebrew package: Statcard name → **Supermarine Aviation Works (Vickers) Type 361 | (כנף קצוצה) IX ספיטפייר דגם**.
    - **Weiṣman's Spiṭfayer IX**: Statcard name → **Supermarine Aviation Works (Vickers) Type 361 | 'Ezer Weiṣman's Spiṭfayer Degem IX**.
        - Hebrew package: Statcard name → **Supermarine Aviation Works (Vickers) Type 361 | של עזר ויצמן IX ספיטפייר דגם**.
    - **Smyrniotópoulos' Spitfire L.F. Mk. IX (CW)**: Statcard name → **Supermarine Aviation Works (Vickers) Type 361 | Geórgios Smyrniotópoulos' Spitfire L.F. Mk. IX (clipped wing)**.
    - **F-86F-30-MIT** (Japan) → **F-86F-30-NA**. Statcard name → **North American Aviation NA-191 / Mitsubishi Jū Kōgyō | F-86F-30-NA "Kyokkō"**
        - Japanese package: Statcard name → **North American Aviation NA-191 / 三菱重工業 | F-86F-30-NA「旭光」"**
    - **F-86F-40-MIT** (Japan): Statcard name → **North American Aviation NA-256 / Mitsubishi Jū Kōgyō | F-86F-40-MIT "Kyokkō"**
        - Japanese package: Statcard name → **North American Aviation NA-256 / Mitsubishi Jū Kōgyō | F-86F-40-MIT "Kyokkō"**
    - **F-86F-40-MIT (6 Hitai)** (Japan): Statcard name → **North American Aviation NA-256 / Mitsubishi Jū Kōgyō | F-86F-40-MIT "Kyokkō" (Dai 6 Hikōtai)**
        - Japanese package: Statcard name → **North American Aviation NA-256 / 三菱重工業 | F-86F-40-MIT「旭光」(第6飛行隊)**
    - **F-104J-MIT (C2)** (Japan) → **F-104J (C2)**.
    - **F-4EJ-MIT** (Japan) (all versions) → **F-4EJ**.
    - **F-15J-MIT** (Japan) (all versions) → **F-15J**.
    - **F-2A-MIT (C10)** → **F-2A (C10)**.
    - **XF-2A-MIT (Hi Kai Ji Dan)** → **XF-2A (Hi Kai Ji Dan)**.
    - Australia now uses the British roundel. It's not good, but it's the best we got.
    - **F-16AM-15-CF** (France / Belgium) → **F-16AM-20-CF**. Statcard name → **General Dynamics Corporation / Sociétés Anonyme Belge de Constructions Aéronautiques | F-16AM-20-CF Fighting Falcon**.
    - **Admiral Graf Spee**: Statcard name → **Kriegsmarinewerft Wilhelmshaven, Bau-Nr. 125 / Deutsche Werke Kiel | Panzerschiff Deutschland-Klasse | Admiral Graf Spee (1938)**.
    - **Litvâk's Yak-1** → **Litvâk's Âk-1**.
    - **T-90M**: Statcard name → **Naučno-proizvodstvyennaâ korporacziâ «UralVagonZavod» | Ob"yekt 188M | T-90M obr. 2017 g. "Proryv-3"**.
    - **T-73B3 (Aryena-M)**: Statcard name → **Ural'skij vagonostroityel'nyj zavod im. F. È. Dzyeržinskogo / Naučno-proizvodstvyennaâ korporacziâ «Konstruktorskoye bûro mašinostroyeniâ» | Ob"yekt 184-3M | Tank T-72B3 obr. 2011 g. (Komplyeks aktivnoj zaŝity T09-A6-1 "Aryena-M")**.
    - **LV IRIS-T SLM (Radarfahrzeug) / (Startfahrzeug)** (folder) → **LV IRIS-T SLM**.
    - **P-59A-1-BE**: Statcard name → **Bell Aircraft Corporation Model 27 | P-59A-1-BE Airacomet**.
    - **F/A18 C (Upgrade 25)** → **F/A18 C (RP 17)**. Statcard name → **McDonnell Douglas Corporation Model 267 / Schweizer Flugzeuge und System / Boeing Defense, Space & Security | F/A18 C Hornet (Rüstungsprogramm 2017)**.
    - **Lynx KF41**: Statcard name → **Rheinmetall Lynx KF41 / Rheinmetall Hungary | Lynx KF41 gyalogsági harcjármű "Hiúz"**.
    - **Bravyj**: Statcard name → **Sudostroityel'nyj zavod № 445 / Syevastopol'skij morskoj zavod im. Syergo Ordžonikidzye / Sudostroityel'nyj zavod № 200 im. 61 kommunara | Èskadryennyj minonosyecz proyekt 56K | Bravyj (1964)** (it's so long, multiline soon I promise).

### Weaponry:

- #### Additions:

    - Update "Heavy Cavalry" additions:
        - **12.7 mm M2HB machine gun**
        - **20 mm M61**
        - **3-inch Mark 22 cannon**
        - **120 mm M256 cannon**
        - **5 inch/54 Mk.45 cannon**
        - **5 inch Mark 68 HC-VT**
        - **M393A3**
        - **M1147**
        - **M829A3**
        - **GBU-53**
        - **AIM-54C+**
        - **AGM-84D**
        - **AGM-88C**
        - **AGM-122**
        - **20 mm HS 804 cannon** (for the **IA. 58A**)
        - **120 mm Rh120 L/44 cannon** (another one)
        - **120 mm Rh120 L/55 A1 cannon** (another one)
        - **150 mm s.F.H.18 howitzer**
        - **Gr.19**
        - **Gr.19 Nb**
        - **Gr.19 Be**
        - **Gr.36**
        - **Gr.39 Hl/A**
        - **Pzgr.39 TS**
        - **IM HE**
        - **Pampero**
        - **Aspid**
        - **Pescador**
        - **JATO** (for the **IA. 58A**)
        - **Drop tank (84 gal.)**
        - **BK-BR 125**
        - **BK-BR 130**
        - **BK-BR 250**
        - **BK-BR 500**
        - **BRP 250**
        - **BRP 500**
        - **INC-220**
        - **125 mm 2A46M-5 cannon**
        - **3BM42-2**
        - **Kh-31A**
        - **Kh-31AD**
        - **Kh-31P L-111**
        - **Kh-31P L-112**
        - **Kh-31P L-113**
        - **Kh-31PK L-111**
        - **Kh-31PK L-112**
        - **Kh-31PK L-113**
        - **Kh-31PD**
        - **Kh-58USh**
        - **Kh-59MK**
        - **Kh-59MKE**
        - **FAB-100 M80**
        - **FAB-250 M79**
        - **FAB-250 PGB**
        - **PLAB-350**
        - **M80**
        - **M-16D**
        - **GROM**
        - **GROM-B**
        - **KOSAVA 3 TM**
        - **Drop tank (500 liters)**
        - **Drop tank (820 liters)** (another one)
        - **Drop tank (1150 liters)**
        - **Drop tank (2150 liters)**
        - **120 mm L30A1 cannon** (another one)
        - **4 inch/45 Mark XVI cannon**
        - **PGM 500/1**
        - **PGM 500/2**
        - **PGM 500/3**
        - **PGM 2000/1**
        - **PGM 2000/2**
        - **PGM 2000/3**
        - **ALARM**
        - **7.62 mm SM2 V1 machine gun**
        - **Type 64 HEAT**
        - **Type 68 HESH**
        - **37 mm Type 76 Improved version cannon**
        - **125 mm ZPT98 cannon** (another one for no reason)
        - **76 mm smoke grenade launcher**
        - **HEI-T** (for the **PGZ88**)
        - **AP-T** (for the **PGZ88**)
        - **YJ-91**
        - **YJ-91A**
        - **YJ-91 L111**
        - **YJ-91 L112**
        - **YJ-91 L113**
        - **LD-10**
        - **CM-102**
        - **6.5 mm Colt Model 15 machine gun**
        - **155 mm/41 FH 70 cannon**
        - **P3**
        - **P5**
        - **Drop tank (630 liters)**
        - **100 mm/55 MLE model 45 cannon**
        - **OFL 120 F2**
        - **AS 37 C**
        - **AS 37 L**
        - **AS 37 S**
        - **AS 37 ARMAT**
        - **Mistral** (another one)
        - **AGM-119A Penguin**
        - **NOMADS SAM**
        - **JHL-3** (explosive)
        - **PAX-48** (explosive)
        - **PAX-3** (explosive)
        - **PBXN-104**
        - **PBX(AF)-108**
        - **Destex** (explosive)

- #### Changes:

    - Update "Heavy Cavalry" changes:
        - **12.7 mm M2HB machine gun** → **Machine Gun, Caliber .50, Browning, M2, Heavy Barrel, Flexible**.
        - **20 mm M61** → **M61A1**. Statcard name → **Cannon, 20mm, M61A1 Vulcan**.
        - **3-inch Mark 22 cannon** → **Gun, 3"/50, Hand Rammed, Mk 22 Mod 0**.
        - **120 mm M256 cannon** → **Gun, 120mm, M256**.
        - **5 inch/54 Mk.45 cannon** → **Mount, Gun, 5"/54, Mk 45 Mod 0** with **Gun, 5"/54, Mk 19 Mod 0**.
        - **5 inch Mark 68 HC-VT** → **5"/54, HE-CVT, Mk 68**.
            - Full Ammunition Names package:**5 inch Mark 68 HC-VT** → **Projectile, 5"/54, HE-CVT, Mk 68**.
        - **M393A3**:
            - Full Ammunition Names package: **M393A3** → **Cartridge, 105mm: HEP-T, M393A3**.
        - **M1147**:
            - Full Ammunition Names package: **M1147** → **Cartridge, 120mm: HEMP-T, M1147 Advanced Multi Purpose**.
        - **M829A3**:
            - Full Ammunition Names package: **M829A3** → **Cartridge, 120mm: APFSDS-T, M829A3**.
        - **GBU-53** → **GBU-53/B**. Statcard name → **Bomb, Guided, GBU-53/B Small Diameter Bomb II**.
        - **AIM-54C+** → **AIM-54C (ECP-82)**. Statcard name → **Air-Launched, Intercept-Aerial, Guided Missile, AIM-54C Phoenix (ECP-82)**.
        - **AGM-84D** → **AGM-84D-1**. Statcard name → **Air-Launched, Surface-Attack, Guided Missile, AGM-84D-1 Harpoon**.
        - **AGM-88C**: Statcard name → **Air-Launched, Surface-Attack, Guided Missile, AGM-88C High-Speed Anti-Radiation Missile**.
        - **AGM-122** → **AGM-122A**. Statcard name → **Air-Launched, Surface-Attack, Guided Missile, AGM-122A Sidearm**.
        - **20 mm HS 804 cannon** (for the **IA. 58A**) → **Cañón de 20 mm DCA-804**.
        - **150 mm s.F.H. 18 howitzer** → **15cm schwere Feldhaubitze 18/1 (Selbtstfahrlafette)**.
        - **120 mm Rh120 L/44 cannon** (new and old) → **Bordkanone 120 mm L44**.
        - **120 mm Rh120 L/55 A1 cannon** (new one) → **Rh120-L55A1**.
        - **Gr.19** → **15cm Gr. 19**.
            - Full Ammunition Names package:**Gr.19** → **15cm Granate 19**.
        - **Gr.19 Nb** → **15cm Gr. 19 Nb.**.
            - Full Ammunition Names package:**Gr.19 Nb** → **15cm Granate 19 Nebel**.
        - **Gr.19 Be** → **15cm Gr. 19 Be.**.
            - Full Ammunition Names package:**Gr.19 Be** → **15cm Granate 19 Beton**.
        - **Gr.36** → **15cm Gr. 36**.
            - Full Ammunition Names package:**Gr.36** → **15cm Granate 36**.
        - **Gr.39 Hl/A** → **15cm Gr. 39 Hl./A**.
            - Full Ammunition Names package:**Gr.39 Hl/A** → **15cm Granate 39 Hohlladung/A**.
        - **Pzgr.39 TS** → **15cm Pz.Gr. 39 T.S.**.
            - Full Ammunition Names package:**Pzgr.39 TS** → **15cm Panzergranate 39 Treibspiegel**.
        - **IM HE** → **120mm IM HE-T**.
            - Full Ammunition Names package:**IM HE** → **120mm Insensitive Munition High Explosive - Tracer**.
        - **Aspid** → **IA. C 1057 Áspid ARM AP**. Statcard name → **IA. Cohete 57 mm Áspid ARM Aletas Plegables**.
        - **Pampero** → **Pampero AS**. Statcard name → **Cohete 105 mm Pampero Aire-Superficie**.
        - **Pescador** → **Martín Pescador MP-1000**. Statcard name → **Misil aire-superficie Martín Pescador MP-1000**.
        - **JATO** (for the **IA. 58A**) → **J.A.T.O.**. Statcard name → **Sistema de suspensión y encendido J.A.T.O.**. This is not a standardized format for JATO rockets, the **IA. 58A**'s manual calls it this. It's probably wrong, but it's less wrong than Gaijin's.
        - **Drop tank (84 gal.)** → **Tanque auxiliar (300 L)**. Statcard name → **Tanque auxiliar de combustible de 300 litros**.
        - **BK-BR 125** → **PG BK-BR 125**. Statcard name → **Bomba de propósito general BK-BR de 125 kg**.
        - **BK-BR 130** → **PG BK-BR 130**. Statcard name → **Bomba de propósito general BK-BR de 130 kg**.
        - **BK-BR 250** → **PG BK-BR 250**. Statcard name → **Bomba de propósito general BK-BR de 250 kg**.
        - **BK-BR 500** → **PG BK-BR 500**. Statcard name → **Bomba de propósito general BK-BR de 500 kg**.
        - **BRP 250**: Statcard name → **Bomba retardada por paracaídas de 250 kg**.
        - **BRP 500**: Statcard name → **Bomba retardada por paracaídas de 500 kg**.
        - **INC-220** → **INC 220**. Statcard name → **Bomba incendiaria de 220 kg**.
        - **125 mm 2A46M-5 cannon** → **125-mm tankovaâ puška 2A46M-5**.
        - **3BM42-2** → **3VBM17 (3BM42-2 + 3BM44-2)**.
        - **Kh-31A**: Statcard name → **YJ91 | K/AKD91 Kòng Dì Dǎodàn (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-4VP)**.
        - **Kh-31AD**: Statcard name → **YJ91 | K/AKD91 Kòng Dì Dǎodàn (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-4VP)**.
        - **Kh-31P L-111** → **Kh-31P (PRGS-4VP)**. Statcard name → **izd. 77P | Upravlâyemaâ rakyeta Kh-31P (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-4VP)**.
        - **Kh-31P L-112** → **Kh-31P (PRGS-5VP)**. Statcard name → **izd. 77P | Upravlâyemaâ rakyeta Kh-31P (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-5VP)**.
        - **Kh-31P L-113** → **Kh-31P (PRGS-6VP)**. Statcard name → **izd. 77P | Upravlâyemaâ rakyeta Kh-31P (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-6VP)**.
        - **Kh-31PK L-111** → **Kh-31PK (PRGS-4VP)**. Statcard name → **izd. 77PK | Upravlâyemaâ rakyeta Kh-31PK (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-4VP)**.
        - **Kh-31PK L-112** → **Kh-31PK (PRGS-5VP)**. Statcard name → **izd. 77PK | Upravlâyemaâ rakyeta Kh-31PK (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-5VP)**.
        - **Kh-31PK L-113** → **Kh-31PK (PRGS-6VP)**. Statcard name → **izd. 77PK | Upravlâyemaâ rakyeta Kh-31PK (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-6VP)**.
        - **Kh-31PD**: Statcard name → **izd. 77PD | Upravlâyemaâ rakyeta Kh-31PD**.
        - **Kh-58USh** → **Kh-58UŠ**. Statcard name → **izd. 112UŠ | Upravlâyemaâ rakyeta Kh-58UŠ**.
        - **Kh-59MK**: Statcard name → **izd. D-9MK | Upravlâyemaâ rakyeta Kh-59MK "Ovod-MK"**.
        - **Kh-59MKE** → **Kh-59MKÈ**. Statcard name → **izd. D-9MKÈ | Upravlâyemaâ rakyeta Kh-59MKÈ "Ovod-MKÈ"**.
        - **FAB-100 M80**: Statcard name → **Avio-bomba FAB-100 M80**.
            - Serbian package: **FAB-100 M80** → **ФАБ-100 М80**. Statcard name → **Авио-бомба ФАБ-100 М80**.
        - **FAB-250 M79**: Statcard name → **Avio-bomba FAB-250 M79**.
            - Serbian package: **FAB-250 M79** → **ФАБ-250 М79**. Statcard name → **Авио-бомба ФАБ-250 М79**.
        - **FAB-250 PGB**: Statcard name → **Vođena avio-bomba FAB-250 PGB**.
            - Serbian package: **FAB-250 PGB** → **ФАБ-250 ПГБ**. Statcard name → **Вођена авио-бомба ФАБ-250 ПГБ**.
        - **PLAB-350** → **PLAB-350 M73**. Statcard name → **Plamena avio-bomba PLAB-350 M73**.
            - Serbian package: **PLAB-350** → **ПЛАБ-350 М73**. Statcard name → **Пламена авио-бомба ПЛАБ-350 М73**.
        - **M80** → **BR-VZ-128 M80**. Statcard name → **Balistički raketa vazduh-zemlja 128 mm M-80 Munja**.
            - Serbian package: **M80** → **БР-ВЗ-128 М80**. Statcard name → **Балистички ракета ваздух-земља 128 мм М-80 Муња**.
        - **M-16D**: Statcard name → **Vođena raketa vazduh-zemlja M-16D**.
            - Serbian package: **M-16D** → **М-16Д**. Statcard name → **Вођена ракета ваздух-земља М-16Д**.
        - **GROM**: Statcard name → **Vođena raketa vazduh-zemlja GROM**.
            - Serbian package: **GROM** → **ГРОМ**. Statcard name → **Вођена ракета ваздух-земља ГРОМ**.
        - **GROM-B**: Statcard name → **Vođena raketa vazduh-zemlja GROM-B**.
            - Serbian package: **GROM-B** → **ГРОМ-Б**. Statcard name → **Вођена ракета ваздух-земља ГРОМ-Б**.
        - **KOSAVA 3 TM** → **KOŠAVA 3 TM**. Statcard name → **Vođena raketa vazduh-zemlja KOŠAVA 3 TM**.
            - Serbian package: **KOSAVA 3 TM** → **КОШАВА 3 ТМ**. Statcard name → **Вођена ракета ваздух-земља КОШАВА 3 ТМ**.
        - **VRVZ-240**: Statcard name → **Vođena raketa vazduh-zemlja VRVZ-240**.
            - Serbian package: **VRVZ-240** → **ВРВЗ-240**. Statcard name → **Вођена ракета ваздух-земља ВРВЗ-240**.
        - **E-24-A1**: Statcard name → **Vođena raketa vazduh-zemlja E-24-A1**.
            - Serbian package: Statcard name → **Вођена ракета ваздух-земља Е-24-А1**.
        - **Drop tank (820 liters)** → **PTB-800**. Statcard name (old and new) → **Podvyesnoj toplivnyj bak PTB-800**.
        - **Drop tank (1150 liters)** → **PTB-1150**. Statcard name → **Podvyesnoj toplivnyj bak PTB-1150**.
        - **Drop tank (2150 liters)** → **PTB-2150**. Statcard name → **Podvyesnoj toplivnyj bak PTB-2150**.
        - **120 mm L30A1 cannon** (existing and new one) → **Ordnance, B.L., 120 mm, Tk., L30A1**.
        - **4 inch/45 Mark XVI cannon** → **Mounting, H.A., Twin, Mk. XIX** with **Gun, Q.F., 4-inch, Mk. XVI**.
        - **ALARM**: Statcard name → **Air Launched Anti-Radiation Missile**.
        - **7.62 mm SM2 V1 machine gun** → **Senapan Mesin Serbaguna SM2-V2 Kaliber 7,62mm**.
        - **Type 64 HEAT** → **64 Shiki 106mm Tai Sensha Ryūdan**.
            - Mandarin package: **Type 64 HEAT** → **64式106mm対戦車りゅう弾**.
        - **Type 64 HESH** → **68 Shiki 106mm Nenchaku Ryūdan**.
            - Mandarin package: **Type 64 HESH** → **68式106mm粘着リュウ弾**.
        - **37 mm Type 76 Improved version cannon** → **PGZ1988 Shì Shuāng Guan 37 Háomi Lüdài Shì Zì Háng Gāo Pào**.
            - Mandarin package: **37 mm Type 76 Improved version cannon** → **PGZ1988式双管37毫米履带式自行高炮**.
        - **125 mm ZPT98 cannon** (the new one) → **ZPT1998 Xíng 125 Háomi Tankè Pào**.
            - Mandarin package: **125 mm ZPT98 cannon** → **ZPT1998式125毫米坦克炮**.
        - **HEI-T** (for the **PGZ88**) → **55 Shì 57 Háomi Yè Shā Liú Dàn**.
            - Full Ammunition Names package: **HEI-T** → **1955 Nián Shì 37 Háomi Gāoshè Pào Yèguāng Shāshāng Liú Dàn**.
            - Mandarin package: **HEI-T** → **55式37毫米曳杀榴弹**.
            - Full Ammunition Names pMandarin package: **HEI-T** → **1955年式37毫米高射炮曳光杀伤榴弹**.
        - **AP-T** (for the **PGZ88**) → **55 Shì 37 Háomi Yè Chuān Jia Dàn**.
            - Full Ammunition Names package: **AP-T** → **1955 Nián Shì 37 Háomi Gāoshè Pào Yèguāng Shíxīn Chuān Jia Dàn**.
            - Mandarin package: **AP-T** → **55式37毫米曳穿甲弹**.
            - Full Ammunition Names pMandarin package: **AP-T** → **1955年式37毫米高射炮曳光实心穿甲弹**.
        - **YJ-91A** → **K/AKD91**. Statcard name → **YJ91 | K/AKD91 Kòng Dì Daodàn**.
            - Mandarin package: Statcard name → **YJ91 | K/AKD91空地导弹**.
            - Full Mandarin package: Statcard name → **鹰击91 | K/AKD91空地导弹**.
        - **YJ-91** → **H/AKJ91**. Statcard name → **YJ91A | H/AKJ91 Kōng Jiàn Daodàn**. Yeah, Gaijin named them backwards.
            - Mandarin package: Statcard name → **YJ91A | H/AKJ91空舰导弹**.
            - Full Mandarin package: Statcard name → **鹰击91A | H/AKJ91空舰导弹**.
        - **YJ-91 L111** → **K/AKD91 (PRGS-4VP)**. Statcard name → **YJ91 | K/AKD91 Kòng Dì Daodàn (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-4VP)**.
            - Mandarin package: Statcard name → **YJ91 | K/AKD91空地导弹 (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-4VP)**.
            - Full Mandarin package: Statcard name → **鹰击91 | K/AKD91空地导弹 (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-4VP)**.
            - Mandarin + Russian package: Statcard name → **YJ91 | K/AKD91空地导弹 (Пассивная радиолокационная головка самонаведения ПРГС-4ВП)**.
            - Full Mandarin + Russian package: Statcard name → **鹰击91 | K/AKD91空地导弹 (Пассивная радиолокационная головка самонаведения ПРГС-4ВП)**.
        - **YJ-91 L112** → **K/AKD91 (PRGS-5VP)**. Statcard name → **YJ91 | K/AKD91 Kòng Dì Daodàn (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-5VP)**.
            - Mandarin package: Statcard name → **YJ91 | K/AKD91空地导弹 (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-5VP)**.
            - Full Mandarin package: Statcard name → **鹰击91 | K/AKD91空地导弹 (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-5VP)**.
            - Mandarin + Russian package: Statcard name → **YJ91 | K/AKD91空地导弹 (Пассивная радиолокационная головка самонаведения ПРГС-5ВП)**.
            - Full Mandarin + Russian package: Statcard name → **鹰击91 | K/AKD91空地导弹 (Пассивная радиолокационная головка самонаведения ПРГС-5ВП)**.
        - **YJ-91 L113** → **K/AKD91 (PRGS-6VP)**. Statcard name → **YJ91 | K/AKD91 Kòng Dì Daodàn (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-6VP)**.
            - Mandarin package: Statcard name → **YJ91 | K/AKD91空地导弹 (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-6VP)**.
            - Full Mandarin package: Statcard name → **鹰击91 | K/AKD91空地导弹 (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-6VP)**.
            - Mandarin + Russian package: Statcard name → **YJ91 | K/AKD91空地导弹 (Пассивная радиолокационная головка самонаведения ПРГС-6ВП)**.
            - Full Mandarin + Russian package: Statcard name → **鹰击91 | K/AKD91空地导弹 (Пассивная радиолокационная головка самонаведения ПРГС-6ВП)**.
        - **LD-10** → **LD10**. Statcard name → **LD10 Qīngxíng Jìn Chéng Fǎn Fúshè Daodàn**.
            - Mandarin package: Statcard name → **LD10轻型近程反辐射导弹**.
        - **CM-102** → **CM102**. Statcard name → **CM102 Fan Fúshè Daodàn Wuqì Xìtong**.
            - Mandarin package: Statcard name → **LD10轻型近程反辐射导弹**.
        - **6.5 mm Colt Model 15 machine gun** → **Mitragliatrice Colt da 6,5 mm modello 1915**.
        - **155 mm/41 FH 70 cannon** → **Mitragliatrice Colt da 6,5 mm modello 1915**.
        - **P3** → **P3 HE**.
        - **100 mm/55 MLE model 45 cannon** → **Canon de 100 mm/45 modèle 1945**.
        - **OFL 120 F2**:
            - Full Ammunition Names package: **OFL 120 F2** → **Cartouche à obus flèche de 120 mm modèle F2**.
        - **AS 37 C** → **AS 37 (C)**. Statcard name → **AS 37 Martel (C)**.
        - **AS 37 L** → **AS 37 (L)**. Statcard name → **AS 37 Martel (L)**.
        - **AS 37 S** → **AS 37 (S)**. Statcard name → **AS 37 Martel (S)**.
        - **AS 37 ARMAT**: Statcard name → **AS 37 ARMAT**.
        - **AGM-119A Penguin** → **Penguin MK3**. Statcard name → **Penguin MK3**.
        - **NOMADS SAM** → **National Manoeuvre Air Defence System**.
        - **JHL-3** (explosive) → **JHL3**.
    - **Kh-58U** → **Kh-58U (PRGS-58M)**. Statcard name → **izd. 112U | Upravlâyemaâ rakyeta Kh-58U (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-58M)**.
    - **Kh-58UŠK**: Statcard name → **izd. 112UŠK | Upravlâyemaâ rakyeta Kh-58UŠK**.
    - **128 mm PaK44 cannon** → **12,8cm Panzerjägerkanone 80 L/55**.
    - **Diehl Defence ML-98 | luftvärnsrobotsystem 98** → **luftvärnsrobotsystem 98**.
    - **59 Shì 57 Háomi Bèi Mào Chuān Jia Dàn**:
        - Full Ammunition Names package: **1959 Nián Shì 57 Háomi Gāoshè Pào Yè Guāng Bèi Mào Chuān Jia Dàn** → **1959 Nián Shì 57 Háomi Gāoshè Pào Yèguāng Bèi Mào Chuān Jia Dàn**.
    - **106 mm Recoilless Rifle Type 60 (B)** → **60 Shiki Shasai 106mm Mu Handō Hō B Gata**.
        - Japanese package: **106 mm Recoilless Rifle Type 60 (B)** → **60式車載106mm無反動砲B型**.
    - **2A46M-5** → **125-mm tankovaâ puška 2A46M-5**.
    - **2A46M-5-01** → **125-mm tankovaâ puška 2A46M-5-01**.
    - **120 mm Rh120 L/55 cannon** → **Bordkanone 120 mm L55**.
    - **120 mm Rh120 L/55 A1 cannon** → **Bordkanone 120 mm L55 A1**.
    - **PTB-500**: Statcard name → **Podvyesnoj toplivnyj bak PTB-500**.
    - **PTB-1500**: Statcard name → **Podvyesnoj toplivnyj bak PTB-1500**.
    - **PTB-2000**: Statcard name → **Podvyesnoj toplivnyj bak PTB-2000**.
    - **PTB-3000**: Statcard name → **Podvyesnoj toplivnyj bak PTB-3000**.
    - **PTB-5000**: Statcard name → **Podvyesnoj toplivnyj bak PTB-5000**.

### Decals:

- #### Changes:

    - **French Sports Stripes** (horrible name jesus christ) → **Marquage de l'action de l'État en mer**.
    - **Badge of VT-3 Squadron, US Navy** → **Emblem of Torpedo Squadron VT-3**.

### Sensors:

- #### Additions:

    - **AN/APG-71**
    - **AN/APQ-159(V)**
    - **AN/ASQ-213 R5 HARM**
    - **L-066**
    - **L-081 A**
    - **L-081 B**
    - **L-081 C**
    - **L-086**
    - **JL-10AG**
    - **WA316LD (Type 74)**

- #### Changes:

    - **AN/APG-71** → **Radar Set, AN/APG-71**.
    - **AN/APQ-159(V)** → **Radar Set, AN/APQ-159(V)**.
    - **AN/ASQ-213 R5 HARM** → **AN/ASQ-213 (R5)**. Statcard name → **AN/ASQ-213 HARM Targeting System (Release 5)**.
    - **L-066**: Statcard name → **Kontyejnyernaâ stancziâ radiotyekhničyeskoj razvyedki L-066 "V'ûga"**.
    - **L-080 A** → **L-080**. Statcard name → **Kontyejnyernaâ stancziâ radiotyekhničyeskoj razvyedki L-080 "Fantasmagoriâ-A"**.
    - **L-081 B** → **L-080**. Statcard name → **Kontyejnyernaâ stancziâ radiotyekhničyeskoj razvyedki L-081 "Fantasmagoriâ-B"**.
    - **L-081 C** → **Fantasmagoriâ-S**. Statcard name → **Kontyejnyernaâ stancziâ radiotyekhničyeskoj razvyedki "Fantasmagoriâ-S"**.
    - **L-086**: Statcard name → **Kontyejnyernaâ stancziâ radiotyekhničyeskoj razvyedki L-086 "V'ûga-17"**.
    - **AN/APG-66(V)3** → **AN/APG-63(V)3**.
    - **JL-10AG** → **JL-10AG Xìliè Shèjí Miáozhun Léidá**.
        - Mandarin package" **JL-10AG** → **JL-10AG系列射击瞄准雷达**.
    - **WA316LD (Type 74)** → **WA316LD**.

### Engines:

- #### Additions:

    - **R1830-43**
    - **J57-P-13**
    - **F124-GA-200**
    - **AI-222-25**
    - **RD-33MK**
    - **Merlin-46**
    - **Merlin-72**
    - **Merlin-73**
    - **Astazou XVIG**

- #### Changes:

    - **R1830-43** → **R-1830-43**.
    - **AI-222-25** → **Dvigatyel' AI-222-25**.
    - **RD-33MK** → **Dvigatyel' RD-33MK**.
    - **Merlin-46** → **R.M. 6.S. | Merlin Mk. 46**.
    - **Merlin-72** → **R.M. 8.S.M. | Merlin Mk. 72**.
    - **Merlin-73** → **R.M. 8.S.M. | Merlin Mk. 73**.
    - **Rolls-Royce R.M. 11S | Merlin Mk. 77** → **R.M. 11.S. | Merlin Mk. 77**.

## 1.17.04 - 6-05-2026

### Vehicles:

- #### Additions:

    - **KV-8**

- #### Changes:

    - **KV-8**: Statcard name → **Kirovskij zavod Narkomata tankovoj promyšlyennosti v gorodye Čyelâbinskye (Zavod № 100) | Ob"yekt 228 | Tank KV-8**.
    - **F6C (1976)** → **F6C (Oct, 1976)**. Statcard name → **Opytno-konstruktorskoye bûro № 155 SM-7/3 / Guóyíng Sōnglíng Jīxiè Chang | F6C Xíng Fēijī (October, 1976)**.
        - Mandarin package: Statcard name → **Opytno-konstruktorskoye bûro № 155 SM-7/3 / 国营松陵机械厂 | F6C型飞机 (October, 1976)**.
        - Mandarin + Russian package: Statcard name → **Опытно-конструкторское бюро № 155 СМ-7/3 / 国营松陵机械厂 | F6C型飞机 (October, 1976)**.
    - **K/JJH7A (prototype)** → **JH7A (1 Hào)**. Statcard name → **Xī'ān Fēijī Gōngyè (Jítuán) | JH7A Xíng Fēijī "Fēi Bào" (Yàngchē 1 Hào)**.
        - Mandarin package: **K/JJH7A (prototype)** → **JH7A (1号)**. Statcard name → **西安飞机工业 (集团) | JH7A型飞机 "飞豹" (样车1号)**.
        - Mandarin + Russian package: **K/JJH7A (prototype)** → **歼轰7A (1号)**. Statcard name → **西安飞机工业 (集团) | 歼轰7A型飞机 "飞豹" (样车1号)**.
    - **Leopard 2A4 NL**: Statcard name → **Krauss-Maffei Wegmann | Gevechtstank, Rups, Leopard 2A4 NL m/kanon 120 mm**.
    - **Leopard 2A4 NL (OTCo)**: Statcard name → **Krauss-Maffei Wegmann | Gevechtstank, Rups, Leopard 2A4 NL m/kanon 120 mm (Opleidings- en Trainingscommando)**.
    - **Leopard 2A5 NL**: Statcard name → **Krauss-Maffei Wegmann | Gevechtstank, Rups, Leopard 2A5 NL m/kanon 120 mm**.
    - **Leopard 2A6 NL**: Statcard name → **Krauss-Maffei Wegmann | Gevechtstank, Rups, Leopard 2A6 NL m/kanon 120 mm**.
    - **CV9035NL**: Statcard name → **BAE Systems Hägglunds Combat Vehicle 9035NL | Infanteriegevechtsvoertuig, Pantser, Rups, CV9035NL m/kanon 35 mm**.
    - **Chieftain 10/900** (folder) → **Chieftain, Mk. 10 / 900**.
    - Removed K/JJ, K/JJH, H/JJ, K/JQ, etc. from Chinese aircraft and replaced them with J, JH, J, JQ, etc. respectively. In the full Manadarin package, they have been replaced with Chinese characters.
    - **A-1A**: Statcard name → **AMX International AMX | A-1A**.
    - **39 M. Csaba pc. gk.**: Statcard name → **Weiss Manfréd Acél- és Fémművek | 39 M. Csaba páncélgépkocsi**.
    - **40/43 M. Zrínyi**: Statcard name → **Weiss Manfréd Acél- és Fémművek | 10,5 cm 40/43 M. Zrínyi roham tarack**.
    - **44 M. Zrínyi (sorozatvető)**: Statcard name → **Weiss Manfréd Acél- és Fémművek | 7,5 cm 44 M. Zrínyi rohamágyú (43 M. rakéta sorozatvető)**.
    - **9A35M** (Italy / Hungary): Statcard name → **Konstruktorskoye bûro točnogo mašinostroyeniâ im. A. È. Nudyel'mana | 9A35M önjáró légvédelmi rakétakomplexum "Sztrela-10M"**.
    - **MB. 5**: Statcard name → **Martin-Baker Aircraft Company MB. 5**.
    - **St.-Chamond mle. 1918** → **St-Chamond mle. 1918**.
    - **I.A.R.316-B**: Statcard name → **Société Nationale Industrielle Aérospatiale / Industria Aeronautică Română | I.A.R.316-B**.
    - **Mārut Mk I**: Statcard name → **Hindustān Ēyronōṭiks Limiṭeḍ HF-24 | Mārut Mk I**.
    - **Jaguar IS (DARIN II)**: Statcard name → **SEPECAT Jaguar IS / Hindustān Ēyronōṭiks Limiṭeḍ | Jaguar DARIN II (Stage 3) "Shamsher"**.
    - **Héja I**: Statcard name → **Officine Meccaniche Italiane / Magyar Királyi Állami Vas-, Acél- és Gépgyárak | Héja I vadászrepülőgép**.
    - Impromptu Swedish air tree rework:
        - **J 8 A**: Statcard name → **Gloster Aircraft Company SS.37 | flygplan typ J 8 A**.
        - **Iacobi's J 8 A**: Statcard name → **Gloster Aircraft Company SS.37 | Ian Iacobi's flygplan typ J 8 A**.
        - **J 6 B**: Statcard name → **Svenska Aero Jaktfalken | flygplan typ J 6 B**.
        - **J 11**: Statcard name → **Fiat Aviazione | flygplan typ J 11**.
        - **S 17 BS**: Statcard name → **Saab 17BS | flygplan typ S 17 BS**.
        - **B 17 B**: Statcard name → **Saab 17B | flygplan typ B 17 B**.
        - **B 17 A**: Statcard name → **Saab 17A | flygplan typ B 17 A**.
        - **T 2**: Statcard name → **Heinkel Flugzeugwerke | flygplan typ T 2**.
        - **B 3 C-2**: Statcard name → **Junkers Flugzeug- und Motorenwerke / Saab | flygplan typ B 3 C-2**.
        - **J 20**: Statcard name → **Officine Meccaniche Italiane | flygplan typ J 20**.
        - **J 22-1**: Statcard name → **Kungliga Flygförvaltningens Flygverkstad i Stockholm | flygplan typ J 22-1**.
        - **J 22-2**: Statcard name → **Kungliga Flygförvaltningens Flygverkstad i Stockholm | flygplan typ J 22-2**.
        - **B 18 A**: Statcard name → **Saab 18A | flygplan typ B 18 A**.
        - **B 18 B**: Statcard name → **Saab 18B | flygplan typ B 18 B**.
        - **T 18 B**: Statcard name → **Saab 18B | flygplan typ T 18 B**.
        - **T 18 B (57 mm akan m/47)**: Statcard name → **Saab 18B | flygplan typ T 18 B (57 mm automatkanon m/47)**.
        - **J 26**: Statcard name → **North American Aviation NA-122 | flygplan typ J 26**.
        - **J 26 (B-7)** → **J 26 (26001)**. Statcard name → **North American Aviation NA-104 | flygplan typ J 26 (Upplands flygflottilj (F 16), 26001 "Vit D")**.
        - **J 21 A-1**: Statcard name → **Saab 21A-1 | flygplan typ J 21 A-1**.
        - **J 21 A-2**: Statcard name → **Saab 21A-2 | flygplan typ J 21 A-2**.
        - **A 21 A-3 (1952)**: Statcard name → **Saab 21A-3 | flygplan typ A 21 A-3 (1952)**.
        - **J 29 A** → **J 29 A (1951)**. Statcard name → **Saab 29A | flygplan typ J 29 A Tunnan**.
        - **A 29 B**: Statcard name → **Saab 29B | flygplan typ A 29 B Tunnan**.
        - **J 29 D (Alt. 2)** → **J 29 D (alt. 2)**. Statcard name → **Saab 29D | flygplan typ J 29 D Tunnan (alt. 2)**.
        - **J 29 F**: Statcard name → **Saab 29F | flygplan typ J 29 F Tunnan**.
        - **SK 60 B**: Statcard name → **Saab 105 | flygplan typ SK 60 B**.
        - **Saab 105 G** → **Saab 105G**.
        - **Saab 105 Ö** (Austria) → **Saab 105Ö**.
        - **J 28 B (1953)**: Statcard name → **de Havilland Aircraft Company D.H. 100 | flygplan typ J 28 B (1953)**.
        - **VA**: Statcard name → **de Havilland Aircraft Company D.H. 100 | VA "Vamppi"**.
        - **J 32 B**: Statcard name → **Saab 32B | flygplan typ J 32 B Lansen**.
        - **J 32 A**: Statcard name → **Saab 32A | flygplan typ J 32 A Lansen**.
        - **J 32 A (F 17)**: Statcard name → **Saab 32A | flygplan typ J 32 A Lansen (Blekinge flygflottilj (F 17))**.
        - **J 34**: Statcard name → **Hawker Aircraft P.1067 | flygplan typ J 34**.
        - **J 35 A-1** → **J 35 A (kort)**. Statcard name → **Saab 35A | flygplan typ J 35 A Draken "Adam kort"**.
        - **J 35 D**: Statcard name → **Saab 35D | flygplan typ J 35 D Draken**.
        - **JA 37 C**: Statcard name → **Saab 37C | flygplan typ JA 37 C Viggen**.
        - **JA 37 D**: Statcard name → **Saab 37D | flygplan typ JA 37 D Viggen**.
        - **JA 37 DI**: Statcard name → **Saab 37DI | flygplan typ JA 37 DI Viggen**.
        - **JA 37 DI (F 21)**: Statcard name → **Saab 37DI | flygplan typ JA 37 DI Viggen (Norrbottens flygflottilj (F 21))**.
        - **AJ 37**: Statcard name → **Saab 37 | flygplan typ AJ 37 Viggen**.
        - **AJS 37**: Statcard name → **Saab 37 | flygplan typ AJS 37 Viggen**.
        - **DKS (1993)**: Statcard name → **Saab 35XS / Valmet | DKS "Silitysrauta" (1993)**.
        - **F-35 (WDNS)**: Statcard name → **Saab 35XD | F-35 Draken (Weapon Delivery and Navigation System)**.
        - **JAS 39 A (Cobra)**: Statcard name → **Saab 39 Gripen A | flygplan typ JAS 39 A Gripen (Cobra)**.
        - **JAS 39 C (Cobra)**: Statcard name → **Saab 39 Gripen C | flygplan typ JAS 39 C Gripen (Cobra)**.
        - **JAS 39 D (Cobra)**: Statcard name → **Saab 39 Gripen D | flygplan typ JAS 39 D Gripen (Cobra)**.
        - **JAS 39 E**: Statcard name → **Saab 39 Gripen E | flygplan typ JAS 39 E Gripen**.
    - **Lago I**: Statcard name → **Landsverk Lago I**.
    - **strv m/42 EH**: Statcard name → **Landsverk Lago IV | stridsvagn m/42 EH**.
    - **strv m/42 TM (DT)**: Statcard name → **Landsverk Lago II | stridsvagn m/42 TM (Delat Torn)**.
    - **U SH 405 (204GK)** → **U SH (204GK)**. Statcard name → **Landsverk + Unimog SH (20 mm Belt-Feed Gun Type 204GK)**.
    - **U SH 405 (Typ 3Z 8DLa)** → **U SH (Typ 3Z 8DLa)**. Statcard name → **Landsverk + Unimog SH (Typ 3Z 8DLa)**.
    - **Tiger B (Fgst.Nr. 6)** (Sweden): Statcard name → **Henschel & Sohn | Panzerkampfwagen Tiger Ausf. B mit frühem Turm (Sd.Kfz. 182) (Fgst.Nr. 280006) "Königstiger"**.
    - **Tiger B (Fgst.Nr. 15)**: Statcard name → **Henschel & Sohn | Panzerkampfwagen Tiger Ausf. B (Sd.Kfz. 182) (Fgst.Nr. 280015)**.
    - **pbv 302A (Rb 56)** → **pbv 302A (rbs 56)**. Statcard name → **Hägglund & Söner | pansarbandvagn 302A (robotsystem 56)**.
    - **UDES 33 / pbv 302** (folder) → **UDES 33 / pbv 302A**.
    - **strv 81 (C III)**: Statcard name → **Royal Ordnance Factory, Leeds | stridsvagn 81 (C III)**.
    - **strv 81 (C III) (rb 52A)** (Sweden & UK / Sweden): Statcard name → **Royal Ordnance Factory, Leeds | stridsvagn 81 (C III) (robot 52A)**.

### Weaponry:

- #### Additions:

    - **ATO-41 Flamethrower**
    - **Drop tank (760 liters)** (forgot to add this for the **F6C** event)
    - **Drop tank (1140 liters)** (forgot to add this for the **F6C** event)
    - **AGM-22** (new default one)

- #### Changes:

    - **ATO-41 Flamethrower** → **Avtomatičyeskij tankovyj ognyemyet ATO-41**.
    - **Drop tank (760 liters)** → **Drop tank (760 L)**.
    - **Drop tank (1140 liters)** → **"Gondola"**.
    - **AGM-22**: Statcard name → **Air-Launched, Surface-Attack, Guided Missile, AGM-22**.

### Menu:

- #### Additions:

    - Removed the mouse click to close a statcard tip from the top of the statcard because wtf, it's a terrible and useless tip, no one asked for this and it clutters the statcard.

### Loading screens:

- #### Additions:

    - **F-6C** (forgot to add this for the **F6C** event)
    - **Spitfire LF Mk.IXc (CW)** (forgot to add this for the **Apollo's Chariot** BP)

- #### Changes:

    - **F-6C** → **F6C (Oct, 1976)**.
    - **Spitfire LF Mk.IXc (CW)** → **Smyrniotópoulos' Spitfire L.F. Mk. IX (CW)**.
    - Not a loading screen, but the "The Missile Knows Where It Is" title has been given the full text of that audio because... it was funny. Credit to... *sigh*... MiGoon Fox-3 for this idea.

## 1.17.03 - 24-04-2026

### Vehicles:

- #### Additions:

    - **IJN Suzutsuki**
    - **Spitfire LF Mk IXc** (Israel / Greece)

- #### Changes:

    - **IJN Suzutsuki** → **Suzutsuki**. Statcard name → **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo / Kure Kaigun Kōshō | Ittō Kuchikukan | Akizuki Gata Kuchikukan (F-51) | Suzutsuki (1944)**.
        - Japanese package: **IJN Suzutsuki** → **涼月**. Statcard name → **三菱重工業長崎造船所 / 呉海軍工廠 | 一等驅逐艦 | 秋月型驅逐艦 (F-51) | 涼月 (1944)**.
    - **Spitfire LF Mk IXc** → **Smyrniotópoulos' Spitfire L.F. Mk. IX (CW)**. Statcard name → **Vickers Supermarine Type 361 | Geórgios Smyrniotópoulos' Spitfire L.F. Mk. IX (clipped wing)**.
    - Added the missing EC **Akizuki** to the Japanese package.
    - **USS PT-95**: Statcard name → **Huckins Yacht Corporation | Huckins 78'-class Motor Torpedo Boat | USS PT-95**.
    - **USS PT-262**: Statcard name → **Huckins Yacht Corporation | Huckins 78'-class Motor Torpedo Boat | USS PT-262**.
    - **Misairu Tei 2 Gō (PG-822)**: Statcard name → **Sumitomo Jū Kikai Kōgyō | 1 Gō Gata Misairu Tei | Misairu Tei 2 Gō (PG-822)**.
    - **Tomozuru**: Statcard name → **Maizuru Kaigun Kōshō | Chidori Gata Suiraitei (F-46) | Tomozuru (1944)**.
    - **Harukaze (DD-101)**: Statcard name → **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Kō Gata Goeikan | Harukaze Gata Goeikan (F-101) | Harukaze (DD-101)**.
    - **Yūgure (DD-184)**: Statcard name → **Boston Navy Yard / Ishikawajima Jū Kōgyō | Kō Gata Goeikan | Airake Gata Goeikan | Yūgure (DD-184)**.
    - **Isuzu**: Statcard name → **Uraga Senkyo / Kure Kaigun Kōshō | Nitō Junyōkan | Nagara Gata Junyōkan (C-33) | Isuzu (1944)**.
    - **MC 485**: Statcard name → **Fr. Lürssen Werft, Bau-Nr. 12860 | Motosiluranti Tipo Lürssen S 26 | MC 485**.
    - Removed manufacturer names from EC vessels because their long names show in combat.
    - Reclassified the long distance names of a bunch of Italian coastal fleet vessels to match what Italy classified them as.
    - Changed every instance of "caniteri", the incorrectly used plural form, to "cantiere" for Italian naval manufacturers.
    - **Bi-17 Ji** (Israel): Statcard name → **Boeing Airplane Company Model 299P | Bi-17 Degem Ji Mivṣar Me'ofef**.
        - Hebrew package: Statcard name → **Boeing Airplane Company Model 299P | בי-17 דגם ג׳י מבצר מעופף**.
    - **B-52H-140-BW (1979)**: Statcard name → **Boeing Airplane Company Model 464-261 | B-52H-140-BW Stratofortress (Project Jolly Well) (Project Rivet Ace) (AN/ASQ-151) (Project Quick Start) (AN/ALT-32 (SALT II-compliant))**.
    - **Z-2** → **USS Z-2**. Statcard name → **Fincantieri Marinette Marine | Landing Craft, Mechanized, (Mk. 6) (Flamethrower) "Zippo" | USS Z-2**.
    - **Yeryevan** → **Yerevan**.
    - **HMS Spey (K 246)**: Statcard name → **Smiths Dock Co. / Sri Lanka Navy Dockyard | River-class | HMS Spey (K 246) (1944)** (it accidentally said "Sir Lanka").
    - **HMS Orsay (J 450) (Q.F., 4-inch, Mk. V)** → **HMS Orsay (J 450)**. The statcard name has remained the same, this is just simplifying the short name.
    - **HMS Kent / Norfolk** (folder) → **HMS Kent / Norfolk / London**.
    - **M4A3E8(76)W**: Statcard name → **United States Army Ordnance Department | G-104 | Tank, Medium, M4A3E8(76)W Sherman**.
    - **HSTV(L)**: Statcard name → **AAI Corperation | High Survivability Test Vehicle (Lightweight)**.
    - **M1A1HC**: Statcard name → **General Dynamics Land Systems | Tank, Combat, Full Tracked, 120mm Gun, M1A1 Abrams, Heavy Common**.
    - **M1A1HC** (Senrai Maidens, *sigh*): Statcard name → **General Dynamics Land Systems | Tank, Combat, Full Tracked, 120mm Gun, M1A1HC Abrams, Heavy Common «Kate»**.
    - **M1097A2 (AN/MPQ-64)**: Statcard name → **Raytheon Technologies Corporation | Truck, Utility: Heavy Variant, 4x4, M1097A2 (Radar Set, AN/MPQ-64 Sentinel)**.
    - **300 GD (AN/MPQ-64)**: Statcard name → **Mercedes-Benz G-Class 300 GD (Radar Set, AN/MPQ-64 Sentinel)**.
    - **SC-1**: Statcard name → **Curtiss-Wright Corporation Model 97B | SC-1 Seahawk**.
    - **YF-5A-NO**: Statcard name → **Northrop Corporation N-156F | YF-5A-NO Freedom Fighter**.
    - **F-5C-NO**: Statcard name → **Northrop Corporation N-156F | F-5C-NO Skoshi Tiger**.
    - **F-5E-3-NO**: Statcard name → **Northrop Corporation F-5-21 | F-5E-3-NO Tiger II**.
    - **F-105D-31-RE**: Statcard name → **Republic Aviation Corporation AP-63-31 | F-105D-31-RE Thunderchief**.
    - **He 112 V5**: Statcard name → **Heinkel Flugzeugwerke | He 112 V5**.
    - **He 112 A-0**: Statcard name → **Heinkel Flugzeugwerke | He 112 A-0**.
    - **He 112 B-0**: Statcard name → **Heinkel Flugzeugwerke | He 112 B-0**.
    - **T 2**: Statcard name → **Heinkel Flugzeugwerke | T 2**.
    - **Alpha Jet A** (Germany): Statcard name → **Avions Marcel Dassault-Breguet Aviation + Dornier Flugzeugwerke | Alpha Jet A**.
    - **Alpha Jet E** (France): Statcard name → **Avions Marcel Dassault-Breguet Aviation + Dornier Flugzeugwerke | Alpha Jet E**.
    - **SMS König**: Statcard name → **Kaiserliche Werft Wilhelmshaven, Bau-Nr. 33 | Linienschiff König-Klasse | SMS König (1917)**.
    - **Mackensen**: Statcard name → **Blohm & Voss, Bau-Nr. 240 | großer Kreuzer Mackensen-Klasse | Mackensen**.
    - **Ersatz Yorck**: Statcard name → **Stettiner Maschinenbau Actien-Gesellschaft Vulcan, Bau-Nr. 35 | großer Kreuzer Ersatz Yorck-Klasse | Ersatz Yorck**.
    - **Scharnhorst**: Statcard name → **Kriegsmarinewerft Wilhelmshaven, Bau-Nr. 125 | Schlachtschiff Scharnhorst-Klasse | Scharnhorst (1943)**.
    - **Gneisenau**: Statcard name → **Deutsche Werke Kiel, Bau-Nr. 235 / Deutsche Werke Gotenhafen | Schlachtschiff Scharnhorst-Klasse | Gneisenau (1943)**.
    - **Bismarck**: Statcard name → **Blohm & Voss, Bau-Nr. 509 / Seebahnhof Pier | Schlachtschiff Bismarck-Klasse | Bismarck (1941)**.
    - **Litvâk's Yak-1**: Statcard name → **Opytno-konstruktorskoye bûro № 115 | Lidiâ Vladimirovna Litvâk's Samolyet Yak-1**.
    - **F-84F-51-GK (Ṭayeset 200)**: Statcard name → **Republic Aviation Corporation AP-23M | F-84F-51-GK Thunderstreak (Ṭayeset 200)**.
        - Hebrew package: Statcard name → **Republic Aviation Corporation AP-23M | (טייסת 200) F-84F-51-GK Thunderstreak**.
    - **F-84F-51-GK (EC 1/1)**: Statcard name → **Republic Aviation Corporation AP-23M | F-84F-51-GK Thunderstreak (Escadron de Chasse 1/1 "Corse")**.

## 1.17.02 - 16-04-2026

### Vehicles:

- #### Additions:

    - "Lion of Peshwar" additions:
        - **F-6C** (Pakistan)

- #### Changes:

    - **F-6C** → **F6C (1976)**. Statcard name → **Opytno-konstruktorskoye bûro № 155 SM-7/3 / Guóyíng Sōnglíng Jīxiè Chang | F6C Xíng Fēijī (August, 1976)** (it specifies August to differentiate it from the October fit later that year).
        - Mandarin package: Statcard name → **Opytno-konstruktorskoye bûro № 155 SM-7/3 / 国营松陵机械厂 | F6C型飞机 (August, 1976)**.
        - Mandarin + Russian package: Statcard name → **Опытно-конструкторское бюро № 155 СМ-7/3 / 国营松陵机械厂 | F6C型飞机 (August, 1976)**.
    - **A-6E (TRAM)** → **A-6E (WCSI)**. Statcard name → **Grumman Aerospace Corporation G-128S | A-6E Intruder (Weapons Control System Improvement)**.
    - **B-52H-140-BW (1974)** → **B-52H-140-BW (1979)**. Statcard name → **Boeing Airplane Company Model 464-261 | B-52H-140-BW Stratofortress (Project Jolly Well) (Project Rivet Ace) (AN/ASQ-151) (Project Quick Start) (AN/ALT-32)**.
    - **9K79** (AI) (event) → **9P129**. Statcard name → **Taktičyeskij rakyetnyj komplyeks 9P129 "Točka"**.
    - **KPz Leopard 1 A1 A1 (Rh120 L44)** → **Leopard 1 (MPI)**. Statcard name → **Krauss-Maffei Wegmann / Rheinmetall Defense Engineering Main Battle Tank Leopard 1 (Maximum Product Improvement)**.
    - **Zaḥalad 20 mm (Do-Kani)** → **Zaḥalad Ṣriḥon Du-Kani**. Statcard name → **White Motor Company | Zaḥeli Lemeḥeṣah Dizel Ṣriḥon Du-Kani 20 mm**.
        - Hebrew package: **זחל״ד 20 מ״מ (דו-קני)** → **Zaḥalad Ṣriḥon Du-Kani**. Statcard name → **White Motor Company | Zaḥeli Lemeḥeṣah Dizel Ṣriḥon Du-Kani 20 mm**.
    - **Magaḥ 6B**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M60 A1 RISE | Ṭank Magaḥ 6 Bet**.
        - Hebrew package: Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M60 A1 RISE טנק מגח 6ב | טנק**.
    - **Magaḥ 6B Gal**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M60 A1 RISE | Ṭank Magaḥ 6 Bet Gal**.
        - Hebrew package: Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M60 A1 RISE טנק מגח 6ב גל | טנק**.
    - **Magaḥ 6B Gal Baṭaš**: Statcard name → **Chrysler Defense / ha-Ta'asiah ha-Ṣva'it Mif'al Slavin | Ṭank M60 A1 RISE | Ṭank Magaḥ 6 Bet Gal Baṭaš**.
        - Hebrew package: Statcard name → **התעשייה הצבאית מפעל סלבין / Chrysler Defense | M60 A1 RISE טנק מגח 6ב גל בט״ש | טנק**.
    - **Merkavah 4B "LIC"** → **Merkavah 4B Baṭaš (2006)**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Merkavah Siman 4 Bet Baṭaš (2006)**.
        - Hebrew package: **"LIC" מרכבה 4ב** → **מרכבה 4ב בט״ש**. Statcard name → **טנק מרכבה סימן 4ב בט״ש | מרכז שיקום ואחזקה 7000**.
    - **Merkavah 4B / B "LIC"** (folder) → **Merkavah 4B / B Baṭaš**.
        - Hebrew package: **"LIC" מרכבה 4ב / 4ב** → **מרכבה 4ב / 4ב ש״טב**.
    - Corrected a missing space in the Hebrew package statcard name for the **Merkavah 4M**.
    - **Mi-35P** (Japan / Indonesia): Statcard name → **Moskovskij vyertolëtnyj zavod im. M. L. Milâ | Mi-35P**.
    - **UH-1B** (Japan):
        - Japanese package: Statcard name → **Bell Helicopter Company / 富士重工業 | UH-1B多用途ヘリコプター「ひよどり」**.
    - **12 Senchi Ji Hō** → **12 Sanchi Jisō Hō**. Statcard name → **Kaigun Kansei Honbu Dai 1 Bu | 12 Sanchi Jisō Hō**.
        - Japanese package: **十二糎自走** → **十二糎自走砲**. Statcard name → **艦政本部第一部 | 十二糎自走砲**.
    - **12 Senchi Hō Sen** → **12 Sanchi Hō Sen**. Statcard name → **Kaigun Kansei Honbu Dai 1 Bu | 12 Sanchi Hō Sensha**.
        - Japanese package: Statcard name → **艦政本部第一部 | 十二糎砲戦車**.
    - **Chi To**: Statcard name → **Mitsubishi Jū Kōgyō | Shisei 4 Shiki Chū Sensha | Chi To**.
        - Japanese package: Statcard name → **三菱重工業 | 試製四式中戦車 | チト**.
    - **Na To**:
        - Japanese package: Statcard name → **第四陸軍技術研究所 | 試製七糎半対戦車自走砲 | ナト**.
    - **M4A3E8** (Japan): Statcard name → **Detroit Arsenal Tank Plant | M4A3E8 Sensha "Shāman"**.
        - Japanese package: Statcard name → **Detroit Arsenal Tank Plant | M4A3E8戦車「シャーマン」**.
    - **Tiger E (mitte)** (Japan): Statcard name → **Henschel & Sohn | Sd.Kfz. 181 | Panzerkampfwagen Tiger Ausf. E (mitte)**.
    - **60APC (ATM-1)** (Japan): Statcard name → **Mitsubishi Jū Kōgyō | 60 Shiki Sōkō Sha (ATM-1)**.

### Weaponry:

- #### Changes:

    - Corrected the display of the statcard name of the **PL12AE** ([Report](https://github.com/Addysaurus/lang_modding/issues/146)).
    - **AIM-9P-3** → **AIM-9P-1**.

## 1.17.01 - 07-04-2026

- All Hungarian postwar aircraft have been reworked. I would like to greatly thank [atta26hu](https://forum.warthunder.com/u/atta26hu) for help with this. It would not have been possible without him. With this, all Hungarian vehicles have now been reworked!

### Vehicles:

- #### Additions:

    - "Nuclear Thunder" additions:
        - **B-52H**
        - **A-10A** (event)
        - **A-7E** (event)
        - **A-6E TRAM** (event)
        - **F-4E Phantom II** (event)
        - **Tu-95M**
        - **MiG-23MLD** (event)
        - **Su-24M** (event)
        - **Su-25T** (event)
        - **AN/TPS-59 acquisition radar** (AI) (event)
        - **"CWAR" SAM "HAWK" acquisition radar** (AI) (event) (jesus christ that name is pain)
        - **AN/MPQ-53 SAM "Patriot" target tracking radar** (AI) (event) (so this really is how they're gonna format these now. these and buk)
        - **AN/MPQ-46 SAM "HAWK" target tracking radar** (AI) (event) (painpainpain)
        - **M270 MLRS** (AI) (event)
        - **MGM-52 "Lance" tactical ballistic missile** (AI) (event)
        - **"Patriot" SAM M901 launcher** (AI) (event)
        - **"HAWK" SAM M192 launcher** (AI) (event)
        - **M939** (AI) (event)
        - **M978** (AI) (event)
        - **55Zh6 "Nebo" acquisition radar** (AI) (event)
        - **5N64S SAM "S-300" acquisition radar** (AI) (event)
        - **5N63S "S-300" SAM target tracking radar** (AI) (event)
        - **9K37 "BUK", Target acquisition and designation system 9S18** (AI) (event)
        - **9A52-2 "Smerch" MLRS** (AI) (event)
        - **9K79 "Tochka" tactical ballistic missile** (AI) (event)
        - **"S-300" SAM 5P85SE launcher** (AI) (event)
        - **9K37 "BUK", Transporter erector launcher and radar 9A310** (AI) (event)
        - **KAMAZ-4310** (AI) (event)

- #### Changes:

    - "Nuclear Thunder" changes:
        - **B-52H** → **B-52H-140-BW (1974)**. Statcard name → **Boeing Airplane Company Model 464-261 | B-52H-140-BW Stratofortress (Project Jolly Well) (Project Rivet Ace) (AN/ASQ-151) (Project Quick Start)**.
        - **A-10A** (event) → **A-10A (1979)**. Statcard name → **Fairchild Industries, Fairchild Republic Divison | A-10A Thunderbolt II "Warthog" (1979)**.
        - **A-7E** (event) → **A-7E-4-CV**. Statcard name → **LTV Aerospace, Vought Aeronautics Division | A-7E-4-CV Corsair II**.
        - **A-6E TRAM** (event) → **A-6E (TRAM)**. Statcard name → **Grumman Aerospace Corporation G-128S | A-6E Intruder (Target Recognition and Attack Multi-Sensor)**.
        - **F-4E Phantom II** (event) → **F-4E-48-MC**. Statcard name → **McDonnell Douglas Corporation Model 98HO | F-4E-48-MC Phantom II**.
        - **Tu-95M**: Statcard name → **Zavod № 18 im. Vorošilova | izd. VM | Samolyet Tu-95M**.
        - **MiG-23MLD** (event): Statcard name → **Moskovskoye aviaczionnoye proizvodstvyennoye ob"yedinyeniye | izd. 23-18 | MiG-23MLD**.
        - **Su-24M** (event) → **Su-24M2**. Statcard name → **Kompaniâ «Sukhoj» | izd. T-6M2 | Samolyet Su-24M2**.
        - **Su-25T** (event): Statcard name → **Ulan-Udènskij aviaczionnyj zavod | izd. T-8M | Su-25T "Grač"**.
        - **AN/TPS-59 acquisition radar** (AI) (event) → **AN/TPS-59**. Long name → **Radar Set, Lightweight, 3D, AN/TPS-59**.
        - **"CWAR" SAM "HAWK" acquisition radar** (AI) (event) → **AN/MPQ-55**. Long name → **Radar Set, AN/MPQ-55 Continuous Wave Acquisition Radar**.
        - **AN/MPQ-53 SAM "Patriot" target tracking radar** (AI) (event) → **AN/MPQ-53**. Long name → **Radar Set, Semitrailer Mounted: AN/MPQ-53**.
        - **AN/MPQ-46 SAM "HAWK" target tracking radar** (AI) (event) → **AN/MPQ-46**. Long name → **Radar Set, AN/MPQ-46**.
        - **M270 MLRS** (AI) (event) → **M270**. Long name → **Launcher, Rocket, Armored Vehicle Mounted: M270**.
        - **MGM-52 "Lance" tactical ballistic missile** (AI) (event) → **M752**. Long name → **Carrier, Guided Missile Equipment: Self-Propelled, M752**.
        - **"Patriot" SAM M901 launcher** (AI) (event) → **M901**. Long name → **Launching Station, Guided Missile, Semitrailer Mounted: M901**.
        - **"HAWK" SAM M192 launcher** (AI) (event) → **M192**. Long name → **Launcher, Zero Length, Guided Missile, Semitrailer Mounted: M192**.
        - **M939** (AI) (event): Long name → **Truck, Chassis: 5-Ton, 6x6, M939**.
        - **M978** (AI) (event): Long name → **Truck, Tank: Fuel Servicing, 8x8, 2,500 gal, HEMTT, M978**.
        - **55Zh6 "Nebo" acquisition radar** (AI) (event) → **55Ž6**. Long name → **Radiolokaczionnaâ stancziâ 55Ž6 «Nyebo»**.
        - **5N64S SAM "S-300" acquisition radar** (AI) (event) → **5N64S**. Long name → **Radiolokator obnaružyeniâ 5N64S**.
        - **5N63S "S-300" SAM target tracking radar** (AI) (event) → **5N63S**. Long name → **Komandnyj punkt 5N63S**.
        - **9K37 "BUK", Target acquisition and designation system 9S18** (AI) (event) → **9S18**. Long name → **Stancziâ obnaružyeniâ i czyelyeukazaniâ 9S18 "Kupol"**.
        - **9A52-2 "Smerch" MLRS** (AI) (event) → **9A52-2**. Long name → **Boyevaâ mašina 9A52-2 "Smyerč-M"**.
        - **9K79 "Tochka" tactical ballistic missile** (AI) (event) → **9K79**. Long name → **Taktičyeskij rakyetnyj komplyeks 9K79 "Točka"**.
        - **"S-300" SAM 5P85SE launcher** (AI) (event) → **5P85S**. Long name → **Samokhodnaâ ognyevaâ ustanovka 5P85S** (definitely didn't spend too much time figuring this out for a name you'll never see).
        - **9K37 "BUK", Transporter erector launcher and radar 9A310** (AI) (event) → **9A310**. Long name → **Samokhodnaâ ognyevaâ ustanovka 9A310 "Buk"**.
    - Hungarian postwar aircraft rework:
        - **Il-10 (1947)**: Statcard name → **Zavod № 18 | Il-10 Párduc repülőgép (1947)**.
        - **Tu-2Sz-59**: Statcard name → **Aviaczionnyj zavod № 23 | Tu-2Sz széria 59 repülőgép**.
        - **Jak-9P**: Statcard name → **Zavod № 153 | Jak-9P repülőgép**.
        - **Il-28**: Statcard name → **Aviaczionnyj zavod № 30 | Il-28 repülőgép**.
        - **MiG-15bisz** → **MiG-15Bisz**. Statcard name → **Aviaczionnyj zavod № 153 SD | MiG-15Bisz repülőgép**.
        - **MiG-17PF**: Statcard name → **Gor'kovskij aviaczionnyj zavod im. S. Ordžonikidzye | MiG-17PF repülőgép**.
        - **Szu-22M3**: Statcard name → **Komsomol'skij-na-Amurye aviaczionnyj zavod im. Û. A. Gagarina | Szu-22M3 repülőgép**.
        - **MiG-21MF**: Statcard name → **Gor'kovskij aviaczionnyj zavod im. S. Ordžonikidzye | MiG-21MF repülőgép**.
        - **MiG-21bisz** → **MiG-21Bisz**. Statcard name → **Gor'kovskij aviaczionnyj zavod im. S. Ordžonikidzye | MiG-21Bisz repülőgép**.
        - **MiG-21MF / bisz** (folder) → **MiG-21MF / Bisz**.
        - **MiG-23MF**: Statcard name → **Moskovskij mašinostroityel'nyj zavod «Znamâ Truda» | MiG-23MF repülőgép**.
        - **MiG-29 (9-12B)** → **MiG-29**. Statcard name → **Nižyegorodskij gosudarstvyennyj aviaczionnyj zavod «Sokol» | MiG-29 Fulcrum-A repülőgép**.
        - **JAS 39 C EBS HU**: Statcard name → **Saab 39 Gripen C | JAS 39 C EBS HU Gripen repülőgép**.
        - **Mi-24D**: Statcard name → **Aviaryemontnyj zavod № 116 | Mi-24D helikopter**.
        - **Mi-24P**: Statcard name → **Aviaczionnaâ proizvodstvyennaâ ob"yedinyeniye «Progryess» im. N. I. Sazykina | Mi-24P helikopter**.
        - **Mi-24V**: Statcard name → **Aviaczionnaâ proizvodstvyennaâ ob"yedinyeniye «Progryess» im. N. I. Sazykina | Mi-24V helikopter**.
    - **A-10A (1979)**: Statcard name → **Fairchild Industries, Fairchild Republic Divison | A-10A Thunderbolt II "Warthog" (1979)**.
    - **A-10A (1983)**: Statcard name → **Fairchild Industries, Fairchild Republic Divison | A-10A Thunderbolt II "Warthog" (1983)**.
    - **A-10C**: Statcard name → **Fairchild Industries, Fairchild Republic Divison / Lockheed Martin Systems Integration - Owego | A-10C Thunderbolt II "Warthog"**.
    - **A-7D-8-CV**: Statcard name → **LTV Aerospace, Vought Aeronautics Division | A-7D-8-CV Corsair II**.
    - **A-7E-4-CV**: Statcard name → **LTV Aerospace, Vought Aeronautics Division | A-7E-4-CV Corsair II**.
    - **A-7K-CV**: Statcard name → **Vought Corporation | A-7K-CV Corsair II**.
    - **B.JT.1K**: Statcard name → **Vought Corporation | Ekhrụxng Bin Jomtī Bæb Thī 1K**.
        - Thai package: Statcard name → **Vought Corporation | เครื่องบินโจมตีแบบที่ ๑ก**.
    - **A-6E (TRAM)**: Statcard name → **Grumman Aerospace Corporation G-128S | A-6E Intruder (Target Recognition and Attack Multi-Sensor)**.
    - **MiG-23MLD**: Statcard name → **Moskovskoye aviaczionnoye proizvodstvyennoye ob"yedinyeniye | izd. 23-18 | MiG-23MLD**.
    - **Su-25T**: Statcard name → **Ulan-Udènskij aviaczionnyj zavod | izd. T-8M | Su-25T "Grač"**.
    - Added the missing long distance (_2) name to **Verdun (X 33)**.
    - **MiG-29M**: Statcard name → **Nižyegorodskij gosudarstvyennyj aviaczionnyj zavod «Sokol» | izd. 9-15 | Samolyet MiG-29M**.
    - **MiG-29 Sniper**: Statcard name → **Mikoân i Guryevič / Aerostar + Elbit Systems | MiG-29 Sniper**.
    - **Re.2005 (9-12087A)**: Statcard name → **Officine Meccaniche Italiane | Re.2005 Sagittario (MM.495) (9-12087A)**.
    - Corrected the roundel in the statcard name of the **3 Shì Zhàn 1 Xíng**.
    - **P-38L-1-LO** (Taiwan): Statcard name → **Lockheed Corporation Model 422-87-23 | P-38L-1-LO Xíng Qūzhú Jī "Shuāng Shēn Jī"**.
        - Mandarin package: Statcard name → **Lockheed Corporation Model 422-87-23 | P-38L-1-LO型驅逐機「雙身機」**.
    - **F-51D-20-NA** (Taiwan): Statcard name → **North American Aviation NA-122 | F-51D-20-NA Xíng Qūzhú Jī "Yěma Jī"**.
        - Mandarin package: Statcard name → **North American Aviation NA-122 | F-51D-20-NA型驅逐機「野馬機」**.
    - **P4Y-2** (Taiwan): Statcard name → **Consolidated Vultee Aircraft Corporation Model 100 | P4Y-2 Xíng Xúnluó Jī**.
        - Mandarin package: Statcard name → **Consolidated Vultee Aircraft Corporation Model 100 | P4Y-2型巡邏機**.
    - **Dù 2S-44** (China):
        - Mandarin package: Statcard name → **Czyentral'noye konstruktorskoye bûro № 29 | 杜2S-44型飞机**.
        - Mandarin + Russian package: Statcard name → **Центральное конструкторское бюро № 29 | 杜2С-44型飞机**.
    - **Yīěr 10** → **Yīěr 10 (1947)**.
    - **Yīěr 28 (1947)** (China) → **Yīěr 28**. The 1947 date was a typo left over by accident from when I copied the entry for the Il-10 to do the Il-28 in our spreadsheet.
    - **Migé 15 Bisī** (China): Statcard name → **Opytno-konstruktorskoye bûro № 155 SD | Migé 15 Bisī Xíng Fēijī**.
        - Mandarin package: Statcard name → **Opytno-konstruktorskoye bûro № 155 SD | 米格15比斯型飞机**.
        - Mandarin + Russian package: Statcard name → **Опытно-конструкторское бюро № 155 СД | 米格15比斯型飞机**.
    - **I-307** (China): Statcard name → **Opytno-konstruktorskoye bûro № 155 | izd. FR | I-307**.
    - **F-104A-25-LO** (Taiwan): Statcard name → **Lockheed Corporation Model 83 | F-104A-25-LO Xíng Zhàndòu Jī "Xīng Shì Zhàndòu Jī"**.
        - Mandarin package: Statcard name → **Lockheed Corporation Model 83 | F-104A-25-LO型戰鬥機「星式戰鬥機」**.
    - **F-104G-10-LO** (Taiwan): Statcard name → **Lockheed Corporation Model 83 | F-104G-10-LO Xíng Zhàndòu Jī "Xīng Shì Zhàndòu Jī"**.
        - Mandarin package: Statcard name → **Lockheed Corporation Model 83 | F-104G-10-LO型戰鬥機「星式戰鬥機」**.
    - **J7II**: Statcard name → **Opytno-konstruktorskoye bûro № 155 / Guóyíng 132 Chang | J7II Xíng Fēijī**.
    - **F5** (North Korea): Statcard name → **Opytno-konstruktorskoye bûro № 155 / Guóyíng Sōnglíng Jīxiè Chang | Chugyeokgi 《F5》**.
        - Mandarin package: Statcard name → **Opytno-konstruktorskoye bûro № 155 / 国营松陵机械厂 | Chugyeokgi 《F5》**.
        - Mandarin + Russian package: Statcard name → **Опытно-конструкторское бюро № 155 / 国营松陵机械厂 | Chugyeokgi 《F5》**.
    - **Sū 30MKK** (China): Statcard name → **Kompaniâ «Sukhoj» | Sū 30MKK Xíng Fēijī**.
        - Mandarin package: Statcard name → **Kompaniâ «Sukhoj» | 苏30MKK型飞机**.
        - Mandarin + Russian package: Statcard name → **Компания «Сухой» | 苏30MKK型飞机**.
    - **PAO «Kompaniâ Sukhoj»** (manufacturer) → **Kompaniâ «Sukhoj»** in the Mandarin & Mandarin + Russian packages for all the **K/JJ11**s.
    - **JF-17 Block I**:
        - Mandarin package: Statcard name → **成都飞机工业集团 + Pākistān Aironāṭikal Kampḷiks | JF-17 Block I Thunder**.
    - **Z19**: Statcard name → **Hā'ěrbīn Fēijī Gōngyè (Jítuán) | Z19 Xíng Wuzhuāng Zhíshēngjī "Hēi Xuànfēng"**.
    - **Z19E**: Statcard name → **Hā'ěrbīn Fēijī Gōngyè (Jítuán) | Z19E Xíng Wuzhuāng Zhíshēngjī "Hēi Xuànfēng"**.
    - **Z10**: Statcard name → **Chānghé Fēijī Gōngyè (Jítuán) | Z10 Xíng Wuzhuāng Zhíshēngjī "Yuān"**.
    - **Z10ME-02**: Statcard name → **Chānghé Fēijī Gōngyè (Jítuán) | Z10ME-02 Xíng Wuzhuāng Zhíshēngjī "Pīlìhuǒ"**.
    - **Z10 (2018)**: Statcard name → **Chānghé Fēijī Gōngyè (Jítuán) | Z10 Xíng Wuzhuāng Zhíshēngjī "Pīlìhuǒ" (2018)**.
    - **LVT (ZiS-2)** (USA / China): Statcard name → **Food Machinery Corporation | LVT Shuilù Tankè (ZiS-2 obr. 1941 g.)**.
    - **PT-76** (China): Statcard name → **Vsyerossijskij naučno-isslyedovatyel'skij institut transportnogo mašinostroyeniâ (VNII-100) | Ob"yekt 740 | PT-76 obr. 1953 g.**.
        - Mandarin + Russian package: Statcard name → **Всероссийский научно-исследовательский институт транспортного машиностроения (ВНИИ-100) | Объект 740 | Плавающий танк ПТ-76 обр. 1953 г.**.
    - **211 (4 Hào) (63 Shì)**: Statcard name → **Xīnán Chēliàng Zhìzào Chang | 211 Shuilù Tankè (Yàng Chē 4 Hào) (1963 Nián Shì 85 Háomi Tankè Pào)**.
        - Mandarin + Russian package: Statcard name → **西南车辆制造厂 | 211水陆坦克 (样车4号) (1963年式85毫米坦克炮)**.
    - **T-62 (57-go Po.)**: Statcard name → **Opytno-konstruktorskoye bûro № 520 | Ob"yekt 166 | T-62 obr. 1964 g. (57-go Pogranotryada)**.
        - Mandarin + Russian package: Statcard name → **Опытно-конструкторское бюро № 520 | Объект 166 | Танк Т-62 обр. 1964 г. (57-го Погранотряда)**.
    - **ZTZ88A**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ122G | ZTZ1988A Shì Zhu Zhàn Tankè** (it accidentally said WZ122G and ZTZ1988A).
    - **ZTZ96A**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ122R | ZTZ1996A Shì Zhu Zhàn Tankè** (it accidentally said WZ122H and ZTZ1996).
    - **PTZ89**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WA371 | PTZ1989 Shì 120 Háomi Zìxíng Fan Tankè Pào** (it accidentally said PGZ2009).
    - **Jiàn 1 Fáng Fēi Xì**: Mid-distance name → **Jiàn 1 Fáng Fēi Xì** (it accidentally was duplicated and said **Jiàn 1 Fáng Fēi XìJiàn 1 Fáng Fēi Xì**).
    - **al-Khālid I**: Statcard name → **Zhōngguó Běifāng Gōngyè Gōngsī / Hēvī Inḍasṭrīz Ṭaksalā | al-Khālid I Ṭaink**.
    - **9A331-1** (China): Statcard name → **Naučno-proizvodstvyennoye ob"yedinyeniye Antyej | Boyevaâ mašina 9A331-1**.
    - Made capitalization consistent across ground vehicle long distance names (**Light tank** → **Light Tank**, **Medium tank** → **Medium Tank**, etc.).
    - **Thịp 16** → **B.Kh.11**. Statcard name → **Curtiss-Wright Corperation Hawk Model 75N | Ekhrụxng Bin Khạb Lị Bæb Thī 11** (**Thịp 16** / **ไทป์ ๑๖** was the old name).
        - Thai package: **ไทป์ ๑๖** → **บ.ข.๑๑**. Statcard name → **Curtiss-Wright Corperation Hawk Model 75N | เครื่องบินขับไล่แบบที่ ๑๑**.
    - **B.J.3**: Statcard name → **Curtiss-Wright Corporation Model 84G | Ekhrụxng Bin Jomtī Bæb Thī 3**.
        - Thai package: Statcard name → **Curtiss-Wright Corporation Model 84G | เครื่องบินโจมตีแบบที่ ๓**.
    - **B.Kh.16**: Statcard name → **Republic Aviation Corporation AP-23 | Ekhrụxng Bin Khạb Lị Bæb Thī 16**. It somehow had the manufacturer before as North American Rockwell because that apparrently got accidentally transposed into it over a year ago from the unused Thai OV-10C Bronco in our spreadsheet, which was made by North American Rockwell, and is one line above it in our sheet.
        - Thai package: Statcard name → **Republic Aviation Corporation AP-23 | เครื่องบินขับไล่แบบที่ ๑๖**.
    - **B.Kh.20**: Statcard name → **Saab 39 Gripen C | Ekhrụxng Bin Khạb Lị Bæb Thī 20**.
        - Thai package: Statcard name → **Saab 39 Gripen C | เครื่องบินขับไล่แบบที่ ๒๐**.
    - **F14** (USA / Iran): Statcard name → **Grumman Aerospace Corporation G-303 | F14 Tāmkat**.
        - Farsi package: Statcard name → **Grumman Aerospace Corporation G-303 | تامکت F14**.
    - **44 psv KW 1 A**: Statcard name → **Kirovskij zavod | Ps. 271-1 | 44 tonnin panssarivaunu KW 1 A "Klimi"**.
    - **44 psv KW 1 B**: Statcard name → **Kirovskij zavod | Ps. 272-1 | 44 tonnin panssarivaunu KW 1 B "Klimi"**.
    - **15 psv T 50**:
        - Finnish Ps. Designator package: **15 psv T 50** → **Ps. 183-1**.
    - **M24** (Sweden / Denmark): Statcard name → **Cadillac Motor Car Division | Tank, Light, M24 Chaffee**.
    - **Bi-17 Ji** (Israel): Statcard name → **Boeing Airplane Company | Bi-17 Degem Ji Mivṣar Me'ofef**.
    - **'Organ (Mis 29)**: Statcard name → **Avions Marcel Dassault | M.D.450B 'Organ (Ṭayeset 113 "Ṭayeset Haṣar'ah", Mis 29)**.
    - Added the missing roundel to the statcard name of the **A-4N** (Israel).
    - **F-84F-51-GK (EC 1/1)** (France / Israel): Statcard name → **Republic Aviation Corporation AP-23 | F-84F-51-GK Thunderstreak (Escadron de Chasse 1/1 "Corse")**.
    - **F-84F-51-GK (Ṭayeset 200)** (Israel): Statcard name → **Republic Aviation Corporation AP-23 | F-84F-51-GK Thunderstreak (Ṭayeset 200)**.
    - **Kfir Block 60** (Israel / Colombia): Statcard name → **ha-Ta'asiah ha-'Avirit le-Yisra'el Kfir Block 60**.
        - Hebrew package: **Kfir Block 60** (Israel / Colombia): Statcard name → **Kfir Block 60 התעשייה האווירית לישראל**.
    - **MD 500/'Orev** (Israel) → **500 MD/'Orev**. Statcard name → **Hughes Helicopters 500 MD | 500 MD/'Orev Defender "Lahaṭuṭ"** (fr this time, I forgot to actually do it last update).
    - **AH-1Q** (Israel): Statcard name → **Bell Helicopter Company Model 209 | AH-1Q Ṣefa' Bet** (fr this time, I forgot to actually do it last update).
    - **AH-64D** (Israel):
        - Hebrew package: Statcard name → **Boeing Rotorcraft Systems | שרף AH-64D** (manufacturer corrected).
    - **Magaḥ 7G**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Magaḥ 7 Gimel** (fr this time, I forgot to actually do it last update).
    - **Magaḥ 6B Gal**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M60 A1 E2 | Ṭank Magaḥ 6 Bet Gal** (fr this time, I forgot to actually do it last update).
    - **Ḥoveṭ**: Statcard name → **General Electric Company | Tomat Nem M163 | Tomat Nem Ḥoveṭ**.
        - Hebrew package: Statcard name → **General Electric Company | M163 תומ״ת נ״מ חובט | תומ״ת נ״מ**.
    - **Maḥbeṭ**: Statcard name → **General Electric Company / ha-Ta'asiah ha-'Avirit le-Yisra'el | Tomat Nem M163 | Tomat Nem Maḥbeṭ**.
        - Hebrew package: Statcard name → **התעשייה האווירית לישראל / General Electric Company | M163 תומ״ת נ״מ מחבט | תומ״ת נ״מ**.
    - **M47 RKM** (Italy / Israel): Statcard name → **Detroit Arsenal / ha-Ta'asiah ha-Ṣva'it + 'Ordan Ta'ashiyot Matekhet Viṣikot Pledah M47 RKM**.
        - Hebrew package: Statcard name → **M47 RKM התעשייה הצבאית + אורדן תעשיות מתכת ויציקות פלדה / Detroit Arsenal**.
    - **Merkavah 2B (early)** (USA / Israel) → **Merkavah 2B (late)**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Merkavah Siman 2 Bet (late)** (it was supposed to be late the whole time but accidentally was set as early when I was copying from the Israeli tree **Merkavah 2B (early)**.).
    - Corrected the ordering of the manufacturers for the **Ṭiran 4** and **Ṭiran 4 Š (early)** in the Hebrew and Hebrew + Russian packages.
    - **SPYDER MFU AiO SR**: Statcard name → **Rafa'el Me'rkot le-Ḥimah Mitkadmot SPYDER Missile Firing Unit All-in-One Short Range**.
        - Hebrew package: Statcard name → **SPYDER Missile Firing Unit All-in-One Short Range רפאל מערכות לחימה מתקדמות**.
    - **Hagiri's A5M4**: Statcard name → **Mitsubishi Jū Kōgyō | 96 Shiki 4 Gō Kanjō Sentōki 4 Gata | Matsuo Hagiri's A5M4**.
        - Japanese package: Statcard name → **三菱重工業 | 九六式四号艦上戦闘機四型 | 羽切松雄のA5M4**.
    - **Tada's Ki 61-I Hei**: Statcard name → **Kawasaki Kōkūki Kōgyō | 3 Shiki Sentōki 1 Gata Hei | Takeichi Tada's Ki 61-I Hei "Hien"**.
        - Japanese package: Statcard name → **川崎航空機工業 | 三式戦闘機一型丙 | 多田武一のキ61-I丙「飛燕」**.
    - Corrected an accidental extra quote in the American **Ki 43-II (early)**.
        - Japanese package: **Ki 43-II (early)** → **キ43-II (early)**. Statcard name → **中島飛行機 | 一式戦闘機二型 | キ43-II「隼」(early)**.
    - **Ki 61-I Otsu** (USA):
        - Japanese package: **Ki 61-I Otsu** → **キ61-I乙**. Statcard name → **川崎航空機工業 | 三式戦闘機一型乙 | キ61-I乙「飛燕」**.
    - **A6M2 (21 Gata)** (USA):
        - Japanese package: **A6M2 (21 Gata)** → **A6M2 (二一型)**. Statcard name → **三菱重工業 | 零式艦上戦闘機二一型 | A6M2「零戦」 "Akutan Zero"**.
    - **Me 210 A-1** → **Me 210 A-1 (lang)**.
    - **P-51C-11-NT** (Japan) → **North American Aviation NA-103 | P-51C-11-NT Mustang «Evalina»**.
    - **B-17E (early)** (Japan) → **Boeing Airplane Company Model 299O | B-17E Flying Fortress (Sperry No. 645705-D)**.
    - **R2Y2-G (11 Gata)**: Statcard name → **Yokosuka Kaigun Kōshō | Shisei Keiun Kai 11 Gata | R2Y2-G**.
        - Japanese package: Statcard name → **横須賀海軍工廠 | 試製景雲改一一型 | R2Y2-G**.
    - **R2Y2-G (22 Gata)**: Statcard name → **Yokosuka Kaigun Kōshō | Shisei Keiun Kai 22 Gata | R2Y2-G**.
        - Japanese package: Statcard name → **横須賀海軍工廠 | 試製景雲改二二型 | R2Y2-G**.
    - **R2Y2-G (32 Gata)**: Statcard name → **Yokosuka Kaigun Kōshō | Shisei Keiun Kai 32 Gata | R2Y2-G**.
        - Japanese package: Statcard name → **横須賀海軍工廠 | 試製景雲改三二型 | R2Y2-G**.
    - **9A317M**: Statcard name → **Naučno-isslyedovatyel'skij institut priborostroyeniâ im. V. V. Tikhomirova (NIIP) | Samokhodnaâ ognyevaâ ustanovka 9A317M "Buk-M3"** (somehow, I'm not exactly sure how, the Buks ended up beyond fucked).
    - **9S18M3**: Statcard name → **Naučno-isslyedovatyel'skij institut priborostroyeniâ im. V. V. Tikhomirova (NIIP) | Stancziâ obnaružyeniâ i czyelyeukazaniâ "Kupol-M3"**.

### Weaponry:

- #### Additions:

    - **23 mm AM-23 cannon**
    - **RN-28**
    - **RN-40**
    - **RDS-37**
    - **B61 (5 kt)**
    - **B61 (30 kt)**
    - **B28**
    - **B83**
    - **AGM-45B-10**
    - **AGM-88A**
    - **RIM-24B**
    - **MIM-104B**
    - **MIM-23B**
    - **M26A2** (launcher)
    - **M26A2** (rocket)
    - **Kh-25MP** (2 of them)
    - **Kh-25MPU**
    - **Kh-27PS** (2 of them)
    - **Kh-58U** (4 of them but they all have the same name irl)
    - **Kh-58UShK**
    - **Kh-59**
    - **9M55F** (launcher)
    - **9M55F** (rocket)
    - **9M79**
    - **9M38M1**
    - **5V55R**
    - **M117 750 lb**
    - **M117 AIR 750 lb**
    - **MK84 2000 lb**
    - **PBXN-107** (explosive type)
    - **FAB-5000M-54**
    - **FAB-9000**

- #### Changes:

    - **23 mm AM-23 cannon** → **9-A-037 | 23-mm sistyema oboronityel'nogo pušyečnogo vooružyeniâ PV-23-Tu-95**.
    - **RN-28** → **RN28**. Statcard name → **Spyeczial'naâ aviabomba RN28**.
    - **RN-40** → **RN40**. Statcard name → **Spyeczial'naâ aviabomba RN40**.
    - **RDS-37**: Statcard name → **Spyeczial'naâ boyevaâ čast' RDS-37**.
    - **B61 (5 kt)** → **B61-10 (5 kt)**. Statcard name → **B61 Mod 10**.
    - **B61 (30 kt)** → **B61-8 (30 kt)**. Statcard name → **B61 Mod 8**.
    - **B61-8** (the old one): Statcard name → **B61 Mod 8**.
    - **B28** → **B28Y5**. Statcard name → **B28Y5**.
    - **B83**: Statcard name → **B83**.
    - **AGM-45B-10**: Statcard name → **Air-Launched, Surface-Attack, Guided Missile, AGM-45B-10 Shrike**.
    - **AGM-88A**: Statcard name → **Air-Launched, Surface-Attack, Guided Missile, AGM-88A High-Speed Anti-Radiation Missile**.
    - **RIM-24B**:
        - Full Ammunition Names package: **RIM-24B** → **Ship-Launched, Intercept-Aerial, Guided Missile, RIM-24B Tartar**.
    - **MIM-104B**:
        - Full Ammunition Names package: **MIM-104B** → **Guided Missile, Intercept-Aerial, MIM-104B**.
    - **MIM-23B**:
        - Full Ammunition Names package: **MIM-23B** → **Guided Missile, Intercept-Aerial, MIM-23B**.
    - **MGM-52** → **MGM-52C**.
        - Full Ammunition Names package: **MGM-52** → **Guided Missile, Surface Attack, MGM-52C Lance**.
    - **M26A2** (launcher): Statcard name → **Rocket Pod, 298mm: M26A2**.
    - **M26A2** (rocket):
        - Full Ammunition Names package: Statcard name → **Rocket, 227mm, M26A2**.
    - **Kh-25MP** (the 1st one) → **Kh-25MP (PGRS-1VP)**. Statcard name → **izd. 711 | Upravlâyemaâ rakyeta Kh-25MP (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-1VP)**.
    - **Kh-25MP** (the 2nd one) → **Kh-25MP (PGRS-2VP)**. Statcard name → **izd. 712 | Upravlâyemaâ rakyeta Kh-25MP (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-2VP)**.
    - **Kh-25MPU**: Statcard name → **Upravlâyemaâ rakyeta Kh-25MPU**.
    - **Kh-27PS** (the 1st one) → **Kh-27PS (PGRS-1VP)**. Statcard name → **izd. 721 | Upravlâyemaâ rakyeta Kh-27PS (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-1VP)**.
    - **Kh-27PS** (the 2nd one) → **Kh-27PS (PGRS-2VP)**. Statcard name → **izd. 722 | Upravlâyemaâ rakyeta Kh-27PS (Passivnaâ radiolokaczionnaâ golovka samonavyedyeniâ PRGS-2VP)**.
    - **Kh-58U**: Statcard name → **izd. 112U | Upravlâyemaâ rakyeta Kh-58U**.
    - **Kh-58UShK** → **Kh-58UŠK**. Statcard name → **izd. 112U | Upravlâyemaâ rakyeta Kh-58UŠK**.
    - **Kh-59**: Statcard name → **izd. D-9 | Upravlâyemaâ rakyeta Kh-59**.
    - **9M55F** (launcher) → **9P614**. Statcard name → **Apparatura puska 9P614**.
    - **9M55F** (rocket):
        - Full Ammunition Names package: **9M55F** → **300-mm ryeaktivnyj snarâd 9M55F**.
    - **9M79**:
        - Full Ammunition Names package: **9M79** → **Taktičyeskaâ ballističyeskaâ rakyeta 9M79**.
    - **9M38M1**:
        - Full Ammunition Names package: **9M38M1** → **Zyenitnaâ upravlâyemaâ rakyeta 9M38M1**.
    - **5V55R** → **V-500R**.
        - Full Ammunition Names package: **5V55R** → **Zyenitnaâ upravlâyemaâ rakyeta 5V55R**.
    - **M117 750 lb** → **M117**. Statcard name → **Bomb, 750lb, GP, M117**.
    - **M117 AIR 750 lb** → **M117 (MAU-91A/B)**. Statcard name → **Bomb, 750lb, GP, M117 (MAU-91A/B)**.
    - **MK84 2000 lb** → **Mk 84 Mod 0**. Statcard name → **Bomb, 2000lb, GP, Mk 84 Mod 0**.
    - **FAB-5000M-54**: Statcard name → **5000-kg aviabomba FAB-5000M-54**.
    - **FAB-9000**: Statcard name → **9000-kg aviabomba FAB-9000**.
    - The **85-1 Shì 125 Háomi Chuān Jia Dàn** now actually displays correctly, instead of still displaying as **125-I** because I forgot to remove the old entry.
    - **Flab.-Mg. 29** → **Fl.-Mg. 29**. Statcard name → **7,5 mm Flugzeug-Maschinengewehr 29**.
    - **Flab.-D.-Mg. 29** → **Beob.-D.-Mg. 29**. Statcard name → **7,5 mm Beobachter-Doppel-Maschinengewehr 29**.
    - **H.S.-Flz.F.Kan. 45** → **FF.-K. 45**. Statcard name → **7,5 mm Beobachter-Doppel-Maschinengewehr 29**.
    - **H.S.-Flz.M.Kan. 45** → **FM.-K. 45**. Statcard name → **20 mm Flugzeugmotor-Kanone 45**.

### Infantry weaponry:

- #### Additions:
    
    - **SCAR-L**

- #### Changes:

    - **M249**: Statcard name → **FN America | Machine Gun, 5.56 mm, M249 "Para"**.
    - **M11** → **M11/9mm**. Statcard name → **Cobray Company M11/9mm Submachine Gun**.
    - **SCAR-L** → **Mk 16 Mod 0**. Statcard name → **FN America SCAR-L | Rifle, 5.56mm, Mk 16 Mod 0**.
    - **M7** → **XM5**. Statcard name → **Sig Sauer Next Generation Squad Weapon-Rifle | Rifle, 6.8mm, XM5**.
    - **AK-12**: Statcard name → **Konczyern «Kalašnikov» | 6P70M | 5,45-mm avtomat Kalašnikova AK-12 (2020)**.

### Sensors:

- #### Additions:
    
    - **AN/MPQ-61**
    - **Phantasmagoria-A**
    - **Phantasmagoria-B**

- #### Changes:

    - **AN/MPQ-61** → **Radar Set, High Power, AN/MPQ-61**.
    - **Phantasmagoria-A** → **L-080**. Statcard name → **Kontyejnyernaâ L-080 "Fantasmagoriâ-A"**. I hate this thing, it drives me crazy, and it has cost me so much time that idc anymore. It'll get redone later.
    - **Phantasmagoria-B** → **L-081**. Statcard name → **Kontyejnyernaâ L-081 "Fantasmagoriâ-B"**.
    - **AN/MPQ-64 Sentinel** → **Radar Set, AN/MPQ-64 Sentinel**.
    - The **BOX-3** countermeasure pod for the **A 32 A** has been *temporarily* renamed to just **Chaff**. This will be changed back, but as of time of writing, Gaijin has decided that the B-52H and Tu-95M are using that same 50 mm file. If/when this is fixed, it will be corrected.

### Engines:

- #### Additions:
    
    - **TF33-P-3**
    - **Kuznezov** (manufacturer)
    - **NK-12M**

- #### Changes:

    - **Kuznezov** (manufacturer) → **Gosudarstvyennyj Soûznyj opytnyj zavod № 276**.
    - **NK-12M** → **Motor NK-12M**.

### Sensors:

- #### Additions:
    
    - **AN/MPQ-61**
    - **Phantasmagoria-A**
    - **Phantasmagoria-B**
    - **StrikeShield**

- #### Changes:

    - **AN/MPQ-61** → **Radar Set, High Power, AN/MPQ-61**.
    - **Phantasmagoria-A** → **L-080**. Statcard name → **Kontyejnyernaâ L-080 "Fantasmagoriâ-A"**. I hate this thing, it drives me crazy, and it has cost me so much time that idc anymore. It'll get redone later.
    - **Phantasmagoria-B** → **L-081**. Statcard name → **Kontyejnyernaâ L-081 "Fantasmagoriâ-B"**.
    - **AN/MPQ-64 Sentinel** → **Radar Set, AN/MPQ-64 Sentinel**.

### Loading screens:

- #### Additions:
    
    - **Tu-95M** (loading screen)
    - **Tu-95M** (profile header)

## 1.17.00 - 23-03-2026

This update completely reworks every Israeli vehicle and weapon in the game. New Hebrew and Hebrew-Russian combination packages have been introduced, as well as a new Full Ammunition Names Ukrainian package. Additionally, all Hungarian WWII aircraft have been reworked. I would like to greatly thank [atta26hu](https://forum.warthunder.com/u/atta26hu) for help with this. It would not have been possible without him.

### Vehicles:

- ### Additions:

    - Update "Ninth Wave" additions:
        - **F-16C PoBIT**
        - **F/A-18** (folder)
        - **AH-64A** (killstreak)
        - **M1296**
        - **USS Helm**
        - **USS Oklahoma**
        - **Me 210A-1**
        - **Alpha Jet A (JaboG 41)** (Germany)
        - **Sd.Kfz.234/2 "Biene"**
        - **sWaTrgIng**
        - **S-61**
        - **Z52**
        - **MiG-29 (9-12)**
        - **MiG-29M (9-15)**
        - **MiG-29** (folder)
        - **Mi-35M** (killstreak)
        - **T-64B/80B** (folder)
        - **Pantsir-SM-SV**
        - **TK-126**
        - **F-111/Tornado** (folder)
        - **F/A-18** (UK / Australia) (folder)
        - **F/A-18F** (UK / Australia)
        - **G6/Tortoise** (folder)
        - **AS90**
        - **GBT 155**
        - **MTB-379**
        - **Me 210 V22**
        - **F-15J** (Japan) (folder)
        - **F-5/F-16** (Japan / Thailand) (folder)
        - **AH-64DJP (AT)**
        - **Ho-Ni II**
        - **Ho-Ro/Ni** (folder)
        - **BTR-3E1** (Japan / Thailand)
        - **IJN Tade**
        - **IJN Kagero**
        - **J-15T**
        - **ZTZ96B**
        - **Ba.65 A.80**
        - **WM-21**
        - **Héja I**
        - **Héja II**
        - **WM-23**
        - **Me 210 Ca-1**
        - **Me 210 Ca-1 39M**
        - **Me 410 Ca** (Italy / Hungary) (folder)
        - **Fw 190 F-8** (Italy / Hungary)
        - **Centauro II (P)**
        - **RN Saetta**
        - **RN Vincenzo Gioberti**
        - **Verdun**
        - **F-16A** (Sweden / Norway)
        - **JAS39D**
        - **JAS39** (folder)
        - **T-50** (Sweden / Finland)
        - **Kurnass/Baz** (folder)
        - **Barak II/Sufa**
        - **Eitan (P)**

- #### Changes:

    - Update "Ninth Wave" changes"
        - **F-16C PoBIT** → **F-16C-52Q-MC (PoBIT)**. Statcard name → **Lockheed Martin Corporation | F-16C-52Q-MC Fighting Falcon (Post Block Integration Team)**.
        - **F/A-18** (folder) → **F/A-18A-18 / C-52**.
        - **AH-64A** (killstreak): Statcard name → **McDonnell Douglas Helicopter Systems | Helicopter, Attack, AH-64A Apache**.
        - **M1296** → **M1296 ICVD**. Statcard name → **General Dynamics Land Systems | Combat Vehicle, Infantry, Dragoon, M1296**.
        - **USS Helm** → **USS Helm (DD-388)**. Statcard name → **Norfolk Naval Shipyard / Mare Island Naval Shipyard | Bagley-class Destroyer | USS Helm (DD-388) (1944)**.
        - **USS Oklahoma** → **USS Oklahoma (BB-37)**. Statcard name → **New York Shipbuilding Corporation / Philadelphia Naval Shipyard | Nevada-class Battleship | USS Oklahoma (BB-37) (1929)**.
        - **Me 210A-1** → **Me 210 A-1**. Statcard name → **Messerschmitt | Me 210 A-1**.
        - **Alpha Jet A (JaboG 41)** (Germany): Statcard name → **Avions Marcel Dassault-Breguet Aviation + Dornier Flugzeugwerke | Alpha Jet A (Jagdbombergeschwader 41)**.
        - **Sd.Kfz.234/2 "Biene"** → **s.Pz.Spw. (Kw.K. 39/1) (Pz.A.A. 20)**. Statcard name → **Büssing-NAG | schwerer Panzerspähwagen mit 5cm Kw.K. 39/1 L/60 (Sd.Kfz. 234/2) (20. Panzer-Division, 20. Panzer-Aufklärungs-Abteilung)**.
        - **sWaTrgInf**: Statcard name → **ARTEC + Rheinmetall Landsysteme Boxer Combat Reconnaissance Vehicle | schwerer Waffenträger Infanterie**.
        - **S-61** → **S 61**. Statcard name → **Fr. Lürssen Werft, Bau-Nr. 12854 | Schnellboot (S 54-61) | S 61**.
        - **Z52** → **Z 52**. Statcard name → **Deutsche Schiff- und Maschinenbau A.G. "Weser" | Zerstörer Typ 1944 | Z 52**.
        - **MiG-29 (9-12)**: Statcard name → **Moskovskoye aviaczionnoye proizvodstvyennoye ob"yedinyeniye | izd. 9-12 | Samolyet MiG-29**.
        - **MiG-29M (9-15)** → **MiG-29M**. Statcard name → **Aviastroityel'nyj zavod «Sokol» | izd. 9-15 | Samolyet MiG-29M**.
        - **MiG-29** (folder) → **MiG-29 (9-12) / (9-13)**.
        - **Mi-35M** (killstreak) → **Mi-24VM**. Statcard name → **Rostovskij vyertolëtnyj proizvodstvyennyj komplyeks «Rostvyertol» imyeni B. N. Slûsarâ | Vyertolyet Mi-24VM**.
        - **T-64B/80B** (folder) → **T-64BV / 80B**.
        - **Pantsir-SM-SV** → **Panczir'-SM-SV**. Statcard name → **Konstruktorskoye bûro priborostroyeniâ | Zyenitnyj rakyetno-pušyečnyj komplyeks "Panczir'-SM-SV"**. It doesn't have a normal style Russian name because we absolutely cannot find this thing's GRAU index so we're relegated to Panczir'-SM-SV.
        - **TK-126**: Statcard name → **Zavod № 640 | Torpyednyj katyer proyekt 19-OK | TK-126 (1944)**.
        - **F-111/Tornado** (folder) → **F-111F / Tornado G.R. Mk. 1**.
        - **F/A-18** (UK / Australia) (folder) → **F/A-18A / A (HUG 2.4)**.
        - **F/A-18F** (UK / Australia) → **F/A-18F-2-MC**. Statcard name → **Boeing Defense, Space & Security | F/A-18F-2-MC Super Hornet**.
        - **G6/Tortoise** (folder) → **G6-45 / Tortoise**.
        - **AS90** → **L131**. Statcard name → **Vickers Shipbuilding and Engineering | Gun Equipment, 155 mm, L131**.
        - **GBT 155** → **SP 155**. Statcard name → **Vickers Shipbuilding and Engineering SP 155**.
        - **MTB-379** → **HMS MTB 379**. Statcard name → **Vosper & Co. | Vosper 73 ft-class | HMS MTB 379**.
        - **Me 210 V22** → **Me 210 V22 (D.B. 601 F). Statcard name → **Messerschmitt / Kawasaki Kōkūki Kōgyō Akashi Kōjō | Me 210 V22 (D.B. 601 F)**.
            - Japanese package: Statcard name → **Messerschmitt / 川崎航空機工業明石工場 | Me 210 V22 (D.B. 601 F)**.
        - **F-15J** (Japan) (folder) → **F-15J (C4) / J(M)**.
        - **F-5/F-16** (Japan / Thailand) (folder) → **B.Kh.18Kh (2014) / 19**.
            - Thai package: **F-5/F-16** (Japan / Thailand) (folder) → **บ.ข.๑๘ข (2014) / ๑๙**.
        - **AH-64DJP (AT)** → **AH-64D (3 Tai Sen Heri)**. Statcard name → **Boeing Rotorcraft Systems AH-64DJP / Fuji Jū Kōgyō + Sojitz Kabushiki Gaisha | AH-64D Sentō Herikoputā "Apatchi Rongubou" (Dai 3 Tai Sensha Herikoputā Tai)**.
            - Japanese package: **AH-64DJP (AT)** → **AH-64D (3対戦ヘリ)**. Statcard name → **Boeing Rotorcraft Systems AH-64DJP / 富士重工業 + 双日株式会社 | AH-64D戦闘ヘリコプター「アパッチロングボウ」 (第3対戦車ヘリコプター隊)**.
        - **Ho-Ni II** → **Ho Ni II (early)**. Statcard name → **Rikugun Yasen Hōhei Gakkō | 1 Shiki 10 Senchi Jisō Hō | Ho Ni II (early)**.
            - Japanese package: **Ho-Ni II** → **ホニII (early)**. Statcard name → **陸軍野戦砲兵学校 | 一式十糎自走砲 | ホニII (early)**.
        - **Ho-Ro/Ni** (folder) → **Ho Ro / Ni II**.
            - Japanese package: **Ho-Ro/Ni** (folder) → **ホロ / ニII**.
        - **BTR-3E1** → **Bīthīxār 3 Xī 1**. Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova | Roth Kerāa Lo Yāng Bīthīxār 3 Xī 1**.
            - Thai package: **BTR-3E1** → **บีทีอาร์ ๓ อี ๑**. Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova | รถเกราะล้อยาง บีทีอาร์ ๓ อี ๑**.
            - Ukrainian package: Statcard name → **Харківське конструкторське бюро з машинобудування ім. O. O. Морозова | Roth Kerāa Lo Yāng Bīthīxār 3 Xī 1**.
            - Thai + Ukrainian package: **BTR-3E1** → **บีทีอาร์ ๓ อี ๑**. Statcard name → **Харківське конструкторське бюро з машинобудування ім. O. O. Морозова | รถเกราะล้อยาง บีทีอาร์ ๓ อี ๑**.
        - **IJN Tade** → **Tade**. Statcard name → **Fujinagata Zōsensho | Nitō Kuchikukan | Tade Gata Kuchikukan (F-37) | Tade**.
            - Japanese package: **IJN Tade** → **蓼**. Statcard name → **藤永田造船所 | 二等驅逐艦 | 樅型驅逐艦 (F-37) | 蓼**.
        - **IJN Kagero** → **Kagerō**. Statcard name → **Maizuru Kaigun Kōshō / Kure Kaigun Kōshō | Ittō Kuchikukan | Kagerō Gata Kuchikukan (F-49) | Kagerō (1943)**.
            - Japanese package: **IJN Kagero** → **陽炎**. Statcard name → **舞鶴海軍工廠 / 呉海軍工廠 | 一等驅逐艦 | 陽炎型驅逐艦 (F-49) | 陽炎 (1943)**.
        - **J-15T** → **H/JJ15T**. Statcard name → **Shěnyáng Fēijī Gōngyè (Jítuán) | H/JJ15T Xíng Fēijī "Fēi Shā"**.
            - Mandarin package: Statcard name → **沈阳飞机工业 (集团) | H/JJ15T型飞机 "飞鲨"**.
        - **ZTZ96B** → **ZTZ96B (2017)**. Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ122 | ZTZ1996B Shì Zhǔ Zhàn Tankè (2017)**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WZ122 | ZTZ1996B式主战坦克 (2017)**.
        - **Ba.65 A.80** → **Ba. 65 (A. 80)**. Statcard name → **Società Italiana Ernesto Breda | Ba. 65 (A. 80 R.C. 41)**.
        - **WM-21** → **W.M.21**. Statcard name → **Weiss Manfréd Acél- és Fémművek | W.M.21 Sólyom közelfelderítő**.
        - **Héja I**: Statcard name → **Reggiane Officine Meccaniche Italiane / Magyar Királyi Állami Vas-, Acél- és Gépgyárak | Héja I vadászrepülőgép**.
        - **Héja II**: Statcard name → **Magyar Királyi Állami Vas-, Acél- és Gépgyárak | Héja II vadászrepülőgép**.
        - **WM-23** → **W.M.23**. Statcard name → **Weiss Manfréd Acél- és Fémművek | W.M.23 Ezüst Nyíl vadászrepülőgép**.
        - **Me 210 Ca-1**: Statcard name → **Messerschmitt / Dunai Repülogépgyár | Me 210 Ca-1 nehéz vadászrepülőgép**.
        - **Me 210 Ca-1 39M** → **Me 210 Ca-1 (36 M.)**. Statcard name → **Messerschmitt / Dunai Repülogépgyár | Me 210 Ca-1 nehéz vadászrepülőgép (4 cm 36 M. légvédelmi gépágyú)**.
        - **Me 210 Ca** (Italy / Hungary) (folder) → **Me 210 Ca-1 / 1 (36 M.)**.
        - **Fw 190 F-8** (Italy / Hungary): Statcard name → **Focke-Wulf Flugzeugbau | Fw 190 F-8 vadászrepülőgép**.
        - **Centauro II (P)** → **Centauro II 120**. Statcard name → **Consortium Iveco-Oto Melara | Centauro II 120 (Guardian H3)**.
        - **RN Saetta** → **Saetta (SA)**. Statcard name → **Cantiere navale del Tirreno di Riva Trigoso / Cantieri navali riuniti di Palermo | Cacciatorpediniere Classe Freccia | Saetta (SA) (1942)**.
        - **RN Vincenzo Gioberti** → **Vincenzo Gioberti (GB)**. Statcard name → **Odero-Terni-Orlando Cantieri di Livorno / Cantiere navale di Castellammare di Stabia | Cacciatorpediniere Classe Alfredo Oriani | Vincenzo Gioberti (GB) (1942)**.
        - **Verdun** → **Verdun (X 33)**. Statcard name → **Ateliers et chantiers de la Loire / Arsenal de Sidi-Abdallah | Contre-torpilleur de la classe Guépard | Verdun (X 33) (1941)**.
        - **F-16A** (Sweden / Norway) → **F-16A-10-CF**. Statcard name → **General Dynamics Corporation | F-16A-10-CF Fighting Falcon**.
        - **JAS39D** → **JAS 39 D (Cobra)**. Statcard name → **Saab 39 D | JAS 39 D Gripen (Cobra)**.
        - **JAS39** (folder) → **JAS 39 A / C**.
        - **T-50** (Sweden / Finland) → **15 psv T 50**. Statcard name → **Lyeningradskij gosudarstvyennyj zavod № 174 im. K. Ye. Vorošilova | Ps. 183-1 | 15 tonnin panssarivaunu T 50 "Pikku-Sotka"**.
        - **Kurnass/Baz** (folder) → **F-4E Kurnas 2000 / F-15A-18**.
            - Hebrew package: **Kurnass/Baz** (folder) → **15A-18 / 2000 קורנס F-4E**.
        - **Barak II/Sufa** (folder) → **F-16D-40 / I**.
        - **Eitan (P)** → **'Eitan Ṣariaḥ**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Nagmaš 'Eitan im Ṣariaḥ**.
            - Hebrew package: **Eitan (P)** → **איתן צריח**. Statcard name → **נגמ״ש איתן עם צריח | מרכז שיקום ואחזקה 7000**.
    - Israel rework & Hebrew package (I apologize for all the horrible names in advance):
        - Aircraft:
            - **Spitfire F. Mk. IX** → **Spiṭfayer IX**. Statcard name → **Vickers Supermarine Type 361 | Spiṭfayer Degem IX**.
                - Hebrew package: **Spitfire F. Mk. IX** → **IX ספיטפייר**. Statcard name → **Vickers Supermarine Type 361 | IX ספיטפייר דגם**.
            - **Spitfire L.F. Mk. IXe (CW)** → **Spiṭfayer IX (KK)**. Statcard name → **Vickers Supermarine Type 361 | Spiṭfayer Degem IX (Knef Kṣoṣah)**.
                - Hebrew package: **Spitfire L.F. Mk. IXe (CW)** → **(כ״ק) IX ספיטפייר**. Statcard name → **Vickers Supermarine Type 361 | (כנף קצוצה) IX ספיטפייר דגם**.
            - **Weizman's Spitfire L.F. Mk. IXe** → **Weiṣman's Spiṭfayer IX**. Statcard name → **Vickers Supermarine Type 361 | 'Ezer Weiṣman's Spiṭfayer Degem IX**.
                - Hebrew package: **Weizman's Spitfire L.F. Mk. IXe** → **של ויצמן IX ספיטפייר**. Statcard name → **Vickers Supermarine Type 361 | של עזר ויצמן IX ספיטפייר דגם**.
            - **S.199** → **Si.210**. Statcard name → **Avia Motors C.210 | Si.210 "Sakin"**.
                - Hebrew package: **S.199** → **סי.210**. Statcard name → **Avia Motors C.210 | "סי.210 "סכין**.
            - **P-51D-20-NA** → **Pi-51 Di**. Statcard name → **North American Aviation NA-122 | Pi-51 Degem Di Musṭang**.
                - Hebrew package: **P-51D-20-NA** → **פי-51 די**. Statcard name → **North American Aviation NA-122 | פי-51 דגם די מוסטנג**.
            - **B-17G-95-DL** → **Bi-17 Ji**. Statcard name → **Boeing Airplane Company | Bi-17 Degem Ji Mivtzar Me'ofef**.
                - Hebrew package: **B-17G-95-DL** → **בי-17 ג׳י**. Statcard name → **Boeing Airplane Company | בי-17 דגם ג׳י מבצר מעופף**.
            - **Meteor N.F. Mk. 13** → **Meṭe'or 13**. Statcard name → **Gloster Aircraft Company G.47 / Armstrong Whitworth | Meṭe'or Degem 13**.
                - Hebrew package: **Meteor N.F. Mk. 13** → **מטאור 13**. Statcard name → **Gloster Aircraft Company G.47 / Armstrong Whitworth | מטאור דגם 13**.
            - **Meteor F. Mk. 8** → **Meṭe'or 8**. Statcard name → **Gloster Aircraft Company G.41K | Meṭe'or Degem 8**.
                - Hebrew package: **Meteor F. Mk. 8** → **מטאור 8**. Statcard name → **Gloster Aircraft Company G.41K | מטאור דגם 8**.
            - **Meteor F.R. Mk. 9** → **Meṭe'or 9**. Statcard name → **Gloster Aircraft Company G.41L | Meṭe'or Degem 9**.
                - Hebrew package: **Meteor F.R. Mk. 9** → **מטאור 9**. Statcard name → **Gloster Aircraft Company G.41L | מטאור דגם 9**.
            - **Mystère IV A** → **Misṭer IV**. Statcard name → **Avions Marcel Dassault | Misṭer IV** (Ah yes, Mr. IV).
                - Hebrew package: **Mystère IV A** → **IV מיסטר**. Statcard name → **Avions Marcel Dassault | IV מיסטר**.
            - **Super Mystère B2** → **Super Misṭer B-2**. Statcard name → **Avions Marcel Dassault | Super Misṭer B-2 "Sambad"** (Mr. B-2 is quite super I see).
                - Hebrew package: **Super Mystère B2** → **סופר מיסטר ב-2**. Statcard name → **Avions Marcel Dassault | "סופר מיסטר ב-2 "סמב״ד**.
            - **Sa'ar**: Statcard name → **Avions Marcel Dassault / ha-Ta'asiah ha-'Avirit le-Yisra'el | Sa'ar**.
                - Hebrew package: **Sa'ar** → **סער**. Statcard name → **התעשייה האווירית לישראל / Avions Marcel Dassault | סער**.
            - **Super Mystère B2 / Sa'ar** (folder) → **Super Misṭer B-2 / Sa'ar**.
                - Hebrew package: **Super Mystère B2 / Sa'ar** → **סופר מיסטר ב-2 / סער**.
            - **A-4H**: Statcard name → **McDonnell Douglas Corporation D-640 | A-4H 'Ayiṭ**.
                - Hebrew package: Statcard name → **McDonnell Douglas Corporation D-640 | עיט A-4H**.
            - **A-4E (AFC 418-II)**: Statcard name → **McDonnell Douglas Corporation D-640 | A-4E 'Ayiṭ (AFC 418-II)**.
                - Hebrew package: Statcard name → **McDonnell Douglas Corporation D-640 | (AFC 418-II) עיט A-4E**.
            - **A-4N**: Statcard name → **McDonnell Douglas Corporation D-640 | A-4N 'Ayiṭ**.
                - Hebrew package: Statcard name → **McDonnell Douglas Corporation D-640 | עיט A-4N**.
            - **A-4E (AFC 482)**: Statcard name → **McDonnell Douglas Corporation D-640 | A-4E 'Ayiṭ (AFC 482)**.
                - Hebrew package: Statcard name → **McDonnell Douglas Corporation D-640 | (AFC 482) עיט A-4E**.
            - **Vautour II A** (Israel & the hidden French Israeli one) → **Vuṭur A**. Statcard name → **Société nationale des constructions aéronautiques du Sud-Ouest | Vuṭur A**.
                - Hebrew package: **Vautour II A** → **A ווטור**. Statcard name → **Société nationale des constructions aéronautiques du Sud-Ouest | A ווטור**.
            - **Vautour II N (C)** → **Vuṭur N**. Statcard name → **Société nationale des constructions aéronautiques du Sud-Ouest | Vuṭur N**.
                - Hebrew package: **Vautour II N (C)** → **N ווטור**. Statcard name → **Société nationale des constructions aéronautiques du Sud-Ouest | N ווטור**.
            - **Vautour II A / N (C)** (folder) → **Vuṭur A / N**.
                - Hebrew package: **Vautour II A / N (C)** → **N / A ווטור**.
            - **F-84F-51-GK (Ṭayeset 200)**:
                - Hebrew package: **F-84F-51-GK (Ṭayeset 200)** → **(טייסת 200) F-84F-51-GK**. Statcard name → **Republic Aviation Corporation | (טייסת 200) F-84F-51-GK Thunderstreak**.
            - **F-84F-51-GK (EC 1/1)**: Statcard name → **Republic Aviation Corporation | F-84F-51-GK Thunderstreak (Escadron de Chasse 1/1 "Corse")**.
            - **Mirage III CJ** → **Miraž III CJ**. Statcard name → **Avions Marcel Dassault | Miraž III CJ "Šahak"**.
                - Hebrew package: **Mirage III CJ** → **CJ III מירז׳**. Statcard name → **Avions Marcel Dassault | "שחק" CJ III מירז׳**.
            - **Kfir C.7**: Statcard name → **ha-Ta'asiah ha-'Avirit le-Yisra'el | Kfir C.7**.
                - Hebrew package: **Kfir C.7** → **C.7 כפיר**. Statcard name → **התעשייה האווירית לישראל | C.7 כפיר**.
            - **Kfir Gderot**: Statcard name → **ha-Ta'asiah ha-'Avirit le-Yisra'el | Kfir Gderot**.
                - Hebrew package: **Kfir Gderot** → **כפיר גדרות**. Statcard name → **כפיר גדרות | התעשייה האווירית לישראל**.
            - **Kfir C.2**: Statcard name → **ha-Ta'asiah ha-'Avirit le-Yisra'el | Kfir C.2**.
                - Hebrew package: **Kfir C.2** → **C.2 כפיר**. Statcard name → **התעשייה האווירית לישראל | C.2 כפיר**.
            - **Kfir Block 60**: Statcard name → **ha-Ta'asiah ha-'Avirit le-Yisra'el | Kfir Block 60**.
                - Hebrew package: **Kfir Block 60** → **Kfir Block 60**. Statcard name → **התעשייה האווירית לישראל | Kfir Block 60**.
            - **Nešer A**: Statcard name → **Avions Marcel Dassault-Breguet Aviation / ha-Ta'asiah ha-'Avirit le-Yisra'el | Nešer A**.
                - Hebrew package: **Nešer A** → **A נשר**. Statcard name → **התעשייה האווירית לישראל / Avions Marcel Dassault-Breguet Aviation | A נשר**.
            - **F-4E-48-MC**: Statcard name → **McDonnell Douglas Corporation Model 98HO | F-4E-48-MC Kurnas**.
                - Hebrew package: **F-4E-48-MC**: Statcard name → **McDonnell Douglas Corporation Model 98HO | קורנס F-4E-48-MC**.
            - **Ḳurnas 2000** → **F-4E Kurnas 2000**. Statcard name → **McDonnell Douglas Corporation Model / ha-Ta'asiah ha-'Avirit le-Yisra'el | F-4E Kurnas 2000**.
                - Hebrew package: **Ḳurnas 2000** → **2000 קורנס F-4E**. Statcard name → **התעשייה האווירית לישראל / McDonnell Douglas Corporation Model | 2000 קורנס F-4E**.
            - **F-16A-15OCU-CF**: Statcard name → **General Dynamics Corporation | F-16A-15OCU-CF Neṣ**.
                - Hebrew package: **F-16A-15OCU-CF**: Statcard name → **General Dynamics Corporation | נץ F-16A-15OCU-CF**.
            - **F-16A-15OCU-CF (1987)**:
                - Hebrew package: **F-16A-15OCU-CF (1987)**: Statcard name → **General Dynamics Corporation | (1987) נץ F-16A-15OCU-CF**.
            - **F-16C-40L-CF**: Statcard name → **General Dynamics Corporation | F-16C-40L-CF Barak II**.
                - Hebrew package: **F-16C-40L-CF**: Statcard name → **General Dynamics Corporation | II ברק F-16C-40L-CF**.
            - **F-16D-40-CF**: Statcard name → **General Dynamics Corporation | F-16D-40-CF Barak II**.
                - Hebrew package: **F-16D-40-CF**: Statcard name → **General Dynamics Corporation | II ברק F-16D-40-CF**.
            - **F-16I**: Statcard name → **General Dynamics Corporation | F-16I Sufah**.
                - Hebrew package: **F-16I**: Statcard name → **General Dynamics Corporation | סופה F-16I**.
            - **F-15A-18-MC (MSIP)**: Statcard name → **McDonnell Douglas Corporation Model 199-1C | F-15A-18-MC Baz (Multistage Improvement Program)**.
                - Hebrew package: **F-15A-18-MC (MSIP)**: Statcard name → **McDonnell Douglas Corporation Model 199-1C | (Multistage Improvement Program) בז F-15A-18-MC**.
            - **F-15C-40-MC (MSIP II)**: Statcard name → **McDonnell Douglas Corporation Model 199-1C | F-15C-40-MC Baz (Multistage Improvement Program II)**.
                - Hebrew package: **F-15C-40-MC (MSIP II)**: Statcard name → **McDonnell Douglas Corporation Model 199-1C | (Multistage Improvement Program II) בז F-15C-40-MC**.
            - **F-15I**: Statcard name → **McDonnell Douglas Corporation Model 199-1C | F-15I Ra'am**.
                - Hebrew package: **F-15I**: Statcard name → **McDonnell Douglas Corporation Model 199-1C | רעם F-15I**.
            - **AH-1G**: Statcard name → **Bell Helicopter Company Model 209 | AH-1G Ṣefa' Alef**.
                - Hebrew package: **AH-1G**: Statcard name → **Bell Helicopter Company Model 209 | צפע א AH-1G**.
            - **AH-1Q**: Statcard name → **Bell Helicopter Company Model 209 | AH-1Q Ṣefa' Bet**.
                - Hebrew package: **AH-1Q**: Statcard name → **Bell Helicopter Company Model 209 | צפע ב AH-1Q**.
            - **AH-1S (MC) (CN)**: Statcard name → **Bell Helicopter Textron Model 209 | AH-1S Ṣefa' Dalet (Modernized Cobra) (Cobra Night Imaging Thermal Equipment)**.
                - Hebrew package: **AH-1S (MC) (CN)**: Statcard name → **Bell Helicopter Textron Model 209 | (Cobra Night Imaging Thermal Equipment) (Modernized Cobra) צפע ד AH-1S**.
            - **MD 500/'Orev** → **500 MD/'Orev**. Statcard name → **Hughes Helicopters 500 MD | 500 MD/'Orev Defender "Lahaṭuṭ"**.
                - Hebrew package: **MD 500/'Orev** → **500 MD/עורב**. Statcard name → **Hughes Helicopters 500 MD | "דיפנדר "להטוט** **500 MD/עורב**. (I can't get it to format right, it's supposed to look like the short name does).
            - **AH-64A** (USA / Israel & Israel):
                - Hebrew package: Statcard name → **McDonnell Douglas Helicopter Systems | פתן AH-64A**.
            - **AH-64A (PV264)** → **AH-64A (Ṭayeset 113)**. Statcard name → **McDonnell Douglas Helicopter Systems | AH-64A Peten (Ṭayeset 113 "Ṭayeset ha-Ṣar'ah")**.
                - Hebrew package: **AH-64A (PV264)** → **(טייסת 113) AH-64A**. Statcard name → **McDonnell Douglas Helicopter Systems | ("טייסת 113 "טייסת הצרעה) פתן AH-64A**.
            - **AH-64D-I** → **AH-64D**. Statcard name → **Boeing Rotorcraft Systems | AH-64A Saraf**.
                - Hebrew package: **AH-64D-I** → **AH-64D**. Statcard name → **Boeing Rotorcraft Systems | שרף AH-64A**.
            - **ABH Demonstrator**:
                - Hebrew package: Statcard name → **Sikorsky Aircraft Corperation + Elbit Systems Armed Blackhawk Demonstrator "ינשוף חמוש"** (the formatting on this one isn't great but there's not really a good way to format this).
        - Ground vehicles:
            - **M-51 Degem G** → **Šerman M-51 (1975)**. Statcard name → **Pressed Steel Car Company / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Šerman M-51 (1975)**.
                - Hebrew package: **M-51 Degem G** → **שרמן מ-51 (1975)**. Statcard name → **מרכז שיקום ואחזקה 7000 / Pressed Steel Car Company | טנק שרמן מ-51 (1975)**.
            - **M-51 (Ṣ-814794)** → **Šerman M-51 (Ṣ-814794)**. Statcard name → **Detroit Arsenal Tank Plant / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Šerman M-51 (Ṣ-814794)**.
                - Hebrew package: **M-51 (Ṣ-814794)** → **שרמן מ-51 (צ-814794)**. Statcard name → **מרכז שיקום ואחזקה 7000 / Detroit Arsenal Tank Plant | טנק שרמן מ-51 (צ-814794)**.
            - **Magaḥ 2**: Statcard name → **Chrysler Defense | Ṭank M48 A2 C | Ṭank Magaḥ 2**.
                - Hebrew package: **Magaḥ 2** → **מגח 2**. Statcard name → **Chrysler Defense | M48 A2 C טנק מגח 2 | טנק**.
            - **Magaḥ 1 / 2** (folder):
                - Hebrew package: **Magaḥ 1 / 2** → **מגח 1 / 2**.
            - **Magaḥ 3**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M48 A3 | Ṭank Magaḥ 3**.
                - Hebrew package: **Magaḥ 3** → **מגח 3**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M48 A3 טנק מגח 3 | טנק**.
            - **Magaḥ 3 (Baltan)** (USA / Israel & Israel) → **Magaḥ 3 (Balṭan)**. Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M48 A3 | Ṭank Magaḥ 3 (Balṭan)**.
                - Hebrew package: **Magaḥ 3 (Baltan)** → **מגח 3 (בלטן)**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M48 A3 טנק מגח 3 (בלטן) | טנק**.
            - **Magaḥ 6**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M60 | Ṭank Magaḥ 6**.
                - Hebrew package: **Magaḥ 6** → **מגח 6**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M60 טנק מגח 6 | טנק**.
            - **Magaḥ 3 / 6** (folder):
                - Hebrew package: **Magaḥ 3 / 6** → **מגח 3 / 6**.
            - **Magaḥ 6A**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M60 A1 | Ṭank Magaḥ 6 Alef**.
                - Hebrew package: **Magaḥ 6A** → **מגח 6א**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M60 A1 טנק מגח 6א | טנק**.
            - **Magaḥ 5**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M48 A5 | Ṭank Magaḥ 5**.
                - Hebrew package: **Magaḥ 5** → **מגח 5**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M48 A5 טנק מגח 5 | טנק**.
            - **Magaḥ 6A / 5** (folder):
                - Hebrew package: **Magaḥ 6A / 5** → **מגח 6א / 5**.
            - **Magaḥ 6R**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M60 | Ṭank Magaḥ 6 Reš**.
                - Hebrew package: **Magaḥ 6R** → **מגח 6ר**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M60 טנק מגח 6ר | טנק**.
            - **Magaḥ 6B**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M60 A1 E2 | Ṭank Magaḥ 6 Bet**.
                - Hebrew package: **Magaḥ 6B** → **מגח 6ב**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M60 A1 E2 טנק מגח 6ב | טנק**.
            - **Magaḥ 6R (M261)**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M60 | Ṭank Magaḥ 6 Reš (M261 19-Round Lightweight Launcher)**.
                - Hebrew package: **Magaḥ 6R (M261)** → **(M261) מגח 6ר**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M60 טנק | (M261 19-Round Lightweight Launcher) טנק מגח 6ר**.
            - **Magaḥ 6B / R / R (M261)** (folder):
                - Hebrew package: **Magaḥ 6B / R / R (M261)** → **(M261) מגח 6ב / ר / ר**.
            - **Magaḥ 6M Tadaḥ**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M60 | Magaḥ 6 Mem Tadaḥ**.
                - Hebrew package: **Magaḥ 6M Tadaḥ** → **מגח 6מ טד״ח**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M60 טנק מגח 6מ טד״ח | טנק**.
            - **Magaḥ 6G**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M60 A3 | Ṭank Magaḥ 6 Gimel**.
                - Hebrew package: **Magaḥ 6G** → **מגח 6ג**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M60 A3 טנק מגח 6ג | טנק**.
            - **Magaḥ 6M / G** (folder):
                - Hebrew package: **Magaḥ 6M / G** → **מגח 6מ / ג**.
            - **Magaḥ 6B Gal Baṭaš**: Statcard name → **Chrysler Defense / ha-Ta'asiah ha-Ṣva'it Mif'al Slavin | Ṭank M60 A1 E2 | Ṭank Magaḥ 6 Bet Gal Baṭaš**.
                - Hebrew package: **Magaḥ 6B Gal Baṭaš** → **מגח 6ב גל בט״ש**. Statcard name → **התעשייה הצבאית מפעל סלבין / Chrysler Defense | M60 A1 E2 טנק מגח 6ב גל בט״ש | טנק**.
            - **Magaḥ 7G**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Magaḥ 7 Gimel**.
                - Hebrew package: **Magaḥ 7G** → **מגח 7ג**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | טנק מגח 7ג**.
            - **Magaḥ 6B Gal Baṭaš / 7G** (folder):
                - Hebrew package: **Magaḥ 6M / G** → **מגח 6ב גל בט״ש / 7ג**.
            - **Magaḥ 6B Gal**: Statcard name → **Chrysler Defense / Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank M60 A1 E2 | Ṭank Magaḥ 6 Bet Gal**.
                - Hebrew package: **Magaḥ 6B Gal** → **מגח 6ב גל**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M60 A1 E2 טנק מגח 6ב גל | טנק**.
            - **AMX 13** → **'Ameks 13**. Statcard name → **Atelier de construction de Roanne | Ṭank Kal 'Ameks 13**.
                - Hebrew package: **AMX 13** → **אמכס 13**. Statcard name → **Atelier de construction de Roanne | טנק קל אמכס 13**.
            - **AML 90** → **Širyonit 'Amal 90**. Statcard name → **Panhard type 245 | Širyonit 'Amal 90**.
                - Hebrew package: **AML 90** → **אמל 90**. Statcard name → **Panhard type 245 | שריונית אמל 90**.
            - **Centurion, Mk. 5** → **Senṭuryon 5**. Statcard name → **Royal Ordnance Factory Leeds | Ṭank Senṭuryon Siman 5 "Šoṭ"**.
                - Hebrew package: **Centurion, Mk. 5** → **סנטוריון 5**. Statcard name → **Royal Ordnance Factory Leeds | "טנק סנטוריון סימן 5 "שוט**.
            - **Zaḥalad (TCM-20)** → **Zaḥalad 20 mm (Do-Kani)**. Statcard name → **White Motor Company | Zaḥeli Lemeḥeṣah Dizel 20 mm Mitnaye'a (Do-Kani)**.
                - Hebrew package: **Zaḥalad (TCM-20)** → **זחל״ד 20 מ״מ (דו-קני)**. Statcard name → **White Motor Company | זחלי למחצה דיזל 20 מ״מ מתנייע (דו-קני)**.
            - **Zaḥalam (Tager)** → **Zaḥalam (Tager)**. Statcard name → **White Motor Company | Zaḥeli Lemeḥeṣah (Tager)**.
                - Hebrew package: **Zaḥalam (Tager)** → **זחל״ם (תגר)**. Statcard name → **White Motor Company | זחלי למחצה (תגר)**.
            - **ZSU-57-2** → **Zi.'S.Yu.-57-2**. Statcard name → **Omskij zavod № 174 im. Vorošilova | Tomat Nem Zi.'Es.Yu.-57-2** (yes I hate it too).
                - Hebrew package: **ZSU-57-2** → **זי.אס.יו.-2-57**. Statcard name → **Omskij zavod № 174 im. Vorošilova | תומ״ת נ״מ זי.אס.יו.-2-57**.
                - Hebrew + Russian package: **ZSU-57-2** → **זי.אס.יו.-2-57**. Statcard name → **Омский завод № 174 им. Ворошилова | תומ״ת נ״מ זי.אס.יו.-2-57**.
            - **Ḥoveṭ**: Statcard name → **General Electric Company | Tomat Nem Ḥoveṭ**.
                - Hebrew package: **Ḥoveṭ** → **חובט**. Statcard name → **General Electric Company | תומ״ת נ״מ חובט**.
            - **M109**: Statcard name → **Cadillac Motor Car Division | Tomat M109**.
                - Hebrew package: **M109**: Statcard name → **Cadillac Motor Car Division | M109 תומ״ת**.
            - **Rokhev A**: Statcard name → **Cadillac Motor Car Division / Merkaz Šikum ve-'Aḥzakah 7000 | Tomat M109 A1 | Tomat Rokhev Alef**.
                - Hebrew package: **Rokhev A** → **רוכב א**. Statcard name → **מרכז שיקום ואחזקה 7000 / Chrysler Defense | M109 A1 תומ״ת רוכב א | תומ״ת**.
            - **Rokhev A / Zaḥalam Tager** (folder) → **רוכב א / זחל״ם (תגר)**.
                - Hebrew package: **Rokhev A / Zaḥalam Tager** → **טירן 4 / 4 ש**.
            - **Šolef V1**: Statcard name → **Soltam Me'rkot | Tomat Šolef V1**.
                - Hebrew package: **Šolef V1** → **V1 שולף**. Statcard name → **סולתם מערכות | V1 תומ״ת שולף**.
            - **Ṭiran 4**: Statcard name → **Ural'skij vagonostroityel'nyj zavod im. I. V. Stalina | Ṭank Ṭiran 4**.
                - Hebrew package: **Ṭiran 4** → **טירן 4**. Statcard name → **Ural'skij vagonostroityel'nyj zavod im. I. V. Stalina | טנק טירן 4**.
                - Hebrew + Russian package: **Ṭiran 4** → **טירן 4**. Statcard name → **Уральский вагоностроительный завод им. И. В. Сталина | טנק טירן 4**.
            - **Ṭiran 4Sh (early)** → **Ṭiran 4 Š (early)**. Statcard name → **Ural'skij vagonostroityel'nyj zavod im. I. V. Stalina / Ḥil ha-Ḥimuš | Ṭank Ṭiran 4 Šrir (early)**.
                - Hebrew package: **Ṭiran 4Sh (early)** → **(early) טירן 4 ש**. Statcard name → **חיל החימוש / Ural'skij vagonostroityel'nyj zavod im. I. V. Stalina | (early) טנק טירן 4 שריר**.
                - Hebrew + Russian package: **Ṭiran 4Sh (early)** → **(early) טירן 4 ש**. Statcard name → **חיל החימוש / Уральский вагоностроительный завод им. И. В. Сталина | (early) טנק טירן 4 שריר**.
            - **Ṭiran 4 / 4Sh** (folder) → **Ṭiran 4 / 4 Š**.
                - Hebrew package: **Ṭiran 4 / 4Sh** → **טירן 4 / 4 ש**.
            - **Ṭiran 6**: Statcard name → **Ural'skim vagonostroityel'nym zavodom im. F. È. Dzyeržinskogo / Ḥil ha-Ḥimuš | Ṭank Ṭiran 6**.
                - Hebrew package: **Ṭiran 6** → **טירן 6**. Statcard name → **חיל החימוש / Ural'skij vagonostroityel'nyj zavod im. I. V. Stalina | טנק טירן 6**.
                - Hebrew + Russian package: **Ṭiran 6** → **טירן 6**. Statcard name → **חיל החימוש / Уральский вагоностроительный завод им. И. В. Сталина | טנק טירן 6**.
            - **Shoṭ Ḳal A** → **Šoṭ Kal A**. Statcard name → **Royal Ordnance Factory Leeds / Ḥil ha-Ḥimuš | Ṭank Šoṭ Kal Alef**.
                - Hebrew package: **Shoṭ Ḳal A** → **שוט קל א**. Statcard name → **חיל החימוש / Royal Ordnance Factory Leeds | טנק שוט קל א**.
            - **Shoṭ Ḳal G** → **Šoṭ Kal G**. Statcard name → **Royal Ordnance Factory Leeds / Ḥil ha-Ḥimuš | Ṭank Šoṭ Kal Gimel**.
                - Hebrew package: **Shoṭ Ḳal G** → **שוט קל ג**. Statcard name → **חיל החימוש / Royal Ordnance Factory Leeds | טנק שוט קל ג**.
            - **Sho't/Tiran** (folder) → **Šoṭ Kal G / Ṭiran 6**.
                - Hebrew package: **Sho't/Tiran** → **טירן 6 / שוט קל ג**.
            - **Shoṭ Ḳal D** (UK / Israel & Israel) → **Šoṭ Kal D**. Statcard name → **Royal Ordnance Factory Leeds / Ḥil ha-Ḥimuš | Ṭank Šoṭ Kal Dalet**.
                - Hebrew package: **Shoṭ Ḳal D** → **שוט קל ד**. Statcard name → **חיל החימוש / Royal Ordnance Factory Leeds | טנק שוט קל ד**.
            - **ZSU-23-4** → **Gu'ndiš**. Statcard name → **Mytiŝinskij ordyena Otyečyestvyennoj vojny 1 styepyeni mašinostroityel'nyj zavod | Tomat Nem Zi.'Es.Yu.-23-4 | Tomat Nem Gu'ndiš**.
                - Hebrew package: **ZSU-23-4** → **גאנדיש**. Statcard name → **Mytiŝinskij ordyena Otyečyestvyennoj vojny 1 styepyeni mašinostroityel'nyj zavod | תומ״ת נ״מ גאנדיש | תומ״ת נ״מ זי.אס.יו.-4-23**.
                - Hebrew + Russian package: **ZSU-23-4** → **גאנדיש**. Statcard name → **Мытищинский ордена Отечественной войны 1 степени машиностроительный завод | תומ״ת נ״מ גאנדיש | תומ״ת נ״מ זי.אס.יו.-4-23**.
            - **Bardelas (HVMS 60)**: Statcard name → **FMC Corporation / ha-Ta'asiah ha-Ṣva'it | Nagma'š M113 A2 | Nagma'š Bardelas (60 mm Hyper-Velocity Medium Support Weapon System)**.
                - Hebrew package: **Bardelas (HVMS 60)** → **גאנדיש**. Statcard name → **התעשייה הצבאית / FMC Corporation | M113 A2 נגמ׳ש | (60 mm Hyper-Velocity Medium Support Weapon System) נגמ׳ש ברדלס**.
            - **Merkavah Mk. 1** (USA / Israel & ISrael) → **Merkavah 1**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭanḳ Merkavah Siman 1**.
                - Hebrew package: **Merkavah Mk. 1** → **מרכבה 1**. Statcard name → **טנק מרכבה סימן 1 | מרכז שיקום ואחזקה 7000**.
            - **Merkavah Mk. 1M** → **Merkavah 1 Mešupar**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭanḳ Merkavah Siman 1 Mešupar**.
                - Hebrew package: **Merkavah Mk. 1M** → **מרכבה 1 משופר**. Statcard name → **טנק מרכבה סימן 1 משופר | מרכז שיקום ואחזקה 7000**.
            - **Merkavah Mk. 2B (early)** → **Merkavah 2B (early)**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Merkavah Siman 2 Bet (early)**.
                - Hebrew package: **Merkavah Mk. 2B (early)** → **(early) מרכבה 2ב**. Statcard name → **מרכז שיקום ואחזקה 7000 | (early) טנק מרכבה סימן 2ב**.
            - **Merkavah Mk. 1M / 2B** (folder) → **Merkavah 1 Mešupar / 2B**.
                - Hebrew package: **Merkavah Mk. 1M / 2B** → **מרכבה 1 משופר / 2ב**.
            - **Merkavah Mk. 2B (late)** (USA / Israel) → **Merkavah 2B (late)**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Merkavah Siman 2 Bet (late)**.
                - Hebrew package: **Merkavah Mk. 2B (late)** → **(late) מרכבה 2ב**. Statcard name → **מרכז שיקום ואחזקה 7000 | (late) טנק מרכבה סימן 2ב**.
            - **Merkavah Mk. 2B Baṭaš** → **Merkavah 2B le-Baṭaš**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Merkavah Siman 2 Bet le-Baṭaš**.
                - Hebrew package: **Merkavah Mk. 2B Baṭaš** → **מרכבה 2ב לבט״ש**. Statcard name → **טנק מרכבה סימן 2ב לבט״ש | מרכז שיקום ואחזקה 7000**.
            - **Merkavah Mk. 3 Ramaḥ** → **Merkavah 3 Ramaḥ**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Merkavah Siman 3 Ramaḥ**.
                - Hebrew package: **Merkavah Mk. 3 Ramaḥ** → **מרכבה 3 רמ״ח**. Statcard name → **טנק מרכבה סימן 3 רמ״ח | מרכז שיקום ואחזקה 7000**.
            - **Merkavah Mk. 3B Baz** → **Merkavah 3B Baz**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Merkavah Siman 3 Bet Baz**.
                - Hebrew package: **Merkavah Mk. 3B Baz** → **מרכבה 3ב ב״ז**. Statcard name → **טנק מרכבה סימן 3ב ב״ז | מרכז שיקום ואחזקה 7000**.
            - **Merkavah Mk. 3 Ramaḥ / B Baz** (folder) → **Merkavah 3 Ramaḥ / B Baz**.
                - Hebrew package: **Merkavah Mk. 3 Ramaḥ / B Baz** → **מרכבה 3 רמ״ח / 3ב ב״ז**.
            - **Merkavah Mk. 3D (Ra'am Segol)** → **Merkavah 3D (Ra'am Segol)**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Merkavah Siman 3 Dalet Baz (Ra'am Segol)**.
                - Hebrew package: **Merkavah Mk. 3D (Ra'am Segol)** → **מרכבה 3ד (רעם סגול)**. Statcard name → **טנק מרכבה סימן 3ד ב״ז (רעם סגול) | מרכז שיקום ואחזקה 7000**.
            - **Merkavah Mk. 3D** (USA / Israel) → **Merkavah 3D**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Merkavah Siman 3 Dalet Baz**.
                - Hebrew package: **Merkavah Mk. 3D** → **מרכבה 3ד**. Statcard name → **טנק מרכבה סימן 3ד ב״ז | מרכז שיקום ואחזקה 7000**.
            - **Merkavah Mk. 4B** → **Merkavah 4B**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Merkavah Siman 4 Bet**.
                - Hebrew package: **Merkavah Mk. 4B** → **מרכבה 4ב**. Statcard name → **טנק מרכבה סימן 4ב | מרכז שיקום ואחזקה 7000**.
            - **Merkavah Mk. 4B "LIC"** → **Merkavah 4B "LIC"**. Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Ṭank Merkavah Siman 4 Bet "Low Intensity Conflict"**.
                - Hebrew package: **Merkavah Mk. 4B "LIC"** → **"LIC" מרכבה 4ב**. Statcard name → **מרכז שיקום ואחזקה 7000 | "Low Intensity Conflict" טנק מרכבה סימן 4ב**.
            - **Merkavah Mk. 4B / B "LIC"** (folder) → **Merkavah 4B / B "LIC"**.
                - Hebrew package: **Merkavah Mk. 4B / B "LIC"** → **"LIC" מרכבה 4ב / 4ב**.
            - **Maḥbeṭ**: Statcard name → **General Electric Company / ha-Ta'asiah ha-'Avirit le-Yisra'el | Tomat Nem Maḥbeṭ**.
                - Hebrew package: **Maḥbeṭ** → **מחבט**. Statcard name → **התעשייה האווירית לישראל / General Electric Company | תומ״ת נ״מ מחבט**.
            - **Gi'raf** → **Bardelas (Jiraf)**. Statcard name → **FMC Corporation | Nagma'š M113 A1 | Nagma'š Bardelas (Jiraf)**.
                - Hebrew package: **Gi'raf** → **ברדלס (ג׳ירף)**. Statcard name → **FMC Corporation | M113 A1 נגמ׳ש ברדלס (ג׳ירף) | נגמ׳ש**.
            - **Sabrah Mk. 1** → **Sabrah 1**. Statcard name → **ha-Ta'asiah ha-Ṣva'it | Ṭank Sabrah Siman 1**.
                - Hebrew package: **Sabrah Mk. 1** → **מרכבה 4מ**. Statcard name → **טנק סברה סימן 1 | התעשייה הצבאית**.
            - **Draḳon** → **Drakon**. Statcard name → **Ford Aerospace & Communications Corporation | Me'rkat Nem Mitnaye'at Drakon**.
                - Hebrew package: **Draḳon** → **דרקון**. Statcard name → **Ford Aerospace & Communications Corporation | מערכת נ״מ מתנייעת דרקון**.
            - **Namer (RCWS-30)**: Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 / Rafa'el Me'rkot le-Ḥimah Mitkadmot | Nagmaš Merkavah (Samson Remote Controlled Weapon Station 30mm)**.
                - Hebrew package: **Namer (RCWS-30)** → **(RCWS-30) נמ״ר**. Statcard name → **מרכז שיקום ואחזקה 7000 / רפאל מערכות לחימה מתקדמות | (Samson Remote Controlled Weapon Station 30mm) נגמ״ש מרכבה**.
            - **Namer Ṣariaḥ**: Statcard name → **Merkaz Šikum ve-'Aḥzakah 7000 | Nagmaš Merkavah im Ṣariaḥ**.
                - Hebrew package: **Namer Ṣariaḥ** → **נמ״ר צריח**. Statcard name → **נגמ״ש מרכבה עם צריח | מרכז שיקום ואחזקה 7000**.
            - **SPYDER MFU AiO SR**": Statcard name → **Rafa'el Me'rkot le-Ḥimah Mitkadmot | SPYDER Missile Firing Unit All-in-One Short Range**.
                - Hebrew package: **SPYDER MFU AiO SR**: Statcard name → **רפאל מערכות לחימה מתקדמות | SPYDER Missile Firing Unit All-in-One Short Range**.
    - Hungarian WWII vehicles rework:
        - **He 112 B-1/U2** (Germany / Hungary): Statcard name → **Heinkel Flugzeugwerke | He 112 B-1/U2 vadászrepülőgép**.
        - **Bf 110 G-4** (Italy / Hungary): Statcard name → **Messerschmitt | Bf 110 G-4 éjjeli vadász**.
        - **Bf 109 F-4** (Italy / Hungary): Statcard name → **Messerschmitt | Bf 109 F-4 vadászrepülőgép**.
        - **Bf 109 G-2** (Italy / Hungary): Statcard name → **Messerschmitt | Bf 109 G-2 vadászrepülőgép**.
        - **44 M. Zrínyi (sorozatvető)**: Statcard name → **Manfréd Weiss | 7,5 cm 44 M. Zrínyi rohamágyú (43 M. rakéta sorozatvető)**.
    - **He 112 B-2/U2** (Germany / Romania): Statcard name → **Heinkel Flugzeugwerke | He 112 B-2/U2**.
    - **La-200-02** → **200**. Statcard name → **Opytno-konstruktorskoye bûro № 301 200** (yeah I know it sucks).
    - **La-15**: Statcard name → **Aviaczionnyj zavod № 21 | izd. 52 | Samolyet La-15**.
    - **La-174** → **174**. Statcard name → **Opytno-konstruktorskoye bûro № 301 174** (yeah I know it sucks).
    - **La-200 / 15** (folder) → **200 / La-15**.
    - **MiG-23BN** (Germany): Statcard name → **Moskovskoye aviaczionnoye proizvodstvyennoye ob""yedinyeniye | Erzeugn. 32-24B | MiG-23BN**.
    - **MiG-23MLA** (Germany) → **MiG-23ML**. Statcard name → **Moskovskoye aviaczionnoye proizvodstvyennoye ob""yedinyeniye | Erzeugn. 23-12A | MiG-23ML**.
    - **MiG-23MF** (Germany): Statcard name → **Moskovskoye aviaczionnoye proizvodstvyennoye ob""yedinyeniye | Erzeugn. 23-11A | MiG-23MF**.
    - **Su-22UM3K** (Germany): Statcard name → **Komsomol'skij-na-Amurye aviaczionnyj zavod im. Û. A. Gagarina | Erzeugn. S-52UM3K | Su-22UM3K**.
    - **Su-22M4** (Germany): Statcard name → **Komsomol'skij-na-Amurye aviaczionnyj zavod im. Û. A. Gagarina | Erzeugn. S-54K | Su-22M4**.
    - **Su-22M4 (WTD 61)** (Germany): Statcard name → **Komsomol'skij-na-Amurye aviaczionnyj zavod im. Û. A. Gagarina | Erzeugn. S-54K | Su-22M4 Fitter-K (Wehrtechnische Dienststelle 61)**.
    - **Ptx. M 163** → **Ptx. Xěm 163**. Statcard name ** → **General Electric Company | Pụ̄n Txsū Xākāṣyān 20 mm Xạttā Jr Bæb Xěm 163**.
        - Thai package: **ปตอ. เอ็ม 163** → **ปตอ. เอ็ม ๑๖๓**. Statcard name → **General Electric Company | ปืนต่อสู้อากาศยาน ๒๐ มม อัตตาจรแบบ เอ็ม ๑๖๓**.
    - **Th.Hlạk M 60 A3** → **Th.Hlạk Xěm 60 Xe 3**. Statcard name → **Chrysler Defense Engineering | Roth Thạng Hlạk Xěm 60 Xe 3**.
        - Thai package: **ถ.หลัก เอ็ม 60 เอ 3** → **ถ.หลัก เอ็ม ๖๐ เอ ๓**. Statcard name → **Chrysler Defense Engineering | รถถังหลัก เอ็ม ๖๐ เอ ๓**.
    - **Th.Bao 32**: Statcard name → **Cadillac Gage Stingray | Roth Thạng Bao 32**.
        - Thai package: **ถ.เบา 32** → **ถ.เบา ๓๒**. Statcard name → **Cadillac Gage Stingray | รถถังเบา ๓๒**.
    - **Th.Hlạk 57**: Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova | Roth Thạng Hlạk 57**.
        - Thai package: **ถ.หลัก 57** → **ถ.หลัก ๕๗**. Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova | รถถังหลัก ๕๗**.
        - Ukrainian package: Statcard name → **Харківське конструкторське бюро з машинобудування ім. О. О. Морозова | Roth Thạng Hlạk 57**.
        - Thai + Ukrainian package: **ถ.หลัก 57** → **ถ.หลัก ๕๗**. Statcard name → **Харківське конструкторське бюро з машинобудування ім. O. O. Морозова | รถถังหลัก ๕๗**.
    - **B.Kh.20**:
        - Thai package: Statcard name → **Saab 39 C | เครื่องบินขับไล่แบบที่ ๒๐** (previously it was accidentally เครื่องบินขับไล่แบบที่ ๒๐ก (B.Kh.20K) which is the JAS 39 D).
    - **Ba.65 / Ju 87 R** (folder) → **Ba. 65 (K-14fc) (L) / Ju 87 R-2**.
    - **Ba.65 (K-14fc) L** → **Ba. 65 (K-14fc) (L)**. Statcard name → **Società Italiana Ernesto Breda | Ba. 65 (K-14fc) (Torretta ad Arcone Tipo L)**.
    - **Alpha Jet A** (Germany): Statcard name → **Avions Marcel Dassault-Breguet Aviation + Dornier Flugzeugwerke | Alpha Jet A**.
    - **Alpha Jet E** (France): Statcard name → **Avions Marcel Dassault-Breguet Aviation + Dornier Flugzeugwerke | Alpha Jet E**.
    - **K/JJ10C** → **J10CE**. The new FWS10B means that, combined with the weapon config, it is now identical to the 2024 display of the J10CE. It also gets no K/ because the J10CE isn't in service (the K/ thing is also prob gonna be removed from all aircraft but that's not this update).
        - Full Mandarin package: **K/JJ10C** → **歼10CE**.
    - **JAS 39 E**: Statcard name → **Saab 39 Gripen E | JAS 39 E Gripen**.
    - **Bf 109 E-7** (Japan) → **Bf 109 E-7/N**.
    - **VBM Freccia C/C**: Statcard name → **Consortium Iveco-Oto Melara | Veicolo Blindato Medio Freccia Contro Carro**.
    - **VBM Freccia C/C (OWS 30mm)**: Statcard name → **Consortium Iveco-Oto Melara | Veicolo Blindato Medio Freccia Contro Carro (HITFIST Overhead Weapon Systsem 30mm)**.
    - **s.Pz.Spw. (5cm)** → **s.Pz.Spw. (Kw.K. 39/1)**. Statcard name → **Büssing-NAG | schwerer Panzerspähwagen mit 5cm Kw.K. 39/1 L/60 (Sd.Kfz. 234/2)**.
    - **Mi-24VM**: Statcard name → **Rostovskij vyertolëtnyj proizvodstvyennyj komplyeks «Rostvyertol» imyeni B. N. Slûsarâ | Vyertolyet Mi-24VM**.
    - Japanese package: the F-4EJs, F-15J, and F-16AJ have recieved their missing roundels.
    - **AH-1S (MC) (CN) (4 Tai Sen Heri)**: Statcard name → **Bell Helicopter Textron / Fuji Jū Kōgyō | AH-1S Kōgeki Herikoputā (Fully Modernized Cobra) (Cobra Night Imaging Thermal Equipment) (Dai 4 Tai Sensha Herikoputā Tai)**.
    - **Chi Ha (1 Shiki)** (Standard & Twitch drop):
        - Japanese package: Statcard name → **三菱重工業 | 九七式中戦車 | チハ (一式四十七粍戦車砲)**.
    - **Ha Gō (late) (94 Shiki)**:
        - Japanese package: Statcard name → **三菱重工業 | 九五式軽戦車 | ハ号 (late) (九四式三十七粍戦車砲)**.
    - **Ha Gō (Shiki) (94 Shiki) (1 Sen Ren)**:
        - Japanese package: Statcard name → **三菱重工業 | 九五式軽戦車 | ハ号 (指揮) (九四式三十七粍戦車砲) (第一戦車連隊)**.

### Weapons:

- #### Additions:

    - Update "Ninth Wave" additions:
        - **7.62 mm M1919A4E1 machine gun**
        - **30 mm Orbital ATK XM813 cannon**
        - **14 inch/45 Mk.1 cannon**
        - **AIM-9X Block 2** (like a SAM one I think)
        - **AIM-120C-7** (another one)
        - **AIM-120D**
        - **AGM-84H**
        - **AGM-154A1**
        - **Drop tank/IRST**
        - **533 mm Bliss-Leavitt**
        - **30 mm M44/73 cannon**
        - **55 mm Gerät 58 cannon**
        - **55 mm HEI-T**
        - **GSh-6-23M**
        - **95Ya6M**
        - **95Ya6M** (launcher)
        - **TKB-1055**
        - **EPW2**
        - **155 mm L/31 howitzer**
        - **155 mm L/39 howitzer**
        - **30 mm ZTM-1 automatic cannon**
        - **30 mm AG-17 automatic grenade launcher**
        - **105 mm Type 91 howitzer**
        - **Type 91 HE**
        - **Type 3 Type 3 HEAT**
        - **Barrier ATGM**
        - **R2**
        - **PL-12A**
        - **YJ-83K**
        - **KD-88**
        - **KD-88A**
        - **LS-6(IR) 500**
        - **8.56 mm Gebauer 1939.M machine gun**
        - **8 mm Gebauer Gebauer 1926/39.M machine gun**
        - **8 mm Gebauer Gebauer 1934/37.M machine gun**
        - **12.7 mm Gebauer 1940.M GKM machine gun**
        - **36.M. mm M39 cannon** (considering my report is what got it changed to 36.M (really should be 36 M.), this pains me)
        - **120 mm OTO LEONARDO 120/45 cannon**
        - **Wgr.41 Spr**
        - **138.6 mm/40 model 1923**
        - **F1 HE**
        - **I-Derby ER**
        - **I-Derby SR** (like a SAM one I think)
        - **Python 5** (like a SAM one I think)

- #### Changes:

    - Update "Ninth Wave" changes:
        - **7.62 mm M1919A4E1 machine gun** → **Machine Gun, Caliber .30, Browning, M1919A4E1**.
        - **30 mm Orbital ATK XM813 cannon** → **Cannon, 30mm, XM813**.
        - **14 inch/45 Mk.1 cannon** → **Gun, 14"/45, Mk 1 Mod 0**.
        - **AIM-9X Block 2** → **AIM-9X-2**.
        - **AIM-120C-7**: Statcard name → **Air-Launched, Intercept-Aerial, Guided Missile, AIM-120C-7 AMRAAM**.
        - **AIM-120D**: Statcard name → **Air-Launched, Intercept-Aerial, Guided Missile, AIM-120D AMRAAM**.
        - **AGH-84A** → **AGM-84H-1**. Statcard name → **Air-Launched, Surface-Attack, Guided Missile, AGM-84H-1 Standoff Land Attack Missile Expanded Response**.
        - **AGM-154A1** → **AGM-154A-1**. Statcard name → **Air-Launched, Surface-Attack, Guided Missile, AGM-154A-1 Joint Standoff Weapon**.
        - **Drop tank/IRST** → **AN/ASG-34(V)1**.
        - **533 mm Bliss-Leavitt** → **Torpedo, Mk 9 Mod 1**. Statcard name → **Torpedo, Mk 9 Mod 1**.
        - **30 mm M44/73 cannon** → **3cm Flugabwehrkanone M/44 L/73**.
        - **55 mm Gerät 58 cannon** → **5,5cm Gerät 58**.
        - **55 mm HEI-T** → **5,5cm M.Gesch.Patr.L'spur.o.Zerl.**.
            - Full Ammunition Names package: **55 mm HEI-T** → **5,5cm Minengeschoß Patrone Leuchtspur ohne Zerleger**.
        - **GSh-6-23M** → **GŠ-6-23M**. Statcard name → **30-mm Avtomatičyeskaâ puška GŠ-6-23M**.
        - **95Ya6M** → **57È6M-Ye-M**.
            - Full Ammunition Names package: **95Ya6M** → **Zyenitnaâ upravlâyemaâ rakyeta 57È6M-Ye-M**.
        - **95Ya6M** (launcher) → **95Â6M**. Statcard name → **Transportno-puskovoj kontyejnyer 95Â6M**.
        - **TKB-1055**:
            - Full Ammunition Names package: **TKB-1055** → **Zyenitnaâ upravlâyemaâ rakyeta TKB-1055**.
        - **EPW2** → **EPWII**. Statcard name → **Bomb, 1000 lb, Enhanced Paveway II**.
        - **155 mm L/31 howitzer** → **Ordnance, 155mm, L31A1**.
        - **155 mm L/39 howitzer** → **Ordnance, 155mm, L22**.
        - **30 mm ZTM-1 automatic cannon** → **30-mm avtomatična harmata ZTM-1**.
            - Ukrainian package: **30 mm ZTM-1 automatic cannon** → **30-мм автоматична гармата ЗТМ-1**.
        - **30 mm AG-17 automatic grenade launcher** → **30-mm avtomatičnij hranatomyet KBA-117**.
            - Ukrainian package: **30 mm AG-17 automatic grenade launcher** → **30-мм автоматичний гранатомет КБА-117**.
        - **105 mm Type 91 howitzer** → **91 Shiki 10 Senchi Ryūdanhō**.
            - Japanese package: **105 mm Type 91 howitzer** → **九一式十糎榴弾砲**.
        - **Type 3 Type 3 HEAT** → **10 Senchi 3 Shiki Chuān Kō Ryūdan** (Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 Type 3 ).
            - Japanese package: **Type 3 Type 3 HEAT** → **十糎三式穿甲榴弾**.
        - **Type 91 HE** → **10 Senchi 91 Shiki Ryūdan**.
            - Japanese package: **Type 91 HE** → **十糎九一式榴弾**.
        - **Barrier ATGM** → **Transportno-puskovij kontyejnyer TPK-2S**.
            - Ukrainian package: **Barrier ATGM** → **Транспортно-пусковий контейнер ТПК-2С**.
        - **R2** → **R-2S**.
            - Full Ammunition Names package package: **R2** → **Raketa R-2S**.
            - Ukrainian package: **R2** → **Р-2С**.
            - Full Ammunition Names Ukrainian package: **R2** → **Р-2С**.
        - **PL-12A** → **PL12AE**. Statcard name → **PL12AE Kōng Kōng Dǎodàn**.
            - Mandarin package: Statcard name → **PL12AE空空导弹**.
            - Full Mandarin package: **PL-12A** → **霹雳12AE**. Statcard name → **霹雳12AE空空导弹**.
        - **YJ-83K** → **H/AKJ83**. Statcard name → **YJ83K | H/AKJ83 Kōng Jiàn Daodàn**.
            - Mandarin package: Statcard name → **YJ83K | H/AKJ83空舰导弹**.
            - Full Mandarin package: Statcard name → **鹰击83K | H/AKJ83空舰导弹**.
        - **KD-88** → **K/AKD88**. Statcard name → **K/AKD88 Kòng Dì Daodàn**.
            - Mandarin package: Statcard name → **K/AKD88空地导弹**.
        - **KD-88A** → **K/AKD88A**. Statcard name → **K/AKD88A Kòng Dì Daodàn**.
            - Mandarin package: Statcard name → **K/AKD88A空地导弹**.
        - **LS-6(IR) 500** → **LS-6/500 (Hóngwài)**. Statcard name → **LS-6 Xíng 500 Gōngjīn Zhìdao Huáxiáng Zhàdàn (Hóngwài Daoyintóu)**.
            - Mandarin package: **LS-6(IR) 500** → **LS-6/500 (红外)**. Statcard name → **LS-6型500公斤制导滑翔炸弹 (红外导引头)**.
        - **8.56 mm Gebauer 1939.M machine gun** → **8,56 mm 39 M. géppuska**.
        - **8 mm Gebauer Gebauer 1926/39.M machine gun** → **8 mm 26/31 M. géppuska** (Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer).
        - **8 mm Gebauer Gebauer 1934/37.M machine gun** → **8 mm 34/37 M. géppuska** (Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer Gebauer).
        - **12.7 mm Gebauer 1940.M GKM machine gun** → **12,7 mm 40 M. géppuska**.
        - **36.M. mm M39 cannon** (considering my report is what got it changed to 36.M, this pains me) → **4 cm 36 M. légvédelmi gépágyú**.
        - **120 mm OTO LEONARDO 120/45 cannon** → **Cannone OTO-Melara da 120/45**.
        - **Wgr.41 Spr** → **43 M. rakétagránát**. Statcard name → **15 cm-es 43 M. rakétagránát**.
        - **138.6 mm/40 model 1923** → **Canon de 138 mm/40 mle. 1923**. Statcard name → **Canon de 138 mm/40 modèle 1923**.
        - **F1 HE** → **OE 120 F1**.
            - Full Ammunition Names package: **F1 HE** → **Cartouche à obus explosif de 120 mm modèle F1**.
        - **I-Derby ER**: Statcard name → **I-Derby Extended Range**.
        - **Python 5** (like a SAM one I think) → **Python 5 SR**
    - Israel rework & Hebrew package:
        - **Canon de 105mm D.1508 ABS L/51** → **Tutaḥ 105 mm M-51**.
            - Hebrew package: **Canon de 105mm D.1508 ABS L/51** → **תותח 105 מ״מ מ-51**.
        - **Šarir** → **Tutaḥ 105 mm Šrir**.
            - Hebrew package: **Šarir** → **תותח 105 מ״מ שריר**.
        - **Gun, 105mm, M68** (the Israeli one) → **Tutaḥ 105 mm Šrir**.
            - Hebrew package: **Gun, 105mm, M68** → **תותח 105 מ״מ שריר**.
        - **MG251** → **Tutaḥ 120 mm MG251**.
            - Hebrew package: **MG251** → **MG251 תותח 120 מ״מ**.
        - **MG251-LR** → **Tutaḥ 120 mm Reti'ah 'Arukah MG251-LR**.
            - Hebrew package: **MG251-LR** → **MG251-LR תותח 120 מ״מ רתיעה ארוכה**.
        - **MG253** → **Tutaḥ 120 mm Reti'ah 'Arukah MG253**.
            - Hebrew package: **MG253** → **MG253 תותח 120 מ״מ רתיעה ארוכה**.
        - **Šafrir** → **Šafrir 1**.
            - Hebrew package: **Šafrir** → **שפריר 1**.
        - **Šafrir 2**:
            - Hebrew package: **Šafrir 2** → **שפריר 2**.
        - **Piton 3**:
            - Hebrew package: **Piton 3** → **פיתון 3**.
        - **Piton 4**:
            - Hebrew package: **Piton 4** → **פיתון 4**.
        - **Derby** → **Derbi** (the export Derbys for the SPYDER have remained the same).
            - Hebrew package: **Derby** → **דרבי**.
    - **Piton 5 SR** → **Python 5 SR**. Statcard name → **Python 5 Short Range**. It's an export missile so it doesn't get it's IDF Piton name.
    - **2cm Flugzeugabwehrkanone-Zwilling 38** → **2cm Flugabwehrkanone-Zwilling 38**.
    - **43 M. rakéta sorozatvető**: Type tag changed to LCH.
    - **95Ya6** → **57È6-Ye**.
        - Full Ammunition Names package: **95Ya6** → **Zyenitnaâ upravlâyemaâ rakyeta 57È6-Ye**.
    - **95Ya6** (launcher) → **95Â6**. Statcard name → **Transportno-puskovoj kontyejnyer 95Â6**.
    - Corrected the display of the **AGS-30M** grenade launcher (it accidentally had the wrong file name).
    - **16"/50 Mk 7 Mod 0** → **Gun, 16"/50, Mk 7 Mod 0**.
    - **16" A.P. Mk 8 Mod 0** → **AP, Mk 8 Mod 0**.
        - Full Ammunition Names package: **16" A.P. Mk 8 Mod 0** → **Projectile, 16", AP, Mk 8 Mod 0**.
    - **16" A.P. Mk 8 Mod 6** → **AP, Mk 8 Mod 6**.
        - Full Ammunition Names package: **16" A.P. Mk 8 Mod 6** → **Projectile, 16", AP, Mk 8 Mod 6**.
    - **3,7cm Brand-Sprenggranate Patrone Lange/4,1 (Leuchtspurhülse 37)** → **3,7cm Bd.-Spr.Gr.Patr. L/4,1 (Lh. 37)**
        - Full Ammunition Names package: **3,7cm Brand-Sprenggranate Patrone Lange/4,1 (Leuchtspurhülse 37)** → **3,7cm Brand-Sprenggranate Patrone L/4,1 (Leuchtspurhülse 37)**
    - **8,8cm Spr.Gr.Patr. L/4,5 (Kpf.Z.)**:
        - Full Ammunition Names package: **8,8cm Sprenggranate Patrone Lange/4,5 (Kopfzünder)** → **8,8cm Sprenggranate Patrone L/4,5 (Kopfzünder)**
    - **35cm Spr.Gr. L/4,2 (Bd.Z.)**:
        - Full Ammunition Names package: **35cm Sprenggranate Lange/4,2 (Bodenzünder)** → **35cm Sprenggranate L/4,2 (Bodenzünder)**
    - **35cm Pz.Spr.Gr. L/3,6**:
        - Full Ammunition Names package: **35cm Panzersprenggranate Lange/3,6** → **35cm Panzersprenggranate L/3,6**
    - **35cm Schnelladekanone Lange/45** → **35cm Schnelladekanone L/45**.
    - **Kongsberg Defence & Aerospace | Penguin MK3** → **Penguin MK3**.
    - **I-Go Model 1 Otsu | Ki-148** → **I Go Model 1 Otsu | Ki-148**.
    - **94 Shiki 37 Miri Sensha Hō**:
        - Japanese package: **九四式三七粍戦車砲** → **九四式三十七粍戦車砲**.
    - **1 Shiki 47 Miri Sensha Hō**:
        - Japanese package: **一式四七粍戦車砲** → **一式四十七粍戦車砲**.
    - Japanese translit change: **Tekkō** → **Tek Kō**.

### Modifications:

- #### Changes:

    - Update "Ninth Wave" changes:
        - For this update, not all modifications have had their descriptions changed because modification descriptions take a lot of time and we are in the process of reworking our modification format anyway right now (since it's inconsistent and kind of horrid), so it would be pointless to rename it now just to do so again later under a new format (and also this update is kind of on crunch time).
    - Corrected the display of the **K/AKK5C** modification in the Full Ammunition Names Full Mandarin + Russian package.

### Engines & Transmissions:

- #### Additions:

    - Update "Ninth Wave" additions:
        - **ZF** (manufacturer)
        - **Weiss Manfred** (manufacturer)
        - **Scania-Vabis** (manufacturer)
        - **F100-PW-200**
        - **VTA903T V8**
        - **3200 SP**
        - **4800 SP**
        - **MTU 8V 199 TE21-D**
        - **Friedrichshafen LSG 2000**
        - **ZF 7HP 902**
        - **VK-105RA**
        - **RD-33K**
        - **T700-IHI-701C**
        - **VECTOR 8V**
        - **WM K-14A**
        - **WM K-14B**
        - **603/2**

- #### Changes:

    - Update "Ninth Wave" additions:
        - **ZF** (manufacturer) → **ZF Friedrichshafen**.
        - **Weiss Manfred** (manufacturer) → **Société des moteurs Gnome et Rhône / Weiss Manfréd Acél- és Fémművek**.
        - **VTA903T V8** → **VTA-903T**.
        - **Friedrichshafen LSG 2000** → **LSG 2000**.
        - **VK-105RA** → **Motor VK-105RA**.
        - **RD-33K** → **Dvigatyel' RD-33K**.
        - **VECTOR 8V** → **Vector 8V Euro III**.
        - **ZF 7HP 902** → **7 HP 902**.
        - **WM K-14A** → **W.M.14 Kirs NO motor** (i fuckin hate these W.M.14 engines so much).
        - **WM K-14B** → **W.M.14 B motor**.
        - **603/2** → **typ 603/2**.

### Sensors:

- #### Additions:

    - Update "Ninth Wave" additions:
        - **1RS1-4**
        - **1RS2-3**
        - **Large caliber chaff countermeasures** (for the **A 32 A**)
        - **Iron Fist Light Decoupled**
        - A bunch of new /desc texts because of the new statcards.

- #### Changes:

    - Update "Ninth Wave" additions:
        - **1RS1-4** → **Stancziâ obnaružyeniâ czyelyej 1RS1-4**.
        - **1RS2-3** → **Mnogofunkczional'naâ radiolokaczionnaâ stancziâ 1RS2-3 "Šlyem"**.
        - **Large caliber chaff countermeasures** (for the **A 32 A**) → **BOX-3**.
    - **Thorium** → **Radiolokaczionnaâ stancziâ Torij-A**.
    - **N010M Zhuk-M** → **Radiolokaczionnyj priczyel'nyj komplyeks N010M "Žuk-M"**.
    - **Type 930** → **930 Léidá Gàojing Shèbèi** ([Report](https://github.com/Addysaurus/lang_modding/issues/127)).
        - Mandarin package: **Type 930** → **930雷达告警设备**.
    - Corrected the display of the **208A**, **1473**, **JL-7A**, and **930-4** ([Report](https://github.com/Addysaurus/lang_modding/issues/127)).
    - **1473H Léidá | KLJ-3 Jīzǎi Màichōng Duō Pǔ Lè Huǒ Kòng Léidá | K/LKK73H Jīzǎi Màichōng Duō Pǔ Lè Huǒ Kòng Léidá** → **1473 Léidá | KLJ-3 Jīzǎi Màichōng Duō Pǔ Lè Huǒ Kòng Léidá | K/LKK73 Jīzǎi Màichōng Duō Pǔ Lè Huǒ Kòng Léidá**.
        - Mandarin package: **1473H雷达 | KLJ-3机载脉冲多普勒火控雷达 | K/LKK73H机载脉冲多普勒火控雷达** → **1473雷达 | KLJ-3机载脉冲多普勒火控雷达 | K/LKK73机载脉冲多普勒火控雷达**.
    - **1492 Léidá | K/LKK92 Léidá** → **1492 Léidá | K/LKK92 Jīzai Màichōng Duō Pu Lè Huǒ Kòng Léidá**.
        - Mandarin package: **1492雷达 | K/LKK92雷达** → **1492雷达 | K/LKK92机载脉冲多普勒火控雷达**.
    - **1493 Léidá | K/LKK92 Léidá** → **1493 Léidá | K/LKK92 Jīzai Màichōng Duō Pu Lè Huǒ Kòng Léidá**.
        - Mandarin package: **1493雷达 | K/LKK92雷达** → **1493雷达 | K/LKK92机载脉冲多普勒火控雷达**.

### Loading screens:

- #### Additions:

    - Update "Ninth Wave" additions:
        - **J-15T**
        - **Royal Hungarian Air Force**
        - **Armoured fighting vehicles**
    - **F-16A Block 5**
    - **USS Oklakhoma**
    - **Match start: Team "Dragons"**

- #### Changes:

    - Update "Ninth Wave" additions:
        - **J-15T** → **H/JJ15T**.
        - **Armoured fighting vehicles** → **Centauro II 120, sWaTrgInf, and Bīthīxār 3 Xī 1**.
            - Thai package: **Armoured fighting vehicles** → **Centauro II 120, sWaTrgInf, and บีทีอาร์ ๓ อี ๑**.
    - **F-16A Block 5** → **F-16A-5-CF**.
    - **USS Oklakhoma** → **USS Oklahoma (BB-37)**.
    - **Šolef V1**:
        - Hebrew package: **Šolef V1** → **V1 שולף**.

### Countries:

- #### Changes:

    - **Israel**:
        - Hebrew package: **Israel** → **ישראל**.

## 1.16.02 - 21-02-2026

### Vehicles:

- #### Additions:

    - **F-16A** (France / Netherlands)

- #### Changes:

    - **F-16A** (France / Netherlands) → **F-16A-5-CF**. Statcard name → **General Dynamics Corporation / N.V. Koninklijke Nederlandse Vliegtuigenfabriek Fokker | F-16A-5-CF Fighting Falcon**.
    - Changed the Indian roundel back to the Wheel of Dharma because even though it looks like a pirate ship steering wheel ingame, the Khanda is a Sikh religious symbol.
    - **T-72B3 (Aryena-È)** → **T-72B3 (Aryena-M)**. Statcard name → **Ural'skij vagonostroityel'nyj zavod im. F. È. Dzyeržinskogo / Naučno-proizvodstvyennaâ korporacziâ «Konstruktorskoye bûro mašinostroyeniâ» | Ob"yekt 184-3M | Tank T-72B3 obr. 2011 g. (Komplyeks aktivnoj zaŝity T09-A6-1 «Aryena-M»)**.
    - **Garford**: Statcard name → **Garford Motor Truck Company / Putilovskij zavod | Bronirovannyj avtomobil' "Garford"**.
    - **Su-27SM3** → **Su-27SM**. Statcard name → **Kompaniâ «Sukhoj» | izd. T-10SM | Samolyet Su-27SM** ([Report](https://github.com/Addysaurus/lang_modding/issues/120)).
    - **PAO «Kompaniâ Sukhoj»** (manufacturer) → **Kompaniâ «Sukhoj»**.
    - **75MSSR**: Statcard name → **Komatsu Seisaku KA161 | 75 Shiki Jisō 130mm Tarensō Rokettodan Hasshaki ([Report](https://github.com/Addysaurus/lang_modding/issues/121))**.
        - Japanese package: Statcard name → **小松製作 KA161 | 75式自走130mm多連装ロケット弾発射機**.
    - **Mi-35P**: Statcard name → **Moskovskij vyertolëtnyj zavod im. M. L. Milâ / Kholding «Vyertolëty Rossii» + Rostovskij vyertolëtnyj proizvodstvyennyj komplyeks akczionyernoye obŝyestvo «Rostvyertol» im. B. N. Slûsarâ Mi-35P Transportno-boyevoj Vyertolyet "Fyeniks"** (it is very slightly shorter now by 4 characters).
    - **Mi-8AMTŠ-VN**: Statcard name → **Moskovskij vyertolëtnyj zavod im. M. L. Milâ | Vyertolyet Mi-8AMTŠ-VN "Sapsan"**.
    - **D.XXI-2**. Statcard name → **N.V. Koninklijke Nederlandse Vliegtuigenfabriek Fokker Ontwerp 141 | D.XXI-2**.
    - **G.I Mercury** → **G.I (Mercury Mk. VIII)**. Statcard name → **N.V. Koninklijke Nederlandse Vliegtuigenfabriek Fokker Ontwerp 138 | G.I (Mercury Mk. VIII)**.
    - **D.XXIII**. Statcard name → **N.V. Koninklijke Nederlandse Vliegtuigenfabriek Fokker Ontwerp 155 | D.XXIII**.

### Weaponry:

- #### Additions:

    - **M.C. 500 lb** (another one, same as the existing one) (default bomb not needing a mod that was added at some point, idr when)
    - **Oktogel** (no clue when this was added)

- #### Changes:

    - Corrected the caliber tag of the **DT** machine gun to 7.62 mm.
    - **M.C. 500 lb** → **M.C., 500 lb., Mk. I (No. 25 Mk. III)**. Statcard name → **Bomb, H.E., Aircraft, M.C., 500 lb., Mk. I (Tail, 500 lb., No. 25 Mk. III)**.
    - **20 mm Type 99 Model 1 cannon** → **99 Shiki 20 Miri 1 Gō Kotei Kijū 3 Gata**. I was reviewing a wiki article and it came up so I had to reseach it anyway. Thought might as well.
        - Japanese package: **20 mm Type 99 Model 1 cannon** → **九九式二十粍一號固定機銃三型**.
    - **20 mm Type 99 Model 2 Mark 3 cannon** → **99 Shiki 20 Miri 2 Gō Kotei Kijū 3 Gata**.
        - Japanese package: **20 mm Type 99 Model 2 Mark 3 cannon** → **九九式二十粍二號固定機銃三型**.
    - **20 mm Type 99 Model 2 cannon** → **99 Shiki 20 Miri 2 Gō Kotei Kijū 4 Gata**.
        - Japanese package: **20 mm Type 99 Model 2 cannon** → **九九式二十粍二號固定機銃四型**.
    - **20 mm Type 99 Model 2 Mark 5 cannon** → **99 Shiki 20 Miri 2 Gō Kotei Kijū 5 Gata**.
        - Japanese package: **20 mm Type 99 Model 2 Mark 5 cannon** → **九九式二十粍二號固定機銃五型**.
    - Removed the erroneous type tag from the **9M33M3**.

### Infantry weaponry:

- #### Changes:

    - **M249**: Statcard name → **FN America | Light Machine Gun, 5.56 mm, M249 "Para"**.

### Sensors:

- #### Additions:

    - **CLC-1** (somehow missed this when doing the China rework)

- #### Changes:

    - **CLC-1** → **CLC1 Duanchéng Dīkōng Jānshì Léidá**.
        - Mandarin package: **CLC-1** → **CLC1短程低空监视雷达**.

## 1.16.01 - 22-01-2026

### Vehicles:

- #### Additions:

    - **ELC 901**
    - **Mosquito J30**
    - **Ar-2** (in all of the time this mod has existed which, if you count the personal project part, is over 2 years, I somehow have forgotten to include this plane that has been in the game forever)

- #### Changes:

    - **Mosquito J30** → **J 30**. Statcard name → **de Havilland Aircraft Company D.H. 98 | J 30**.
    - **ELC 901** → **E.L.C. (TC.901)**. Statcard name → **Atelier de construction d'Issy-les-Moulineaux | Engin léger de combat avec tourelle-casemate de 901**.
    - **ELC bis** → **E.L.C. bis**. Statcard name → **Atelier de construction d'Issy-les-Moulineaux | Engin léger de combat bis avec tourelle-casemate de 90**.
    - **T-72B3 "Arena"** → **T-72B3 (Aryena-È)**. Statcard name → **Ural'skij vagonostroityel'nyj zavod im. F. È. Dzyeržinskogo / Naučno-proizvodstvyennaâ korporacziâ «Konstruktorskoye bûro mašinostroyeniâ» | Ob"yekt 184-3M | Tank T-72B3 obr. 2011 g. (Komplyeks aktivnoj zaŝity T09-A6 «Aryena-È»)**.
    - **T-72B3A**: Statcard name → **Ural'skij vagonostroityel'nyj zavod im. F. È. Dzyeržinskogo / Naučno-proizvodstvyennaâ korporacziâ «Konstruktorskoye bûro mašinostroyeniâ» | Ob"yekt 184-5 | Tank T-72B3A obr. 2024 g.**.
    - **FR-1**: Statcard name → **Ryan Aeronautical Company Model 28-1 | FR-1 Fireball**. I also made it actually display correctly.
    - **Huòkè 75H**:
        - Mandarin package: Statcard name → **Curtiss-Wright Corporation Hawk Model 75H | 霍克75H驅逐機** (the manufacturer designation was still accidentally 75M).
    - **Ar-2**: Statcard name → **Czyentral'nyj aèrogidrodinamičyeskij institut imyeni profyessora N. Ye. Žukovskogo | Samolyet Ar-2**. As pennance for me somehow forgetting this age old plane for years, here's a proper rename of it ([Report](https://github.com/Addysaurus/lang_modding/issues/85)).
    - **RakJPz 4 Jaguar 2**: Statcard name → **Thyssen Henschel | Raketenjagdpanzer 4 Jaguar 2** (Reported).
    - **Ayanami**:
        - Japanese package: Statcard name → **藤永田造船所 | 特型驅逐艦 | 綾波型驅逐艦 (F-43) | 綾波 (1936)** (it was somehow missing its plan number).
    - **81 Shiki (C) Kadaibu**: Statcard name → **Gijutsu Kenkyū Honbu + Tōshiba | 81 Shiki Tankyori Chi Taikū Yūdōdan C Gata Kadaibu "Shōto Arō"** ([Report](https://github.com/Addysaurus/lang_modding/issues/102)).
    - **81 Shiki (C) Sha Tō Sō**: Statcard name → **Gijutsu Kenkyū Honbu + Tōshiba | 81 Shiki Tankyori Chi Taikū Yūdōdan C Gata Shageki Tōsei Sōchi "Shōto Arō"** ([Report](https://github.com/Addysaurus/lang_modding/issues/102)).
    - **03 Shiki Sha Rēda Sō Sorabu** → **03 Shiki Sha Rēda Sō Kūsen-bu**. Statcard name → **Mitsubishi Jū Kōgyō | 03 Shiki Chūkyori Chi Taikū Yūdōdan Shagekiyō Rēda Sōchi Kūchūsen-bu** ([Report](https://github.com/Addysaurus/lang_modding/issues/102)).
    - **03 Shiki Has Sō**: Statcard name → **Mitsubishi Jū Kōgyō | 03 Shiki Chūkyori Chi Taikū Yūdōdan Hassha Sōchi** ([Report](https://github.com/Addysaurus/lang_modding/issues/102)).
    - **E-15 Bisī**: Statcard name → **Moskovskij aviaczionnyj zavod № 39 im. V. R. Myenžinskogo | E-15 Bisī Qūzhú Jī "Qīshénkè"** ([Report](https://github.com/Addysaurus/lang_modding/issues/100)).
        - Mandarin package: Statcard name → **Moskovskij aviaczionnyj zavod № 39 im. V. R. Myenžinskogo | E-15比斯驅逐機「柒什克」**.
        - Mandarin + Russian package: Statcard name → **Московский авиационный завод № 39 им. В. Р. Менжинского | E-15比斯驅逐機「柒什克」**.
    - **E-16-5**: Statcard name → **Moskovskij aviaczionnyj zavod № 39 im. V. R. Myenžinskogo | E-16-5 Xíng Qūzhú Jī** ([Report](https://github.com/Addysaurus/lang_modding/issues/100)).
        - Mandarin package: Statcard name → **Moskovskij aviaczionnyj zavod № 39 im. V. R. Myenžinskogo | E-16-5型驅逐機**.
        - Mandarin + Russian package: Statcard name → **Московский авиационный завод № 39 им. В. Р. Менжинского | E-16-5型驅逐機**.
    - **E-16-10**: Statcard name → **Moskovskij aviaczionnyj zavod № 39 im. V. R. Myenžinskogo | E-16-10 Xíng Qūzhú Jī** ([Report](https://github.com/Addysaurus/lang_modding/issues/100)).
        - Mandarin package: Statcard name → **Moskovskij aviaczionnyj zavod № 39 im. V. R. Myenžinskogo | E-16-10型驅逐機**.
        - Mandarin + Russian package: Statcard name → **Московский авиационный завод № 39 им. В. Р. Менжинского | E-16-10型驅逐機**.
    - **E-16-17**: Statcard name → **Moskovskij aviaczionnyj zavod № 39 im. V. R. Myenžinskogo | E-16-17 Xíng Qūzhú Jī** ([Report](https://github.com/Addysaurus/lang_modding/issues/100)).
        - Mandarin package: Statcard name → **Moskovskij aviaczionnyj zavod № 39 im. V. R. Myenžinskogo | E-16-17型驅逐機**.
        - Mandarin + Russian package: Statcard name → **Московский авиационный завод № 39 им. В. Р. Менжинского | E-16-17型驅逐機**.
    - **Zhōng 28 Jia**: Statcard name → **Moskovskij aviaczionnyj zavod № 39 im. V. R. Myenžinskogo / Zhōngyāng Fēijī Zhìzào Chang | Zhōng 28 Jia Xíng Qūzhú Jī** ([Report](https://github.com/Addysaurus/lang_modding/issues/100)).
        - Mandarin package: Statcard name → **Moskovskij aviaczionnyj zavod № 39 im. V. R. Myenžinskogo / 中央飛機製造廠 | 忠28甲型驅逐機**.
        - Mandarin + Russian package: Statcard name → **Московский авиационный завод № 39 им. В. Р. Менжинского / 中央飛機製造廠 | 忠28甲型驅逐機**.
    - **E-153**: Statcard name → **Moskovskij aviaczionnyj zavod № 39 im. V. R. Myenžinskogo | E-153 Qūzhú Jī "Qīshénkè"** ([Report](https://github.com/Addysaurus/lang_modding/issues/100)).
        - Mandarin package: Statcard name → **Moskovskij aviaczionnyj zavod № 39 im. V. R. Myenžinskogo | E-153驅逐機「柒什克」**.
        - Mandarin + Russian package: Statcard name → **Московский авиационный завод № 39 им. В. Р. Менжинского | E-153驅逐機「柒什克」**.
    - **C.B. (M-103U)** → **SB**. Statcard name → **Aviaczionnyj zavod № 22 im. S. P. Gorbunova | SB Shì Qīng Hōngzhà Jī**. The documents are contradictory, I gotta choose something. There's probably more documents that call it a third different thing, but I only have 2 documents to go off of.
    - **D.B.3 / C.B. (M-103U)** (folder) → **D.B.3 / SB**.
        - Mandarin + Russian package: **D.B.3 / C.B. (M-103U)** → **D.B.3 / СБ**.
        - Mandarin package: **C.B. (M-103U)** → **SB**. Statcard name → **Aviaczionnyj zavod № 22 im. S. P. Gorbunova | SB式輕轟炸機**.
        - Mandarin + Russian package: **C.B. (М-103У)** → **СБ**. Statcard name → **Авиационный завод № 22 им. С. П. Горбунова | СБ式輕轟炸機**.
    - **P-43** (China / Taiwan): Statcard name → **Republic Aviation Corporation AP-4A | P-43 Shì Qūzhú Jī**.
        - Mandarin package: Statcard name → **Republic Aviation Corporation AP-4A | P-43式驅逐機**.
    - **A-29-LO**: Statcard name → **Lockheed Corporation Model 414 | A-29-LO Shì Hōngzhà Jī**.
        - Mandarin package: Statcard name → **Lockheed Corporation Model 414 | A-29-LO式轟炸機**.
    - **D.B.3** (China / Taiwan): Statcard name → **Zavod № 18 | D.B.3 Shì Hōngzhà Jī**.
        - Mandarin package: Statcard name → **Zavod № 18 | D.B.3式轟炸機**.
        - Mandarin + Russian package: Statcard name → **Завод № 18 | D.B.3式轟炸機**.
    - **Madīng 139**: Statcard name → **Glenn L. Martin Company Model 139WC | Madīng 139 Shì Hōngzhà Jī**.
        - Mandarin package: Statcard name → **Glenn L. Martin Company Model 139WC | 馬丁139式轟炸機**.
    - **FB-26** (China / Taiwan): Statcard name → **de Havilland Aircraft Company D.H. 98 | FB-26 Hōngzhà Jī**.
        - Mandarin package: Statcard name → **de Havilland Aircraft Company D.H. 98 | FB-26轟炸機**.
    - **Mosquito F.B. Mk. VI**: Statcard name → **de Havilland Aircraft Company D.H. 98 | Mosquito F.B. Mk. VI**.
    - **Mosquito F.B. Mk. XVIII**: Statcard name → **de Havilland Aircraft Company D.H. 98 | Mosquito F.B. Mk. XVIII**.
    - **Mosquito N.F. Mk. II**: Statcard name → **de Havilland Aircraft Company D.H. 98 | Mosquito N.F. Mk. II**.
    - **Mosquito T.R. Mk. 33**: Statcard name → **de Havilland Aircraft Company D.H. 98 | Mosquito T.R. Mk. 33**.
    - **Mosquito B. Mk. XVI**: Statcard name → **de Havilland Aircraft Company D.H. 98 | Mosquito B. Mk. XVI**.
    - **Mosquito F. Mk. II** (Sweden / Norway): Statcard name → **de Havilland Aircraft Company D.H. 98 | Mosquito F. Mk. II**.
    - **Mosquito F.B. Mk. VI** (Sweden / Norway): Statcard name → **de Havilland Aircraft Company D.H. 98 | Mosquito F.B. Mk. VI**.
    - **Mosquito F.B. Mk. VI (A.S.V. Mk. IX)** (Sweden / Norway): Statcard name → **de Havilland Aircraft Company D.H. 98 | Mosquito F.B. Mk. VI (A.S.V. Mk. IX)**.
    - **Sky Sabre (iLauncher)** → **SV 15T (Land Ceptor)**. Statcard name → **Rafael International + MBDA UK | Support Vehicle 15-Tonne (Land Ceptor)**.
    - **Sky Sabre (Giraffe AMB)** → **SV 15T (Giraffe AMB)**. Statcard name → **Support Vehicle 15-Tonne (Giraffe Agile Multi Beam)**.
    - **Sky Sabre (iLauncher) / (Giraffe AMB)** (folder) → **Sky Sabre**.
    - **Project 68** (folder) → **Čapayev / Sverdlov / Mikhail Kutuzov**.
    - **EBRC Jaguar**: Statcard name → **Groupement Momentané d'Entreprises Engin Blindé Multi Rôles | Engin blindé de reconnaissance et de combat Jaguar**.
    - **BMPT (2002)**: Statcard name → **Ural'skoye konstruktorskoye bûro transportnogo mašinostroyeniâ | Ob"yekt 199 | Boyevaâ mašina poddyeržki tankov BMPT obr. 2002 g. "Tyerminator"**.
    - **BMPT-72**: Statcard name → **Ural'skoye konstruktorskoye bûro transportnogo mašinostroyeniâ | Ob"yekt 183 | Boyevaâ mašina poddyeržki tankov BMPT-72 "Tyerminator-2"**.
    - **CV90120** → **CV90120-T**. Statcard name → **BAE Systems Hägglunds Combat Vehicle 90120-T**.
    - Changed the roundel for Indian vehicles to ☬ (the Khanda) because the "Wheel of Dharma" character we were using was really just a pirate ship stearing wheel.
    - Changed the roundel for Malaysian vehicles to a sun to be more like the Malaysian Air Force roundel, rather than the same as the British one.
    - Corrected the roundel for the **MiG-21SPSK** from East German to German.
    - Corrected the display of the statcard name on the Chinese **9A331-1**.

### Weaponry:

- #### Additions:

    - **Akan m/46A**

- #### Changes:

    - **Akan m/46A** → **20 mm akan m/46A**. Statcard name → **20 mm automatkanon m/46A**.
    - **QJK99-12.7-1** → **QJK99**. Statcard name → **QJK1999 Shì 12.7 Háomi Hángkōng Jīqiāng**.
        - Mandarin package: **QJK99-12.7-1** → **QJK99**. Statcard name → **QJK1999式12.7毫米航空机枪**.
    - **BA-11A** ([Report](https://github.com/Addysaurus/lang_modding/issues/85)):
        - Full Mandarin package: **蓝新-11A** → **蓝箭-11A**. Statcard name → **蓝箭-11A型空地导弹**.
    - Corrected the type tag of the **BK 27** and **ADEN 25** from RCNN to ACNN (Reported).
    - **Common Anti-Air Modular Missile** → **CAMM**. The Full Ammunition Names package name was accidentally the base name too. It is still the original in the Full Ammunition Names package.
    - **Common Anti-Air Modular Missile Extended Range** → **CAMM-ER**. The Full Ammunition Names package name was accidentally the base name too. It is still the original in the Full Ammunition Names package.
    - **AAM-3**: Statcard name → **90 Shiki Kū Taikū Yūdōdan | AAM-3** (transliteration change) ([Report](https://github.com/Addysaurus/lang_modding/issues/102)).
    - **AAM-4**: Statcard name → **99 Shiki Kū Taikū Yūdōdan | AAM-4** (transliteration change) ([Report](https://github.com/Addysaurus/lang_modding/issues/102)).
    - **ASM-1**: Statcard name → **80 Shiki Kū Taikan Yūdōdan | ASM-1** (transliteration change) ([Report](https://github.com/Addysaurus/lang_modding/issues/102)).
    - **ASM-2**: Statcard name → **93 Shiki Kū Taikan Yūdōdan | ASM-2** (transliteration change) ([Report](https://github.com/Addysaurus/lang_modding/issues/102)).
    - **RUAG Defence 120 mm Compact Tank Gun** → **120 mm Compact Tank Gun L50**.

### Modifications:

- #### Changes:

    - Corrected the **FS70** modification accidentally appearing as the Mandarin **火蛇70** even when not using the Mandarin package.
    - Added pylon names for the Chinese HF rocket launcher modifications and corrected their extended names to "Hángkōng Huǒjiàn Fāshèqì" from "Fāshèqì" ("发射器" → "航空火箭发射器" in the Mandarin packages). The pylon named were missed last update by mistake.

### Infantry weaponry:

- #### Additions:

    - **M249 Para**
    - **M4A1**
    - **MAC-11 PDW**
    - **M110 SDMR**
    - **M16A4**
    - **XM5**
    - **ASM Val**
    - **AK-12**

- #### Changes:

    - **M249 Para** → **M249**. Statcard name → **FN America | Light Machine Gun, 5.56 mm, M249**.
    - **M4A1**: Statcard name → **Colt's Manufacturing Company Model 921 | Rifle, 5.56mm, M4A1**.
    - **MAC-11 PDW** → **M11**. Statcard name → **Military Armament Corporation Model 11 | Submachine Gun, 9mm: M11**.
    - **M110 SDMR** → **M110A1 SDMR**. Statcard name → **Heckler & Koch | Rifle, Precision Lightweight, 7.62mm, M110A1 Squad Designated Marksman Rifle**.
    - **M16A4**: Statcard name → **Colt's Manufacturing Company Model 945 | Rifle, 5.56mm, M16A4**.
    - **XM5** → **M7**. Statcard name → **SIG Sauer | Rifle, 6.8mm, M7**.
    - **ASM Val** → **ASM**. Statcard name → **AO «Czyentral'nyj naučno-isslyedovatyel'skij institut točnogo mašinostroyeniâ» | 6P30M | 9-mm avtomat spyeczial'nyj ASM "Val"**.
    - **AK-12**: Statcard name → **Konczyern «Kalašnikov» | 6P70 | 5,45-mm avtomat Kalašnikova AK-12 obr. 2012 g.**.

### Sensors:

- #### Additions:

    - **Arena-E**
    - **APK-9** (forgot to add this in Line of Contact)

- #### Changes:

    - **Arena-E** → **Komplyeks aktivnoj zaŝity T09-A6 «Aryena-È»**.

### Sensors:

- #### Additions:

    - **Arena-E**
    - **APK-9** (forgot to add this in Line of Contact)

- #### Changes:

    - **Arena-E** → **Komplyeks aktivnoj zaŝity T09-A6 «Aryena-È»**.
    - **Komplyeks aktivnoj zaŝity Aryena-M** → **Komplyeks aktivnoj zaŝity T09-A6-1 «Aryena-M»**.
    - **Komplyeks aktivnoj zaŝity 1030M-01 | Drozd** → **Komplyeks aktivnoj zaŝity 1030M-01 «Drozd»**.
    - **APK-9**: Long name → **Agryegat počvoobrabatyvaûŝij kombinirovannyj APK-9**.
    - **KLJ-10 Jīzai Màichōng Duō Pu Lè Huo Kòng Léidá** → **KLJ-10A Jīzai Màichōng Duō Pu Lè Huo Kòng Léidá**.
        - Mandarin package: **KLJ-10机载脉冲多普勒火控雷达** → **KLJ-10A机载脉冲多普勒火控雷达**.
    - Changed the type tag of the Kh-59M and Kh-59MÈ to AGM-EO.

### Loading screens & profile backgrounds:

- #### Additions:

    - Update "Line of Contact" additions (forgot to add last time):
        - **MiG-25PD**
        - **F/A-18E**
        - **HMS Prince of Wales**
        - **BMPT-72**
        - **Winter Concert**
    - **ELC 901**
    - Update "Leviathans" additions (somehow forgot to add over half a year ago, I'm stupid):
        - **IRIS-T SLM**
        - **RAH-66**
        - **CS/SA5**
        - **IJN Yamato**

- #### Changes:

    - Update "Line of Contact" changes:
        - **F/A-18E** → **F/A-18E-2-MC**.
        - **HMS Prince of Wales** → **HMS Prince of Wales (53)**.
    - **ELC 901** → **E.L.C. (TC.901)**.
    - Update "Leviathans" changes (how did I forget these ffs):
        - **IRIS-T SLM** → **LV IRIS-T SLM**.
        - **RAH-66** → **YRAH-66A (2000)**.
        - **CS/SA5** → **CS/SA5 (2022)**.
        - **IJN Yamato** → **Yamato**.
            - Japanese package: **IJN Yamato** → **大和**.
    - **Re. 2005 (9-12 010 A)** → **Re.2005 (9-12087A)** (renamed the vehicle in an earlier update but forgot to rename the loading screen).
    - **Yamashiro**:
        - Japanese package: **Yamashiro** → **山城**.
    - **Leopard 2 A6 vs T-90A and ZTZ99 (Phase 2)** → **Leopard 2 A6 vs. T-90A and ZTZ99 (2 Qí)**.
        - Mandarin package: **Leopard 2 A6 vs T-90A and ZTZ99 (Phase 2)** → **Leopard 2 A6 vs. T-90A and ZTZ99 (二期)**.
    - **Z10**:
        - Full Mandarin package: **Z10** → **直10**.
    - **ZBD04A and Z10**:
        - Full Mandarin package: **ZBD04A and Z10** → **ZBD04A and 直10**.

## 1.16.00 - 26-12-2025

### General:

- After 7 long months and literal hundreds of hours of reading, researching, and going kind of insane, the China rework and Mandarin package are finally are! Every single Chinese thing in the entire game has been reworked. Every vehicle, every weapon, every sensor, every modification, every engine, *everything*. It has all been reworked completely. And with that, 6 new Mandarin packages have been added: standard Mandarin, Full Mandarin (e.g. HQ-11 becomes 红旗-11), Mandarin + Russian combo, Full Mandarin + Russian combo, Full Ammunition Names Mandarin, and Full Ammunition Names Full Mandarin. From the bottom of my heart, I hope you enjoy it. I would also like to massively thank kleinerPanzer for help sourcing and researching this rework. Without her, this rework would have been impossible and from the bottom of my heart, she deserves the biggest thank you on the planet. Oh and the transliteration is Pinyin but is a bit weird because the 3rd tone diacritic works for every letter in weapons, but only for Ě (E caron) in vehicles, so aside from Ě, vehicles are missing 3rd tone diacritics. Why? idk
- I would also like to welcome KittyCatAjax to the mod team!

### Vehicles:

- #### Additions:

    - Update "Line of Contact" additions:
        - **FR-1 Fireball**
        - **F/A-18E**
        - **M10 Booker**
        - **NASAMS 3 (TADS)** (USA / Norway) (why does the US get a Norwegian one? idfk)
        - **NASAMS 3 (TEL)** (USA / Norway)
        - **USS Forrest Sherman**
        - **USS South Dakota**
        - **EF-2000 (AESA)**
        - **Jaguar 2**
        - **MPK Pr.1331**
        - **Lütjens**
        - **DB-LK**
        - **MiG-25PD**
        - **Su-30SM2**
        - **BMPT**
        - **BMPT-72**
        - **Tor-M1**
        - **Stalingrad**
        - **Typhoon (AESA)**
        - **Ajax**
        - **CRV Block 2** (UK / Australia)
        - **HMS Fiji**
        - **HMS Prince of Whales**
        - **Hawk 209** (Japan / Indonesia)
        - **MiG-29N** (Japan / Malaysia)
        - **F/A-18D Late** (Japan / Malaysia)
        - **Su-30MKM** (Japan / Malaysia)
        - **Type 61 (B)**
        - **Type 03 (TADS)**
        - **Type 03 (TEL)**
        - **IJN Oyodo**
        - **IJN Tosa**
        - **H-75M**
        - **J-10C**
        - **Su-30MKK**
        - **M1A2T** (China / Taiwan)
        - **HQ11**
        - **MB-326B**
        - **F-2000A (AESA)**
        - **Freccia OWS 30**
        - **Cassiopea**
        - **RN Armando Diaz**
        - **Rafale M F3-R**
        - **Le Corse**
        - **Suffren**
        - **JAS39E**
        - **NASAMS 3 (TADS)** (Sweden / Norway)
        - **NASAMS 3 (TEL)** (Sweden / Norway)
        - **Merkava Mk.1**
    - "Sea Defender" additions:
        - **AK-225**

- #### Changes:

    - Update "Line of Contact" changes:
        - **FR-1 Fireball** → **FR-1**. Statcard name → **Ryan Aeronautical Company | FR-1 Fireball**.
        - **F/A-18E** → **F/A-18E-2-MC**. Statcard name → **McDonnell Douglas Corporation | F/A-18E-2-MC Super Hornet**.
        - **M10 Booker** → **M10**. Statcard name → **General Dynamics Land Systems | Combat Vehicle, Tracked, Light Armored, M10 Booker**.
        - **NASAMS 3 (TADS)** (USA / Norway) → **M1097A2 (AN/MPQ-64)**. Statcard name → **Raytheon Technologies Corporation | Truck, Utility: Heavy Variant, 4x4, M1097A2 (AN/MPQ-64 Sentinel)**.
        - **NASAMS 3 (TEL)** (USA / Norway) → **P113H 380 (NASAMS 3)**. Statcard name → **Scania 3-Series P113H 380 6x2 (Norwegian Advanced Surface-to-Air Missile System 3)** (because Gaijin says it's Norwegian, it gets called this).
        - **USS Forrest Sherman** → **USS Forrest Sherman (DD-931)**. Statcard name → **Bath Iron Works | Forrest Sherman-class Destroyer | USS Forrest Sherman (DD-931)**.
        - **USS South Dakota** → **USS South Dakota (BB-57)**. Statcard name → **New York Shipbuilding Corporation / Puget Sound Naval Shipyard and Intermediate Maintenance Facility | South Dakota-class Battleship | USS South Dakota (BB-57) (1944)**.
        - **EF-2000 (AESA)** → **Eurofighter (P3Ec1)**. Statcard name → **Eurofighter Jagdflugzeug EF2000 Typhoon (Tranche 2 Block 10) | Eurofighter (Phase 3 Enhancement C Step 1)**. It's an evil nightmare hybrid and I don't care anymore.
        - **Jaguar 2** → **RakJPz 4 Jaguar 2**. Statcard name → **Hispano Suiza HS 30 | Raketenjagdpanzer 4 Jaguar 2**.
        - **Parchim** → **Parchim (242)**. Statcard name → **Peene-Werft | U-Boot-Abwehrschiff Projekt 133.1 | Parchim (242)**.
        - **Lütjens** → **Lütjens (D 185)**. Statcard name → **Bath Iron Works | Zerstörer Lütjens-Klasse (Typ 103) | Lütjens (D 185)**.
        - **DB-LK**: Statcard name → **Czyentral'nyj aèrogidrodinamičyeskij institut imyeni profyessora N. Ye. Žukovskogo | Samolyet DB-LK**.
        - **MiG-25PD**: Statcard name → **Moskovskij mašinostroityel'nyj zavod «Zyenit» | izd. 84D | Samolyet MiG-25PD**.
        - **Su-30SM2**: Statcard name → **PAO «Kompaniâ Sukhoj» | izd. T-10PU | Samolyet Su-30SM2**.
        - **BMPT** → **BMPT (2002)**. Statcard name → **OAO «Ural'skoye konstruktorskoye bûro transportnogo mašinostroyeniâ» | Ob"yekt 199 | Boyevaâ mašina poddyeržki tankov BMPT obr. 2002 g. «Tyerminator»**.
        - **BMPT-72**: Statcard name → **OAO «Ural'skoye konstruktorskoye bûro transportnogo mašinostroyeniâ» | Ob"yekt 183 | Boyevaâ mašina poddyeržki tankov BMPT-72 «Tyerminator-2»**.
        - **Tor-M1** → **9A331-1**. Statcard name → **Naučno-proizvodstvyennoye ob"yedinyeniye Antyej | Boyevaâ mašina 9A331-1**.
        - **Stalingrad**: Statcard name → **Nikolayevskiye ob"yedinënnyye gosudarstvyennyye zavody im. Andrye Marti | Tâžëlyj kryejsyer proyekt 82, tip Stalingrad | Stalingrad**.
        - **Typhoon (AESA)** → **Typhoon F.G.R. Mk. 4 (ZK355)**. Statcard name → **Eurofighter Jagdflugzeug EF2000 Typhoon (Tranche 3) | Typhoon F.G.R. Mk. 4 (ZK355)**.
        - **Ajax**: Statcard name → **General Dynamics Land Systems UK AJAX | Combat Vehicle, Reconnaissance, Full Tracked, Ajax**.
        - **CRV Block 2** (UK / Australia) → **Boxer CRV (LAND 400)**. Statcard name → **ARTEC + Rheinmetall Landsysteme Boxer Combat Reconnaissance Vehicle (LAND 400 Phase 2)**.
        - **HMS Fiji** → **HMS Fiji (58)**. Statcard name → **John Brown & Co. / Clydebank Shipyard | Colony-class | HMS Fiji (58) (1941)**.
        - **HMS Prince of Whales** → **HMS Prince of Wales (53)**. Statcard name → **Cammell Laird & Co. / Cape Town Dockyard | King George V-class | HMS Prince of Wales (53) (1941)**.
        - **Hawk 209** (Japan / Indonesia) → **Hawk Mk. 209**. Statcard name → **British Aerospace Hawk 209 | Hawk Mk. 209**.
        - **MiG-29N** (Japan / Malaysia): Statcard name → **Aviaczionnyj naučno-promyšlyennyj komplyeks «MiG» | MiG-29N Fulcrum**.
        - **F/A-18D Late** (Japan / Malaysia) → **F/A-18D**. Statcard name → **McDonnell Douglas Corporation Model 267 | F/A-18D Hornet**.
        - **Su-30MKM** (Japan / Malaysia): Statcard name → **AO «Kompaniâ Sukhoj» | Su-30MKM**.
        - **Type 61 (B)** → **61TK (C) (13 Sen-3)**. Statcard name **Mitsubishi Jū Kōgyō | 61 Shiki Sensha C Gata (Dai 13 Sensha Daitai, Dai 3 Sensha Chūtai)**.
            - Japanese package: **Type 61 (C)** → **61TK (C) (13戦-3)**. Statcard name **三菱重工業 | 61式戦車C型 (第13戦車大隊, 第3戦車中隊)**.
        - **Type 03 (TADS)** → **03 Shiki Sha Rēda Sō Sorabu**. Statcard name **Mitsubishi Jū Kōgyō | 03 Shiki Chūkyorichi Taikū Yūdōdan Shagekiyō Rēda Sōchi Kūchūsenbu**.
            - Japanese package: **Type 03 (TADS)** → **03式射レーダ装空部**. Statcard name **三菱重工業 | 03式中距離地対空誘導弾射撃用レーダ装置空中線部**.
        - **Type 03 (TEL)** → **03 Shiki Has Sō**. Statcard name **Mitsubishi Jū Kōgyō | 03 Shiki Chūkyorichi Taikū Yūdōdan Hassha Sōchi**.
            - Japanese package: **Type 03 (TEL)** → **03式発装**. Statcard name **三菱重工業 | 03式中距離地対空誘導弾発射装置**.
        - **Type 03** (folder) → **03 Shiki**.
            - Japanese package: **Type 03** (folder) → **03式**.
        - **IJN Oyodo** → **Ōyodo**. Statcard name **Kure Kaigun Kōshō / Dai 101 Kaigun Shisetsubu | Santō Junyōkan | Ōyodo Gata Junyōkan (C-42) | Ōyodo (1945)**.
            - Japanese package: **IJN Oyodo** → **大淀**. Statcard name **呉海軍工廠 / 第百一海軍施設部 | 三等巡洋艦 | 大淀型巡洋艦 (C-42) | 大淀 (1945)**.
        - **IJN Tosa** → **Tosa**. Statcard name **Mitsubishi Zōsen Kabushiki Gaisha Nagasaki Zōsenjo | Tosa Gata Senkan (A-127) | Tosa**.
            - Japanese package: **IJN Tosa** → **土佐**. Statcard name **三菱造船株式会社長崎造船所 | 土佐型戦艦 (A-127) | 土佐**.
        - **H-75M** → **Huòkè 75M**. Statcard name → **Curtiss-Wright Corporation Hawk Model 75M / Zhōngyāng Fēijī Zhìzào Chang | Huòkè 75M Qūzhú Jī**.
            - Mandarin package: **H-75M** → **霍克75M**. Statcard name → **Curtiss-Wright Corporation Hawk Model 75M / 中央飛機製造廠 | 霍克75M驅逐機**.
        - **J-10C** → **K/JJ10C**. Statcard name → **Chéngdū Fēijī Gōngyè (Jítuán) | K/JJ10C Xíng Fēijī "Meng Lóng"**.
            - Mandarin package: **J-10C** → **K/JJ10C**. Statcard name → **成都飞机工业 (集团) | K/JJ10C型飞机 "猛龙"**.
        - **Su-30MKK** → **Sū 30MKK**. Statcard name → **PAO «Kompaniâ Sukhoj» | Sū 30MKK Xíng Fēijī**.
            - Mandarin package: **Su-30MKK** → **苏30MKK**. Statcard name → **PAO «Kompaniâ Sukhoj» | 苏30MKK型飞机**.
            - Mandarin + Russian package: **Su-30MKK** → **苏30MKK**. Statcard name → **ПАО «Компания „Сухой“» | 苏30MKK型飞机**.
        - **M1A2T** (China / Taiwan): Statcard name → **General Dynamics Land Systems | M1A2T Zhànchē**.
            - Mandarin package: Statcard name → **General Dynamics Land Systems | M1A2T戰車**.
        - **HQ11** → **ADK11**. Statcard name → **Zhōngguó Gángtiān Kē Gōng Jítuán Youxiàn Gōngsī | HQ-11 | ADK11 Tōngyòng Mòduān Fángyù Wuqì Xìtong**.
            - Mandarin package: **HQ11** → **ADK11**. Statcard name → **中国航天科工集团有限公司 | HQ-11 | ADK11通用末端防御武器系统**.
            - Full Mandarin package: **HQ11** → **ADK11**. Statcard name → **中国航天科工集团有限公司 | 红旗-11 | ADK11通用末端防御武器系统**.
        - **MB-326B**: Statcard name → **Aermacchi MB-326B**.
        - **F-2000A (AESA)** → **F-2000A (ECRS Mk2)**. Statcard name → **Eurofighter Jagdflugzeug EF2000 Typhoon (Tranche 2 Block 15) | F-2000A Typhoon (ECRS Mk2)**. It's an evil nightmare hybrid and I don't care anymore.
        - **Freccia OWS 30** → **VBM Freccia C/C (OWS 30mm)**. Statcard name → **Iveco-Oto Melara Consortium | Veicolo Blindato Medio Freccia Contro Carro (HITFIST Overhead Weapon Systsem 30mm)**.
        - **Cassiopea** → **Cassiopea (P 401)**. Statcard name → **Fincantieri del Muggiano | Pattugliatori Classe Cassiopea | Cassiopea (P 401)**.
        - **RN Armando Diaz** → **Armando Diaz**. Statcard name → **Società per la Costruzione di Navi, Macchine ed Artiglierie Odero Terni-Orlando di Muggiano | Incrociatore Leggero Classe Condottieri Tipo Luigi Cadorna | Armando Diaz**.
        - **Rafale M F3-R** → **Rafale M (F3R)**. Statcard name → **Dassault Aviation | Rafale M (F3R)**.
        - **Le Corse** → **Le Corse (F 761)**. Statcard name → **Arsenal de Lorient | Escorteur rapide de type E 50 | Le Corse (F 761)**.
        - **Suffren**: Statcard name → **Arsenal de Brest / Arsenal de Toulon | Croiseur de 1ère classe de la classe Suffren | Suffren (1945)**.
        - **JAS39E** → **JAS 39 E**. Statcard name → **Saab 39 E | JAS 39 E Gripen**.
        - **NASAMS 3 (TADS)** (Sweden / Norway) → **300 GD (AN/MPQ-64)**. Statcard name → **Mercedes-Benz G-Class 300 GD (AN/MPQ-64 Sentinel)**.
        - **NASAMS 3 (TEL)** (Sweden / Norway) → **P113H 380 (NASAMS 3)**. Statcard name → **Scania 3-Series P113H 380 6x2 (Norwegian Advanced Surface-to-Air Missile System 3)**.
        - **Merkava Mk.1** → **Merkavah Mk. 1**. Statcard name → **Minhalet Tokhnit ha-Merkavah ve-ha-Raḳam, Meḥalḳet Pituḥ ha-Ṭanḳ | Ṭanḳ Merkavah Siman 1**. A full Israel rework and a Hebrew package are coming early next year and this will probably be changed to Merkavah S. 1 then, along with a rework of the translit, but for now, enjoy your Merkavah Mk. 1.
    - "Sea Defender" changes:
        - **AK-225**: Statcard name → **Lyeningradskij Primorskij zavod | Artillyerijskij katyer proyekt 205PÈ | AK-225 (1975)**.
    - China rework and Mandarin package:
        - **Gladiator Mk. I** → **Dòushì Mk. I**. Statcard name → **Gloster Aircraft Company SS.37 | Dòushì Mk. I Xíng Qūzhú Jī "Gé Jī"**.
            - Mandarin package: **Gladiator Mk. I** → **鬥士Mk. I**. Statcard name → **Gloster Aircraft Company SS.37 | 鬥士Mk. I型驅逐機「格機」**.
        - **Ki 27 Otsu** → **97 Shì Zhàn Yi**. Statcard name → **Nakajima Hikōki | 97 Shì Zhàndòujī Yi**.
            - Mandarin package: **Ki 27 Otsu** → **九七式戰乙**. Statcard name → **中島飛行機 | 九七式戰鬥機乙**.
        - **Ki 43-III Kō** → **1 Shì Zhàn 3 Xíng Jia**. Statcard name → **Nakajima Hikōki | 1 Shì Zhàndòujī 3 Xíng Jia "Sun"**.
            - Mandarin package: **Ki 43-III Kō** → **一式戰三型甲**. Statcard name → **中島飛行機 / 立川飛行機 | 一式戰鬥機三型甲「隼」**.
        - **CW-21** → **C.W.21**. Statcard name → **Curtiss-Wright Corporation Model 21 | C.W.21 Qūzhú Jī**.
            - Mandarin package: **CW-21** → **C.W.21**. Statcard name → **Curtiss-Wright Corporation Model 21 | C.W.21驅逐機**.
        - **I-15** → **E-15 Bisī**. Statcard name → **Czyentral'naâ kliničyeskaâ bol'nicza № 39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye im. Myenžinskogo | E-15 Bisī Xíng Qūzhú Jī**.
            - Mandarin package: **I-15** → **E-15比斯**. Statcard name → **Czyentral'naâ kliničyeskaâ bol'nicza № 39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye im. Myenžinskogo | E-15比斯型驅逐機**.
            - Mandarin + Russian package: **I-15** → **E-15比斯**. Statcard name → **Центральная клиническая больница № 39 Объединённое государственное политическое управление им. Менжинского | E-15比斯型驅逐機**.
        - **I-16-1** → **E-16-5**. Statcard name → **Czyentral'naâ kliničyeskaâ bol'nicza № 39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye im. Myenžinskogo | E-16-5 Xíng Qūzhú Jī**.
            - Mandarin package: **I-16-1** → **E-16-5**. Statcard name → **Czyentral'naâ kliničyeskaâ bol'nicza № 39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye im. Myenžinskogo | E-16-5型驅逐機**.
            - Mandarin + Russian package: **I-16-1** → **E-16-5**. Statcard name → **Центральная клиническая больница № 39 Объединённое государственное политическое управление им. Менжинского | E-16-5型驅逐機**.
        - **I-16-2** → **E-16-10**. Statcard name → **Czyentral'naâ kliničyeskaâ bol'nicza № 39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye im. Myenžinskogo | E-16-10 Xíng Qūzhú Jī**.
            - Mandarin package: **I-16-2** → **E-16-10**. Statcard name → **Czyentral'naâ kliničyeskaâ bol'nicza № 39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye im. Myenžinskogo | E-16-10型驅逐機**.
            - Mandarin + Russian package: **I-16-2** → **E-16-10**. Statcard name → **Центральная клиническая больница № 39 Объединённое государственное политическое управление им. Менжинского | E-16-10型驅逐機**.
        - **I-16-3** → **E-16-17**. Statcard name → **Czyentral'naâ kliničyeskaâ bol'nicza № 39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye im. Myenžinskogo | E-16-17 Xíng Qūzhú Jī**.
            - Mandarin package: **I-16-3** → **E-16-17**. Statcard name → **Czyentral'naâ kliničyeskaâ bol'nicza № 39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye im. Myenžinskogo | E-16-17型驅逐機**.
            - Mandarin + Russian package: **I-16-3** → **E-16-17**. Statcard name → **Центральная клиническая больница № 39 Объединённое государственное политическое управление им. Менжинского | E-16-17型驅逐機**.
        - **Zhōng 28 Jia**: Statcard name → **Czyentral'naâ kliničyeskaâ bol'nicza № 39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye im. Myenžinskogo / Zhōngyāng Fēijī Zhìzào Chang | Zhōng 28 Jia Xíng Qūzhú Jī**.
            - Mandarin package: **Zhōng 28 Jia** → **忠28甲**. Statcard name → **Czyentral'naâ kliničyeskaâ bol'nicza № 39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye im. Myenžinskogo / 中央飛機製造廠 | 忠28甲型驅逐機**.
            - Mandarin + Russian package: **Zhōng 28 Jia** → **忠28甲**. Statcard name → **Центральная клиническая больница № 39 Объединённое государственное политическое управление им. Менжинского / 中央飛機製造廠 | 忠28甲型驅逐機**.
        - **I-15-3** → **E-153**. Statcard name → **Czyentral'naâ kliničyeskaâ bol'nicza № 39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye im. Myenžinskogo | E-153 Qūzhú Jī**.
            - Mandarin package: **I-15-3** → **E-153**. Statcard name → **Czyentral'naâ kliničyeskaâ bol'nicza № 39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye im. Myenžinskogo | E-153驅逐機**.
            - Mandarin + Russian package: **I-15-3** → **E-153**. Statcard name → **Центральная клиническая больница № 39 Объединённое государственное политическое управление им. Менжинского | E-153驅逐機**.
        - **Hs 123 A-1**: Statcard name → **Henschel Flugzeug-Werke | Hs 123 A-1 Xíng Hōngzhà Jī "Héng Jī"**.
            - Mandarin package: Statcard name → **Henschel Flugzeug-Werke | Hs 123 A-1型轟炸機「恆機」**.
        - **V-11-G**: Statcard name → **Vultee Aircraft V-11-G | V-11-G Xíng Hōngzhà Jī**.
            - Mandarin package: Statcard name → **Vultee Aircraft V-11-G | V-11-G型轟炸機**.
        - **V-12-D**: Statcard name → **Vultee Aircraft V-12-D | V-12-D Xíng Hōngzhà Jī**.
            - Mandarin package: Statcard name → **Vultee Aircraft V-12-D | V-12-D型轟炸機**.
        - **Martin 139WC** → **Madīng 139**. Statcard name → **Glenn L. Martin Company Model 139WC | Madīng 139 Hōngzhà Jī**.
            - Mandarin package: **Martin 139WC** → **馬丁139**. Statcard name → **Glenn L. Martin Company Model 139WC | 馬丁139轟炸機**.
        - **C-68C** → **Huòkè III**. Statcard name → **Curtiss-Wright Corporation Hawk Model 68C / Zhōngyāng Fēijī Zhìzào Chang | Huòkè III Qūzhú Jī**.
            - Mandarin package: **C-68C** → **霍克III**. Statcard name → **Curtiss-Wright Corporation Hawk Model 68C / 中央飛機製造廠 | 霍克III驅逐機**.
        - **D.510C**: Statcard name → **Constructions Aéronautiques Émile Dewoitine | D.510C Xíng Qūzhú Jī "Dì Jī"**.
            - Mandarin package: Statcard name → **Constructions Aéronautiques Émile Dewoitine | D.510C型驅逐機「地機」**.
        - **P-66** → **P-48-C**. Statcard name → **Vultee Aircraft V-48-C | P-48-C Xíng Qūzhú Jī "Qiánfēng"**.
            - Mandarin package: **P-66** → **P-48-C**. Statcard name → **Vultee Aircraft V-48-C | P-48-C型驅逐機「前鋒」**.
        - **P-43A-1-RE** → **P-43**. Statcard name → **Republic Aviation Corporation AP-4A | P-43 Qūzhú Jī**.
            - Mandarin package: **P-43A-1-RE** → **P-43**. Statcard name → **Republic Aviation Corporation AP-4A | P-43驅逐機**.
        - **P-40E-1-CU** → **P-40E-CU**. Statcard name → **Curtiss-Wright Corporation Hawk Model 87B-2 | P-40E-CU Xíng Qūzhú Jī**.
            - Mandarin package: **P-40E-1-CU** → **P-40E-CU**. Statcard name → **Curtiss-Wright Corporation Hawk Model 87B-2 | P-40E-CU型驅逐機**.
        - **A-29-LO**: Statcard name → **Lockheed Corporation Model 414 | A-29-LO Hōngzhà Jī**.
            - Mandarin package: Statcard name → **Lockheed Corporation Model 414 | A-29-LO轟炸機**.
        - **DB-3A** → **D.B.3**. Statcard name → **Opytno-konstruktorskoye bûro № 39 | D.B.3 Hōngzhà Jī**.
            - Mandarin package: **DB-3A** → **D.B.3**. Statcard name → **Opytno-konstruktorskoye bûro № 39 | D.B.3轟炸機**.
            - Mandarin + Russian package: **DB-3A** → **D.B.3**. Statcard name → **Опытно-конструкторское бюро № 39 | D.B.3轟炸機**.
        - **SB 2M-103U** → **C.B. (M-103U)**. Statcard name → **Opytno-konstruktorskoye bûro № 156 | C.B. Hōngzhà Jī (M-103U)**.
            - Mandarin package: **SB 2M-103U** → **C.B. (M-103U)**. Statcard name → **Opytno-konstruktorskoye bûro № 156 | C.B.轟炸機 (M-103U)**.
            - Mandarin + Russian package: **SB 2M-103U** → **C.B. (М-103У)**. Statcard name → **Опытно-конструкторское бюро № 156 | C.B.轟炸機 (М-103У)**.
        - **P1Y1** → **Yínhé 11 Xíng**. Statcard name → **Nakajima Hikōki | Yínhé 11 Xíng Hōngzhà Jī**.
            - Mandarin package: **P1Y1** → **銀河一一型**. Statcard name → **中島飛行機 | 銀河一一型轟炸機**.
        - **H-81A-3 (AVG)** → **Huòkè 81A-3**. Statcard name → **Curtiss-Wright Corporation Hawk Model 81A-3 / Central Aircraft Manufacturing Company | Huòkè 81A-3 Xíng Qūzhú Jī**.
            - Mandarin package: **H-81A-3 (AVG)** → **霍克81A-3**. Statcard name → **Curtiss-Wright Corporation Hawk Model 81A-3 / 中央飛機製造廠 | 霍克81A-3型驅逐機**.
        - **Ki 45 Kai Hei (Tei)** → **2 Shì Shuāng Zuò Zhàn Bing (Dīng)**. Statcard name → **Kawasaki Kōkūki Kōgyō | 2 Shì Shuāng Zuò Zhàndòujī Bing "Tú Lóng" (Dīng Zhuāngbèi)**.
            - Mandarin package: **Ki 45 Kai Hei (Tei)** → **二式雙座戰丙 (丁)**. Statcard name → **川崎航空機工業 | 二式雙座戰鬥機丙「屠龍」(丁装備)**.
        - **P-47D-23-RA**: Statcard name → **Republic Aviation Corporation AP-10 | P-47D-23-RA Xíng Qūzhú Jī**.
            - Mandarin package: Statcard name → **Republic Aviation Corporation AP-10 | P-47D-23-RA型驅逐機**.
        - **F-47D-30-RE**: Statcard name → **Republic Aviation Corporation AP-10 | F-47D-30-RE Xíng Qūzhú Jī**.
            - Mandarin package: Statcard name → **Republic Aviation Corporation AP-10 | F-47D-30-RE型驅逐機**.
        - **F-47N-25-RE**: Statcard name → **Republic Aviation Corporation AP-10 | F-47N-25-RE Xíng Qūzhú Jī**.
            - Mandarin package: Statcard name → **Republic Aviation Corporation AP-10 | F-47N-25-RE型驅逐機**.
        - **F-51D-20-NA**: Statcard name → **North American Aviation NA-111 | F-51D-20-NA Xíng Qūzhú Jī "Yema Jī"**.
            - Mandarin package: Statcard name → **North American Aviation NA-111 | F-51D-20-NA型驅逐機「野馬機」**.
        - **F-51K-15-NT**: Statcard name → **North American Aviation NA-111 | F-51K-15-NT Xíng Qūzhú Jī "Yema Jī"**.
            - Mandarin package: Statcard name → **North American Aviation NA-111 | F-51D-15-NT型驅逐機「野馬機」**.
        - **P-51C-11-NT**: Statcard name → **North American Aviation NA-103 | P-51C-11-NT Xíng Qūzhú Jī "Yema Jī" «Evalina»**.
            - Mandarin package: Statcard name → **North American Aviation NA-103 | P-51C-11-NT型驅逐機「野馬機」«Evalina»**.
        - **Ki-44-II Hei** → **2 Shì Zhàn 2 Xíng Bing**. Statcard name → **Nakajima Hikōki | 2 Shì Zhàndòujī 2 Xíng Bing "Zhōngkuí"**.
            - Mandarin package: **Ki-44-II Hei** → **2 Shì Zhàn 2 Xíng Bing**. Statcard name → **中島飛行機 | 二式戰鬥機二型丙「鍾馗」**.
        - **Ki-61-I Otsu** → **3 Shì Zhàn 1 Xíng**. Statcard name → **Kawasaki Kōkūki Kōgyō | 3 Shì Zhàndòujī 1 Xíng Yi "Fēiyàn"**.
            - Mandarin package: **Ki-61-I Otsu** → **三式戰一型乙**. Statcard name → **川崎航空機工業 | 三式戰鬥機一型乙「飛燕」**.
        - **FB-26**: Statcard name → **de Havilland Aircraft Company DH.98 | FB-26 Hōngzhà Jī**.
            - Mandarin package: Statcard name → **de Havilland Aircraft Company DH.98 | FB-26轟炸機**.
        - **P-38L-1-LO**: Statcard name → **Lockheed Corporation | P-38L-1-LO Xíng Qūzhú Jī "Shuāng Shēn Jī"**.
            - Mandarin package: Statcard name → **Lockheed Corporation | P-38L-1-LO型驅逐機「雙身機」**.
        - **B-25J-30-NC**: Statcard name → **North American Aviation NA-108 | B-25J-30-NC Xíng Hōngzhà Jī**.
            - Mandarin package: Statcard name → **North American Aviation NA-108 | B-25J-30-NC型轟炸機**.
        - **A6M2 (21 Gata)** → **0 Shì Zhàn 21 Xíng**. Statcard name → **Mitsubishi Jū Kōgyō | 0 Shì Zhàndòujī 21 Xíng "Líng"**.
            - Mandarin package: **A6M2 (21 Gata)** → **〇式戰二一型**. Statcard name → **三菱重工業 | 〇式戰鬥機二一型「零」**.
        - **La-11** → **Lā 11**. Statcard name → **Opytno-konstruktorskoye bûro № 301 | Lā 11 Xíng Fēijī**.
            - Mandarin package: **La-11** → **拉11**. Statcard name → **Opytno-konstruktorskoye bûro № 301 | 拉11型飞机**.
            - Mandarin + Russian package: **La-11** → **拉11**. Statcard name → **Опытно-конструкторское бюро № 301 | 拉11型飞机**.
        - **La-9** → **Lā 9**. Statcard name → **Opytno-konstruktorskoye bûro № 301 | Lā 9 Xíng Fēijī**.
            - Mandarin package: **La-9** → **拉9**. Statcard name → **Opytno-konstruktorskoye bûro № 301 | 拉9型飞机**.
            - Mandarin + Russian package: **La-9** → **拉9**. Statcard name → **Опытно-конструкторское бюро № 301 | 拉9型飞机**.
        - **IL-10 (1947)** → **Yīěr 10**. Statcard name → **Opytno-konstruktorskoye bûro № 39 | Yīěr 10 Xíng Fēijī**.
            - Mandarin package: **IL-10 (1947)** → **伊尔10**. Statcard name → **Opytno-konstruktorskoye bûro № 39 | 伊尔10型飞机**.
            - Mandarin + Russian package: **IL-10 (1947)** → **伊尔10**. Statcard name → **Опытно-конструкторское бюро № 39 | 伊尔10型飞机**.
        - **P4Y-2**: Statcard name → **Consolidated Aircraft Corporation | P4Y-2 Xíng Xúnluó Jī**.
            - Mandarin package: Statcard name → **Consolidated Aircraft Corporation | P4Y-2型巡邏機**.
        - **Tu-2S-44** → **Dù 2S-44**. Statcard name → **Czyentral'noye konstruktorskoye bûro № 29 | Dù 2S-44 Xíng Fēijī**.
            - Mandarin package: **Tu-2S-44** → **杜2S-44**. Statcard name → **Czyentral'noye konstruktorskoye bûro № 29 | 杜2S syerii 44型飞机**.
            - Mandarin + Russian package: **Tu-2S-44** → **杜2С-44**. Statcard name → **Центральное конструкторское бюро № 29 | 杜2С серии 44型飞机**.
        - **Qīng 6**: Statcard name → **Gosudarstvyennyj soûznyj opytnyj zavod № 49 / Zhōngguó tèzhong fēixíngqì yánjiū suo | Qīng 6 Xíng Fēijī**.
            - Mandarin package: **Qīng 6** → **青6**. Statcard name → **Gosudarstvyennyj soûznyj opytnyj zavod № 49 / 中国特种飞行器研究所 | 青6型飞机**.
            - Mandarin + Russian package: **Qīng 6** → **青6**. Statcard name → **Государственный союзный опытный завод № 49 / 中国特种飞行器研究所 | 青6型飞机**.
        - **Ki 84-I Kō** → **4 Shì Zhàn 1 Xíng Jia**. Statcard name → **Nakajima Hikōki | 4 Shì Zhàndòujī 1 Xíng Jia "Jífēng"**.
            - Mandarin package: **Ki 84-I Kō** → **四式戰一型甲**. Statcard name → **中島飛行機 | 四式戰鬥機一型甲「疾風」**.
        - **F-86F-30-NA**: Statcard name → **North American Aviation NA-191 | F-86F-30-NA Xíng Zhàndòu Jī "Jūndāo Jī"**.
            - Mandarin package: Statcard name → **North American Aviation NA-191 | F-86F-30-NA型戰鬥機「軍刀機」**.
        - **F-86F-40-NA**: Statcard name → **North American Aviation NA-227 | F-86F-40-NA Xíng Zhàndòu Jī "Jūndāo Jī"**.
            - Mandarin package: Statcard name → **North American Aviation NA-227 | F-86F-40-NA型戰鬥機「軍刀機」**.
        - **MiG-9** → **Migé 9**. Statcard name → **Opytno-konstruktorskoye bûro № 155 | Migé 9 Xíng Fēijī**.
            - Mandarin package: **MiG-9** → **米格9**. Statcard name → **Opytno-konstruktorskoye bûro № 155 | 米格9型飞机**.
            - Mandarin + Russian package: **MiG-9** → **米格9**. Statcard name → **Опытно-конструкторское бюро № 155 | 米格9型飞机**.
        - **I-307**: Statcard name → **Opytno-konstruktorskoye bûro № 155 | izd. FF | I-307**.
            - Mandarin + Russian package: **I-307** → **И-307**. Statcard name → **Опытно-конструкторское бюро № 155 | изд. ФФ | И-307**.
        - **MiG-15bis** → **Migé 15 Bisī**. Statcard name → **Opytno-konstruktorskoye bûro № 155 | Migé 15 Bisī Xíng Fēijī**.
            - Mandarin package: **MiG-15bis** → **米格15比斯**. Statcard name → **Opytno-konstruktorskoye bûro № 155 | 米格15比斯型飞机**.
            - Mandarin + Russian package: **MiG-15bis** → **米格15比斯**. Statcard name → **Опытно-конструкторское бюро № 155 | 米格15比斯型飞机**.
        - **MiG-17** → **Migé 17**. Statcard name → **Opytno-konstruktorskoye bûro № 155 | Migé 17 Xíng Fēijī**.
            - Mandarin package: **MiG-17** → **米格17**. Statcard name → **Opytno-konstruktorskoye bûro № 155 | 米格17型飞机**.
            - Mandarin + Russian package: **MiG-17** → **米格17**. Statcard name → **Опытно-конструкторское бюро № 155 | 米格17型飞机**.
        - **F-84G-21-RE**: Statcard name → **Republic Aviation Corporation AP-23 | F-84G-21-RE Xíng Zhàndòu Jī "Léitíng Shì"**.
            - Mandarin package: Statcard name → **Republic Aviation Corporation AP-23 | F-84G-21-RE型戰鬥機「雷霆式」**.
        - **F-84G-31-RE**: Statcard name → **Republic Aviation Corporation AP-23 | F-84G-31-RE Xíng Zhàndòu Jī "Léitíng Shì"**.
            - Mandarin package: Statcard name → **Republic Aviation Corporation AP-23 | F-84G-31-RE型戰鬥機「雷霆式」**.
        - **Tu-4** → **Dù 4**. Statcard name → **Opytno-konstruktorskoye bûro № 156 | Dù 4 Xíng Fēijī**.
            - Mandarin package: **Tu-4** → **杜4**. Statcard name → **Opytno-konstruktorskoye bûro № 156 | 杜4型飞机**.
            - Mandarin + Russian package: **Tu-4** → **杜4**. Statcard name → **Опытно-конструкторское бюро № 156 | 杜4型飞机**.
        - **Il-28** → **Yīěr 28 (1947)**. Statcard name → **Opytno-konstruktorskoye bûro № 39 | Yīěr 28 Xíng Fēijī (1947)**.
            - Mandarin package: **Il-28** → **伊尔28 (1947)**. Statcard name → **Opytno-konstruktorskoye bûro № 39 | 伊尔28型飞机 (1947)**.
            - Mandarin + Russian package: **Il-28** → **伊尔28 (1947)**. Statcard name → **Опытно-конструкторское бюро № 39 | 伊尔28型飞机 (1947)**.
        - **F-100A-16-NA**: Statcard name → **North American Aviation NA-192 | F-100A-16-NA Xíng Zhàndòu Jī "Chāojí Jūndāo Jī"**.
            - Mandarin package: Statcard name → **North American Aviation NA-192 | F-100A-16-NA型戰鬥機「超級軍刀機」**.
        - **F-100F-6-NA**: Statcard name → **North American Aviation NA-243 | F-100F-6-NA Xíng Zhàndòu Jī "Chāojí Jūndāo Jī"**.
            - Mandarin package: Statcard name → **North American Aviation NA-243 | F-100F-6-NA型戰鬥機「超級軍刀機」**.
        - **F-104A-25-LO**: Statcard name → **Lockheed Corporation | F-104A-25-LO Xíng Zhàndòu Jī "Xīng Shì Zhàndòu Jī"**.
            - Mandarin package: Statcard name → **Lockheed Corporation | F-104A-25-LO型戰鬥機「星式戰鬥機」**.
        - **F-104G-10-LO**: Statcard name → **Lockheed Corporation | F-104G-10-LO Xíng Zhàndòu Jī "Xīng Shì Zhàndòu Jī"**.
            - Mandarin package: Statcard name → **Lockheed Corporation | F-104G-10-LO型戰鬥機「星式戰鬥機」**.
        - **J6A**: Statcard name → **Opytno-konstruktorskoye bûro № 155 SM-7/3 / Guóyíng Sōnglíng Jīxiè Chang | J6A Xíng Fēijī**.
            - Mandarin package: Statcard name → **Opytno-konstruktorskoye bûro № 155 SM-7/3 / 国营松陵机械厂 | J6A型飞机**.
            - Full Mandarin package: **J6A** → **歼6A**. Statcard name → **Opytno-konstruktorskoye bûro № 155 SM-7/3 / 国营松陵机械厂 | 歼6A型飞机**.
            - Mandarin + Russian package: Statcard name → **Опытно-конструкторское бюро № 155 СМ-7/3 / 国营松陵机械厂 | J6A型飞机**.
            - Full Mandarin + Russian package: **J6A** → **歼6A**. Statcard name → **Опытно-конструкторское бюро № 155 СМ-7/3 / 国营松陵机械厂 | 歼6A型飞机**.
        - **J7B** → **J7II**. Statcard name → **Guóyíng 132 Chang | J7II Xíng Fēijī**.
            - Mandarin package: **J7B** → **J7II**. Statcard name → **Opytno-konstruktorskoye bûro № 155 / 国营132厂 | J7II型飞机**.
            - Full Mandarin package: **J7B** → **歼7II**. Statcard name → **Opytno-konstruktorskoye bûro № 155 / 国营132厂 | 歼7II型飞机**.
            - Mandarin + Russian package: **J7B** → **J7II**. Statcard name → **Опытно-конструкторское бюро № 155 / 国营132厂 | J7II型飞机**.
            - Full Mandarin + Russian package: **J7B** → **歼7II**. Statcard name → **Опытно-конструкторское бюро № 155 / 国营132厂 | 歼7II型飞机**.
        - **J7D** → **K/JJ7D**. Statcard name → **Opytno-konstruktorskoye bûro № 155 / Guóyíng Sōnglíng Jīxiè Chang | K/JJ7D Xíng Fēijī**.
            - Mandarin package: **J7D** → **K/JJ7D**. Statcard name → **Opytno-konstruktorskoye bûro № 155 / 国营松陵机械厂 | K/JJ7D型飞机**.
            - Mandarin + Russian package: **J7D** → **K/JJ7D**. Statcard name → **Опытно-конструкторское бюро № 155 / 成都飛機制造厂 | K/JJ7D型飞机**.
        - **J7E** → **K/JJ7E**. Statcard name → **Guóyíng Sōnglíng Jīxiè Chang | K/JJ7E Xíng Fēijī**.
            - Mandarin package: **J7E** → **K/JJ7E**. Statcard name → **成都飛機制造厂 | K/JJ7E型飞机**.
        - **Q5**: Statcard name → **Nánchāng Fēijī Zhìzào Gōngsī | Q5 Xíng Fēijī**.
            - Mandarin package: Statcard name → **南昌飞机制造公司 | Q5型飞机**.
            - Full Mandarin package: **Q5** → **强5**. Statcard name → **南昌飞机制造公司 | 强5型飞机**.
        - **Q5B**: Statcard name → **Nánchāng Fēijī Zhìzào Gōngsī | Q5B Xíng Fēijī**.
            - Mandarin package: Statcard name → **南昌飞机制造公司 | Q5B型飞机**.
            - Full Mandarin package: **Q5B** → **强5B**. Statcard name → **南昌飞机制造公司 | 强5B型飞机**.
        - **Q5L** → **K/JQ5L**. Statcard name → **Nánchāng Fēijī Zhìzào Gōngsī | K/JQ5L Xíng Fēijī**.
            - Mandarin package: **Q5L** → **K/JQ5L**. Statcard name → **南昌飞机制造公司 | K/JQ5L型飞机**.
        - **F-5A-25-NO**: Statcard name → **Northrop Corporation N-156F | F-5A-25-NO Xíng Zhàndòu Jī**.
            - Mandarin package: Statcard name → **Northrop Corporation N-156F | F-5A-25-NO型戰鬥機**.
        - **F-5E**: Statcard name → **Northrop Corporation F-5-21 / Hàn Xiáng Hángkōng Gōngyè | F-5E Xíng Zhōngzhèng Hào Zhàndòu Jī**.
            - Mandarin package: Statcard name → **Northrop Corporation F-5-21 / 漢翔航空工業 | F-5E型中正號戰鬥機**.
        - **J8B** → **K/JJ8B**. Statcard name → **Shěnyáng Fēijī Gōngyè (Jítuán) | K/JJ8B Xíng Fēijī**.
            - Mandarin package: **J8B** → **K/JJ8B**. Statcard name → **沈阳飞机工业 (集团) | K/JJ8B型飞机**.
        - **J8F** → **K/JJ8F**. Statcard name → **Shěnyáng Fēijī Gōngyè (Jítuán) | K/JJ8F Xíng Fēijī**.
            - Mandarin package: **J-8F** → **K/JJ8F**. Statcard name → **沈阳飞机工业 (集团) | K/JJ8F型飞机**.
        - **H/JJH7**:
            - Mandarin package: Statcard name → **西安飞机工业 (集团) | H/JJH7型飞机 "飞豹"**.
        - **K/JJH7A**:
            - Mandarin package: Statcard name → **西安飞机工业 (集团) | K/JJH7A型飞机 "飞豹"**.
        - **K/JJH7A (prototype)**:
            - Mandarin package: Statcard name → **西安飞机工业 (集团) | K/JJH7A型飞机 "飞豹" (prototype)**.
        - **A-5C** → **A5C (2003)**. Statcard name → **Nánchāng Fēijī Zhìzào Gōngsī | A5C Xíng Fēijī (2003)**.
            - Mandarin package: **A-5C** → **A5C (2003)**. Statcard name → **南昌飞机制造公司 | A5C型飞机 (2003)**.
        - **F-16A-20-CF**: Statcard name → **Lockheed Martin Corporation | F-16A-20-CF Xíng Zhàndòu Jī**.
            - Mandarin package: Statcard name → **Lockheed Martin Corporation | F-16A-20-CF型戰鬥機**.
        - **J10A** → **K/JJ10A**. Statcard name → **Chéngdū Fēijī Gōngyè (Jítuán) | K/JJ10A Xíng Fēijī "Meng Lóng"**.
            - Mandarin package: **J10A** → **K/JJ10A**. Statcard name → **成都飞机工业 (集团) | K/JJ10A型飞机 "猛龙"**.
        - **Huànxiàng 2000-5** → **M-2000-5**. Statcard name → **Dassault Aviation | M-2000-5 Xíng Zhàndòu Jī**.
            - Mandarin package: **Huànxiàng 2000-5** → **M-2000-5**. Statcard name → **Dassault Aviation | M-2000-5型戰鬥機**.
        - **Su-27SK** → **K/JJ11**. Statcard name → **PAO «Kompaniâ „Sukhoj“» / Shěnyáng Fēijī Gōngyè (Jítuán) | K/JJ11 Xíng Fēijī "Yìng Lóng"**.
            - Mandarin package: **Su-27SK** → **K/JJ11**. Statcard name → **PAO «Kompaniâ „Sukhoj“» / 沈阳飞机工业 (集团) | K/JJ11型飞机 "应龙"**.
            - Mandarin + Russian package: **Su-27SK** → **K/JJ11**. Statcard name → **ПАО «Компания „Сухой“» / 沈阳飞机工业 (集团) | K/JJ11型飞机 "应龙"**.
        - **J11A (MLU)** → **K/JJ11A (MLU)**. Statcard name → **PAO «Kompaniâ Sukhoj» / Shěnyáng Fēijī Gōngyè (Jítuán) | K/JJ11A Xíng Fēijī "Yìng Lóng" (Mid-Life Update)**.
            - Mandarin package: **J11A (MLU)** → **K/JJ11A (MLU)**. Statcard name → **PAO «Kompaniâ Sukhoj» / 沈阳飞机工业 (集团) | K/JJ11A型飞机 "应龙" (Mid-Life Update)**.
            - Mandarin + Russian package: **J11A (MLU)** → **K/JJ11A (MLU)**. Statcard name → **ПАО «Компания Сухой» / 沈阳飞机工业 (集团) | K/JJ11A型飞机 "应龙" (Mid-Life Update)**.
        - **J11B** → **K/JJ11B**. Statcard name → **PAO «Kompaniâ Sukhoj» / Shěnyáng Fēijī Gōngyè (Jítuán) | K/JJ11B Xíng Fēijī "Yìng Lóng"**.
            - Mandarin package: **J11B** → **K/JJ11B**. Statcard name → **PAO «Kompaniâ Sukhoj» / 沈阳飞机工业 (集团) | K/JJ11B型飞机 "应龙"**.
            - Mandarin + Russian package: **J11B** → **K/JJ11B**. Statcard name → **ПАО «Компания Сухой» / 沈阳飞机工业 (集团) | K/JJ11B型飞机 "应龙"**.
        - **JF-17 Blāk I** → **JF-17 Block I**. Statcard name **Chéngdū Phējī Udyoga Samūha + Pākistān Aironāṭikal Kampḷiks | JF-17 Block I Thunder**.
            - Mandarin package: Statcard name → **Pakistan Aeronautical Complex / 成都飞机工业集团 | JF-17 Block I Thunder**.
        - **YL1** → **GJ1**. Statcard name → **Chéngdū Fēijī Gōngyè (Jítuán) | GJ1 Xíng Wúrénjī**.
            - Mandarin package: 
            - Full Mandarin package: **YL1** → **攻击1** Statcard name → **成都飞机工业 (集团) | 攻击1型无人机**.
        - **Ki 27 / 43-III** (folder) → **97 Shì Zhàn / 1 Shì Zhàndòujī 3 Xíng**.
            - Mandarin package: Folder name → **九七式戰 / 一式戰鬥機三型**.
        - **Zhōng 28 / I-16-1** (folder) → **Zhōng 28 / E-16-5**.
            - Mandarin package: Folder name → **忠28 / E-16-5**.
        - **DB-3A / SB 2M-103U** (folder) → **D.B.3 / C.B. (M-103U)**.
            - Mandarin + Russian package: Folder name → **D.B.3 / C.B. (М-103У)**.
        - **MiG-9 / I-307** (folder) → **Migé 9 / I-307**.
            - Mandarin package: Folder name → **米格9 / I-307**.
            - Mandarin + Russian package: Folder name → **米格9 / И-307**.
        - **MiG-15bis / 17** (folder) → **Migé 15 Bisī / 17**.
            - Mandarin package: Folder name → **米格15比斯 / 17**.
        - **J6A / 7B** (folder) → **J6A / 7II**.
            - Full Mandarin package: Folder name → **歼6A / 7II**.
        - **Su-27SK / J11A** (folder) → **K/JJ11 / 11A**.
        - **Z11WA**: Statcard name → **Chānghé Fēijī Gōngyè (Jítuán) | Z11WA Xíng Wuzhuāng Zhíshēngjī**.
            - Mandarin package: Statcard name → **昌河飞机工业 (集团) | Z11WA型武装直升机**.
            - Full Mandarin package: **Z11WA** → **直11WA**. Statcard name → **昌河飞机工业 (集团) | 直11WA型武装直升机**.
        - **SA 342 L**: Statcard name → **Société Nationale Industrielle Aérospatiale | SA 342 L Xíng Wuzhuāng Zhíshēngjī**.
            - Mandarin package: Statcard name → **Société Nationale Industrielle Aérospatiale | SA 342 L型武装直升机**.
        - **Z9W**: Statcard name → **Hā'ěrbīn Fēijī Gōngyè (Jítuán) | Z9W Xíng Wuzhuāng Zhíshēngjī**.
            - Mandarin package: Statcard name → **哈尔滨飞机工业 (集团) | Z9W型武装直升机**.
            - Full Mandarin package: **Z9W** → **直9W**. Statcard name → **哈尔滨飞机工业 (集团) | 直9W型武装直升机**.
        - **Z9WA**: Statcard name → **Hā'ěrbīn Fēijī Gōngyè (Jítuán) | Z9WA Xíng Wuzhuāng Zhíshēngjī**.
            - Mandarin package: Statcard name → **哈尔滨飞机工业 (集团) | Z9WA型武装直升机**.
            - Full Mandarin package: **Z9WA** → **直9WA**. Statcard name → **哈尔滨飞机工业 (集团) | 直9WA型武装直升机**.
        - **Z19**: Statcard name → **Hā'ěrbīn Fēijī Gōngyè (Jítuán) | Z19 Xíng Wuzhuāng Zhíshēngjī**.
            - Mandarin package: Statcard name → **哈尔滨飞机工业 (集团) | Z19型武装直升机**.
            - Full Mandarin package: **Z19** → **直19**. Statcard name → **哈尔滨飞机工业 (集团) | 直19型武装直升机**.
        - **Z19E**: Statcard name → **Hā'ěrbīn Fēijī Gōngyè (Jítuán) | Z19E Xíng Wuzhuāng Zhíshēngjī**.
            - Mandarin package: Statcard name → **哈尔滨飞机工业 (集团) | Z19E型武装直升机**.
            - Full Mandarin package: **Z19E** → **直19E**. Statcard name → **哈尔滨飞机工业 (集团) | 直19E型武装直升机**.
        - **OH-58D**: Statcard name → **Bell Helicopter Textron Model 406 | OH-58D Zhàn Sōu Zhíshēngjī**.
            - Mandarin package: Statcard name → **Bell Helicopter Textron Model 406 | OH-58D戰搜直升機**.
        - **AH-1W**: Statcard name → **Bell Helicopter Textron Model 209 | AH-1W Zhàndòu Zhíshēngjī**.
            - Mandarin package: Statcard name → **Bell Helicopter Textron Model 209 |  AH-1W戰鬥直升機**.
        - **Z10**: Statcard name → **Chānghé Fēijī Gōngyè (Jítuán) | Z10 Xíng Wuzhuāng Zhíshēngjī**.
            - Mandarin package: Statcard name → **昌河飞机工业 (集团) | Z10型武装直升机**.
            - Full Mandarin package: **Z10** → **直10**. Statcard name → **昌河飞机工业 (集团) | 直10型武装直升机**.
        - **Z10ME-02**: Statcard name → **Chānghé Fēijī Gōngyè (Jítuán) | Z10ME-02 Xíng Wuzhuāng Zhíshēngjī**.
            - Mandarin package: Statcard name → **昌河飞机工业 (集团) | Z10ME-02型武装直升机**.
            - Full Mandarin package: **Z10ME-02** → **直10ME-02**. Statcard name → **昌河飞机工业 (集团) | 直10ME-02型武装直升机**.
        - **L/Z10 (2018)** → **Z10 (2018)**. Statcard name → **Chānghé Fēijī Gōngyè (Jítuán) | Z10 Xíng Wuzhuāng Zhíshēngjī (2018)**.
            - Mandarin package: Statcard name → **昌河飞机工业 (集团) | Z10型武装直升机 (2018)**.
            - Full Mandarin package: **L/Z10 (2018)** → **直10 (2018)**. Statcard name → **昌河飞机工业 (集团) | 直10型武装直升机 (2018)**.
        - **AH-64E (v6)**: Statcard name → **Boeing Defense, Space & Security | AH-64E Zhàndòu Zhíshēngjī (Capability Version 6)**.
            - Mandarin package: Statcard name → **Boeing Defense, Space & Security | AH-64E戰鬥直升機 (Capability Version 6)**.
        - **M8 LAC** → **M8**. Statcard name → **Ford Motor Company | M8 Zhuāngjia Chē**.
            - Mandarin package: **M8 LAC** → **M8**. Statcard name → **Ford Motor Company | M8裝甲車**.
        - **T-26 (1937)** → **Tè 26 (1937)**. Statcard name → **Vickers-Armstrongs / Opytno-konstruktorskij myekhaničyeskij otdyel | Tè 26 Qīngxíng Zhànchē (1937)**.
            - Mandarin package: **T-26 (1937)** → **特26 (1937)**. Statcard name → **Vickers-Armstrongs / Opytno-konstruktorskij myekhaničyeskij otdyel | 特26轻型戰車 (1937)**.
            - Mandarin + Russian package: **T-26 (1937)** → **特26 (1937)**. Statcard name → **Vickers-Armstrongs / Опытно-конструкторский механический отдел | 特26轻型戰車 (1937)**.
        - **T-26 (1937) (Dì 200 Shī)** → **Tè 26 (1937) (Dì 200 Shī)**. Statcard name → **Vickers-Armstrongs / Opytno-konstruktorskij myekhaničyeskij otdyel | Tè 26 Qīngxíng Zhànchē (1937) (Dì 200 Shī)**.
            - Mandarin package: **T-26 (1937) (Dì 200 Shī)** → **特26 (1937) (第200师)**. Statcard name → **Vickers-Armstrongs / Opytno-konstruktorskij myekhaničyeskij otdyel | 特26轻型戰車 (1937) (第200师)**.
            - Mandarin + Russian package: **T-26 (1937) (Dì 200 Shī)** → **特26 (1937) (第200师)**. Statcard name → **Vickers-Armstrongs / Опытно-конструкторский механический отдел | 特26轻型戰車 (1937) (第200师)**.
        - **Chi-Ha** → **97 Shì**. Statcard name → **Mitsubishi Jū Kōgyō | 97 Shì Zhōngxíng Zhànchē**.
            - Mandarin package: **Chi-Ha** → **九七式**. Statcard name → **三菱重工業 | 九七式中型戰車**.
        - **Chi-Ha Kai** → **97 Shì (1 Shì)**. Statcard name → **Mitsubishi Jū Kōgyō | 97 Shì Gai Zhōngxíng Zhànchē (1 Shì 47 Háomi Zhànchē Pào)**.
            - Mandarin package: **Chi-Ha Kai** → **九七式 (一式)**. Statcard name → **三菱重工業 | 九七式中型戰車 (一式四七毫米戰車砲)**.
        - **le.Pz.Spw. (2cm) A** → **Háoxū Shì 4.5 Dūn**. Statcard name → **Eisenwerk Weserhütte | Háoxū Shì 4.5 Dūn Zhuāngjia Chē**.
            - Mandarin package: **le.Pz.Spw. (2cm) A** → **豪须式四點五吨**. Statcard name → **Eisenwerk Weserhütte | 豪须式四點五吨装甲車**.
        - **M8 HMC** → **8 Shì**. Statcard name → **United States Army Ordnance Department | 8 Shì 75 Pào Zhànchē**.
            - Mandarin package: **M8 HMC** → **八式**. Statcard name → **United States Army Ordnance Department | 八式七五砲戰車**.
        - **SU-76M** → **SU-76**. Statcard name → **Kirovskij mašinostroityel'nyj zavod № 38 im. 1 Maâ (NKTP) | SU-76 Zìxíng Huopào**.
            - Mandarin package: **SU-76M** → **SU-76**. Statcard name → **Kirovskij mašinostroityel'nyj zavod № 38 im. 1 Maâ (NKTP) | SU-76自行火砲**.
            - Mandarin + Russian package: **SU-76M** → **СУ-76**. Statcard name → **Кировский машиностроительный завод № 38 им. 1 Мая (НКТП) | СУ-76自行火砲**.
        - **M3A3**: Statcard name → **United States Army Ordnance Department | M3A3 Qīngxíng Zhànchē**.
            - Mandarin package: Statcard name → **United States Army Ordnance Department | M3A3轻型戰車**.
        - **M3A3 (1st PTG)** → **M3A3 (Dì 1 Lín Zhàn Tuán)**. Statcard name → **United States Army Ordnance Department | M3A3 Qīngxíng Zhànchē (Dì 1 Línshí Zhànchē Tuán)**.
            - Mandarin package: **M3A3 (1st PTG)** → **M3A3 (第一临战团)**. Statcard name → **United States Army Ordnance Department | M3A3轻型戰車 (第一临时战车团)**.
        - **M5A1**: Statcard name → **United States Army Ordnance Department | M5A1 Qīngxíng Zhànchē**.
            - Mandarin package: Statcard name → **United States Army Ordnance Department | M5A1轻型戰車**.
        - **M24**: Statcard name → **United States Army Ordnance Department + Cadillac Motor Car Division | M24 Zhànchē**.
            - Mandarin package: Statcard name → **United States Army Ordnance Department + Cadillac Motor Car Division | M24戰車**.
        - **M4A4**: Statcard name → **United States Army Ordnance Department | M4A4 Zhōngxíng Zhànchē**.
            - Mandarin package: Statcard name → **United States Army Ordnance Department | M4A4中型戰車**.
        - **M4A4 (1st PTG)** → **M4A4 (Dì 1 Lín Zhàn Tuán)**. Statcard name → **United States Army Ordnance Department | M4A4 Zhōngxíng Zhànchē (Dì 1 Línshí Zhànchē Tuán)**.
            - Mandarin package: **M4A4 (1st PTG)** → **M4A4 (第一临战团)**. Statcard name → **United States Army Ordnance Department | M4A4中型戰車 (第一临时战车团)**.
        - **M4A1 (75) W** → **M4A1**. Statcard name → **United States Army Ordnance Department | M4A1 Zhōngxíng Zhànchē**.
            - Mandarin package: **M4A1 (75) W** → **M4A1**. Statcard name → **United States Army Ordnance Department | M4A1中型戰車**.
        - **CCKW 353 (M45C)** → **Jì Mu Xī 10 Lún (M45C)**. Statcard name → **GMC Truck and Coach | Jì Mu Xī 10 Lún Dà Kachē (Mount, Gun: Multiple Caliber .50 Machine Gun, M45C)**.
            - Mandarin package: **CCKW 353 (M45C)** → **季姆西十輪 (M45C)**. Statcard name → **GMC Truck and Coach | 季姆西十輪大卡車 (Mount, Gun: Multiple Caliber .50 Machine Gun, M45C)**.
        - **LVT(A)(4) (ZiS-2)** (USA & China) → **LVT (ZiS-2)**. Statcard name → **Food Machinery Corporation | LVT Shuilù Tankè (ZiS-2 obr. 1941 g.)**.
            - Mandarin package: **LVT(A)(4) (ZiS-2)** → **LVT (ZiS-2)**. Statcard name → **Food Machinery Corporation | LVT水陆坦克 (ZiS-2 obr. 1941 g.)**.
            - Mandarin + Russian package: **LVT(A)(4) (ZiS-2)** → **LVT (ЗиС-2)**. Statcard name → **Food Machinery Corporation | LVT水陆坦克 (ЗиС-2 обр. 1941 г.)**.
        - **M10 GMC** → **M10**. Statcard name → **United States Army Ordnance Department | M10 Qūzhú Pào Chē**.
            - Mandarin package: **M10 GMC** → **M10**. Statcard name → **United States Army Ordnance Department | M10驅逐砲車**.
        - **211 (ZPL63)** → **211 (4 Hào) (63 Shì)**. Statcard name → **Xīnán Chēliàng Zhìzào Chang | 211 (Yàng Chē 4 Hào) (1963 Nián Shì 85 Háomi Tankè Pào)**.
            - Mandarin package: **211 (ZPL63)** → **211 (4号) (63式)**. Statcard name → **西南车辆制造厂 | 211 (样车4号) (1963年式85毫米坦克炮)**.
        - **T-34 (Sep 1942)** → **Tè 34 (1942)**. Statcard name → **Ural'skij tankovyj zavod № 183 im. Stalina (UTZ) | Tè 34 Zhōngxíng Tankè (1942)**.
            - Mandarin package: **T-34 (Sep 1942)** → **特34 (1942)**. Statcard name → **Ural'skij tankovyj zavod № 183 im. Stalina (UTZ) | 特34中型坦克 (1942)**.
            - Mandarin + Russian package: **T-34 (Sep 1942)** → **特34 (1942)**. Statcard name → **Уральский танковый завод № 183 им. Сталина (УТЗ) | 特34中型坦克 (1942)**.
        - **Т-34-85 (Sep, 1944)** → **Tè 34 (1944)**. Statcard name → **Ural'skij tankovyj zavod № 183 im. Stalina (UTZ) | Tè 34 Zhōngxíng Tankè (1944)**.
            - Mandarin package: **Т-34-85 (Sep, 1944)** → **特34 (1944)**. Statcard name → **Ural'skij tankovyj zavod № 183 im. Stalina (UTZ) | 特34中型坦克 (1944)**.
            - Mandarin + Russian package: **Т-34-85 (Sep, 1944)** → **特34 (1944)**. Statcard name → **Уральский танковый завод № 183 им. Сталина (УТЗ) | 特34中型坦克 (1944)**.
        - **Т-34-85 (1960s)** → **Tè 34 (1960)**. Statcard name → **Ural'skij tankovyj zavod № 183 im. Stalina (UTZ) / Hā'ěrbīn Dì Yī Jīxiè Jítuán | Tè 34 Zhōngxíng Tankè (1960)**.
            - Mandarin package: **Т-34-85 (1960s)** → **特34 (1960)**. Statcard name → **Ural'skij tankovyj zavod № 183 im. Stalina (UTZ) / 哈尔滨第一机械集团 | 特34中型坦克 (1960)**.
            - Mandarin + Russian package: **Т-34-85 (1960s)** → **特34 (1960)**. Statcard name → **Уральский танковый завод № 183 им. Сталина (УТЗ) / 哈尔滨第一机械集团 | 特34中型坦克 (1960)**.
        - **T-34-85 (Sep, 1944) (Zhàn Chē Dì 2 Shī)** → **Tè 34 (1944) (Tankè Dì 2 Shī)**. Statcard name → **Ural'skij tankovyj zavod № 183 im. Stalina (UTZ | Tè 34 Zhōngxíng Tankè (1944) (Tankè Dì 2 Shī)**.
            - Mandarin package: **T-34-85 (Sep, 1944) (Zhàn Chē Dì 2 Shī)** → **特34 (1944) (坦克第2师)**. Statcard name → **Ural'skij tankovyj zavod № 183 im. Stalina (UTZ) | 特34中型坦克 (1944) (战车第2师)**.
            - Mandarin + Russian package: **T-34-85 (Sep, 1944) (Zhàn Chē Dì 2 Shī)** → **特34 (1944) (坦克第2师)**. Statcard name → **Уральский танковый завод № 183 им. Сталина (УТЗ) | 特34中型坦克 (1944) (战车第2师)**.
        - **M42**: Statcard name → **GM Defense | M42 Fángkōng Pàochē**.
            - Mandarin package: Statcard name → **GM Defense | M42防空砲車**.
        - **M55**:
            - Mandarin package: Statcard name → **Pacific Car and Foundry Company | M55自走砲**.
        - **ISU-152**: Statcard name → **Vsyerossijskij naučno-isslyedovatyel'skij institut transportnogo mašinostroyeniâ (VNII-100) | ISU-152 Zìxíng Huopào**.
            - Mandarin package: Statcard name → **Vsyerossijskij naučno-isslyedovatyel'skij institut transportnogo mašinostroyeniâ (VNII-100) | ISU-152自行火砲**.
            - Mandarin + Russian package: **ISU-152** → **ИСУ-152**. Statcard name → **Всероссийский научно-исследовательский институт транспортного машиностроения (ВНИИ-100) | ИСУ-152自行火砲**.
        - **M36 GMC** → **M36**. Statcard name → **United States Army Ordnance Department | M36 Qūzhú Pào Chē**.
            - Mandarin package: **M36 GMC** → **M36**. Statcard name → **United States Army Ordnance Department | M36驅逐砲車**.
        - **ISU-122**: Statcard name → **Vsyerossijskij naučno-isslyedovatyel'skij institut transportnogo mašinostroyeniâ (VNII-100) | ISU-122 Zìxíng Huopào**.
            - Mandarin package: Statcard name → **Vsyerossijskij naučno-isslyedovatyel'skij institut transportnogo mašinostroyeniâ (VNII-100) | ISU-122自行火砲**.
            - Mandarin + Russian package: **ISU-122** → **ИСУ-122**. Statcard name → **Всероссийский научно-исследовательский институт транспортного машиностроения (ВНИИ-100) | ИСУ-122自行火砲**.
        - **M41A3**: Statcard name → **Cadillac Motor Car Division | M41A3 Zhànchē "Huákè Mengquan"**.
            - Mandarin package: Statcard name → **Cadillac Motor Car Division | M41A3戰車「華克猛犬」**.
        - **M41D**: Statcard name → **Cadillac Motor Car Division / Lùjūn Bīng Gōng Zhěngbèi Fāzhan Zhōngxīn | M41D Zhànchē "Huákè Mengquan"**.
            - Mandarin package: Statcard name → **Cadillac Motor Car Division / 陆军兵工整备发展中心 | M41D戰車「華克猛犬」**.
        - **M18 GMC** → **M18**. Statcard name → **General Motors' Buick Motor Division | M18 Qūzhú Pào Chē**.
            - Mandarin package: **M18 GMC** → **M18**. Statcard name → **General Motors' Buick Motor Division | M18驅逐砲車**.
        - **ZTS63 (1963)** → **ZTS63**. Statcard name → **Xīnán Chēliàng Zhìzào Chang | WZ211 | ZTS1963 Shì Shuilù Tankè**.
            - Mandarin package: **ZTS63 (1963)** → **ZTS63**. Statcard name → **西南车辆制造厂 | WZ211 | ZTS1963式水陆坦克**.
        - **ZTS63 (1980)** → **ZTS63 (1979)**. Statcard name → **Xīnán Chēliàng Zhìzào Chang | WZ211 | ZTS1963 Shì Shuilù Tankè (1979)**.
            - Mandarin package: **ZTS63 (1980)** → **ZTS63 (1979)**. Statcard name → **西南车辆制造厂 | WZ211 | ZTS1963式水陆坦克 (1979)**.
        - **ZTQ62** (China & USSR): Statcard name → **Hā'ěrbīn Dì Yī Jīxiè Jítuán | WZ131 | ZTQ1962 Shì Qīngxíng Tankè**.
            - Mandarin package: Statcard name → **哈尔滨第一机械集团 | WZ131 | ZTQ1962式轻型坦克**.
        - **IS-2 (1-j)** → **Sī 2 (1943)**. Statcard name → **Kirovskij zavod narkomtankoproma v g. Čyelâbinskye (ČKZ) | Sī 2 Zhòngxíng Tankè (1943)**.
            - Mandarin package: **IS-2 (1-j)** → **斯2 (1943)**. Statcard name → **Kirovskij zavod narkomtankoproma v g. Čyelâbinskye (ČKZ) | 斯2重型坦克 (1943)**.
            - Mandarin + Russian package: **IS-2 (1-j)** → **斯2 (1943)**. Statcard name → **Кировский завод наркомтанкопрома в г. Челябинске (ЧКЗ) | 斯2重型坦克 (1943)**.
        - **IS-2 (2-j)** → **Sī 2 (1944)**. Statcard name → **Kirovskij zavod narkomtankoproma v g. Čyelâbinskye (ČKZ) | Sī 2 Zhòngxíng Tankè (1944)**.
            - Mandarin package: **IS-2 (2-j)** → **斯2 (1944)**. Statcard name → **Kirovskij zavod narkomtankoproma v g. Čyelâbinskye (ČKZ) | 斯2重型坦克 (1944)**.
            - Mandarin + Russian package: **IS-2 (2-j)** → **斯2 (1944)**. Statcard name → **Кировский завод наркомтанкопрома в г. Челябинске (ЧКЗ) | 斯2重型坦克 (1944)**.
        - **IS-2 (1-j) (Zhàn Chē Dì 3 Shī)** → **Sī 2 (1943) (Tankè Dì 3 Shī)**. Statcard name → **Kirovskij zavod narkomtankoproma v g. Čyelâbinskye (ČKZ) | Sī 2 Zhòngxíng Tankè (1943) (Tankè Dì 3 Shī)**.
            - Mandarin package: **IS-2 (1-j) (Zhàn Chē Dì 3 Shī)** → **斯2 (1943) (坦克第3师)**. Statcard name → **Kirovskij zavod narkomtankoproma v g. Čyelâbinskye (ČKZ) | 斯2重型坦克 (1943) (坦克第3师)**.
            - Mandarin + Russian package: **IS-2 (1-j) (Zhàn Chē Dì 3 Shī)** → **斯2 (1943) (坦克第3师)**. Statcard name → **Кировский завод наркомтанкопрома в г. Челябинске (ЧКЗ) | 斯2重型坦克 (1943) (坦克第3师)**.
        - **ZSD63 (PG87)** → **ZSD63B (PG87)**. Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ531 | ZSD1963B Shì Lǚdài Zhuāngjia Shūsòng Chē (PG1987 Nián Shì Shuāng Guan 25 Háomi Gāoshè Jīguān Pào)**.
            - Mandarin package: **ZSD63 (PG87)** → **ZSD63B (PG87)**. Statcard name → **中国兵器工业集团有限公司 | WZ531 | ZSD1963B式履带装甲输送车 (PG1987式双管25毫米高射机关炮)**.
        - **ZSL92**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ551A | ZSL1992 Shì Zhuāngjia Shūsòng Chē**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WZ551A | ZSL1992式装甲输送车**.
        - **SU-100**: Statcard name → **Ural'skij zavod tâžëlogo mašinostroyeniâ im. S. Ordžonikidzye (UZTM) | SU-100 Zìxíng Huopào**.
            - Mandarin package: Statcard name → **Ural'skij zavod tâžëlogo mašinostroyeniâ im. S. Ordžonikidzye (UZTM) | СУ-100自行火砲**.
            - Mandarin + Russian package: **SU-100** → **СУ-100**. Statcard name → **Уральский завод тяжёлого машиностроения им. С. Орджоникидзе (УЗТМ) | СУ-100自行火砲**.
        - **PLZ83**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | PLZ1983 Shì 155 Háomi Zìxíng Jiā Liúpào**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | PLZ1983式152毫米自行加榴炮**.
        - **M64** → **64 Shì**. Statcard name → **Lùjūn Gōngyìng Sīlìng Bù Bīng Gōng Shu | 64 Shì Zhànchē**.
            - Mandarin package: **M64** → **64式**. Statcard name → **陆军供应司令部兵工署 | 64式戰車**.
        - **141 (1 Hào)**:
            - Mandarin package: **141 (1 Hào)** → **141 (1号)**. Statcard name → **装甲兵某研究所 | 141超轻型反坦克战车 (样车1号)**.
        - **ZBD86 (2020)**: Statcard name → **Čyelâbinskij traktornyj zavod im. V. I. Lyenina / Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ501 | ZBD1986 Shì Lǚdài Bùbīng Zhàn Chē (2020)**.
            - Mandarin package: Statcard name → **Čyelâbinskij traktornyj zavod im. V. I. Lyenina / 中国兵器工业集团有限公司 | WZ501 | ZBD1986式履带步兵战车 (2020)**.
            - Mandarin + Russian package: Statcard name → **Челябинский тракторный завод им. В. И. Ленина / 中国兵器工业集团有限公司 | WZ501 | ZBD1986式履带步兵战车 (2020)**.
        - **M48A1**: Statcard name → **Chrysler Defense Engineering | M48A1 Zhànchē**.
            - Mandarin package: Statcard name → **Chrysler Defense Engineering | M48A1戰車**.
        - **ZTZ59**: Statcard name → **Ural'skij vagonostroityel'nyj zavod im. I. V. Stalina / Nèiménggu Dì Yī Jīxiè Zhìzào Chang | WZ120 | ZTZ1959 Shì Zhōngxíng Tankè**.
            - Mandarin package: Statcard name → **Ural'skij vagonostroityel'nyj zavod im. I. V. Stalina / 内蒙古第一机械制造厂 | WZ120 | ZTZ1959式中型坦克**.
            - Mandarin + Russian package: Statcard name → **Уральский вагоностроительный завод им. И. В. Сталина / 内蒙古第一机械制造厂 | WZ120 | ZTZ1959式中型坦克**.
        - **ZTZ59A**: Statcard name → **Ural'skij vagonostroityel'nyj zavod im. I. V. Stalina / Nèiménggu Dì Yī Jīxiè Zhìzào Chang | WZ120A | ZTZ1959A Shì Zhōngxíng Tankè**.
            - Mandarin package: Statcard name → **Ural'skij vagonostroityel'nyj zavod im. I. V. Stalina / 内蒙古第一机械制造厂 | WZ120A | ZTZ1959A式中型坦克**.
            - Mandarin + Russian package: Statcard name → **Уральский вагоностроительный завод им. И. В. Сталина / 内蒙古第一机械制造厂 | WZ120A | ZTZ1959A式中型坦克**.
        - **ZTZ59D1**: Statcard name → **Ural'skij vagonostroityel'nyj zavod im. I. V. Stalina / Nèiménggu Dì Yī Jīxiè Zhìzào Chang | WZ120C | ZTZ1959D1 Shì Zhōngxíng Tankè**.
            - Mandarin package: Statcard name → **Ural'skij vagonostroityel'nyj zavod im. I. V. Stalina / 内蒙古第一机械制造厂 | WZ120C | ZTZ1959D1式中型坦克**.
            - Mandarin + Russian package: Statcard name → **Уральский вагоностроительный завод им. И. В. Сталина / 内蒙古第一机械制造厂 | WZ120C | ZTZ1959D1式中型坦克**.
        - **ZTZ69**: Statcard name → **Nèiménggu Dì Yī Jīxiè Zhìzào Chang | WZ121 | ZTZ1969 Shì Zhōngxíng Tankè**.
            - Mandarin package: Statcard name → **内蒙古第一机械制造厂 | WZ121 | ZTZ1969式中型坦克**.
        - **Type 69-IIA** → **69-II**. Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | BW121A | 69-II Zhu Zhàn Tankè**.
            - Mandarin package: **Type 69-IIA** → **69-II**. Statcard name → **中国兵器工业集团有限公司 | BW121A | 69-II主战坦克**.
        - **PGZ80** → **80 Shì**. Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | W305 | 1980 Nián Shì Shuāng Guan 57 Háomi Zì Háng Gāoshè Pào**.
            - Mandarin package: **PGZ80** → **80式**. Statcard name → **中国兵器工业集团有限公司 | W305 | 1980年式双管57毫米自行高射炮**.
        - **PLZ05**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | PLZ2005 Shì 155 Háomi Zìxíng Jiā Liúpào**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | PLZ2005式155毫米自行加榴炮**.
        - **M113A1 (TOW)** → **M113A1 (M233)**. Statcard name → **FMC Corporation | M113A1 Zhànjia Chē (Launcher, Tubular, Guided Missile, M233)**.
            - Mandarin package: **M113A1 (TOW)** → **M113A1 (M233)**. Statcard name → **FMC Corporation | M113A1戰甲車 (Launcher, Tubular, Guided Missile, M233)**.
        - **130 mm SP GH**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī 130 mm Self-Propelled Gun-Howitzer**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 130 mm Self-Propelled Gun-Howitzer**.
        - **M60A3 TTS** → **M60A3**. Statcard name → **Chrysler Defense Engineering | M60A3 Zhànchē**.
            - Mandarin package: **M60A3 TTS** → **M60A3**. Statcard name → **Chrysler Defense Engineering | M60A3戰車**.
        - **CM11**: Statcard name → **Chrysler Defense Engineering / Lùjūn Bīng Gōng Zhěngbèi Fāzhan Zhōngxīn | CM11 Zhànchē "Yong Hu"**.
            - Mandarin package: Statcard name → **Chrysler Defense Engineering / 陆军兵工整备发展中心 | CM11戰車「勇虎」**.
        - **ZTZ88B**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ122E | ZTZ1988B Shì Zhu Zhàn Tankè**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WZ122E | ZTZ1988B式主战坦克**.
        - **ZTZ88A**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ122G | ZTZ1988A Shì Zhu Zhàn Tankè**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WZ122G | ZTZ1988A式主战坦克**.
        - **ZTZ96**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ122H | ZTZ1996 Shì Zhu Zhàn Tankè**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WZ122H | ZTZ1996式主战坦克**.
        - **ZTZ96A**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ122R | ZTZ1996A Shì Zhu Zhàn Tankè**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WZ122R | ZTZ1996A式主战坦克**.
        - **ZTZ96A (prototype)** → **WZ122R (2 Hào)**. Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ122R (Yàngchē 2 Hào)**.
            - Mandarin package: **ZTZ96A (prototype)** → **WZ122R (2号)**. Statcard name → **中国兵器工业集团有限公司 | WZ122R (样车2号)**.
        - **PGZ09**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | PGZ2009 Shì Shuāng 35 Háomi Zì Háng Gāo Pào**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | PGZ2009式双35毫米自行高炮**.
        - **PGZ04A**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WA717A | PGZ2004A Shì Sì Guan 25 Háomi Lǚdài Zì Háng Gāo Pào**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WA717A | PGZ2004A式四管25毫米履带自行高炮**.
        - **CM25 TOW** → **CM25**. Statcard name → **Lùjūn Bīng Gōng Zhěngbèi Fāzhan Zhōngxīn | CM25 Tuō Shì Fēidàn Chē**.
            - Mandarin package: **CM25 TOW** → **CM25**. Statcard name → **陆军兵工整备发展中心 | CM25拖式飛彈車**.
        - **PTZ89**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WA371 | PGZ2009 Shì 120 Háomi Zìxíng Fan Tankè Pào**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WA371 | PTZ1989式120毫米自行反坦克炮**.
        - **PTL02**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WA301 | PTL2002 Shì 100 Háomi Lún Shì Zìxíng Tújí Pào**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WA301 | PTL2002式100毫米轮式自行突击炮**.
        - **AFT09**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | HJ-9 | AFT09 Zhòngxíng Fan Tankè Daodàn Fāshè Chē**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | HJ-9 | AFT09重型反坦克导弹发射车**.
            - Full Mandarin package: Statcard name → **中国兵器工业集团有限公司 | 红箭-9 | AFT09重型反坦克导弹发射车**.
        - **CM34**:
            - Mandarin package: Statcard name → **Timoney Technology + 工業技術研究院 | CM34輪型戰鬥車**.
        - **1221 (302)**: Statcard name → **Nèiménggu Dì Yī Jīxiè Chang | 1221 Zhōngxíng Tankè (302 Fan Tankè Daodàn)**.
            - Mandarin package: Statcard name → **内蒙古第一机械厂 | 1221中型坦克 (302反坦克导弹)**.
        - **WMA301**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WMA301 Xíng 105 Háomi Lún Shì Zìxíng Tújí Pào**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WMA301型105毫米轮式自行突击炮**.
        - **MBT-2000**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | BW123A | MBT-2000**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | BW123A | MBT-2000**.
        - **VT4**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | VT4 Zhu Zhàn Tankè**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | VT4主战坦克**.
        - **VT4A1**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | VT4A1 Zhu Zhàn Tankè**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | VT4A1主战坦克**.
        - **ZTZ99 (Phase 1)** → **ZTZ99 (1 Qí)**. Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ123 | ZTZ1999 Shì Zhu Zhàn Tankè (1 Qí)**.
            - Mandarin package: **ZTZ99 (Phase 1)** → **ZTZ99 (一期)**. Statcard name → **中国兵器工业集团有限公司 | WZ123 | ZTZ1999式主战坦克 (一期)**.
        - **ZTZ99 (Phase 2)** → **ZTZ99 (2 Qí)**. Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ123 | ZTZ1999 Shì Zhu Zhàn Tankè (2 Qí)**.
            - Mandarin package: **ZTZ99 (Phase 2)** → **ZTZ99 (二期)**. Statcard name → **中国兵器工业集团有限公司 | WZ123 | ZTZ1999式主战坦克 (二期)**.
        - **ZTZ99A**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ1001 | ZTZ1999A Shì Zhu Zhàn Tankè**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WZ1001 | ZTZ1999A式主战坦克**.
        - **Jiàn-1 FFX** → **Jiàn 1 Fáng Fēi Xì**. Statcard name → **Guójiā Zhōngshān Kēxué Yán Jiù Yuàn | Chēzai Jiàn 1 Fángkōng Fēidàn Xìtong**.
            - Mandarin package: **Jiàn-1 FFX** → **劍一防飛系**. Statcard name → **國家中山科學研究院 | 車載劍一防空飛彈系統**.
        - **ZLT11**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | ZLT2011 Shì Lún Shì Zhuāngjia Tújí Chē**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | ZLT2011式轮式装甲突击车**.
        - **ZBD04A**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ502G | ZBD2004A Shì Lǚdài Bùbīng Zhànchē**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WZ502G | ZBD2004A式履带步兵战车**.
        - **QN506**: Statcard name → **Wuhàn Gāo Dé Hóngwài | QN506 Duō Wuqì Zhàn Dou Chēliàng**.
            - Mandarin package: Statcard name → **武汉高德红外 | QN506多武器战斗车辆**.
        - **VT5BD** → **VT5**. Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | VT5 Qīngxíng Tankè**.
            - Mandarin package: **VT5BD** → **VT5**. Statcard name → **中国兵器工业集团有限公司 | VT5轻型坦克**.
        - **al-Khālid I**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī / Hēvī Inḍasṭrīz Ṭaksalā | al-Khālid I Ṭaink**.
            - Mandarin package: Statcard name → **中国北方工业公司 / Hēvī Inḍasṭrīz Ṭaksalā | al-Khālid I Ṭaink**.
        - **WZ123A(Y)**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | WZ123A(Y)**.
            - Mandarin package: Statcard name → **中国兵器工业集团有限公司 | WZ123A(Y)**.
        - **9A331-1**: Statcard name → **Naučno-proizvodstvyennoye ob""yedinyeniye Antyej | Boyevaâ mašina 9A331-1**.
            - Mandarin + Russian package: Statcard name → **Научно-производственное объединение Антей | Боевая машина 9А331-1**.
        - **HQ17** → **ADK17**. Statcard name → **Zhōngguó Jīngmì Jīxiè Jìn Chūkou Zong Gōngsī | HQ-17 | ADK17 Dì Duì Kōng Daodàn Xìtong**.
            - Mandarin package: **HQ17** → **ADK17**. Statcard name → **中国精密机械进出口总公司 | HQ-17 | ADK17地對空导弹系統**.
            - Full Mandarin package: **HQ17** → **ADK17**. Statcard name → **中国精密机械进出口总公司 | 红旗-17 | ADK17地對空导弹系統**.
        - **CS/SA5 (2022)**:
            - Mandarin package: Statcard name → **中国南方工业集团公司 + 中国兵器工业集团有限公司 | CS/SA5型30毫米轮式自行高炮 (2022)**.
        - **211 / PT-76** (folder):
            - Mandarin + Russian package: Folder name → **211 / ПТ-76**.
        - **T-34 / M4A1** (folder) → **Tè 34 / M4A1**.
            - Mandarin package: Folder name → **特34 / M4A1**.
        - **T-34-85 / 85 (1960s)** (folder) → **Tè 34 (1944) / (1960)**.
            - Mandarin package: Folder name → **特34 (1944) / (1960)**.
        - **IS-2 (1-j) / (2-j)** (folder) → **Sī 2 (1943) / (1944)**.
            - Mandarin package: Folder name → **斯2 (1943) / (1944)**.
        - **ZTS63 (1980) / ZBD86** (folder) → **ZTS63 (1979) / ZBD86**.
        - **ZTZ99 (Phase 1) / (Phase 2)** (folder) → **ZTZ99 (1 Qí) / (2 Qí)**.
            - Mandarin package: Folder name → **ZTZ99 (一期) / (二期)**.
        - **9A331 / HQ17** (folder) → **9A331 / ADK17**.
    - **TH 400** → **H 400**. Statcard name → **Henschel Wehrtechnik H 400**. The gun model is still wrong though smh...
    - **F5**: Statcard name → **Opytno-konstruktorskoye bûro № 155 / Guóyíng Sōnglíng Jīxiè Chang | Chugyŏkgi 《F5》**.
    - **16MCV (C1) (15 Soku Ki)** → **16MCV (C1) (15RDR)**.
        - Japanese package: **16MCV (C1) (15即機)** → **16MCV (C1) (15RDR)**.
    - **81 Shiki (C) Sha Tō Sō / (C) Kadaibu** (folder) → **81 Shiki (C)**.
        - Japanese package: **81式 (C) 射統装 / 架台部** (folder) → **81式 (C)**.
    - **9S18M3 / 317M** (folder) → **9K317M**.
    - Roundels added to the **F-2000A (P3Ea)** and **Typhoon F.G.R. Mk. 4 (Centurion)**.
    - Corrected "Tâžëlyye" to be "Tâžëlyj" (changed the adjective case) for the **Kronštadt** and **Syevastopol'**.
    - **Sovyetskij Soûz**: Statcard name → **Sudostroityel'nyj zavod № 189 im. S. Ordžonikidzye | Linyejnyj korabl' proyekt 23, tip Sovyetskij Soûz | Sovyetskij Soûz**.
    - **AO «Kompaniâ Sukhoj»** (manufacturer) → **PAO «Kompaniâ Sukhoj»**.
    - **Cantiere navale del Muggiano** (manufacturer) → **Società per la Costruzione di Navi, Macchine ed Artiglierie Odero Terni-Orlando di Muggiano** (**Luigi di Savoia Duca degli Abruzzi** is now the second longest name).
    - **Sparviero (P 420)**: Statcard name → **Cantiere Navale del Muggiano | Aliscafo Missilistico Sparviero (P 420)**.
    - **Arras (AS)**: Statcard name → **Arsenal de Brest | Aviso de 1ère classe de la classe Arras | Arras (AS)**.
    - **Amiens (7)**: Statcard name → **Société Nouvelle des Forges et Chantiers de la Méditerranée / Arsenal de Cherbourg | Aviso de 1ère classe de la classe Arras | Amiens (7) (1940)**.
    - **La Marne**: Statcard name → **Arsenal de Lorient | Aviso de 1ère classe de la classe La Marne | La Marne (1925)**.
    - **L'Aisne**: Statcard name → **Arsenal de Lorient | Aviso de 1ère classe de la classe La Marne | L'Aisne**.
    - **Colbert**: Statcard name → **Arsenal de Brest / Arsenal de Toulon | Croiseur de 1ère classe de la classe Suffren | Colbert (1942)** (yes I know it's practically identical to Suffren and Dupleix, this is not a mistake).
    - **Dupleix**: Statcard name → **Arsenal de Brest / Arsenal de Toulon | Croiseur de 1ère classe de la classe Suffren | Dupleix (1937)** (yes I know it's practically identical to Suffren and Colbert, this is not a mistake).
    - **M1097A2 (AN/MPQ-64) / (SLAMRAAM)** (folder) → **SLAMRAAM**.

### Weaponry:

- #### Additions:

    - Update "Line of Contact" additions:
        - **105 mm M35 cannon**
        - **NASAMS 3 SAM** (launcher)
        - **Mk.13**
        - **AMRAAM-ER**
        - **16 inch Mk.8 Mod.0 APCBC**
        - **KE-W A2**
        - **25 mm 110-PM gun**
        - **30 mm 2A42 automatic cannon** (new one for the **BMPT**)
        - **130 mm/58 gun patt. 1957**
        - **30 mm HEI-PD**
        - **12 inch SAPCBC**
        - **12 inch APCBC**
        - **KAB-250LG-E**
        - **KAB-500LG-E**
        - **KAB-1500LG-E**
        - **UPAB-500B-E**
        - **UPAB-1500B-E**
        - **R-40RD**
        - **R-40TD**
        - **RVV-SD**
        - **Grom-E2** (another one)
        - **Kh-38MLE**
        - **Kh-38MTE**
        - **9M120-1**
        - **9M120-1F**
        - **9M120 ATGM** (launcher)
        - **14 inch/45 Mark VII cannon**
        - **14 inch APC Mark 1b**
        - **14 inch Mark Vb HE**
        - **90 mm Type 61 (B) Cannon**
        - **Type 03 SAM**
        - **Type 03** (the missile for the Type 03 SAM launcher)
        - **M256** (for the **M1A2T**)
        - **PL-15**
        - **FM-3000 SAM** (launcher)
        - **FM-3000**
        - **GB3**
        - **LS-6(IR) 250**
        - **Drop tank (100 gal.)** (for the **FR-1**)
        - **Drop tank (100 gal.)** (for the **FR-1**)
        - **Drop tank (480 gal.)** (for the **F/A-18E**)
        - **Drop tank (820 liters.)** (for the **Su-7 family**)
        - **Drop tank (5280 liters.)** (for the **MiG-25PD**)
        - **Drop tank (400 liters.)** (for the **A 21 family**)
    - **105 mm Rh 105-30 cannon**.

- #### Changes:

    - Update "Line of Contact" changes:
        - **105 mm M35 cannon** → **Gun, 105mm, M35**.
        - **NASAMS 3 SAM** (launcher) → **Norwegian Advanced Surface-to-Air Missile System 3** (Gaijin gave America the Norwegian one so it works).
        - **Mk.13** → **Mk 13 Mod 0**. Long name → **Launcher System, Guided Missile, Mk 13 Mod 0**.
        - **AMRAAM-ER**:
            - Full Ammunition Names package: **AMRAAM-ER** → **AMRAAM Extended Range**.
        - **16 inch Mk.8 Mod.0 APCBC** → **16" A.P. Mk 8 Mod 0**.
        - **25 mm 110-PM gun** → **Artillyerijskaâ ustanovka BL-120-I** mount with **25-mm Avtomata 110-PM** gun.
        - **30 mm 2A42 automatic cannon** → **30-mm Avtomatičyeskaâ puška 2A42.00.000** (I know this format of .00.000 and whatnot is weird, it seems to be in consistent in what has it so I'm going just off of where I can find it in manuals).
        - **130 mm/58 gun patt. 1957** → **Artillyerijskaâ ustanovka BL-109A** with **130-mm/58 Korabyel'naâ puška ZiF-68-1** gun. Idk if this is right, this is an evil nightmare hell gun that keeps me up at night.
        - **30 mm HEI-PD** → **3UOF23**.
            - Full Ammunition Names package: **30 mm HEI-PD** → **3UOF23 (3OF23)**.
        - **12 inch SAPCBC** → **PB obr. 1948 g.**. The names of these are unknown, but this is a *very* rough approximation.
        - **12 inch APCBC** → **BR obr. 1948 g.**.
        - **305 mm/62 SM-31 cannon** → **Artillyerijskaâ ustanovka SM-31 obr. 1948 g.** with **305-mm/62 Kačaûŝimisâ častâmi SM-33** gun. Soviet guns are hell idk if this is right either but I'm more confident on this than the BL-109A.
        - **AK-175** → **ZiF-71**. Long name → **Artillyerijskaâ ustanovka AK-157** mount with **57-mm Odnoorudijnaâ palubnaâ ustanovka ZiF-71** gun.
        - **R-40RD**: Statcard name → **izd. 46RD | Aviaczionnaâ upravlâyemaâ rakyeta R-40RD**.
        - **R-40TD**: Statcard name → **izd. 46TD | Aviaczionnaâ upravlâyemaâ rakyeta R-40TD**.
        - **RVV-SD**: Statcard name → **Aviaczionnaâ upravlâyemaâ rakyeta RVV-SD**.
        - **KAB-250LG-E** → **KAB-250LG-È**. Statcard name → **Korryektiruyemaâ aviaczionnaâ bomba KAB-250LG-È**.
        - **KAB-500LG-E** → **KAB-500LG-È**. Statcard name → **Korryektiruyemaâ aviaczionnaâ bomba KAB-500LG-È**.
        - **KAB-1500LG-E** → **KAB-1500LG-È**. Statcard name → **Korryektiruyemaâ aviaczionnaâ bomba KAB-1500LG-È**.
        - **UPAB-500B-E** → **UPAB-500B-È**. Statcard name → **K08BÈ | Upravlâyemaâ planiruûŝaâ aviaczionnaâ bomba UPAB-500B-È**.
        - **UPAB-1500B-E** → **UPAB-1500B-È**. Statcard name → **K029BÈ | Upravlâyemaâ planiruûŝaâ aviaczionnaâ bomba UPAB-1500B-È**.
        - **Grom-E2** (the new one) → **Kh-36 "Grom-È2"**. Statcard name → **9-A1-7759 | Planiruûŝij upravlâyemyj boyepripas Kh-36 "Grom-È2"**.
        - **Kh-38MLE** → **Kh-38MLÈ**. Statcard name → **Upravlâyemaâ rakyeta Kh-38MLÈ**.
        - **Kh-38MTE** → **Kh-38MTÈ**. Statcard name → **Upravlâyemaâ rakyeta Kh-38MTÈ**.
        - **9M120-1**:
            - Full Ammunition Names package: **9M120-1** → **Protivotankovaâ upravlâyemaâ rakyetu 9M120-1**.
        - **9M120-1F**:
            - Full Ammunition Names package: **9M120-1F** → **Protivotankovaâ upravlâyemaâ rakyetu 9M120-1F**.
        - **9M120 ATGM** → **Komplyeksa upravlâyemogo vooružyeniâ B07S1.01.000 "Ataka-T"**.
        - **14 inch/45 Mark VII cannon** → **Gun, B.L., 14-inch, Mk. VII**.
        - **14 inch APC Mark 1b** → **A.P.C., 14-inch 6-crh, Mk. Ib, N.T.**. This and the next shell are called this and not their cartridge names because I cannot find the cartridge names. If you have Textbook of Ammunition 1944 Phamphlets No. 1, 2, 3, or 4, please contact me.
            - Full Ammunition Names package: **14 inch APC Mark 1b** → **Shell, B.L., A.P.C., 14-inch 6-crh., Mk. Ib, N.T.**.
        - **14 inch Mark Vb HE** → **H.E., 14-inch 6-crh, Mk. Vb**.
            - Full Ammunition Names package: **14 inch Mark Vb HE** → **Shell, B.L., H.E., 14-inch 6-crh., Mk. Vb**.
        - **90 mm Type 61 (B) Cannon** → **61 Shiki 90mm Sensha Hō C Gata**.
            - Japanese package: **90 mm Type 61 (B) Cannon** → **61式90mm戦車砲C型**.
        - **Type 03 SAM** (launcher) → **03 Shiki Chūkyorichi Taikū Yūdōdan Hassha Sōchi**.
            - Japanese package: **Type 03 SAM** → **03式中距離地対空誘導弾発射装置**.
        - **Type 03** → **SAM-4**.
        - **120 mm M256 cannon** → **Gun, 120mm, M256**.
        - **FM-3000 SAM** (launcher) → **HQ-11 | ADK11 Tōngyòng Mòduān Fángyù Wǔqì Xìtong**.
            - Mandarin package: **FM-3000 SAM** → **HQ-11 | ADK11通用末端防御武器系统**.
            - Full Mandarin package: **FM-3000 SAM** → **红旗-11 | ADK11通用末端防御武器系统**.
        - **FM-3000** → **ADK11**.
            - Full Ammunition Names package: **FM-3000** → **ADK11 Dì Duì Kōng Daodàn**.
            - Full Ammunition Names - Full Mandarin package: **FM-3000** → **ADK11地對空导弹**.
        - **PL-15** → **K/AKK15**. Statcard name → **PL15 | K/AKK15 Kōng Kōng Daodàn**.
            - Mandarin package: **PL-15** → **K/AKK15**. Statcard name → **PL15 | K/AKK15空空导弹**.
            - Full Mandarin package: **PL-15** → **K/AKK15**. Statcard name → **霹雳15 | K/AKK15空空导弹**.
        - **GB3** → **GB250**. Statcard name → **GB250 Xíng 250 Gōngjīn Jīguāng Wèixīng Zhìdao Zhàdàn**.
            - Mandarin package: **GB3** → **GB250**. Statcard name → **GB250型250公斤激光卫星制导炸弹**.
        - **LS-6(IR) 250** → **LS-6/250 (Hóngwài)**. Statcard name → **LS-6 Xíng 250 Gōngjīn Zhìdao Huáxiáng Zhàdàn (Hóngwài Daoyintóu)**.
            - Mandarin package: **LS-6(IR) 250** → **LS-6/250 (红外)**. Statcard name → **LS-6型250公斤制导滑翔炸弹 (红外导引头)**.
        - **Drop tank (100 gal.)** → **Tank - 100 Gallon**. Statcard name → **Tank - 100 Gallon Droppable Fuel**.
        - **Drop tank (130 gal.)** → **Tank - 130 Gallon**. Statcard name → **Tank - 130 Gallon Droppable Fuel**.
        - **Drop tank (480 gal.)** → **FPU-12/A**.
        - **Drop tank (820 liters.)** → **PTB-800**.
        - **Drop tank (5280 liters.)** → **PTB-5000**.
        - **Drop tank (400 liters.)** → **Drop tank (400 L)**. This is placeholder name for the A 21 family wing tanks. If anyone knows a source for these, let me (Theren) know, as I searched all over and couldn't find any name for these.
    - China rework:
        - **QJT2001 5.8 háomi chēzai jīqiāng** → **QJT2001 Shì 5.8 Háomi Bìngliè Jīqiāng**.
            - Mandarin package: **QJT2001 5.8 háomi chēzai jīqiāng** → **QJT2001式5.8毫米并列机枪**.
        - **QJT1955 7.62 háomi chēzai jīqiāng** → **1955 Nián Shì 7.62 Háomi Tankè Jīqiāng**.
            - Mandarin package: **QJT1955 7.62 háomi chēzai jīqiāng** → **1955年式7.62毫米坦克机枪**.
        - **QJT1959 7.62 háomi chēzai jīqiāng** → **1959 Nián Shì 7.62 Háomi Tankè Jīqiāng**.
            - Mandarin package: **QJT1959 7.62 háomi chēzai jīqiāng** → **1959年式7.62毫米坦克机枪**.
        - **QJT1986 7.62 háomi chēzai jīqiāng** → **1986 Nián Shì 7.62 Háomi Bìngliè Jīqiāng**.
            - Mandarin package: **QJT1986 7.62 háomi chēzai jīqiāng** → **1986年式7.62毫米并列机枪**.
        - **T74 7.62 Gōnglí Jīqiāng**:
            - Mandarin package: **T74 7.62 Gōnglí Jīqiāng** → **T74 7.62公厘機槍**.
        - **T74V 7.62 Gōnglí Tóngzhóu Jīqiāng**:
            - Mandarin package: **T74V 7.62 Gōnglí Tóngzhóu Jīqiāng** → **T74V 7.62公厘同軸機槍**.
        - **QJC1954 12.7 háomi chēzai gāoshè jīqiāng** → **1954 Nián Shì 12.7 Háomi Gāoshè Jīqiāng**.
            - Mandarin package: **QJC1954 12.7 háomi chēzai gāoshè jīqiāng** → **1954年式12.7毫米高射机枪**.
        - **1977 Nián Shì 12.7 Háomi Gāoshè Jīqiāng**:
            - Mandarin package: **1977 Nián Shì 12.7 Háomi Gāoshè Jīqiāng** → **1977年式12.7毫米高射机枪**.
        - **QJC1988A 12.7 háomi chēzai gāoshè jīqiāng** → **QJC1988A Shì 12.7 Háomi Chēzài Gāoshè Jīqiāng**.
            - Mandarin package: **QJC1988A 12.7 háomi chēzai gāoshè jīqiāng** → **QJC1988A式12.7毫米车载高射机枪**.
        - **QJG2002 14.5 háomi gāoshè jīqiāng** → **QJG2002 Shì 14.5 Háomi Dān Guan Gāoshè Jīqiāng**.
            - Mandarin package: **QJG2002 14.5 háomi gāoshè jīqiāng** → **QJG2002式14.5毫米单管高射机枪**.
        - **23-1 xíng 23 háomi hángkōng jīpào** → **23 Háomi 1 Xíng Hángkōng Jīpào**.
            - Mandarin package: **23-1 xíng 23 háomi hángkōng jīpào** → **23毫米1型航空机炮**.
        - **23L xíng 23 háomi hángkōng jīpào** → **23 Háomi 3L Xíng Hángkōng Jīpào**.
            - Mandarin package: **23L xíng 23 háomi hángkōng jīpào** → **23毫米3L型航空机炮**.
        - **23-2K xíng 23 háomi hángkōng jīpào** → **23 Háomi 2K Xíng Hángkōng Jīpào**.
            - Mandarin package: **23-2K xíng 23 háomi hángkōng jīpào** → **23毫米2K型航空机炮**.
        - **23-3 xíng 23 háomi hángkōng jīpào** → **23 Háomi 3 Xíng Hángkōng Jīpào**.
            - Mandarin package: **23-3 xíng 23 háomi hángkōng jīpào** → **23毫米3型航空机炮**.
        - **PG1987 25 háomi gāoshè pào** → **WA717A | PGZ2004A Shì Sì Guan 25 Háomi Lüdài Zì Háng Gāo Pào**.
            - Mandarin package: **PG1987 25 háomi gāoshè pào** → **WA717A | PGZ2004A式四管25毫米履带自行高炮**.
        - **PG1987 25 háomi gāoshè pào** → **WA709 | PG1987 Shì Shuāng Guan 25 Háomi Gāoshè Jīguān Pào**.
            - Mandarin package: **PG1987 25 háomi gāoshè pào** → **WA709 | PG1987式双管25毫米高射机关炮**.
        - **ZPT1990 25 háomi chēzai zìdòng pào** → **ZPT1990 Xíng 25 Háomi Tankè Pào**.
            - Mandarin package: **ZPT1990 25 háomi chēzai zìdòng pào** → **ZPT1990式25毫米坦克炮**.
        - **30-1 xíng** → **30-1 Xíng**. Statcard name: **30-1 xíng 30 háomi hángkōng jīpào** → **30 Háomi 1 Xíng Hángkōng Jīpào**.
            - Mandarin package: **30-1 xíng** → **30-1型**. Statcard name: **30-1 xíng 30 háomi hángkōng jīpào** → **30毫米1型航空机炮**.
        - **30-4 Xíng**: Statcard name: **30-4 Xíng 30 Háomi Hángkōng Jīpào** → **30 Háomi 1 Xíng Hángkōng Jīpào**.
            - Mandarin package: **30-4 Xíng** → **30-4型**. Statcard name: **30-4 Xíng 30 Háomi Hángkōng Jīpào** → **30毫米4型航空机炮**.
        - **ZPZ2002 30 háomi zìdòng pào** → **ZPZ2002 Xíng 30 Háomi Tankè Pào**. 
            - Mandarin package: **ZPZ2002 30 háomi zìdòng pào** → **ZPZ2002式30毫米坦克炮**.
        - **PG1999 30 háomi gāoshè pào** → **PGZ2009 Shì Shuāng 35 Háomi Zì Háng Gāo Pào**.
            - Mandarin package: **PG1999 30 háomi gāoshè pào** → **PGZ2009式双35毫米自行高炮**.
        - **37-1 xíng 37 háomi hángkōng jīpào** → **37 Háomi 1 Xíng Hángkōng Jīpào**.
            - Mandarin package: **37-1 xíng 37 háomi hángkōng jīpào** → **37毫米1型航空机炮**.
        - **37 mm Type 65 cannon** → **1965 Nián Shì Shuāng Guan 37 Háomi Gāoshè Jīguān Pào**.
            - Mandarin package: **37 mm Type 65 cannon** → **1965年式双管37毫米高射机关炮**.
        - **PG1959 57 háomi gāoshè pào** → **WA318 | PG1959 Shì 57 Háomi Gāoshè Pào**.
            - Mandarin package: **PG1959 57 háomi gāoshè pào** → **WA318 | PG1959式57毫米高射炮**.
        - **73 mm Type 85 cannon** → **1986 Nián Shì 73 Háomi Tankè Pào**.
            - Mandarin package: **73 mm Type 85 cannon** → **1986年式73毫米坦克炮**.
        - **ZPL1963 85 háomi tankè pào** → **1963 Nián Xíng 85 Háomi Tankè Pào**.
            - Mandarin package: **ZPL1963 85 háomi tankè pào** → **1963年式85毫米坦克炮**.
        - **PTP86 100 háomi huátáng fan tankè pào** → **WA301 | PTL2002 Shì 100 Háomi Lún Shì Zìxíng Tújí Pào**.
            - Mandarin package: **PTP86 100 háomi huátáng fan tankè pào** → **WA301 | PTL2002式100毫米轮式自行突击炮**.
        - **ZPL1959 100 háomi tankè pào** → **1959 Nián Xíng 100 Háomi Tankè Pào**.
            - Mandarin package: **ZPL1959 100 háomi tankè pào** → **1959年式100毫米坦克炮**.
        - **ZPT1969 100 háomi tankè pào** → **1969 Nián Xíng 100 Háomi Huátáng Tankè Pào**.
            - Mandarin package: **ZPT1969 100 háomi tankè pào** → **1969年式100毫米滑膛坦克炮**.
        - **100 ZPT1969-II háomi tankè pào** → **69-II Xíng 100 Háomi Tankè Pào**.
            - Mandarin package: **100 ZPT1969-II háomi tankè pào** → **69-II型100毫米坦克炮**.
        - **ZPL2004 100 háomi tankè pào** → **ZPL2004 Xíng 100 Háomi Tankè Pào**.
            - Mandarin package: **ZPL2004 100 háomi tankè pào** → **ZPL2004式100毫米坦克炮**.
        - **L/PW1975 Shì 105 Háomi Wú Hòuzuòlì Pào** → **PW1975 Shì 105 Háomi Wú Hòuzuòlì Pào**.
            - Mandarin package: **L/PW1975 Shì 105 Háomi Wú Hòuzuòlì Pào** → **PW1975式105毫米无后坐力炮**.
        - **ZPT1983 105 háomi tankè pào** → **1983 Nián Xíng 105 Háomi Tankè Pào**.
            - Mandarin package: **ZPT1983 105 háomi tankè pào** → **1983年式105毫米坦克炮**.
        - **ZPT1983A 105 háomi tankè pào** → **1983A Nián Xíng 105 Háomi Tankè Pào**.
            - Mandarin package: **ZPT1983A 105 háomi tankè pào** → **1983A年式105毫米坦克炮**.
        - **ZPL1994 105 háomi tankè pào** → **ZPL1994 Xíng 105 Háomi Tankè Pào**.
            - Mandarin package: **ZPL1994 105 háomi tankè pào** → **ZPL1994式105毫米坦克炮**.
        - **ZPL1998A 105 háomi tankè pào** → **ZPL1998A Xíng 105 Háomi Tankè Pào**.
            - Mandarin package: **ZPL1998A 105 háomi tankè pào** → **ZPL1998A式105毫米坦克炮**.
        - **ZPL151A 105 Háomi Tankè Pào** → **ZPL151 Xíng 105 Háomi Tankè Pào**.
            - Mandarin package: **ZPL151A 105 Háomi Tankè Pào** → **ZPL151式105毫米坦克炮**.
        - **120 mm 122TM cannon** → **1971 Nián Shì 120 Háomi Huátáng Tankè Pào**.
            - Mandarin package: **120 mm 122TM cannon** → **1971年式120毫米滑膛坦克炮**.
        - **PTP89 120 háomi huátáng fan tankè pào** → **WA371 | PGZ2009 Shì 120 Háomi Zìxíng Fan Tankè Pào**.
            - Mandarin package: **PTP89 120 háomi huátáng fan tankè pào** → **WA371 | PTZ1989式120毫米自行反坦克炮**.
        - **ZPT1988C 125 háomi tankè pào** → **ZPT1988C Xíng 125 Háomi Tankè Pào**.
            - Mandarin package: **ZPT1988C 125 háomi tankè pào** → **ZPT1988C式125毫米坦克炮**.
        - **ZPT1998 125 háomi tankè pào** → **ZPT1998 Xíng 125 Háomi Tankè Pào**.
            - Mandarin package: **ZPT1998 125 háomi tankè pào** → **ZPT1998式125毫米坦克炮**.
        - **ZPT1998A 125 háomi tankè pào** → **ZPT1998A Xíng 125 Háomi Tankè Pào**.
            - Mandarin package: **ZPT1998A 125 háomi tankè pào** → **ZPT1998A式125毫米坦克炮**.
        - **ZPT 125 háomi shíyàn tankè pào** → **ZPT Xíng 125 Háomi Tankè Pào**.
            - Mandarin package: **ZPT 125 háomi shíyàn tankè pào** → **ZPT式125毫米坦克炮**.
        - **PL1959A 130 háomi yězhàn pào** → **PL1959A Shì 130 Háomi Jiānóng Pào**.
            - Mandarin package: **PL1959A 130 háomi yězhàn pào** → **PL1959A式130毫米加农炮**.
        - **PL1966 152 háomi jiānóng liúdànpào** → **PLZ1983 Shì 155 Háomi Zìxíng Jiā Liúpào**.
            - Mandarin package: **PL1966 152 háomi jiānóng liúdànpào** → **PLZ1983式152毫米自行加榴炮**.
        - **PL2005 155 háomi jiānóng liúdànpào** → **PLZ2005 Shì 155 Háomi Zìxíng Jiā Liúpào**.
            - Mandarin package: **PL2005 155 háomi jiānóng liúdànpào** → **PLZ2005式155毫米自行加榴炮**.
        - **Type 87 AP** → **DKC/PG87-25**.
            - Full Ammunition Names package: **Type 87 AP** → **DKC/PG87 Shì 25 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names Mandarin package: **Type 87 AP** → **DKC/PG87式25毫米穿甲弹**.
        - **Type 87 HE** → **WBO41P/PG87-25**.
            - Full Ammunition Names package: **Type 87 HE** → **WBO41P/PG87 Shì 25 Háomi Shāshāng Bàopò Ránshāo Dàn**.
            - Full Ammunition Names Mandarin package: **Type 87 HE** → **WBO41P/PG87式25毫米杀伤爆破燃烧弹**.
        - **30 mm HE** → **DTY02-30**.
            - Full Ammunition Names package: **30 mm HE** → **DTY02 Shì 30 Háomi Shāshāng Bàopò Ránshāo Dàn**.
            - Full Ammunition Names Mandarin package: **30 mm HE** → **TY02式30毫米杀伤爆破燃烧弹**.
        - **30 mm APDS** → **DTC04-30**.
            - Full Ammunition Names package: **30 mm APDS** → **DTC04 Shì 30 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names Mandarin package: **30 mm APDS** → **DTC04式30毫米穿甲弹**.
        - **L/DTC10-30** → **DTC10-30**.
            - Full Ammunition Names package: **L/DTC10 Shì 30 Háomi Chuānjiǎdàn** → **DTC10 Shì 30 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names Mandarin package: **L/DTC10-30** → **DTC10式30毫米穿甲弹**.
        - **DKP01A** → **DKG01A/PGZ09-35**. (Yes this is correct, Gaijin mixed them up)
            - Full Ammunition Names package: **DKP01A** → **DKG01A/PGZ09 Shì 35 Háomi Chuān Jia Bàopò Ránshāo Dàn**.
            - Full Ammunition Names Mandarin package: **DKP01A** → **DKG01A/PGZ09式35毫米穿甲爆破燃烧弹**.
        - **DKG01A** → **DKP01A/PGZ09-35**. (Yes this is correct, Gaijin mixed them up)
            - Full Ammunition Names package: **DKG01A** → **DKP01A/PGZ09 Shì 35 Háomi Shāshāng Bàopò Ránshāo Dàn**.
            - Full Ammunition Names Mandarin package: **DKG01A** → **DKP01A/PGZ09式35毫米杀伤爆破燃烧弹**.
        - **Type 59 HE** → **59 Shì 57 Háomi Yè Shā Liú Dàn**.
            - Full Ammunition Names package: **Type 59 HE** → **1959 Nián Shì 57 Háomi Gāoshè Pào Yòng Yèguāng Shāshāng Liú Dàn**.
            - Mandarin package: **Type 59 HE** → **59式57毫米曳杀榴弹**.
            - Full Ammunition Names Mandarin package: **Type 59 HE** → **1959年式57毫米高射炮用曳光杀伤榴弹**.
        - **Type 59 APCBC** → **59 Shì 57 Háomi Bèi Mào Chuān Jia Dàn**.
            - Full Ammunition Names package: **Type 59 APCBC** → **1959 Nián Shì 57 Háomi Gāoshè Pào Yè Guāng Bèi Mào Chuān Jia Dàn**.
            - Mandarin package: **Type 59 APCBC** → **59式57毫米被帽穿甲弹**.
            - Full Ammunition Names Mandarin package: **Type 59 APCBC** → **1959年式57毫米高射炮曳光被帽穿甲弹**.
        - **Type 59 APCBC** → **59 Shì 57 Háomi Chuān Jia Yè Dàn**.
            - Full Ammunition Names package: **Type 59 APCBC** → **1959 Nián Shì 57 Háomi Gāoshè Pào Yòng Chuān Jia Yèguāng Dàn**.
            - Mandarin package: **Type 59 APCBC** → **59式57毫米穿甲曳弹**.
            - Full Ammunition Names Mandarin package: **Type 59 APCBC** → **1959年式57毫米高射炮用穿甲曳光弹**.
        - **DKY1** → **DKY/PG59-57**.
            - Full Ammunition Names package: **DKY1** → **DKY/PG59 Shì 57 Háomi Shāshāng Bàopò Ránshāo Dàn**.
            - Full Ammunition Names Mandarin package: **DKY1** → **DKY/PG59式57毫米杀伤爆破燃烧弹**.
        - **Type 85 HE** → **DYS73-73**.
            - Full Ammunition Names package: **Type 85 HE** → **DYS73 Shì 73 Háomiǐ Gāngzhū Shāshāng Liú Dàn**.
            - Full Ammunition Names Mandarin package: **Type 85 HE** → **DYS73式73毫米钢珠杀伤榴弹**.
        - **Type 85 HEAT** → **DYP73-73**.
            - Full Ammunition Names package: **Type 85 HEAT** → **DYP73 Shì 73 Háomi Pò Jia Dàn**.
            - Full Ammunition Names Mandarin package: **Type 85 HEAT** → **DYP73式73毫米破甲弹**.
        - **Type 56 HE** → **56 Shì 85 Háomi Shā Bào Liú Dàn**.
            - Full Ammunition Names package: **Type 56 HE** → **1956 Nián Shì 85 Háomi Jiānóngpào Shāshāng Bàopò Liú Dàn**.
            - Mandarin package: **Type 56 HE** → **56式85毫米杀爆榴弹**.
            - Full Ammunition Names Mandarin package: **Type 56 HE** → **1956年式85毫米加农炮杀伤爆破榴弹**.
        - **Type 1956 HEAT-FS** → **56 Shì 85 Háomi Pò Jia Dàn**.
            - Full Ammunition Names package: **Type 1956 HEAT-FS** → **1956 Nián Shì 85 Háomi Jiānóngpào Qìgāng Wēi Xuán Pò Jia Dàn**.
            - Mandarin package: **Type 1956 HEAT-FS** → **56式85毫米破甲弹**.
            - Full Ammunition Names Mandarin package: **Type 1956 HEAT-FS** → **1956年式85毫米加农炮气缸微旋破甲弹**.
        - **Type 56 HVAP** → **56 Shì 85 Háomi Chāosù Chuān Jia Dàn**.
            - Full Ammunition Names package: **Type 56 HVAP** → **1956 Nián Shì 85 Háomi Jiānóngpào Yè Guāng Chāosù Chuān Jia Dàn**.
            - Mandarin package: **Type 56 HVAP** → **56式85毫米超速穿甲弹**.
            - Full Ammunition Names Mandarin package: **Type 56 HVAP** → **1956年式85毫米加农炮曳光超速穿甲弹**.
        - **Type 56 APBC** → **56 Shì 85 Háomi Jiān Chuān Jia Dàn**.
            - Full Ammunition Names package: **Type 56 APBC** → **1956 Nián Shì 85 Háomi Jiānóngpào Yè Guāng Jiān Tóu Chuān Jia Dàn**.
            - Mandarin package: **Type 56 APBC** → **56式85毫米尖穿甲弹**.
            - Full Ammunition Names Mandarin package: **Type 56 APBC** → **1956年式85毫米加农炮曳光尖头穿甲弹**.
        - **Type 56 AP** → **56 Shì 85 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names package: **Type 56 AP** → **1956 Nián Shì 85 Háomi Jiānóngpào Yè Guāng Chuān Jia Dàn**.
            - Mandarin package: **Type 56 AP** → **56式85毫米穿甲弹**.
            - Full Ammunition Names Mandarin package: **Type 56 AP** → **1956年式85毫米加农炮曳光穿甲弹**.
        - **DJW85** → **DJW1-85**.
            - Full Ammunition Names package: **DJW85** → **DJW1 Shì 85 Háomi Wū Héjīn Tuō Ké Chuān Jia Dàn**.
            - Full Ammunition Names Mandarin package: **DJW85** → **DJW1式85毫米钨合金脱壳穿甲弹**.
        - **Type 44 HE** → **59 Shì 100 Háomi Shā Bào Liú Dàn**.
            - Full Ammunition Names package: **Type 44 HE** → **1959 Nián Shì 100 Háomi Tankè Pào Shāshāng Bàopò Liú Dàn**.
            - Mandarin package: **Type 44 HE** → **59式100毫米杀爆榴弹**.
            - Full Ammunition Names Mandarin package: **Type 44 HE** → **1959年式100毫米坦克炮杀伤爆破榴弹**.
        - **Type 44 AP** → **59 Shì 100 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names package: **Type 44 AP** → **1959 Nián Shì 100 Háomi Tankè Pào Chuān Jia Dàn**.
            - Mandarin package: **Type 44 AP** → **59式100毫米穿甲弹**.
            - Full Ammunition Names Mandarin package: **Type 44 AP** → **1959年式100毫米坦克炮穿甲弹**.
        - **Type 1959 APDS** → **59 Shì 100 Háomi Wū Chuān Jia Dàn**.
            - Full Ammunition Names package: **Type 1959 APDS** → **1959 Nián Shì 100 Háomi Tankè Pào Wū Tóu Chuān Jia Dàn**.
            - Mandarin package: **Type 1959 APDS** → **59式100毫米钨穿甲弹**.
            - Full Ammunition Names Mandarin package: **Type 1959 APDS** → **1959年式100毫米坦克炮钨头穿甲弹**.
        - **Type 1973 HEAT-FS** → **73 Shì 100 Háomi Pò Jia Dàn**.
            - Full Ammunition Names package: **Type 1973 HEAT-FS** → **1973 Nián Shì 100 Háomi Huátáng Pào Pò Jia Dàn**.
            - Mandarin package: **Type 1973 HEAT-FS** → **73式100毫米破甲弹**.
            - Full Ammunition Names Mandarin package: **Type 1973 HEAT-FS** → **1973年式100毫米滑膛炮破甲弹**.
        - **1-71-74 HE** → **71 Shì 100 Háomi Shā Bào Liú Dàn**.
            - Full Ammunition Names package: **1-71-74 HE** → **1971 Nián Shì 100 Háomi Huátáng Tankè Pào Shāshāng Bàopò Liú Dàn**.
            - Mandarin package: **1-71-74 HE** → **71式100毫米杀爆榴弹**.
            - Full Ammunition Names Mandarin package: **1-71-74 HE** → **1971年式100毫米滑膛坦克炮杀伤爆破榴弹**.
        - **1-72-85 APDS-FS** → **71 Shì 100 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names package: **1-72-85 APDS-FS** → **1971 Nián Shì 100 Háomi Huátáng Tankè Pào Tuō Ké Chāosù Chuān Jia Dàn**.
            - Mandarin package: **1-72-85 APDS-FS** → **71式100毫米穿甲弹**.
            - Full Ammunition Names Mandarin package: **1-72-85 APDS-FS** → **1971年式100毫米滑膛坦克炮脱壳超速穿甲弹**.
        - **DYW PT86-100** → **DYW/PTL02-100**.
            - Full Ammunition Names package: **DYW PT86-100** → **DYW/PTL02 Shì 100 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names Mandarin package: **DYW PT86-100** → **DYW/PTL02式100毫米穿甲弹**.
        - **Type-83 APDS** → **83 Shì 105 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names package: **Type-83 APDS** → **1983 Nián Shì 105 Háomi Tankè Pào Tuō Ké Chāosù Chuān Jia Dàn**.
            - Mandarin package: **Type-83 APDS** → **1983式105毫米穿甲弹**.
            - Full Ammunition Names Mandarin package: **Type-83 APDS** → **1983年式105毫米坦克炮脱壳超速穿甲弹**.
        - **Type-83 HEAT** → **83 Shì 105 Háomi Pò Jia Dàn**.
            - Full Ammunition Names package: **Type-83 HEAT** → **1983 Nián Shì 105 Háomi Tankè Pò Jia Dàn**.
            - Mandarin package: **Type-83 HEAT** → **1983式105毫米破甲弹**.
            - Full Ammunition Names Mandarin package: **Type-83 HEAT** → **1983年式105毫米坦克炮破甲弹**.
        - **Type-83 HESH** → **83 Shì 105 Háomi Suì Jia Dàn**.
            - Full Ammunition Names package: **Type-83 HESH** → **1983 Nián Shì 105 Háomi Tankè Pào Suì Jia Dàn**.
            - Mandarin package: **Type-83 HESH** → **1983式105毫米碎甲弹**.
            - Full Ammunition Names Mandarin package: **Type-83 HESH** → **1983年式105毫米坦克炮碎甲弹**.
        - **DTP/PW75-105**:
            - Full Ammunition Names Mandarin package: **DTP/PW75-105** → **DTP/PW75式105毫米破甲弹**.
        - **DTJ/PW75-105**:
            - Full Ammunition Names Mandarin package: **DTJ/PW75-105** → **DTJ/PW75式105毫米碎甲弹**.
        - **BTM1** → **BTM1-105**.
            - Full Ammunition Names package: **BTM1** → **BTM1 Shì 105 Háomi Hùnníngtu Pòhuài Dàn**.
            - Full Ammunition Names Mandarin package: **BTM1** → **BTM1式105毫米混凝土破坏弹**.
        - **DTB1** → **DTB1-105**.
            - Full Ammunition Names package: **DTB1** → **DTB1 Shì 105 Háomi Shāshāng Bàopò Liú Dàn**.
            - Full Ammunition Names Mandarin package: **DTB1** → **DTB1式105毫米杀伤爆破榴弹**.
        - **DTW2-105**:
            - Full Ammunition Names package: **DTW2-105** → **DTW2 Shì 105 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names Mandarin package: **DTW2-105** → **DTW2式105毫米穿甲弹**.
        - **120-I** → **71 Shì 120 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names package: **120-I** → **1971 Nián Shì 120 Háomi Huátáng Tankè Pào Tuō Ké Chāosù Chuān Jia Dàn**.
            - Mandarin package: **120-I** → **71式120毫米穿甲弹**.
            - Full Ammunition Names Mandarin package: **120-I** → **1971年式120毫米滑膛坦克炮脱壳超速穿甲弹**.
        - **120-II** → **71 Shì 120 Háomi Wū Chuān Jia Dàn**.
            - Full Ammunition Names package: **120-II** → **1971 Nián Shì 120 Háomi Huátáng Tankè Pào Wū Tóu Tuō Ké Chāosù Chuān Jia Dàn**.
            - Mandarin package: **120-II** → **71式120毫米钨穿甲弹**.
            - Full Ammunition Names Mandarin package: **120-II** → **1971年式120毫米滑膛坦克炮钨头脱壳超速穿甲弹**.
        - **120-HE** → **71 Shì 120 Háomi Shā Bào Liú Dàn**.
            - Full Ammunition Names package: **120-HE** → **1971 Nián Shì 120 Háomi Huátáng Tankè Pào Shāshāng Bàopò Liú Dàn**.
            - Mandarin package: **120-HE** → **71式120毫米杀爆榴弹**.
            - Full Ammunition Names Mandarin package: **120-HE** → **1971年式120毫米滑膛坦克炮杀伤爆破榴弹**.
        - **120-HEAT** → **71 Shì 120 Háomi Pò Jia Dàn**.
            - Full Ammunition Names package: **120-HEAT** → **1971 Nián Shì 120 Háomi Huátáng Tankè Pào Pò Jia Dàn**.
            - Mandarin package: **120-HEAT** → **71式120毫米破甲弹**.
            - Full Ammunition Names Mandarin package: **120-HEAT** → **1971年式120毫米滑膛坦克炮破甲弹**.
        - **DYW1** → **DYW/PTZ89-120**.
            - Full Ammunition Names package: **DYW1** → **DYW/PTZ89 Shì 120 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names Mandarin package: **DYW1** → **DYW/PTZ89式120毫米穿甲弹**.
        - **DYS120** → **DYS/PTZ89-120**.
            - Full Ammunition Names package: **DYS120** → **DYS/PTZ89 Shì 120 Háomi Shāshāng Liú Dàn**.
            - Full Ammunition Names Mandarin package: **DYS120** → **DYS/PTZ89式120毫米杀伤榴弹**.
        - **DTB-125**:
            - Full Ammunition Names package: **DTB-125** → **DTB Shì 125 Háomi Shāshāng Bàopò Liú Dàn**.
            - Full Ammunition Names Mandarin package: **DTB-125** → **DTB式125毫米杀伤爆破榴弹**.
        - **DTB12-125**:
            - Full Ammunition Names package: **DTB12-125** → **DTB12 Shì 125 Háomi Shāshāng Bàopò Liú Dàn**.
            - Full Ammunition Names Mandarin package: **DTB12-125** → **DTB12式125毫米杀伤爆破榴弹**.
        - **DTP-125**:
            - Full Ammunition Names package: **DTP-125** → **DTP Shì 125 Háomi Pò Jia Dàn**.
            - Full Ammunition Names Mandarin package: **DTP-125** → **DTP式125毫米破甲弹**.
        - **125-I** → **85-1 Shì 125 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names package: **125-I** → **1985 Nián 1 Shì 125 Háomi Huátáng Tankè Pào Tuō Ké Chāosù Chuān Jia Dàn**.
            - Mandarin package: **125-I** → **85-1式125毫米穿甲弹**.
            - Full Ammunition Names Mandarin package: **125-I** → **1985年1式125毫米滑膛坦克炮脱壳超速穿甲弹**.
        - **DTW-125**:
            - Full Ammunition Names package: **DTW-125** → **DTW Shì 125 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names Mandarin package: **DTW-125** → **DTW式125毫米穿甲弹**.
        - **DTC10-125**:
            - Full Ammunition Names package: **DTC10-125** → **DTC10 Shì 125 Háomi Chuān Jia Dàn**.
            - Full Ammunition Names Mandarin package: **DTC10-125** → **DTC10式125毫米穿甲弹**.
        - **BTA4-125**:
            - Full Ammunition Names Mandarin package: **BTA4-125** → **BTA4型125毫米穿甲弹**.
        - **DJB2** → **DJB2/PL59A-130**.
            - Full Ammunition Names package: **DJB2** → **DJB2/PL59A Shì 130 Háomi Shāshāng Bàopò Liú Dàn**.
            - Full Ammunition Names Mandarin package: **DJB2** → **DJB2/PL59A式130毫米杀伤爆破榴弹**.
        - **DJB3 (VTF)** → **DJB3/PL59A-130**.
            - Full Ammunition Names package: **DJB3 (VTF)** → **DJB3/PL59A Shì 130 Háomi Shāshāng Bàopò Liú Dàn**.
            - Full Ammunition Names Mandarin package: **DJB3 (VTF)** → **DJB3/PL59A式130毫米杀伤爆破榴弹**.
        - **DJF1** → **DJF1/PL59A-130**.
            - Full Ammunition Names package: **DJF1** → **DJF1/PL59A Shì 130 Háomi Fā Yān Dàn**.
            - Full Ammunition Names Mandarin package: **DJF1** → **DJF1/PL59A式130毫米发烟弹**.
        - **BEE7 HEF** → **CS/BEE7-152**.
            - Full Ammunition Names package: **BEE7 HEF** → **CS/BEE7 Xíng 152 Háomi Di Pái Huojiàn Fùhé Zēng Chéng Dàn**.
            - Full Ammunition Names Mandarin package: **BEE7 HEF** → **CS/BEE7型152毫米底排火箭复合增程弹**.
        - **BEE7 HEF (VTF)** → **CS/BEE7-152 (VTF)**.
            - Full Ammunition Names package: **BEE7 HEF (VTF)** → **CS/BEE7 Xíng 152 Háomi Di Pái Huojiàn Fùhé Zēng Chéng Dàn (Variable Time Fuze)**.
            - Full Ammunition Names Mandarin package: **BEE7 HEF (VTF)** → **CS/BEE7型152毫米底排火箭复合增程弹 (Variable Time Fuze)**.
        - **DDB37 HEF** → **DDB1/PLZ83-152**.
            - Full Ammunition Names package: **DDB37 HEF** → **DDB1/PLZ83 Shì 152 Háomi Shāshāng Bàopò Liú Dàn**.
            - Full Ammunition Names Mandarin package: **DDB37 HEF** → **DDB1/PLZ83式152毫米杀伤爆破榴弹**.
        - **DDB37 HEF (VTF)** → **DDB1/PLZ83-152 (VTF)**.
            - Full Ammunition Names package: **DDB37 HEF (VTF)** → **DDB1/PLZ83 Shì 152 Háomi Shāshāng Bàopò Liú Dàn (Variable Time Fuze)**.
            - Full Ammunition Names Mandarin package: **DDB37 HEF (VTF)** → **DDB1/PLZ83式152毫米杀伤爆破榴弹 (Variable Time Fuze)**.
        - **Type 05 HE** → **DLXA/PLZ05-155**.
            - Full Ammunition Names package: **Type 05 HE** → **DLXA/PLZ05 155 Háomi Shāshāng Bàopò Liú Dàn**.
            - Full Ammunition Names Mandarin package: **Type 05 HE** → **DLXA/PLZ05式155毫米杀伤爆破榴弹**.
        - **Type 05 HE(VT)** → **DLXA/PLZ05-155 (VTF)**.
            - Full Ammunition Names package: **Type 05 HE(VT)** → **DLXA/PLZ05 155 Háomi Shāshāng Bàopò Liú Dàn (Variable Time Fuze)**.
            - Full Ammunition Names Mandarin package: **Type 05 HE(VT)** → **DLXA/PLZ05式155毫米杀伤爆破榴弹 (Variable Time Fuze)**.
        - **BEA1-155** → **CS/BEA1-155**.
            - Full Ammunition Names package: **BEA1-155** → **CS/BEA1 Xíng 155 Háomi Di Pái Chuān Jia Dàn**.
            - Full Ammunition Names Mandarin package: **BEA1-155** → **CS/BEA1型155毫米底排穿甲弹**.
        - **100-2** → **100-2 Xíng**. Statcard name → **100 Gōngjīn 2 Xíng Hángkōng Bàopò Zhàdàn**.
            - Mandarin package: **100-2** → **100-2型**. Statcard name → **100公斤2型航空爆破炸弹**.
        - **250-2** → **250-2 Xíng**. Statcard name → **250 Gōngjīn 2 Xíng Hángkōng Bàopò Zhàdàn**.
            - Mandarin package: **250-2** → **250-2型**. Statcard name → **250公斤2型航空爆破炸弹**.
        - **Type 250-2** → **250-2 Xíng**. Statcard name → **250 Gōngjīn 2 Xíng Hángkōng Bàopò Zhàdàn**.
            - Mandarin package: **Type 250-2** → **250-2型**. Statcard name → **250公斤2型航空爆破炸弹**.
        - **Type 250-3** → **250-3 Xíng**. Statcard name → **250 Gōngjīn 3 Xíng Hángkōng Bàopò Zhàdàn**.
            - Mandarin package: **Type 250-3** → **250-3型**. Statcard name → **250公斤3型航空爆破炸弹**.
        - **250-3** → **250-3 Xíng**. Statcard name → **250 Gōngjīn 3 Xíng Hángkōng Bàopò Zhàdàn**.
            - Mandarin package: **250-3** → **250-3型**. Statcard name → **250公斤3型航空爆破炸弹**.
        - **Type 250-4** → **250-4 Xíng**. Statcard name → **250 Gōngjīn 4 Xíng Hángkōng Bàopò Zhàdàn**.
            - Mandarin package: **Type 250-4** → **250-4型**. Statcard name → **250公斤4型航空爆破炸弹**.
        - **250-1** → **250-1 Xíng (Ránshāo)**. Statcard name → **250 Gōngjīn 1 Xíng Hángkōng Bàopò Ránshāo Zhàdàn**.
            - Mandarin package: **250-1** → **250-1型 (燃烧)**. Statcard name → **250公斤1型航空爆破燃烧炸弹**.
        - **250-2** → **250-1 Xíng (Ránshāo)**. Statcard name → **250 Gōngjīn 1 Xíng Hángkōng Bàopò Ránshāo Zhàdàn**.
            - Mandarin package: **250-2** → **250-1型 (燃烧)**. Statcard name → **250公斤1型航空爆破燃烧炸弹**.
        - **TS250** → **GB3**. Statcard name → **GB250 Xíng 250 Gōngjīn Jīguāng Wèixīng Zhìdao Zhàdàn | GB3 Xíng 250 Gōngjīn Jīguāng Wèixīng Zhìdao Zhàdàn**.
            - Mandarin package: **TS250** → **GB3**. Statcard name → **GB250型250公斤激光卫星制导炸弹 | GB3型250公斤激光卫星制导炸弹**.
        - **LS6** → **LS-6/250**. Statcard name → **LS-6 Xíng 250 Gōngjīn Zhìdao Huáxiáng Zhàdàn**.
            - Mandarin package: **LS6** → **LS-6/250**. Statcard name → **LS-6型250公斤制导滑翔炸弹**.
        - **500-2** → **500-2 Xíng**. Statcard name → **500 Gōngjīn 2 Xíng Hángkōng Bàopò Zhàdàn**.
            - Mandarin package: **500-2** → **500-2型**. Statcard name → **500公斤2型航空爆破炸弹**.
        - **Type 500-3** → **500-3 Xíng**. Statcard name → **500 Gōngjīn 3 Xíng Hángkōng Bàopò Zhàdàn**.
            - Mandarin package: **Type 500-3** → **500-3型**. Statcard name → **500公斤3型航空爆破炸弹**.
        - **Type 500-4** → **500-4 Xíng**. Statcard name → **500 Gōngjīn 4 Xíng Hángkōng Bàopò Zhàdàn**.
            - Mandarin package: **Type 500-4** → **500-4型**. Statcard name → **500公斤4型航空爆破炸弹**.
        - **LS6** → **LS-6/500**. Statcard name → **LS-6 Xíng 500 Gōngjīn Zhìdao Huáxiáng Zhàdàn**.
            - Mandarin package: **LS6** → **LS-6/500**. Statcard name → **LS-6型500公斤制导滑翔炸弹**.
        - **LS500J** → **K/YJG500**. Statcard name → **K/YJG500 Xíng 500 Gōngjīn Jīguāng Zhìdao Zhàdàn**.
            - Mandarin package: **LS500J** → **K/YJG500**. Statcard name → **K/YJG500型500公斤激光制导炸弹**.
        - **LS1000J** → **GB1000**. Statcard name → **GB1000 Xíng 1000 Gōngjīn Jīguāng Wèixīng Zhìdao Zhàdàn**.
            - Mandarin package: **LS1000J** → **GB1000**. Statcard name → **GB1000型1000公斤激光卫星制导炸弹**.
        - **1500-2** → **1500-2 Xíng**. Statcard name → **1500 Gōngjīn 2 Xíng Hángkōng Bàopò Zhàdàn**.
            - Mandarin package: **1500-2** → **1500-2型**. Statcard name → **1500公斤2型航空爆破炸弹**.
        - **3000-2** → **3000-2 Xíng**. Statcard name → **3000 Gōngjīn 2 Xíng Hángkōng Bàopò Zhàdàn**.
            - Mandarin package: **3000-2** → **3000-2型**. Statcard name → **3000公斤2型航空爆破炸弹**.
        - **Type 90-1 (HE)** → **90-1 Xíng (Shā Bào Dàn)**. Statcard name → **90 Háomi 1 Xíng Hángkōng Huojiàn Shāshāng Bàopò Dàn**.
            - Mandarin package: **Type 90-1 (HE)** → **90-1型 (杀爆弹)**. Statcard name → **90毫米1型航空火箭杀伤爆破弹**.
        - **Type 90-1 (HEAT)** → **90-1 Xíng (Pò Jia)**. Statcard name → **90 Háomi 1 Xíng Hángkōng Huojiàn Pò Jia Dàn**.
            - Mandarin package: **Type 90-1 (HEAT)** → **90-1型 (破甲)**. Statcard name → **90毫米1型航空火箭破甲弹**.
        - **FS70**:
            - Mandarin package: Statcard name → **FS70航空火箭弹**.
            - Full Mandarin package: **FS70** → **火蛇70**. Statcard name → **火蛇70航空火箭弹**.
        - **FS70A** → **GR5**. Statcard name → **GR5 Hángkōng Zhìdao Huojiàndàn**.
            - Mandarin package: **FS70A** → **GR5**. Statcard name → **GR5航空制导火箭弹**.
        - **BRM1**: Statcard name → **BRM1 Xíng 90 Háomi Hángkōng Zhìdao Huojiàndàn**.
            - Mandarin package: Statcard name → **BRM1型90毫米航空制导火箭弹**.
        - **Type 130-2** → **130-1 Xíng**. Statcard name → **130 Háomi 1 Xíng Hángkōng Huojiàn Shāshāng Bàopò Dàn**.
            - Mandarin package: **Type 130-2** → **130-1型**. Statcard name → **130毫米1型航空火箭杀伤爆破弹**.
        - **PL2** → **K/AKK2**. Statcard name → **PL2 | K/AKK2 Kōng Kōng Daodàn**.
            - Mandarin package: **PL2** → **K/AKK2**. Statcard name → **PL2 | K/AKK2空空导弹**.
            - Full Mandarin package: **PL2** → **K/AKK2**. Statcard name → **霹雳2 | K/AKK2空空导弹**.
        - **PL5B** → **K/AKK5B**. Statcard name → **PL5B | K/AKK5B Kōng Kōng Daodàn**.
            - Mandarin package: **PL5B** → **K/AKK5B**. Statcard name → **PL5B | K/AKK5B空空导弹**.
            - Full Mandarin package: **PL5B** → **K/AKK5B**. Statcard name → **霹雳5B | K/AKK5B空空导弹**.
        - **PL5C** → **K/AKK5C**. Statcard name → **PL5C | K/AKK5C Kōng Kōng Daodàn**.
            - Mandarin package: **PL5C** → **K/AKK5C**. Statcard name → **PL5C | K/AKK5C空空导弹**.
            - Full Mandarin package: **PL5C** → **K/AKK5C**. Statcard name → **霹雳5C | K/AKK5C空空导弹**.
        - **PL5EII** → **K/AKK5EII**. Statcard name → **PL5EII | K/AKK5EII Kōng Kōng Daodàn**.
            - Mandarin package: **PL5EII** → **K/AKK5EII**. Statcard name → **PL5EII | K/AKK5EII空空导弹**.
            - Full Mandarin package: **PL5EII** → **K/AKK5EII**. Statcard name → **霹雳5EII | K/AKK5EII空空导弹**.
        - **PL7** → **K/AKK7**. Statcard name → **PL7 | K/AKK7 Kōng Kōng Daodàn**.
            - Mandarin package: **PL7** → **K/AKK7**. Statcard name → **PL7 | K/AKK7空空导弹**.
            - Full Mandarin package: **PL7** → **K/AKK7**. Statcard name → **霹雳7 | K/AKK7空空导弹**.
        - **PL8** → **K/AKK8**. Statcard name → **PL8 | K/AKK8 Kōng Kōng Daodàn**.
            - Mandarin package: **PL8** → **K/AKK8**. Statcard name → **PL8 | K/AKK8空空导弹**.
            - Full Mandarin package: **PL8** → **K/AKK8**. Statcard name → **霹雳8 | K/AKK8空空导弹**.
        - **PL8B** → **K/AKK8B**. Statcard name → **PL8B | K/AKK8B Kōng Kōng Daodàn**.
            - Mandarin package: **PL8B** → **K/AKK8B**. Statcard name → **PL8B | K/AKK8B空空导弹**.
            - Full Mandarin package: **PL8B** → **K/AKK*B**. Statcard name → **霹雳8B | K/AKK8B空空导弹**.
        - **PL11** → **K/AKK11**. Statcard name → **PL11 | K/AKK11 Kōng Kōng Daodàn**.
            - Mandarin package: **PL11** → **K/AKK11**. Statcard name → **PL11 | K/AKK11空空导弹**.
            - Full Mandarin package: **PL11** → **K/AKK11**. Statcard name → **霹雳11 | K/AKK11空空导弹**.
        - **PL12** → **SD10A**. Statcard name → **SD10A Kōng Kōng Daodàn**.
            - Mandarin package: **PL12** → **SD10A**. Statcard name → **SD10A空空导弹**.
            - Full Mandarin package: **PL12** → **SD10A**. Statcard name → **SD10A空空导弹**.
        - **AKK90**: Statcard name → **TY90 | AKK90 Kōng Kōng Daodàn**.
            - Mandarin package: **AKK90**: Statcard name → **TY90 | AKK90空空导弹**.
            - Full Mandarin package: **AKK90**: Statcard name → **天燕90 | AKK90空空导弹**.
        - **AKD09**: Statcard name → **AKD09 Kòng Dì Daodàn**.
            - Mandarin package: Statcard name → **AKD09空地导弹**.
        - **AKD10**: Statcard name → **AKD10 Kòng Dì Daodàn**.
            - Mandarin package: **AKD10**: Statcard name → **AKD10空地导弹**.
        - **BA-11** → **BA-11A**. Statcard name → **BA-11A Xíng Kòng Dì Daodàn**.
            - Mandarin package: **BA-11** → **BA-11A**. Statcard name → **BA-11A型空地导弹**.
        - **H/AKJ08**: Statcard name → **YJ81 | H/AKJ08 Kōng Jiàn Daodàn**.
            - Mandarin package: Statcard name → **YJ81 | H/AKJ08空舰导弹**.
            - Full Mandarin package: Statcard name → **鹰击81 | H/AKJ08空舰导弹**.
        - **AFT08A**: Statcard name → **HJ-8A | AFT08A Fan Tankè Daodàn**.
            - Mandarin package: Statcard name → **HJ-8A | AFT08A反坦克导弹**.
            - Full Mandarin package: Statcard name → **红箭-8A | AFT08A反坦克导弹***.
        - **AFT08C**: Statcard name → **HJ-8C | AFT08C Fan Tankè Daodàn**.
            - Mandarin package: Statcard name → **HJ-8C | AFT08C反坦克导弹**.
            - Full Mandarin package: Statcard name → **红箭-8C | AFT08C反坦克导弹**.
        - **AFT08E**: Statcard name → **HJ-8E | AFT08E Fan Tankè Daodàn**.
            - Mandarin package: Statcard name → **HJ-8E | AFT08E反坦克导弹**.
            - Full Mandarin package: Statcard name → **红箭-8E | AFT08E反坦克导弹**.
        - **AFT08H**: Statcard name → **HJ-8H | AFT08H Fan Tankè Daodàn**.
            - Mandarin package: Statcard name → **HJ-8H | AFT08H反坦克导弹**.
            - Full Mandarin package: Statcard name → **红箭-8H | AFT08H反坦克导弹**.
        - **AFT08J**: Statcard name → **HJ-8L | AFT08L Fan Tankè Daodàn**.
            - Mandarin package: Statcard name → **HJ-8L | AFT08L反坦克导弹**.
            - Full Mandarin package: Statcard name → **红箭-8L | AFT08L反坦克导弹**.
        - **AFT07 | HJ73** (launcher) → **HJ-73 | AFT07 Fan Tankè Daodàn**.
            - Mandarin package: **AFT07 | HJ73** → **HJ-73 | AFT07反坦克导弹**.
            - Full Mandarin package: **AFT07 | HJ73** → **红箭-73 | AFT07反坦克导弹**.
        - **AFT07E | HJ73** → **AFT07**.
            - Full Ammunition Names package: **AFT07E | HJ73** → **AFT07 Fan Tankè Daodàn**.
            - Full Ammunition Names + Mandarin package: **AFT07E | HJ73** → **AFT07反坦克导弹**.
        - **AFT07E | HJ73E** (launcher) → **HJ-73E | AFT07E Fan Tankè Daodàn**.
            - Mandarin package: **AFT07E | HJ73E** → **HJ-73E | AFT07E反坦克导弹**.
            - Full Mandarin package: **AFT07E | HJ73E** → **红箭-73E | AFT07E反坦克导弹**.
        - **AFT07E | HJ73E** → **AFT07E**.
            - Full Ammunition Names package: **AFT07E | HJ73E** → **AFT07E Fan Tankè Daodàn**.
            - Full Ammunition Names + Mandarin package: **AFT07E | HJ73E** → **AFT07E反坦克导弹**.
        - **302 Anti-tank Missile** (launcher) → **302 Fan Tankè Daodàn**.
            - Mandarin package: **302 Anti-tank Missile** → **302反坦克导弹**.
        - **302**:
            - Full Ammunition Names package: **302** → **302 Fan Tankè Daodàn**.
            - Full Ammunition Names + Mandarin package: **302** → **302反坦克导弹**.
        - **AFT09 anti-tank missile system** (launcher) → **HJ-9 | AFT09 Zhòngxíng Fan Tankè Daodàn Fāshè Chē**.
            - Mandarin package: **AFT09 anti-tank missile system** → **HJ-9 | AFT09重型反坦克导弹发射车**.
            - Full Mandarin package: **AFT09 anti-tank missile system** → **红箭-9 | AFT09重型反坦克导弹发射车**.
        - **AFT09**:
            - Full Ammunition Names package: **AFT09** → **AFT09 Zhòngxíng Fan Tankè Daodàn**.
            - Full Ammunition Names + Mandarin package: **AFT09** → **AFT09重型反坦克导弹发射车**.
        - **QN201** (launcher) → **QN201 Jīngjì Xíng Duō Yòngtú Daodàn Fāshè Jià**.
            - Mandarin package: **QN201** → **QN201经济型多用途导弹发射架**.
        - **QN201**:
            - Full Ammunition Names package: **QN201** → **QN201 Jīngjì Xíng Duō Yòngtú Daodàn**.
            - Full Ammunition Names + Mandarin package: **QN201** → **QN201经济型多用途导弹**.
        - **QN502C** (launcher) → **QN502C Zhōng Chéng Chēzài Zì Xún Dì Zhìnéng Fan Tankè Daodàn Fāshè Jià**.
            - Mandarin package: **QN502C** → **QN502C中程车载自寻的智能反坦克导弹发射架**.
        - **QN502C**:
            - Full Ammunition Names package: **QN502C** → **QN502C Zhōng Chéng Chēzài Zì Xún Dì Zhìnéng Fan Tankè Daodàn**.
            - Full Ammunition Names + Mandarin package: **QN502C** → **QN502C中程车载自寻的智能反坦克导弹**.
        - **GP105**:
            - Full Ammunition Names package: **GP105** → **GP105 Xíng 105 Háomi Pào Shè Daodàn**.
            - Full Ammunition Names + Mandarin package: **GP105** → **GP105型105毫米炮射导弹**.
        - **GP125**:
            - Full Ammunition Names package: **GP125** → **GP125 Xíng 125 Háomi Pào Shè Daodàn**.
            - Full Ammunition Names + Mandarin package: **GP125** → **GP125型125毫米炮射导弹**.
        - **APS03** → **APS03-100**.
            - Full Ammunition Names package: **APS03** → **APS03 Shì 100 Háomi Fan Tankè Daodàn**.
            - Full Ammunition Names + Mandarin package: **APS03** → **APS03式100毫米反坦克导弹**.
        - **FB10 Dì Duì Kōng Daodàn Fāshè Chē** (launcher):
            - Mandarin package: **FB10 Dì Duì Kōng Daodàn Fāshè Chē** → **FB-10地對空导弹发射架**.
            - Full Mandarin package: **FB10 Dì Duì Kōng Daodàn Fāshè Chē** → **飞豹10地對空导弹发射架**.
        - **FB10**:
            - Full Ammunition Names + Mandarin package: **FB10** → **FB10地對空导弹**.
            - Full Ammunition Names + Full Mandarin package: **FB10** → **飞豹10地對空导弹**.
        - **FB10A**:
            - Full Ammunition Names + Mandarin package: **FB10A** → **FB10A地對空导弹**.
            - Full Ammunition Names + Full Mandarin package: **FB10A** → **飞豹10A地對空导弹**.
        - **HQ17 SAM** (launcher) → **HQ-17 | ADK17 Dì Duì Kōng Daodàn Xìtong**.
            - Mandarin package: **HQ17 SAM** → **HQ-17 | ADK17地對空导弹系統**.
            - Full Mandarin package: **HQ17 SAM** → **红旗-17 | ADK17地對空导弹系統**.
        - **HQ17** → **ADK17**.
            - Full Ammunition Names package: **HQ17** → **ADK17 Dì Duì Kōng Daodàn**.
            - Full Ammunition Names + Mandarin package: **HQ17** → **ADK17地對空导弹**.
        - **TC-1L Tián Jiàn I** (launcher) → **Jiàn 1 Fángkōng Fēidàn Xìtong**.
            - Mandarin package: **TC-1L Tián Jiàn I** → **劍一防空飛彈系統**.
        - **TC-1L** → **Jiàn 1**.
            - Full Ammunition Names package: **TC-1L** → **Jiàn 1 Fēidàn**.
            - Full Ammunition Names + Mandarin package: **TC-1L** → **劍一飛彈**.
        - **HN6** (launcher) → **HN-6 Dì Duì Kōng Daodàn Fāshè Jià**.
            - Mandarin package: **HN6** → **HN-6地對空导弹发射架**.
            - Full Mandarin package: **HN6** → **红缨-6地對空导弹发射架**.
        - **HN6** → **HN-6**.
            - Full Ammunition Names package: **HN6** → **HN-6 Dì Duì Kōng Daodàn**.
            - Full Ammunition Names + Mandarin package: **HN6** → **HN-6地對空导弹**.
            - Full Mandarin package: **HN6** → **红缨-6**.
            - Full Ammunition Names + Full Mandarin package: **HN6** → **红缨-6地對空导弹**.
    - **105 mm Rh 105-30 cannon** → **Rh105-30**.
    - **Type 57-1** → **S-5K**. Statcard name → **Nyeupravlâyemaâ aviaczionnaâ rakyeta S-5K**. Gaijin calls it the Type 57-1, but it's not. It's an S-5K. The Type 57-1 is an HE rocket and is a basic S-5.
    - **250-3** → **Mk 82 Mod 0**. Statcard name → **Bomb, 500lb, GP, Mk 82 Mod 0**. This is not the normal Type 250-3, that's still the Type 250-3, this is the one on the A5C that Gaijin calls the Type 250-3 but is a Mk 82 with the stats of a Type 250-3... for some reason. Enjoy your 216.5 kg Mk 82 Mod 0 I guess.
    - Corrected the type tag on both Kh-59Ms to AGM-TV (it was TV/GNSS on dev and I didn't realize they had changed it).
    - **JAGM-MR (IR)**: Long name → **Joint Air-to-Ground Missile-Medium Range**. The guidance type was removed from the long name because it's pointless since the type tag has it anyway.
    - **JAGM-MR (SAL)**: Long name → **Joint Air-to-Ground Missile-Medium Range**. The guidance type was removed from the long name because it's pointless since the type tag has it anyway.
    - **Kh-36 (A)** → **Kh-36 "Grom-È1"**. Statcard name → **9-A-7759 | Upravlâyemaâ rakyeta Kh-36 "Grom-È1"**.
    - **Kh-36 (A1)** → **Kh-36 "Grom-È2"**. Statcard name → **9-A1-7759 | Planiruûŝij upravlâyemyj boyepripas Kh-36 "Grom-È2"**.
    - **30 mm AG-30M automatic grenade launcher** → **30-mm Avtomatičyeskij granatomyetnyj komplyeks AGS-30M.00.000**.
    - **KE-W A1** → **KE-W**.
    - **A.P.C., 15-inch, 6-crh., Mk. XXIIb** → **A.P.C., 15-inch 6-crh., Mk. XXIIb**.
        - Full Ammunition Names package: **Shell, B.L., A.P.C., 15-inch, 6-crh., Mk. XXIIb** → **Shell, B.L., A.P.C., 15-inch 6-crh., Mk. XXIIb**.
    - **Mk 11 Mod 0**: Long name → **Launcher System, Guided Missile, Mk 11 Mod 0**.
    - **PTB-490** (all MiG-21's) → **PTB-500**. Long name → **Podvyesnoj toplivnyj bak PTB-500**.

### Modifications:

- #### Additions:

    - Update "Line of Contact" additions:
        - **LWS/LR** (for the **M1A2 SEPv2 (TUSK 2)**)
        - **M-910-21/22-10 gun pod**

- #### Changes:

    - Update "Line of Contact" changes:
        - **LWS/LR** → **LWS / LR**
        - **M-910-21/22-10 gun pod** → **M910-21/22-10**
        - All modifications for weapons have been added and corrected (it's pointless listing them all here when it's the same name as the weapons).
    - China rework and Mandarin package:
        - All modifications have been adjusted to match weapon name changes and the multiple packages. Only additional changes will be listed here to make this changelog not a billion lines.
        - **H/AKJ81** modification → **H/AKJ08**. The pylon in the description has been corrected from **H/EDJ49B** to **GDJ-49B** (it was an image where just the corner of the letter was visible, it could have been an E or a G given the font and that it's just a corner but the fact that every other pylon is GDL or, more commonly, GDJ means this is almost certainly GDJ).
        - **AKD08A** → **AFT08A**.
        - **AKD08C** → **AFT08C**.
        - **AKD08E** → **AFT08E**.
        - **AKD08H** → **AFT08H**.
        - **FS70A** → **GR5**.
        - **Mk82/LS-6 250** → **Mk 82 Mod 0 / LS-6/250**.
        - **Mk83/LS-6 500** → **Mk 83 Mod 0 / LS-6/500**.
        - **Type 250 / LS6** → **Type 250 / LS-6/250**.
        - **Type 500 / LS6** → **Type 500 / LS-6/500**.
    - I somehow had misspelled "maintenance" as "maintainance" in literally every modification (and as "maintenence" in 2 of them) because I'm an absolute moron, and it has somehow been like this for almost a year. That has been fixed now. Thanks tNebula for letting me know that I'm an actual dumbass.
    - Corrected a typo in the description of the **F-2A-MIT (C10)**'s **GBU-31(V)1/B / 62(V)1/B** modification.
    - Added bomb masses to the description of the **F-2A-MIT (C10)**'s **GBU-31(V)1/B / 62(V)1/B** modification.
    - Corrected the description of the **39A940-31/32** gun pod modification.
    - **16"/50 Mk 7 Mod 0** modification → **16" A.P. Mk 8 Mod 6** (somehow I gave it the name of the gun and not the ammunition).

### Engines:

- #### Additions:

    - Update "Line of Contact" additions:
        - **MTU 8V 199 TE20**
        - **MTU 8V 199 TE21**
        - **6M70T4**
        - **V-1710-55**
        - **Cyclone R-1820-F53**
        - **R-1820-72w**
        - **DSC1122**
        - **3040 MX**
        - **HD4070**
        - **GRS900R**
        - **HSWL 256B**
        - **AL-31FN series 3**
        - **M88-2E4**
        - **AL-41F1S**
        - **WS-10B**
        - **Viper 11**
        - **F414-GE-400**
        - **F414-GE-39E (RM16)**

- #### Changes:

    - Update "Line of Contact" changes:
        - **V-1710-55** → **Allison Engine Company F10L | V-1710-55**.
        - **Cyclone R-1820-F53** → **GR-1820-F53 Cyclone**.
        - **R-1820-72w** → **R-1820-72W Cyclone**.
        - **GRS900R** → **GRS 900R**.
        - **AL-31FN series 3** → **AL-31FN syeriâ 3**.
        - **AL-41F1S** → **izd. 117S | AL-41F1S**.
        - **WS-10B** → **FWS10B Fādòngjī "Tàixíng"**.
            - Mandarin package: **WS-10B** → **FWS10B发动机 "太行"**.
        - **Viper 11** → **Viper Mk. 200**.
        - **F414-GE-39E (RM16)** → **RM16**.
    - China rework & Mandarin package:
        - **WJ6 Fādòngjī**:
            - Mandarin package: **WJ6 Fādòngjī** → **WJ6发动机**.
            - Full Mandarin package: **WJ6 Fādòngjī** → **涡桨6发动机**.
        - **WP-5** → **WP5 Fādòngjī**.
            - Mandarin package: **WP-5** → **WP5发动机**.
            - Full Mandarin package: **WP-5** → **涡喷5发动机**.
        - **WP-6** → **WP6 Fādòngjī**.
            - Mandarin package: **WP-6** → **WP6发动机**.
            - Full Mandarin package: **WP-6** → **涡喷6发动机**.
        - **WP-6A** → **WP6A Fādòngjī**.
            - Mandarin package: **WP-6A** → **WP6A发动机**.
            - Full Mandarin package: **WP-6A** → **涡喷6A发动机**.
        - **WP-6A-III** → **WP6AIII Fādòngjī**.
            - Mandarin package: **WP-6A-III** → **WP6AIII发动机**.
            - Full Mandarin package: **WP-6A-III** → **涡喷6AIII发动机**.
        - **WP-7B** → **WP7B Fādòngjī**.
            - Mandarin package: **WP-7B** → **WP7B发动机**.
            - Full Mandarin package: **WP-7B** → **涡喷7B发动机**.
        - **WP-7F** → **WP7F Fādòngjī**.
            - Mandarin package: **WP-7F** → **WP7F发动机**.
            - Full Mandarin package: **WP-7F** → **涡喷7F发动机**.
        - **WP-13A-II** → **WP13AII Fādòngjī**.
            - Mandarin package: **WP-13A-II** → **WP13AII发动机**.
            - Full Mandarin package: **WP-13A-II** → **涡喷13AII发动机**.
        - **WP-13B-II** → **WP13BII Fādòngjī**.
            - Mandarin package: **WP-13B-II** → **WP13BII发动机**.
            - Full Mandarin package: **WP-13B-II** → **涡喷13BII发动机**.
        - **WP-13F** → **WP13F Fādòngjī**.
            - Mandarin package: **WP-13F** → **WP13F发动机**.
            - Full Mandarin package: **WP-13F** → **涡喷13F发动机**.
        - **WP-13FI** → **WP13FI Fādòngjī**.
            - Mandarin package: **WP-13FI** → **WP13FI发动机**.
            - Full Mandarin package: **WP-13FI** → **涡喷13FI发动机**.
        - **WS-9** → **FWS9 Fādòngjī "Qínlǐng"**.
            - Mandarin package: **WS-9** → **FWS9发动机 "秦岭"**.
        - **WS-10A** → **FWS10A Fādòngjī "Tàixíng"**.
            - Mandarin package: **WS-10A** → **FWS10A发动机 "太行"**.
        - **WZ-8A** → **WZ8A Fādòngjī**.
            - Mandarin package: **WZ-8A** → **WZ8A发动机**.
            - Full Mandarin package: **WZ-8A** → **涡轴8A发动机**.
        - **WZ-8C** → **WZ8C Fādòngjī**.
            - Mandarin package: **WZ-8C** → **WZ8C发动机**.
            - Full Mandarin package: **WZ-8C** → **涡轴8C发动机**.
        - **WZ-8D** → **WZ8D Fādòngjī**.
            - Mandarin package: **WZ-8D** → **WZ8D发动机**.
            - Full Mandarin package: **WZ-8D** → **涡轴8D发动机**.
        - **WZ-9** → **FWZ9 Fādòngjī**.
            - Mandarin package: **WZ-9** → **FWZ9发动机**.
        - **WZ-9C** → **FWZ9C Fādòngjī**.
            - Mandarin package: **WZ-9C** → **FWZ9C发动机**.
        - **Shenyang Liming** (engine manufacturer) → **Zhōngguó Háng Fā Shěnyáng Límíng Hángkōng Fādòngjī Yǒuxiàn Zérèn Gōngsī**.
            - Mandarin package: **Shenyang Liming** → **中国航发沈阳黎明航空发动机有限责任公司**.
        - **XAEC** (engine manufacturer) → **Xī'ān Hángkōng Fādòngjī (Jítuán) Yǒuxiàn Gōngsī**.
            - Mandarin package: **XAEC** → **西安航空发动机 (集团) 有限公司**.
        - **Zhuzhou Aero-Engine Factory** (engine manufacturer) → **Xī'ān Hángkōng Fādòngjī (Jítuán) Yǒuxiàn Gōngsī**.
            - Mandarin package: **Zhuzhou Aero-Engine Factory** → **西安航空发动机 (集团) 有限公司**.
    - **Allison** (engine manufacturer) → **Allison Engine Company**.
    - **Allison** (transmission manufacturer) → **Allison Transmission**.

### Sensors:

- #### Additions:

    - Update "Line of Contact" additions:
        - **AN/APG-79**
        - **CAPTOR-E**
        - **Sapphire-25/TP-26Sh1**
        - **N001VE**
        - **N035**
        - **Type 03 TA**
        - **KLJ-10A**
        - **YINGS-III**
        - **HQ-11 TA** (the name literally does not exist publically there is no way to rename this one; it's LLQ[something] but I don't know what that something is)
        - **ES-05**

- #### Changes:

    - Update "Line of Contact" changes:
        - **CAPTOR-E** (for the **Eurofighter (P3Ec1)**) → **ECRS Mk1**.
        - **CAPTOR-E** (for the **Typhoon F.G.R. Mk. 4 (ZK355)** and **F-2000A (ECRS Mk2)**) → **ECRS Mk2**.
        - **Sapphire-25/TP-26Sh1** → **Sistyema upravlyeniâ vooružyeniyem S-25** with the **Tyeplopyelyengator TP-26Š1** IRST and the **Bortovoj radiolokaczionnoj stanczii RP-25MN "Sapfir-25"** radar sighting system featuring the **Radiolokaczionnaâ stancziâ N005**.
        - **N001VE** → **Sistyema upravlyeniâ vooružyeniyem SUV-VÈ** with the **Optiko-èlyektronnaâ priczyel'naâ sistyema OÈPS-27** IRST and the **Radiolokaczionnyj priczyel'nyj komplyeks RLPK-27VÈ "Myeč"** radar sighting system featuring the **Radiolokaczionnaâ stancziâ N001VYe**.
        - **N035** → **Radiolokaczionnaâ stancziâ N035 "Irbis"** (we don't know the name of the rest of the system).
        - **Type 03 TA** → **03 Shiki Chūkyorichi Taikū Yūdōdan Shagekiyō Rēda Sōchi Kūchūsenbu**.
            - Japanese package: **Type 03 TA** → **03式中距離地対空誘導弾射撃用レーダ装置空中線部**.
        - **KLJ-10A** → **KLJ-10 Jīzai Màichōng Duō Pu Lè Huo Kòng Léidá**.
            - Mandarin package: **KLJ-10A** → **KLJ-10机载脉冲多普勒火控雷达**.
        - **YINGS-III** → **YINGS-IIIA (Biāo Pèixíng)**. Long name → **YINGS-IIIA Zhòuyè Miáozhǔn Diào Cāng (Biāo Pèixíng)**.
            - Mandarin package: **YINGS-III** → **YINGS-IIIA**. Long name → **YINGS-IIIA昼夜瞄准吊舱**.
            - Full Mandarin package: **YINGS-III** → **鹰隼-IIIA**. Long name → **鹰隼-IIIA昼夜瞄准吊舱**.
        - **ES-05** → **RAVEN ES-05**.
    - China rework & Mandarin package:
        - **Type 280** → **208 Léidá | SL-5 Léidá | K/LKK208 Léidá**.
            - Mandarin package: **Type 280** → **208雷达 | SL-5雷达 | K/LKK208雷达**.
        - **Type 208a** → **208A Léidá | SL-5 Léidá | K/LKK208A Léidá**.
            - Mandarin package: **Type 208a** → **208A雷达 | SL-5A雷达 | K/LKK208A雷达**.
        - **Type 226** → **226 Léidá | K/LKK226 Léidá**.
            - Mandarin package: **Type 226** → **226雷达 | K/LKK226雷达**.
        - **JL-7A** → **JL-7A Xìliè Shèjí Miáozhun Léidá**.
            - Mandarin package: **JL-7A** → **JL-7A系列射击瞄准雷达**.
        - **JL-10A** → **JL-10A Xìliè Shèjí Miáozhun Léidá**.
            - Mandarin package: **JL-10A** → **JL-10A系列射击瞄准雷达**.
        - **Type 1473** → **1473H Léidá | KLJ-3 Jīzai Màichōng Duō Pu Lè Huǒ Kòng Léidá | K/LKK73H Jīzai Màichōng Duō Pu Lè Huǒ Kòng Léidá**.
            - Mandarin package: **Type 1473** → **1473H雷达 | KLJ-3机载脉冲多普勒火控雷达 | K/LKK73H机载脉冲多普勒火控雷达**.
        - **KLJ-7** → **1478 Léidá | KLJ-7 Jīzai Màichōng Duō Pu Lè Huǒ Kòng Léidá | K/LKK78 Jīzai Màichōng Duō Pu Lè Huǒ Kòng Léidá**.
            - Mandarin package: **KLJ-7** → **1478雷达 | KLJ-7机载脉冲多普勒火控雷达 | K/LKK78机载脉冲多普勒火控雷达**.
        - **K/LKK92B** → **1492 Léidá | K/LKK92 Léidá**.
            - Mandarin package: **K/LKK92B** → **1492雷达 | K/LKK92雷达**.
        - **Type 1493** → **1493 Léidá | K/LKK93 Léidá**.
            - Mandarin package: **Type 1493** → **1493雷达 | K/LKK93雷达**.
        - **Z-10 FCR** → **YH Háomi Bō Léidá**.
            - Mandarin package: **Z-10 FCR** → **YH毫米波雷达**.
            - Full Mandarin package: **Z-10 FCR** → **浴火毫米波雷达**.
        - **Type 930-4** (RWR) → **930-4 Léidá Gàojing Shèbèi**.
            - Mandarin package: **Type 930-4** (RWR) → **930-4雷达告警设备**.
        - **KJ8602** (RWR) → **BM/KJ8602 Léidá Gàojing Shèbèi**.
            - Mandarin package: **KJ8602** (RWR) → **BM/KJ8602雷达告警设备**.
        - **KJ8602A** (RWR) → **BM/KJ8602A Léidá Gàojing Shèbèi**.
            - Mandarin package: **KJ8602A** (RWR) → **BM/KJ8602A雷达告警设备**.
        - **YH96** (RWR) → **YH96 Jīzai Daodàn Bījìn Hóngwài Gàojing Shèbèi**.
            - Mandarin package: **YH96** (RWR) → **YH96机载导弹逼近红外告警设备**.
            - Full Mandarin package: **YH96** (RWR) → **浴火96机载导弹逼近红外告警设备**.
        - **K/PSZ01** → **K/PZS01**. Long name → **K/PZS01 Xíng Zhòuyè Miáozhǔn Diào Cāng**.
            - Mandarin package: **K/PSZ01** → **K/PZS01**. Long name → **K/PZS01型昼夜瞄准吊舱**.
        - **K/JDC03A** → **K/JDC03A**. Long name → **K/JDC03A Xíng Zhòuyè Miáozhǔn Diào Cāng**.
            - Mandarin package: **K/JDC03A** → **K/JDC03A**. Long name → **K/JDC03A型昼夜瞄准吊舱**.
        - **K/PZS01** (the one on the **JF-17 Block I**) → **ASELPOD**. Long name → **ASELPOD Advanced Targeting Pod**. It was called the K/PZS01 because of a time when all the models were mixed up and this used the K/JDC03A pod but with the name file of the K/PZS01 or something like that.

## 1.15.01 - 19-11-2025

### Vehicles:

- #### Additions:

    - **R400**

- #### Changes:

    - **R400** → **TH 400**. Statcard name → **Henschel Wehrtechnik TH 400**.
    - **Class 3**: Statcard name → **Henschel Wehrtechnik TH 800 / Sandock-Austral | Proto-Type, Class 3 Armored Car "Bismarck"**.
    - **M44 / M55** (folder) (USA & France / Belgium) → **M44 / 55**. The French/Belgian folder's roundel has been corrected.
    - **T-351** → **T-380**. Statcard name → **Sudostroityel'nyj zavod № 189 im. S. Ordžonikidzye | Ryejdovyye tral'ŝiki proyekt 253L | T-380**. I cannot possibly express how unbelievably difficult this was to track down. I have spent the last year trying to find it, and my saving grace was a random image someone posted on a Russian forum thread I used for research when trying to find this. I used the thread to do my research the first time around, but 6 months ago, someone began posting on that thread again after 2 years of inactivity on that thread with a bunch of new images of it, including 2 images of T-380 which appears to match it exactly. I cannot express how much I hate this vehicle. It has cost me a year of my life. If this thing is truly T-380 and I have finally figured it out, then I can die happy.
    - **Sovyetskij Soûz**: Statcard name → **Sudostroityel'nyj zavod № 189 im. S. Ordžonikidzye | Linyéjnyj korábl' proyekt 23, tip Sovyetskij Soûz | Sovyetskij Soûz**.
    - Corrected the long distance names of both **K/JJH7A**s to **K/JJH7A** (previously it was accidentally **H/JJH7A**).
    - **T-80UD (DU1)**: Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova / Kharkìvs'kij zavod transportnogo mašinobuduvannâ ìm. V. O. Mališyeva | Ob'êkt 478DU1 | T-80UD Byeryeza**.
        - Ukrainian package: **T-80UD (DU1)** → **Т-80УД (ДУ1)**. Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova / Kharkìvs'kij zavod transportnogo mašinobuduvannâ ìm. V. O. Mališyeva | Ob'êkt 478DU1 | T-80UD Byeryeza**.
    - **Re. 2005 (9-12087A)** → **Re.2005 (9-12087A)**. This one isn't exactly clear, so for right now I'll keep it without the sapce and when we rework Italian air eventually (at some indeterminate point), we'll figure it out properly.

### Weaponry:

- #### Changes:

    - **70 mm Hydra-70 M247 rocket** → **2.75-inch, HEDP, M247**. Long name → **Rocket Warhead, 2.75-inch, HEDP, M247**.
    - Type tag removed from the **2.75-inch, HEDP, M247** on the **LAV-AD** because that's a short name, not a statcard name.

### Loading screens & profile backgrounds:

- #### Additions:

    - **XF5U** (profile background) (missed this last time)

- #### Changes:

    - **XF5U** (profile background) → **XF5U-1**.

## 1.15.00 - 11-11-2025

### General:

- #### Additions:

    - 2 new packages have been added: the Original Country Names package and the Full Original Country Names package. Because nation names and flags can now be changed, this replaces the system for country names that are not the research nation of "X / Y". Instead, all countries will have a translated name by default. The Original Country Names package turns everything into their original country names, but transliterates non-Latin scripts. The Full Original Country Names package does the same, but uses the original scripts (except for India because the game does not support the Devanagari script smh). In cases where a country has more than 1 official language for its name, the most common language is used (e.g. Flemish for the Netherlands and Zulu for South Africa).
    - This mod's format for weapon modifications has changed, including the addition of names for pylons in the modification description where I can actually find the names. With this, the Japanese Full Ammunition Names package has been removed since it was only for the old modifications format. It'll come back eventually when I redo some Japanese weapons proper, but for now, it would just be an empty file, so it has been axed (it's entry does still exist in `localization.blk` in case you want the modification for just the ASM-1 and ASM-2 back though).
    - I would like to welcome Violet to the mod team!

### Vehicles:

- #### Additions:

    - Update "Spearhead" additions:
        - **XF5U-1**
        - **F-15C Golden Eagle**
        - **AH-56A**
        - **LVT(A)(1) (M24)**
        - **M44/M55** (folder)
        - **M56/M50** (folder)
        - **M247/Chaparral** (folder)
        - **PT-262**
        - **PGM-9**
        - **USS Oregon City**
        - **Tornado IDS SLE**
        - **Raketenautomat/RakJPz** (folder)
        - **SMS Westfalen/Helgoland** (folder)
        - **SMS König**
        - **Yak-1 Litvyak**
        - **Su-30MK2 AMV** (Venezuela)
        - **T-34 (D-5T/S-53)** (folder)
        - **T-34-85 "Taran"**
        - **IT/Shturm** (folder)
        - **BTR-82AT**
        - **Osa/Strela** (folder)
        - **Erevan**
        - **Mosquito B.Mk.XVI**
        - **Hawk 200**
        - **Hawk 200 RDA**
        - **Hawk 200** (folder)
        - **AH Mk2**
        - **Cromwell/Sherman** (folder)
        - **Chieftain Mk 900** (this is not horribly bad for Gaijin, but somehow hurts more than normal)
        - **Stormer/Osa** (folder)
        - **Stormer/Strela** (folder)
        - **HMS Centurion**
        - **AH-64E** (Japan / Indonesia)
        - **Kari**
        - **IJN Nagato**
        - **IJN Musashi**
        - **JH-7**
        - **JH-7A Prototype**
        - **AH-64E** (China / Taiwan)
        - **CM34**
        - **Oplot-M** (China / Pakistan)
        - **MB-326K**
        - **C13/TUA**
        - **RN Italia**
        - **Fokker D.XXIII**
        - **AH-64E** (France / Netherlands)
        - **M44/M55** (folder) (France / Belgium)
        - **Foch/ACRA** (folder)
        - **Jaguar**
        - **Commandant Dominé**
        - **La Brestois**
        - **Clemenceau**
        - **F-16AM MLU** (Sweden / Norway)
        - **M.D.450B (29)**
        - **Bardelas/60mm HVMS**

- #### Changes:

    - Update "Spearhead" changes:
        - **XF5U-1**: Statcard name → **Vought-Sikorsky Aircraft | XF5U-1 "Flying Flapjack"**.
        - **F-15C Golden Eagle** → **F-15C-33-MC (RIP) (PASS)**. Statcard name → **Boeing Defense, Space & Security | F-15C-33-MC Eagle (Radar Improvement Program) (Passive Attack Sensor System)**. This goddamn plane has been a nightmare of unimaginable proportions to research jesus i hope to never see it again...
        - **AH-56A**: Statcard name → **Lockheed Corporation CL-840 | Helicopter, Attack, AH-56A Cheyenne**.
        - **LVT(A)(1) (M24)** → **LVT(A)(1) (M6)**. Statcard name → **Food Machinery Corporation | Landing Vehicle, Tracked (Armored) (Mk. 1) (Gun, 75mm, M6)**.
        - **M44/M55** (folder) → **M44 / M55**.
        - **M56/M50** (folder) → **M56 / M50**.
        - **M247/Chaparral** (folder) → **M247 / 48A2 GMS**.
        - **PT-262** → **USS PT-262**. Statcard name → **Huckins Yacht Corporation | Huckings 78'-class Motor Torpedo Boat | USS PT-262**.
        - **PGM-9** → **USS PGM-9**. Statcard name → **Consolidated Shipbuilding Corporation | PGM-9-class Motor Gunboat | USS PGM-9**.
        - **USS Oregon City** → **USS Oregon City (CA-122)**. Statcard name → **Fore River Shipyard | Oregon City-class Heavy Cruiser | USS Oregon City (CA-122)**.
        - **Tornado IDS SLE** → **IDS-Tornado (SLE)**. Statcard name → **Panavia Aircraft PA-200 | IDS-Tornado (Service Life Enhancement Program)**.
        - **Raketenautomat/RakJPz** (folder) → **SPz 12-3 (Typ 3Z 8DLA) / RakJPz 2**.
        - **SMS Westfalen/Helgoland** (folder) → **SMS Westfalen / Helgoland**.
        - **SMS König**: Statcard name → **Kaiserliche Werft Wilhelmshaven | Schlachtschiff König-Klasse | SMS König (1917)** (construction and refit location are the same).
        - **Yak-1 Litvyak** → **Litvâk's Yak-1**. Statcard name → **Opytno-konstruktorskoye bûro № 115 | Lídiâ Vladímirovna Litvấk's Samolyet Yak-1**.
        - **Su-30MK2 AMV** (Venezuela) → **Su-30MK2**. Statcard name → **AO «Kompaniâ Sukhoj» | Su-30MK2** (the lack of an izd number is intenional, Venezuela does not use them).
        - **T-34 (D-5T/S-53)** (folder) → **T-34-85 (Mar, 1944) / (Sep, 1944)**.
        - **T-34-85 "Taran"** → **T-34-85 (Mar, 1945) (STP-S-53)**. Statcard name → **Zavod № 112 | Ob"yekt 135 | Tank T-34-85 obr. 1945 g. (March, 1945) (Stabilizator STP-S-53 "Taran")**.
        - **IT/Shturm** (folder) → **IT-1 / 9P149M**.
        - **BTR-82AT** → **BTR-82AT (9P163-1)**. Statcard name → **Arzamasskij mašinostroityel'nyj zavod | Bronyetransportyer BTR-82AT (Puskovoye ustrojstvo 9P163-1)**. Gaijin modeled an accurate BTR-82AT, but then made it into a Frankenstein's monster by grafting a 9P163-1 ATGM launcher for 9M133 Kornet missiles from a field modification of the BTR-82A onto the BTR-82AT.
        - **Osa/Strela** (folder) → **9A33BM3 / 35M2**.
        - **Erevan** → **Yeryevan**. Statcard name → **Sudostroityel'nyj zavod № 198 im. A. Marti | Lidyer proyekt 48, tip Kiyev | Yeryevan**.
        - **Mosquito B.Mk.XVI** → **Mosquito B. Mk. XVI**. Statcard name → **de Havilland Aircraft Company DH.98 | Mosquito B. Mk. XVI**.
        - **Hawk 200** → **Hawk 200 (ZH200)**. Statcard name → **British Aerospace Hawk 200 (ZH200)**.
        - **Hawk 200 RDA** → **Hawk 200 (RDA)**. Statcard name → **British Aerospace Hawk 200 (Radar Development Aircraft)**.
        - **Hawk 200** (folder) → **Hawk 200 (ZH200) / (RDA)**.
        - **AH Mk.2 Apache** → **Apache A.H. Mk. 2**. Statcard name → **Boeing Defense, Space & Security | Apache A.H. Mk. 2**.
        - **HMS Centurion** → **HMS Centurion (12)**. Statcard name → **Devonport Royal Dockyard | King George V-class | HMS Centurion (12)**.
        - **Cromwell/Sherman** (folder) → **Cromwell, Mk. V / I / Sherman, Mk. II**.
        - **Chieftain Mk 900** → **Chieftain 900**. Statcard name → **British Leyland Motor Corporation / Royal Ordnance Factories Chieftain 900**.
        - **Stormer/Osa** (folder) → **Stormer / ☸ 9A33BM2**.
        - **Stormer/Strela** (folder) → **☸ 9A33BM2 / 35M**.
        - **AH-64E** (Japan / Indonesia): Statcard name → **Boeing Defense, Space & Security | Helicopter, Attack, AH-64E Guardian Apache (Capability Version 6)**.
        - **Kari** → **Kari (PC-301)**. Statcard name → **Fujinagata Zōsensho | Kari Gata Kusen Tei (K-101A) | Kari (PC-301)**.
            - Japanese package: **Kari** → **かり (PC-301)**. Statcard name → **藤永田造船所 | カリ型駆潜艇 (K-101A) | カリ (PC-301)**.
        - **IJN Nagato** → **Nagato**. Statcard name → **Kure Kaigun Kōshō | Nagato Gata Senkan (A-114) | Nagato (1944)** (refit location is not missing, it was just built and refitted at Kure).
            - Japanese package: **IJN Nagato** → **長門**. Statcard name → **呉海軍工廠 | 長門型戦艦 (A-114) | 長門 (1944)**.
        - **IJN Musashi** → **Musashi**. Statcard name → **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo / Kure Kaigun Kōshō | Yamato Gata Senkan (A-140F6) | Musashi (1943)**.
            - Japanese package: **IJN Musashi** → **武蔵**. Statcard name → **三菱重工業長崎造船所 / 呉海軍工廠 | 大和型戦艦 (A-140F6) | 武蔵 (1943)**.
        - **JH-7** → **H/JJH7**. Statcard name → **Xī'ān Fēijī Gōngyè (Jítuán) | H/JJH7 Xíng Fēijī "Fēi Bào"**. I know it looks weird next to other Chinese planes, I promise the rest are going to be moved over to this system soon with the China rework
        - **JH-7A Prototype** → **K/JJH7A (prototype)**. Statcard name → **Xī'ān Fēijī Gōngyè (Jítuán) | K/JJH7A Xíng Fēijī "Fēi Bào" (prototype)**.
        - **AH-64E** (China / Taiwan) → **AH-64E (v6)**. Statcard name → **Boeing Defense, Space & Security | AH-64E Zhàndòu Zhíshēngjī (Capability Version 6)**.
        - **CM34**: Statcard name → **Timoney Technology + Gōngyè Jìshù Yán Jiù Yuàn | CM34 Lún Xíng Zhàndòu Chē**.
        - **Oplot-M** (China / Pakistan) → **BM Oplot-M**. Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova | Ob'êkt 478DU9-1 | Bojova mašina Oplot-M**. It's quite confusing, but after a lot of checking of the AC unit and a bit of the APU too, it does appear to be the Oplot-M.
            - Ukrainian package: **Oplot-M** (China / Pakistan) → **БМ Оплот-М**. Statcard name → **Харківське конструкторське бюро з машинобудування ім. O. O. Морозова | Об'єкт 478ДУ9-1 | Бойова машина Оплот-М**.
        - **MB-326K**: Statcard name → **Aermacchi MB-326K** (internal designation that the Italian air force then adopted).
        - **C13/TUA** → **C 13 (TUA)**. Statcard name → **OTO Melara C 13 con sistema d'arma TUA**. This thing is so complictaed and information is so scant.
        - **RN Italia** → **Italia**. Statcard name → **Cantiere navale di Sestri Ponente / Arsenale militare marittimo della Spezia | Corazzata Classe Littorio | Italia**.
        - **Fokker D.XXIII** → **D.XXIII**. Statcard name → **N.V. Koninklijke Nederlandse Vliegtuigenfabriek Fokker | D.XXIII**.
        - **Stormer/Strela** (folder) → **☸ 9A33BM2 / 35M**.
        - **AH-64E** (France / Netherlands) → **AH-64E (v6)**. Statcard name → **Boeing Defense, Space & Security | Helicopter, Attack, AH-64E Guardian Apache (Capability Version 6)**.
        - **M44/M55** (folder) (France / Belgium) → **M44 / M55**.
        - **Foch/ACRA** (folder) → **AMX 50 Foch / 10M**.
        - **Commandant Dominé** → **Commandant Dominé (F 742)**. Statcard name → **Ateliers et Chantiers Dubigeon / La Pallice | Aviso dragueur de mines de la classe Élan | Commandant Dominé (F 742) (1948)**.
        - **Le Brestois** → **Le Brestois (F 762)**. Statcard name → **Arsenal de Lorient | Escorteur rapide de type E 50 | Le Brestois (F 762)**.
        - **Clemenceau**: Statcard name → **Arsenal de Brest | Cuirassé de la Classe Richelieu | Clemenceau**.
        - **F-16AM MLU** (Israel) → **F-16AM-20-CF**. Statcard name → **General Dynamics Corporation | F-16AM-20-CF Fighting Falcon**.
        - **M.D.450B (29)** (Israel) → **'Organ (Mis 29)**. Statcard name → **Avions Marcel Dassault | M.D.450B 'Organ (Mis 29, Ṭayeset 113 "Ṭayeset Haṣar'ah")**.
        - **Bardelas/60mm HVMS** → **Bardelas (HVMS 60)**. Statcard name → **Israel Military Industries | Bardelas (60 mm Hyper-Velocity Medium Support Weapon)**.
    - **Roma**: Statcard name → **Cantieri riuniti dell'Adriatico | Corazzata Classe Littorio | Roma** (refit year removed; the 1943 refit isn't real).
    - **Ouragan** (Israel) → **'Organ**. Statcard name → **Avions Marcel Dassault | M.D.450B 'Organ**.
    - **JH7A** → **K/JJH7A**. Statcard name → **Xī'ān Fēijī Gōngyè (Jítuán) | K/JJH7A Xíng Fēijī "Fēi Bào"**. Just changed to be standardized with the new H/JJH7 and K/JJH7A; other Chinese aircaft will be moved over to this later.
    - **AH-64D** (France / Netherlands): Statcard name → **Boeing Rotorcraft Systems | Helicopter, Attack, AH-64D Longbow Apache** (I somehow forgot to add the manufacturer when it was added).
    - **Re. 2005 (9-12 010 A)** → **Re. 2005 (9-12087A)**.
    - **M48A2 GMS** → **M48A2 GMSIA**. Statcard name → **Ford Aerospace & Communications Corporation | Guided Missile System, Intercept-Aerial, Carrier-Mounted, M48A2**.
    - **M247 / 48A2 GMS** (folder) → **M247 / 48A2 GMSIA**.
    - **M48A2 GMS** (Israel) → **Draḳon**. Statcard name → **Ford Aerospace & Communications Corporation | Draḳon**.
    - **87RCV**: Statcard name → **Komatsu Seisaku KS130W | 87 Shiki Teisatsu Keikaisha "Burakkuai"**.
        - Japanese package: **87RCV**: Statcard name → **小松製作 KS130W | 87式偵察警戒車「ブラックアイ」**.
    - **CTWV (RCV)** → **25RCV**. Statcard name → **Mitsubishi Jū Kōgyō | 25 Shiki Teisatsu Keikaisha**.
        - Japanese package: **CTWV (RCV)** → **25RCV**. Statcard name → **三菱重工業 | 25式偵察警戒車**.
    - Corrected the long distance name of the **F/A18 C** and **F/A18 C (Upgrade 25)** to **F/A18**.
    - **T-44 №1** → **T-44 (№ 1)**.
    - **C-13 (90/38)** → **C 13 (T 90 CKL)**. Statcard name → **OTO Melara C 13 con torretta T 90 CKL equipaggiata con cannone Cockerill Mk. 3 da 90/38**.

### Weaponry:

- #### Additions:

    - Update "Spearhead" additions:
        - **M134 Minigun**
        - **HOSBO**
        - **FAB-100sv**
        - **3OF82**
        - **122 mm 3VDTs3** (it's the orange smoke shell in artillery strikes)
        - **BDSh**
        - **Kh-59M**
        - **Kh-59ME**
        - **9M133 ATGM**
        - **MBDA Sea Eagle**
        - **Drop tank (130 gal.)**
        - **410 mm/45 Type 3** (unused)
        - **Type 94 HE**
        - **410 mm Type 91 APC**
        - **7.62 mm T74 machine gun**
        - **7.62 mm T74V machine gun**
        - **YJ-81(k)**
        - **BA-11A**
        - **Drop tank (330 gal.)**
        - **7.62 mm FN MAG 58 machine gun**
        - **40 mm CTC cannon**
        - **100 mm/45 model 1933**
        - **380 mm/45 model 1935** (unused)
        - **OFLT**
        - **OET**
        - **OET CHR**
        - **PPM CHR**
        - **KE-AB** (unused)
        - **GPR-PD-T** (unused)
        - **GPR-AB-T** (unused)
        - **APFSDS-T** (unused)
        - **100 mm OEA Mle 1945 HE-TF**
        - **MMP**
        - **Akeron MP ATGM** (launcher)
        - **IMI 60mm HVMS**
        - **AHEAD** (shell type)
        - **APDS Sabot** (shell type)
        - **APFSDS Sabot** (shell type)
        - **TV+IOG+GNSS** (guidance type)
        - **XP3264** (explosive type)
        - **Missiles shown** (some random text)

- #### Changes:

    - Update "Spearhead" changes:
        - **M134 Minigun** → **M134**. Long name → **Machine Gun, 7.62mm, M134**.
        - **HOSBO**: Long name → **Hochleistungssprengbombe**.
        - **FAB-100sv**: Long name → **FAB-100sv**.
        - **3OF82** → **3VOF128**.
            - Full Ammunition Names package: **3OF82** → **3VOF128 (3OF82)**.
        - **122 mm 3VDTs3** → **3VDCz3**.
            - Full Ammunition Names package: **122 mm 3VDTs3** → **3VDCz3 (3DCz3)**.
        - **BDSh** → **BDŠ-5**. Long name → **Bol'šaâ dymovaâ šaška BDŠ-5**.
        - **Kh-59M**: Long name → **izd. D-9M | Upravlâyemaâ rakyeta Kh-59M "Ovod-M"**.
        - **Kh-59ME** → **Kh-59MÈ**. Long name → **izd. D-9MÈ | Upravlâyemaâ rakyeta Kh-59MÈ "Ovod-MÈ"**.
        - **9M133 ATGM** → **Puskovoye ustrojstvo 9P163-1**.
        - **MBDA Sea Eagle** → **Sea Eagle**. Long name → **Sea Eagle**.
        - **Drop tank (130 gal.)** → **Drop tank (591 L)**.
        - **410 mm/45 Type 3** → **45 Kōkei 3 Nen Shiki 41 Sanchi Hō**. Long name → **45 Kōkei 3 Nen Shiki 41 Sanchi Hō**.
            - Japanese package: **410 mm/45 Type 3** → **四五口径三年式四一糎砲**. Long name → **四五口径三年式四一糎砲**.
        - **Type 94 HE** → **3.7 Sanchi 94 Shiki Tsūjō Dan**.
            - Japanese package: **Type 94 HE** → **三糎七九四式通常弾**.
        - **410 mm Type 91 APC** → **41 Sanchi 91 Shiki Tekkō Dan**.
            - Japanese package: **410 mm Type 91 APC** → **四一糎九一式徹甲弾**.
        - **7.62 mm T74 machine gun** → **T74 7.62 Gōnglí Jīqiāng**.
        - **7.62 mm T74V machine gun** → **T74V 7.62 Gōnglí Tóngzhóu Jīqiāng**.
        - **YJ-81(k)** → **H/AKJ08**. Long name → **YJ81 | H/AKJ08 Kōng Jiàn Daodàn**.
        - **BA-11A** → **BA-11**. Long name → **Blue Arrow 11 Air-to-Surface Missile**.
        - **Drop tank (330 gal.)** → **Drop tank (330 L)** (this is not an incorrect conversion, Gaijin just wrote gallons even though the tank is actually 330 L).
        - **7.62 mm FN MAG 58 machine gun** → **FN MAG 58**.
        - **40 mm CTC cannon** → **40 mm Cased Telescoped Cannon**.
        - **100 mm/45 model 1933** → **Canon de 100 mm/45 mle. 1933**. Long name **Canon de 100 mm/45 modèle 1933**.
        - **380 mm/45 model 1935** → **Canon de 380 mm/45 mle. 1935**. Long name **Canon de 380 mm/45 modèle 1935**.
        - **OFLT**:
            - Full Ammunition Names package: **OFLT** → **Obus Flèche Traceur**.
        - **OET**:
            - Full Ammunition Names package: **OET** → **Obus Explosif Traceur**.
        - **OET CHR**:
            - Full Ammunition Names package: **OET CHR** → **Obus Explosif Traceur Chronométrique**.
        - **PPM CHR**:
            - Full Ammunition Names package: **PPM CHR** → **Projectile Perforant Multiple Chronométrique**.
        - **100 mm OEA Mle 1945 HE-TF** → **100 mm OEA mle. 1945**.
            - Full Ammunition Names package: **100 mm OEA Mle 1945 HE-TF** → **100 mm Obus Explosif en Acier modèle 1945**.
        - **MMP** → **AKERON MP**.
        - **Akeron MP ATGM** (launcher) → **AKERON MP**.
        - **IMI 60mm HVMS** → **60 mm Hyper-Velocity Medium Support Weapon System**.
        - **TV+IOG+GNSS** (guidance type) → **TV + IOG + GNSS**.
    - **Kh-39**: Long name → **9-A-7755 | izd. 305 | Lyegkaâ mnogoczyelyevaâ upravlâyemaâ rakyeta Kh-39**. Type tag has been corrected to AGM-IR/GNSS.
    - **37 mm OEA Mle. 1935** → **37 mm OEA mle. 1935**.
    - **100 mm OEA Mle. 1928** → **100 mm OEA mle. 1928**.
    - **152 mm OEA Mle. 1936** → **152 mm OEA mle. 1936**.
    - **203 mm OPf(K) RC Mle. 1936** → **203 mm OPf(K) RC mle. 1936**.
    - **380 mm OEA Mle. 1949** → **380 mm OEA mle. 1949**. 
    - **380 mm OPf(K) RC Mle. 1936** → **380 mm OPf(K) RC mle. 1936**. 
    - **380 mm OPf(K) RC Mle. 1943** → **380 mm OPf(K) RC mle. 1943**. 
    - **410 mm/45 Type 3** (the one that already exists, not the new one) → **45 Kōkei 3 Nen Shiki 41 Sanchi Hō**. Long name → **45 Kōkei 3 Nen Shiki 41 Sanchi Hō**.
            - Japanese package: **410 mm/45 Type 3** → **四五口径三年式四一糎砲**. Long name → **四五口径三年式四一糎砲**.
    - **60 Kōkei 3 Nen Shiki 15 Sanchimētoru Han Hō** → **60 Kōkei 3 Nen Shiki 15 Sanchi Han Hō**. "Senchimētoru" is most accurate to the Kanji, but the Japanese Navy and Army had a toddler-level rivaly between them that went so deep that it extended to what dialect was used. So basically, "Sanchimētoru" comes from the dialect the navy used, but both the army and navy officially used the shortened forms of the words so you get "senchi" and "sanchi" respectively. The same applies to "Mirimētoru."
    - **45 Kōkei 94 Shiki 40 Sanchimētoru Hō** → **45 Kōkei 94 Shiki 40 Sanchi Hō**.
    - **98 Shiki 20 Mirimētoru Kōsha Kikanhō** → **98 Shiki 20 Miri Kōsha Kikanhō**.
    - **5 Shiki 30 Mirimētoru Kotei Kijū** → **5 Shiki 30 Miri Kotei Kijū**.
    - **94 Shiki 37 Mirimētoru Sensha Hō** → **94 Shiki 37 Miri Sensha Hō**.
    - **1 Shiki 47 Mirimētoru Sensha Hō** → **1 Shiki 47 Miri Sensha Hō**.
    - **Shisei 5 Shiki 7 Senchimētoru Han Sensha Hō (Naga) I Gata** → **Shisei 5 Shiki 7 Senchi Han Sensha Hō (Naga) I Gata**.
    - **Shisei 5 Shiki 7 Senchimētoru Han Sensha Hō (Naga) II Gata** → **Shisei 5 Shiki 7 Senchi Han Sensha Hō (Naga) II Gata**.
    - Added the missing type tags in the Japanese package for the following weapons:
        - **AAM-3**
        - **AAM-4**
        - **ASM-1**
        - **ASM-2**.

### Modifications:

- #### Additions:

    - Update "Spearhead" additions:
        - **GBU-31/62 JDAM**
        - **Kh-29TE/59M**
        - **Slat armour** (for the **EBRC Jaguar**)
        - **Additional Ballistic Protection Package** (for the **BTR-82AT (9P163-1)**)
        - **39A-940-31/32 gun pod**
        - **Weapon modifications** (some random weapon text idk)

- #### Changes:

    - Update "Spearhead" changes:
        - **GBU-31/62 JDAM** → **GBU-31(V)1/B / 62(V)1/B**.
        - **Kh-29TE/59M** → **Kh-29TÈ / 59M**.
        - **Slat armour** (for the **EBRC Jaguar**) → **Slat Armor**.
        - **Additional Ballistic Protection Package** (for the **BTR-82AT (9P163-1)**) → **Slat Armor**.
        - **39A-940-31/32 gun pod** → **39A940-31/32**.
    - Existing weapons that have recieved the new modification format:
        - **Kh-39**
        - **ASM-1**
        - **ASM-2**
        - **CM502KG** (unknown pylon name)
        - **rb 74**
        - **rb 74 (REMO)**

### Sensors:

- #### Additions:

    - Update "Spearhead" additions:
        - **AN/APG-66H**
        - **AN/APG-66(V)2**
        - **AN/APG-66(V)3**
        - **L-150-14**
        - **Antares**
    - **Targeting pod** → **Bullpup Control Pod**. The guidance pod for using Bullpup AGMs on the FJ-4B (VMF-232). It doesn't appear to have any sort of JETDS `AN/Axx` designation, unfortunately.

- #### Changes:

    - Update "Spearhead" changes:
        - **L-150-14** → **Sistyema pryedupryeždyeniâ ob oblučyenii L-150-14 Pastyel'**.
        - **Antares** → **ANTARES**.
    - **L-150 Pastyel'** → **Sistyema pryedupryeždyeniâ ob oblučyenii L-150 Pastyel'**.
    - **L-150-28M** → **Sistyema pryedupryeždyeniâ ob oblučyenii L-150-28M Pastyel'** (it's unused but it does exist so I am fixing it).
    - **L-150-30SM** → **Sistyema pryedupryeždyeniâ ob oblučyenii L-150-30SM Pastyel'** (it's unused but it does exist so I am fixing it).
    - The RWR type tag has been removed because it was entirely pointless as every RWR is preceded by "RWR:" anyway ("RWR: [RWR NAME] RWR" is pointless repetition).

### Engines:

- #### Additions:

    - Update "Spearhead" additions:
        - **Isotta Fraschini** (manufacturer)
        - **ID38SS**
        - **740.13-300**
        - **Condor 900E**
        - **Merlin-77**
        - **Adour Mk.871**
        - **Viper Mk.540**
        - **Viper Mk 632-43**
        - **Sagitta I-SR**
        - **T64-GE-716**
        - **R2000-7**

- #### Changes:

    - Update "Spearhead" changes:
        - **ID38SS** → **ID 38 SS**.
        - **740.13-300** → **KAMAZ 740.13-300**.
        - **Merlin-77** → **Rolls-Royce R.M. 11S | Merlin Mk. 77**.
        - **Adour Mk.871** → **Adour Mk. 871**.
        - **Viper Mk.540** → **Viper Mk. 540**.
        - **Viper Mk 632-43** → **Viper Mk. 632-43**.
        - **T64-GE-716** → **T64-GE-716(ST)**.
        - **R000-7** → **R-2000-7**.
    - **Viper Mk 633-41** → **Viper Mk. 633-41**.
    - **Viper Mk 633-43** → **Viper Mk. 633-43**.
    - **Viper Mk 633-47** → **Viper Mk. 633-47**.
    - **KamAZ** (manufacturer) → **PAO «KAMAZ»**.
    - **Walter** (manufacturer) → **Walter Aircraft Engines**.
    - **V-84АМС** → **V-84AMS** (I somehow left the AMS part in Russian as АМС even though I did have the V part in English).

### Nations:

- #### Changes:

    - **Iran**:
        - Farsi package: **جمهوری اسلامی ایران** → **ایران** (because names have be shortened now due to the new country renaming feature).
    - **Kingdom Thailand**:
        - Thai package: **ราชอาณาจักรไทย** → **ประเทศไทย** (because names have be shortened now due to the new country renaming feature).

### Loading screens:

- #### Additions:

    - Update "Spearhead" additions:
        - **XF5U-1**
        - **AH-56A**
        - **Hawk 200**
        - **EBRC Jaguar**

- #### Changes:

    - Update "Spearhead" changes:
        - **Hawk 200** → **Hawk 200 (ZH200)**.
    - **T-44 №1** (profile header) → **T-44 (№ 1)**.


## 1.14.02 - 23-10-2025

- #### Additions:

    - Added 3 new loading tips (thanks to @scorpiodude on the Swedish Tech Tree Fan Discord server for writing the Hungarian ones):
        - General: 1
        - Air: 0
        - Ground: 2
        - Naval: 0

### General:

- #### Changes:

    - The mod's transliteration system for Korean (this affects literally only the KGGB) has changed from the 2000 Revised Romanization of Korean (the official romanization system of South Korea) to the 2012 revision of the 1997 Romanization of Korean (the official romanization of North Korea). This was done to keep the Korean transliterations inline with the rest of this mod's transliterations that use diacritics.
    - Corrected the loading tip on the Maus to be historically accurate (thanks to @kermiiiie on the Swedish Tech Tree Fan Discord server for informing me of this).

### Vehicles:

- #### Additions:

    - **RN Luigi Cadorna**
    - **Re.2005 (VDM)**
    - **M1A1 HC** (Senrai Maidens)
    - **Leopard 2A4M** (Senrai Maidens)
    - **T-80U-E1** (Senrai Maidens)
    - **FV/M109** (folder)
    - **Vickers/Olifant** (folder)
    - **Vickers/Rooikat** (folder)
    - **VFM/MTTD** (folder)

- #### Changes:

    - **RN Luigi Cadorna** → **Luigi Cadorna**. Statcard name → **Cantieri riuniti dell'Adriatico | Incrociatore Leggero Classe Condottieri Tipo Luigi Cadorna | Luigi Cadorna (1944)**. I absolutely cannot find the refit location. It's in one of the allied ports it was sent to after the armisitce and the torpedo tubes were removed in April, 1944. But I cannot find where. Please let me know if you do know.
    - **Re.2005 (VDM)** → **Re. 2005 (9-12 010 A)**. Statcard name → **Officine Meccaniche Italiane | Re. 2005 Sagittario (MM.495) (Luftschrauben-Gerätnummer 9-12 010 A)**. VDM is the company that made the propellors, but they made about 90% of the Luftwaffe's propellors and they made a huge amount of different models. The specific model fitted to the 2nd prototype Re. 2005 with serial MM.495 is the 9-12 010 A.
    - **Leopard 2 A4M CAN** (Senrai Maidens) → **Leopard 2A4M CAN**. Statcard name → **KNDS Deutschland | Leopard 2A4M CAN «Elsa»** .
    - **Leopard 2 A4M CAN** → **Leopard 2A4M CAN**. Statcard name → **KNDS Deutschland | Leopard 2A4M CAN** .
    - **M1A1 HC** (Senrai Maidens) → **M1A1HC**. Statcard name → **General Dynamics Land Systems | Tank, Combat, Full Tracked, 120mm Gun, M1A1HC «Kate»**.
    - **M1A1HC**: Statcard name → **General Dynamics Land Systems | Tank, Combat, Full Tracked, 120mm Gun, M1A1HC** (the missing comma after "Gun" was corrected).
    - **M1A1HC "Click-Bait"** → **M1A1HC «Click-Bait»**.
    - **T-80U-E1** (Senrai Maidens) → **T-80U-Ye1**. Statcard name → **Kirovskij zavod / Omskij zavod transportnogo mašinostroyeniâ | Ob""yekt 219AS-1 | Tank T-80U-Ye1 «Maria»**.
    - **T-80UYe-1** → **T-80U-Ye1**. Statcard name → **Kirovskij zavod / Omskij zavod transportnogo mašinostroyeniâ | Ob""yekt 219AS-1 | Tank T-80U-Ye1**.
    - **FV/M109** (folder) → **Centaur / M109A1**.
    - **Vickers/Olifant** (folder) → **Vickers Mk. 3 / Olifant Mk1A**.
    - **Vickers/Rooikat** (folder) → **Vickers Mk. 11 / Rooikat Mk1D**.
    - **VFM/MTTD** (folder) → **VFM5 / MTTD**.
    - **T-80U (Drozd)**: Statcard name → **Kirovskij zavod | Ob"yekt 219AS | Tank T-80U obr. 1995 g. (Drozd)**.
    - **M55** (USA & France / Belgium): Statcard name → **Pacific Car and Foundry Company | G-261 | Howitzer, Heavy, Self-Propelled, Full Tracked: 8-Inch, M55**.
    - **Bismarck**: Statcard name → **Blohm & Voss / Seebahnhof Pier | Schlachtschiff Bismarck-Klasse | Bismarck (1941)**.
    - **B.JT.1**:
        - Thai package: Statcard name → **LTV Corporation | เครื่องบินโจมตีแบบที่ ๑ก** (corrected the misspelling of "corporation" as "corperation").
    - **B.Kh.18Kh (1988)**:
        - Thai package: Statcard name → **Northrop Corporation F-5-21 | เครื่องบินขับไล่แบบที่ ๑๘ข (1988)** (corrected the misspelling of "corporation" as "corperation").
    - **USS Cowell (DD-547)**: Statcard name → **Bethlehem Shipbuilding San Pedro | Fletcher-class Destroyer | USS Cowell (DD-547)**.
    - **Kronštadt**: Statcard name → **Zavod № 194 im. Marti | Tâžyelyye kryejsyer proyekt 69, tip Kronštadt | Kronštadt**.
    - **Syevastopol'**: Statcard name → **Sudostroityel'nyj zavod № 200 imyeni 61 kommunara | Tâžyelyye kryejsyer proyekt 69I, tip Kronštadt | Syevastopol'**.
    - **Sovyetskij Soûz**: Statcard name → **Zavod № 189 imyeni Ordžonikidzye | Linyéjnyj korábl' proyekt 23, tip Sovyetskij Soûz | Sovyetskij Soûz**.
    - **MPK-33**: Statcard name → **Zyelyenodol'skij sudostroityel'nyj zavod № 340 im. A. M. Gor'kogo | Malyj protivolodočnyj korabl' proyekt 1124 "Al'batros" | MPK-33**.
    - **141 (1 Hào)**: Statcard name → **Zhuāngjiabīng Mou Yánjiū Suo | 141 Chāo Qīngxíng Fan Tankè Zhàn Chē (Yàngchē 1 Hào)**. I somehow forgot to add the manufacturer I had written down and ready to go in the spreadsheet for 4 updates in a row! Well, here it is now.

### Weaponry:

- #### Additions:

    - **30 mm Bushmaster 2 Mk.44 Mod.1 cannon** (I noticed it was added at the last minute; don't have time to research and rename it)

- #### Changes:

    - **1975 Shì 105 Háomi Wú Hòuzuòlì Pào** → **L/PW1975 Shì 105 Háomi Wú Hòuzuòlì Pào**.
    - **1977 Shì 12.7 Háomi Gāoshè Jīqiāng** → **1977 Nián Shì 12.7 Háomi Gāoshè Jīqiāng**.
    - **85 mm Type 56 cannon** → **52-PT-365 | ZiS-S-53 obr. 1944 g.**. Gaijin calls it the Type 56 which is a Chinese copy of the D-44, but it's not. It's identical to the ZiS-S-53 obr. 1944 g. but named differently because Gaijin is Gaijin.
    - **L/FB10** → **FB10**.
    - **L/FB10A** → **FB10A**.
    - **L/FB10 Dì Duì Kōng Daodàn Fāshè Chē** → **FB10 Dì Duì Kōng Daodàn Fāshè Chē** (when L/ is and isn't used is a giant nightmare).
    - **Hanguk-hyeong GPS Yudo-poktan** → **Han'guk-hyŏng GPS Yudo-Poktan** (new transliteration system for Korean).

### Engines:

- #### Changes:

    - **MTR390-2c** → **MTR390-2C**.

### Sensors:

- #### Changes:

    - **Drozd** → **Komplyeks aktivnoj zaŝity 1030M-01 | Drozd**.
    - **KAZ Aryena-M** → **Komplyeks aktivnoj zaŝity Aryena-M**.

### Loading screens:

- #### Additions:

    - **EFV** (profile background) (forgot to add this in Semper Fidelis)
    - **RE 2005 (VDM)** (why tf would gaijoobles spell this differently than the way they spell the actual vehicle??)

- #### Changes:

    - **EFV** → **EFV-P1 (SDD-2) (M82)**.
    - **RE 2005 (VDM)** → **Re. 2005 (9-12 010 A)**.

## 1.14.01 - 04-10-2025

### Vehicles:

- #### Additions:

    - "Semper Fidelis" event additions:
        - **EFV**
    - **SU/Object** folder (jesus christ that name)

- #### Changes:

    - "Semper Fidelis" event changes:
        - **EFV** → **EFV-P1 (SDD-2) (M82)**. Statcard name → **General Dynamics Land Systems Expeditionary Fighting Vehicle Personnel Variant 1 (System Development and Demonstration 2) (Grenade, Launcher, Smoke: Simulant Screening, M82)**. It's a mutant. It's an SDD-2, but with a weird cant angle at the front sideskirt notch that doesn't exist on any EFV variant and the smoke grenades from the SDD-1 turret instead of an extendable camera observation tower, though the rest of the turret is an SDD-2 turret. I have reported this already, this name might become just **EFV-P1 (SDD-2)** if Gaijoobles fixes it.
    - **SU/Object** folder → **SU-122-54 / Ob. 268**.
    - **T-55A / AD-1** folder → **T-55A / 62**. Folders have been shuffled around so the vehicles changed.
    - **T-62 / 62M-1** folder → **T-55AD-1 / 62M-1**. Folders have been shuffled around so the vehicles changed.
    - **Sky Sabre (iLauncher) / (Giraffe AMB)** folder → **Sky Sabre (Giraffe AMB) / (iLauncher)** to reflect the order of the vehicles.
    - **F-5E** (Germany / Switzerland) → **F5 E (1999)**.
    - **F/A-18C** (Germany / Switzerland) → **F/A18 C**.
    - **F/A-18C (Upgrade 25)** (Germany / Switzerland) → **F/A18 C (Upgrade 25)**.
    - **Tiger B (früh)** → **Tiger B (Fgst.Nr. 15)**. Statcard name → **Henschel & Sohn | Panzerkampfwagen Tiger Ausf. B (Sd.Kfz. 182) (Fahrgestell Nummer 280015)**.
    - **Tiger B (Serie)** → **Tiger B (Serien-Turm)**. Statcard name → **Henschel & Sohn | Panzerkampfwagen Tiger Ausf. B mit Serien-Turm (Sd.Kfz. 182)**.
    - **Tiger B (Sla.16)** → **Tiger B (Sla. 16)**. Statcard name → **Henschel & Sohn | Panzerkampfwagen Tiger Ausf. B mit SGP Sla. 16 (Sd.Kfz. 182)**.
    - **Tiger B (10,5cm)** → **Tiger B (10,5cm Kw.K.)**. Statcard name → **Henschel & Sohn | Panzerkampfwagen Tiger Ausf. B mit 10,5cm Kw.K. L/68 (Sd.Kfz. 182)**.
    - **BgPz 57** → **Begleit-Pz 57 mm**. Statcard name → **Thyssen Henschel + Bofors Begleitpanzer 57 mm**.
    - **Mi-35P**: Statcard name → **AO «Moskovskij vyertolëtnyj zavod im. M. L. Milâ» / Kholding «Vyertolëty Rossii» + Rostovskij vyertolëtnyj proizvodstvyennyj komplyeks akczionyernoye obŝyestvo «Rostvyertol» im. B. N. Slûsarâ Mi-35P Transportno-boyevoj Vyertolyet ""Fyeniks"** (the accidental Russian quote characters around "Fyeniks" have been replaced with English quote characters, thx Odican for making me realize).
    - **Eurofighter (T2 B10)** → **Eurofighter (P3Ea)**. Statcard name → **Eurofighter Jagdflugzeug EF2000 Typhoon (Tranche 2 Block 10) | Eurofighter (Phase 3 Enhancement A)**.
    - **Typhoon F.G.R. Mk. 4** → **Typhoon F.G.R. Mk. 4 (Centurion)**. Statcard name → **Eurofighter Jagdflugzeug EF2000 Typhoon (Tranche 3A) | Typhoon F.G.R. Mk. 4 (Project Centurion Phase 2)**.
    - **F-2000A** → **F-2000A (P3Ea)**. Statcard name → **Eurofighter Jagdflugzeug EF2000 Typhoon (Tranche 2 Block 15) | F-2000A (Phase 3 Enhancement A)**.
    - **Th.Bao 32**: Statcard name → **Cadillac Gage Stingray | Rth Thạng Bao Stingray | Rth Thạng Bao 32**.
        - Thai package: Statcard name → **Cadillac Gage Stingray | รถถังเบา Stingray | รถถังเบา 32**.
    - **Th.Hlạk 57**: Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova | Rth Thạng Hlạk Oplot | Rth Thạng Hlạk 57**.
        - Thai package: Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova | รถถังหลัก Oplot | รถถังหลัก 57**.
        - Ukrainian package: Statcard name → **Харківське конструкторське бюро з машинобудування ім. O. O. Морозова | Rth Thạng Hlạk Oplot | Rth Thạng Hlạk 57**.
        - Thai + Ukrainian package: Statcard name → **Харківське конструкторське бюро з машинобудування ім. O. O. Морозова | รถถังหลัก Oplot | รถถังหลัก 57**.

### Weaponry:

- #### Changes:

    - **Grenade, Launcher, Smoke, M82** → **Grenade, Launcher, Smoke: Simulant Screening, M82**.

## 1.14.00 — 25-09-2025

I would like to greatly thank [atta26hu](https://forum.warthunder.com/u/atta26hu) for helping with the Hungarian ground tree rework. Without their help, this rework would not have been possible and the sourcing work they did for it was instrumental to it coming out as good as it did.

### General:

- #### Changes:

    - The Japanese package has been moved over to using Japanese numerals where they were used in real life to match the Chinese package currently in development. Writing every change would be a 400 line changelog so this is the 1 line covering it. Any additional listed changes for Japanese stuff are changes made for reasons that are not Japanese numerals. Modern Kanji have also been replaced with the old imperial Kanji where it is historically accurate, especially replacing the character 駆 with 驅 (this is being listed here because it would be another giant changelog) (this is mostly a naval thing that happpened when I was burying through documents for the **Dai 18 Gō** and everything spiraled out of control extremely fast and now I'm stuck here, please help me ahhhhhhhhh)
    - There is a Ukrainian package now that is literally just the Oplot because that thing is the bane of my existence. I expect it to be expanded in the future as more Ukrainian things come to the game over time, but right now, this is just for the Oplot.

### Vehicles:

- #### Additions:

    - Update "Tusk Force" additions (holy shit thats a bad update name):
        - **B-66B**
        - **F-111F** (nuke) (USA, Japan, & Israel)
        - **Bf 109 T-2**
        - **Tornado IDS ASSTA1** (nuke) (Germany, Sweden, France, Italy, UK)
        - **KOR-2**
        - **Su-24M** (nuke) (USSR & China)
        - **Mosquito NF.Mk.II**
        - **Mosquito TR.Mk.33**
        - **F/A-18A** (UK / Australia)
        - **AF/A-18A Late** (UK / Australia) (fucking hell that name)
        - **CF-188A** (UK / Canada)
        - **F-5TH TCU** (Japan / Thailand)
        - **Qing-6**
        - **Mosquito F.Mk.II** (Sweden / Norway)
        - **Mosquito FB Mk VI** (Sweden / Norway)
        - **Mosquito FB Mk VI ASH** (Sweden / Norway)
        - **AH-64E**
        - **Mi-35P**
        - **Mi-35** (Japan / Indonesia)
        - **M55**
        - **T58**
        - **Stingray**
        - **M55** (Germany)
        - **9K317M "BUK-M3" (TELAR)**
        - **9K317M "BUK-M3" (TADS)**
        - **Ram I**
        - **Sky Sabre (TEL)**
        - **Sky Sabre (TADS)**
        - **M163** (Japan / Thailand)
        - **M60A3 TTS** (Japan / Thailand)
        - **Stingray** (Japan / Thailand)
        - **BM Oplot-T** (Japan / Thailand)
        - **M55** (China / Taiwan)
        - **VT4**
        - **M55** (Italy)
        - **FSAF SAMP/T (TEL)** (Italy)
        - **FSAF SAMP/T (TADS)** (Italy)
        - **M55** (France / Belgium)
        - **FSAF SAMP/T (Mamba) (TEL)** (France)
        - **FSAF SAMP/T (Mamba) (TADS)** (France)
        - **CV 90105 TML**
        - **USS Charles F. Adams**
        - **USS Maryland**
        - **Z51**
        - **MPK-33**
        - **HMS Saumarez**
        - **HMS Nelson**
        - **IJN Tsugaru**
        - **IJN Hiei**
        - **Baleno MC-492**
        - **L'Intrépide**
        - **Aisne**
        - **Gloire**
    - "Black Hussar" event additions:
        - **Mackensen**

- #### Changes:

    - Update "Tusk Force" changes:
        - **B-66B** → **B-66B-DL**. Statcard name → **Douglas Aircraft Company D-1327A | B-66B-DL Destroyer**.
        - **F-111F** (nuke) (USA, Japan, & Israel): Statcard name → **General Dynamics Corporation + Grumman Aerospace Corporation | F-111F "Aardvark"**.
        - **Bf 109 T-2**: Statcard name → **Messerschmitt | Bf 109 T-2**.
        - **IDS-Tornado (ASSTA 1)** (nuke) (Germany, Sweden, France, Italy, UK): Statcard name → **Panavia Aircraft PA-200 | IDS-Tornado (Avionics System Software Tornado in ADA 1)**.
        - **KOR-2** → **Bye-4**. Statcard name → **Czyentral'noye konstruktorskoye bûro morskogo samolëtostroyeniâ | Samolyet Bye-4**.
        - **Su-24M** (USSR nuke & China nuke) → **Su-24M2**. Statcard name → **AO «Kompaniâ Sukhoj» | izd. T-6M2 | Samolyet Su-24M2**.
        - **Mosquito NF.Mk.II** → **Mosquito N.F. Mk. II**. Statcard name → **de Havilland Aircraft Company DH.98 | Mosquito N.F. Mk. II**.
        - **Mosquito TR.Mk.33** → **Mosquito T.R. Mk. 33**. Statcard name → **de Havilland Aircraft Company DH.98 | Mosquito T.R. Mk. 33**.
        - **F/A-18A** (UK / Australia): Statcard name → **McDonnell Douglas Corporation Model 267 / Government Aircraft Factories | F/A-18A Hornet**.
        - **AF/A-18A Late** (UK / Australia) → **F/A-18A (HUG 2.4)**. Statcard name → **McDonnell Douglas Corporation Model 267 / Government Aircraft Factories | F/A-18A Hornet (Hornet Upgrade Program Phase 2.4)**.
        - **CF-188A** (UK / Canada): Statcard name → **McDonnell Douglas Corporation Model 267 | CF-188A Hornet**.
        - **F-5TH TCU** (Japan / Thailand) → **B.Kh.18Kh (2014)**. Statcard name → **Northrop Corporation F-5-21 / Elbit Systems F-5TH Super Tigris | Ekhrụxng Bin Khạb Lị Bæb Thī 18Kh (2014)**.
            - Thai package: **F-5TH TCU** → **บ.ข.๑๘ข (2014)**. Statcard name → **เครื่องบินขับไล่แบบที่ ๑๘ข (2014)**.
        - **Qing-6** → **Qīng 6**. Statcard name → **Gosudarstvyennyj soûznyj opytnyj zavod № 49 / Zhōngguó Tèzhong Fēixíngqì Yánjiū Suo | Qīng 6 Xíng Fēijī**.
        - **Mosquito F.Mk.II** → **Mosquito F. Mk. II**. Statcard name → **de Havilland Aircraft Company DH.98 | Mosquito F. Mk. II**.
        - **Mosquito FB Mk VI** → **Mosquito F.B. Mk. VI**. Statcard name → **de Havilland Aircraft Company DH.98 | Mosquito F.B. Mk. VI**.
        - **Mosquito FB Mk VI ASH** → **Mosquito F.B. Mk. VI (A.S.V. Mk. IX)**. Statcard name → **de Havilland Aircraft Company DH.98 | Mosquito F.B. Mk. VI (A.S.V. Mk. IX)**.
        - **Mosquito** (Sweden / Norway) folder → **Mosquito F.B. Mk. VI / VI (A.S.V. Mk. IV)**.
        - **AH-64E** → **AH-64E (v6)**. Statcard name → **Boeing Defense, Space & Security | Helicopter, Attack, AH-64E Guardian Apache (Capability Version 6)**. It's a butchered to hell v6, but it has the JAGM so it is the v6.
        - **Mi-35P**: Statcard name → **AO «Moskovskij vyertolëtnyj zavod im. M. L. Milâ» / Kholding «Vyertolëty Rossii» + Rostovskij vyertolëtnyj proizvodstvyennyj komplyeks akczionyernoye obŝyestvo «Rostvyertol» im. B. N. Slûsarâ Mi-35P Transportno-boyevoj Vyertolyet «Fyeniks»**. What have I done...? I'm scared of my creation...
        - **Mi-35** (Japan / Indonesia) → **Mi-35P**. Statcard name → **AO «Moskovskij vyertolëtnyj zavod im. M. L. Milâ» | Mi-35P**.
        - **M55**: Statcard name → **Pacific Car and Foundry Company | G-261 | Howitzer, Heavy, Self-Propelled, Full Tracked: 203mm, M55**.
        - **T58**: Statcard name → **United Shoe Machinery Corporation | Tank, Combat, Full Tracked: 155mm Gun, T58**.
        - **Stingray**: Statcard name → **Cadillac Gage Stingray**.
        - **M55** → **PzH M 55**. Statcard name → **Pacific Car and Foundry Company | Panzerhaubitze M 55**.
        - **BMD-4M2** → **BMD-4M (Sinicza)**. Statcard name → **Boyevaâ mašina dyesanta BMD-4M (Boyevoye otdyelyeniye Sinicza)**.
        - **9K317M "BUK-M3" (TELAR)** → **9A317M**. Statcard name → **Naučno-isslyedovatyel'skij institut priborostroyeniâ im. V. V. Tikhomirova (NIIP) | Radiolokaczionnaâ stancziâ obnaružyeniâ czyeli 9A317M "Buk-M3"**.
        - **9K317M "BUK-M3" (TADS)** → **9S18M3**. Statcard name → **Naučno-isslyedovatyel'skij institut priborostroyeniâ im. V. V. Tikhomirova (NIIP) | Stancziâ obnaružyeniâ czyelyej 9S18M3 "Kupol-M3"**.
        - **9K317M ""BUK-M3"** folder → **9S18M3 / A317M**.
        - **Ram I** → **Ram, Mk. I**. Statcard name → **Montreal Locomotive Works | Tank, Cruiser, Ram, Mk. I**.
        - **Sky Sabre (TEL)** → **Sky Sabre (iLauncher)**. Statcard name → **Rafael International + MBDA UK Land Ceptor | Sky Sabre (Intelligent Launcher)**.
        - **Sky Sabre (TADS)** → **Sky Sabre (Giraffe AMB)**. Statcard name → **Rafael International + MBDA UK Land Ceptor | Sky Sabre (Giraffe Agile Multi Beam)**.
        - **Sky Sabre** folder → **Sky Sabre (iLauncher) / (Giraffe AMB)**.
        - **M163** (Japan / Thailand) → **Ptx. M 163**. Statcard name → **General Electric Company | Pụn Txsu Xākāṣyān Xạttā Jr 20 mm M 163**.
            - Thai package: **M163** → **ปตอ. เอ็ม 163**. Statcard name → **General Electric Company | ปืนต่อสู้อากาศยานอัตตาจร 20 มม เอ็ม 163**.
        - **M60A3 TTS** (Japan / Thailand) → **Th.Hlạk M 60 A3**. Statcard name → **Chrysler Defense Engineering | Rth Thạng M 60 A3**.
            - Thai package: **M60A3 TTS** → **ถ.หลัก เอ็ม 60 เอ 3**. Statcard name → **Chrysler Defense Engineering | รถถังหลัก เอ็ม 60 เอ 3**.
        - **Stingray** (Japan / Thailand) → **Th.Bao 32**. Statcard name → **Cadillac Gage Stingray | Rth Thạng Bao 32**.
            - Thai package: **Stingray** → **ถ.เบา 32**. Statcard name → **Cadillac Gage Stingray | รถถังเบา 32**.
        - **BM Oplot-T** (Japan / Thailand) → **Th.Hlạk 57**. Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova | Rth Thạng Hlạk 57**.
            - Thai package: **BM Oplot-T** → **ถ.หลัก 57**. Statcard name → **Kharkìvs'kye konstruktors'kye bûro z mašinobuduvannâ ìm. O. O. Morozova | รถถังหลัก 57**.
            - Ukrainian package: Statcard name → **Харківське конструкторське бюро з машинобудування ім. O. O. Морозова | Rth Thạng Hlạk 57**.
            - Thai + Ukrainian package: **BM Oplot-T** → **ถ.หลัก 57**. Statcard name → **Харківське конструкторське бюро з машинобудування ім. O. O. Морозова | รถถังหลัก 57**.
        - **M55** (China / Taiwan): Statcard name → **Pacific Car and Foundry Company | M55 Zì Zou Pào**.
        - **VT4**: Statcard name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | VT4 Zhu Zhàn Tankè**.
        - **M55** (Italy) → **203/25 M55**. Statcard name → **Pacific Car and Foundry Company | Semovente da 203/25 M55**.
        - **FSAF SAMP/T (TEL)** (Italy) → **SAMP/T (MLT)**. Statcard name → **Eurosam | Sol-Air Moyenne Portée/Terrestre (Module de Lancement Terrestre)**.
        - **FSAF SAMP/T (TADS)** (Italy) → **SAMP/T (MRI)**. Statcard name → **Eurosam | Sol-Air Moyenne Portée/Terrestre (Module Radar et IFF)**.
        - **FSAF SAMP/T** (Italy) folder → **SAMP/T (MRI) / (MLT)**.
        - **M55** (France / Belgium): Statcard name → **Pacific Car and Foundry Company | G-261 | Howitzer, Heavy, Self-Propelled, Full Tracked: 203mm, M55**.
        - **FSAF SAMP/T (Mamba) (TEL)** (France) → **SAMP/T (MLT)**. Statcard name → **Eurosam | Sol-Air Moyenne Portée/Terrestre "Mamba" (Module de Lancement Terrestre)**.
        - **FSAF SAMP/T (Mamba) (TADS)** (France) → **SAMP/T (MRI)**. Statcard name → **Eurosam | Sol-Air Moyenne Portée/Terrestre "Mamba" (Module Radar et IFF)**.
        - **FSAF SAMP/T (Mamba)** (France) folder → **SAMP/T (MRI) / (MLT)**.
        - **CV 90105 TML** → **CV90105 (TML 105)**: Statcard name → **Hägglund & Söner + GIAT Industries Combat Vehicle 90105 (TML 105)**.
        - **USS Charles F. Adams** → **USS Charles F. Adams (DDG-2)**. Statcard name → **Bath Iron Works | Charles F. Adams-class Guided Missile Destroyer | USS Charles F. Adams (DDG-2)**.
        - **USS Maryland** → **USS Maryland (BB-46)**. Statcard name → **New York Shipbuilding Corporation / Puget Sound Naval Shipyard and Intermediate Maintenance Facility | Colorado-class Battleship | USS Maryland (BB-46) (1945)**.
        - **Z51** → **Z 51**. Statcard name → **Deutsche Schiff- und Maschinenbau A.G. "Weser" | Zerstörer Typ 1942 | Z 51**.
        - **MPK-33**: Statcard name → **Zyelyenodol'skij sudostroityel'nyj zavod № 340 imyeni A. M. Gor'kogo | Malyj protivolodočnyj korabl' proyekta 1124 ""Al'batros"" | MPK-33**.
        - **HMS Saumarez** → **HMS Saumarez (G 12)**. Statcard name → **R. & W. Hawthorn, Leslie & Co. / HMS Proserpine | S-class | HMS Saumarez (G 12) (1944)**.
        - **HMS Nelson** → **HMS Nelson (28)**. Statcard name → **Vickers-Armstrongs / Philadelphia Navy Yard | Nelson-class | HMS Nelson (28) (1944)**.
        - **IJN Tsugaru** → **Tsugaru**. Statcard name → **Yokosuka Kaigun Kōshō | Tsugaru Gata Fusetsukan (H-10) | Tsugaru (1943)**.
            - Japanese package: **IJN Tsugaru** → **津輕**. Statcard name → **横須賀海軍工廠 | 津輕型敷設艦 (H-10) | 津輕 (1943)**.
        - **IJN Hiei** → **Hiei**. Statcard name → **Yokosuka Kaigun Kōshō / Kure Kaigun Kōshō | Kongō Gata Junyōsenkan (B-46) | Hiei (1923)**.
            - Japanese package: **IJN Hiei** → **比叡**. Statcard name → **横須賀海軍工廠 / 呉海軍工廠 | 金剛型巡洋戦艦 (B-46) | 比叡 (1923)**.
        - **Baleno MC-492** → **Baleno (MC 492)**. Statcard name → **Cantiere navale Triestino | Motocannoniera Convertibile Classe Lampo | Baleno (MC 492)**.
        - **L'Intrépide** → **L'Intrépide (P 630)**. Statcard name → **Constructions mécaniques de Normandie | Escorteur côtier de la classe L'Adroit | L'Intrépide (P 630)**.
        - **Aisne** → **L'Aisne**. Statcard name → **Arsenal de Lorient | Aviso de 1re classe de la classe La Marne | L'Aisne**.
        - **Gloire** → **Montcalm**. Statcard name → **Société Nouvelle des Forges et Chantiers de la Méditerranée | Croiseur léger de la classe La Galissonnière | Montcalm (1946)**. I cannot find any images of Gloire ever having this fit. I can find references to a 1947 refit at Arsenal de Sidi-Abdallah, but I cannot find any images suggesting that this fit of Gloire ever existed. However, this does look *very* similar to Montcalm's 1946 refit at Société Nouvelle des Forges et Chantiers de la Méditerranée in La Seyne, the same place she was also built.
    - **Mackensen**: Statcard name → **Blohm & Voss | großer Kreuzer Mackensen-Klasse | Ersatz Victoria Louise | großer Kreuzer Mackensen**.
    - Hungarian ground vehicles rework:
        - **Csaba** → **39 M. Csaba pc. gk.**. Statcard name → **Manfréd Weiss | 39 M. Csaba páncélgépkocsi**.
        - **Toldi IIA** → **38 M. Toldi hk. B40**. Statcard name → **Landsverk / Magyar Királyi Állami Vas-, Acél- és Gépgyárak | 38 M. Toldi könnyű harckocsi B40**.
        - **Turán I** → **40 M. Turán köz. hk.**. Statcard name → **Diósgyőri Magyar Királyi Állami Vas-, Acél- és Gépgyárak | 40 M. Turán közepes harckocsi**.
        - **Turán II** → **41 M. Turán n. hk.**. Statcard name → **Diósgyőri Magyar Királyi Állami Vas-, Acél- és Gépgyárak | 41 M. Turán nehéz harckocsi**.
        - **Turán III** → **43 M. Turán n. hk.**. Statcard name → **Diósgyőri Magyar Királyi Állami Vas-, Acél- és Gépgyárak | 43 M. Turán nehéz harckocsi**.
        - **Zrínyi II** → **40/43 M. Zrínyi**. Statcard name → **Manfréd Weiss | 10,5 cm 40/43 M. Zrínyi roham tarack**.
        - **Zrínyi I** → **44 M. Zrínyi (sorozatvető)**. Statcard name → **Manfréd Weiss | 7,5 cm 44 M. Zrínyi roham ágyú (43 M. rakéta sorozatvető)**.
        - **2SZ1** (Italy / Hungary): Statcard name → **Kharkìvs'kij traktornij zavod (KhTZ) | 122 mm-es 2SZ1 önjáró tarack "Gvozgyika"**.
        - **ZSZU-57-2** (Italy / Hungary): Statcard name → **Omskij zavod № 174 im. Vorošilova | 57 mm-es ZSZU-57-2 önjáró légvédelmi gépágyú "Büszke"**.
        - **BTR-80A** (Italy / Hungary): Statcard name → **Proizvodstvyennoye ob"yedinyeniye «Gor'kovskij avtomobil'nyj zavod» | BTR-80A gyalogsági harcjármű**.
        - **PzH 2000 HU** (Italy / Hungary) → **PzH 2000HU**. Statcard name → **KNDS | 152 mm-es Panzerhaubitze 2000HU páncélos tarack**.
        - **ZSZU-23-4** (Italy / Hungary) → **ZSZU-23-4V**. Statcard name → **Mytiŝinskij ordyena Otyečyestvyennoj vojny 1 styepyeni mašinostroityel'nyj zavod | 23 mm-es ZSZU-23-4V önjáró légvédelmi gépágyú "Silka"**.
        - **T-72M1** (Italy / Hungary): Statcard name → **Opytno-konstruktorskoye bûro № 520 im. Morozova | T-72M1 harckocsi**.
        - **9A35M** (Italy / Hungary): Statcard name → **9A35M önjáró légvédelmi rakétakomplexum "Sztrela-10M"**.
        - **KPz Leopard 2 A4 HU** (Italy / Hungary) → **Leopard 2A4HU**. Statcard name → **Krauss-Maffei Wegmann | Leopard 2A4HU harckocsi**.
        - **KPz Leopard 2 A7 HU** (Italy / Hungary) → **Leopard 2A7HU**. Statcard name → **KNDS | Leopard 2A7HU harckocsi**.
        - **Lynx KF41**: Statcard name → **Rheinmetall Lynx KF41 | Lynx KF41 gyalogsági harcjármű "Hiúz"**.
    - **AMX 30 Au F1 / (T 142)** folder → **AMX 30 Au F1 / 10M** (they changed the vehicles in the folder).
    - A shit ton Japan fixes (this is excluding the switching to Japanese numerals where accurate) (I reworked Japan air for Maple Syrupy's mod and I've been dragged into this hell for this mod now, god help me):
        - **A7M2**: Statcard name → **Mitsubishi Jū Kōgyō | Reppū 11 Gata | A7M2** (it accidentally said A7M1 before).
        - **Ki 96** → **Ki 96 (3 Gō)**. Statcard name → **Kawasaki Kōkūki Kōgyō | Ki 96 (Shisei 3 Gō)**.
            - Japanese package: **キ96** → **キ96 (三号)**. Statcard name → **川崎航空機工業 | キ96 (試製三号)**.
        - **B7A1 (Homare 12 Gata)** → **B7A1 (NK9C)**.
            - Japanese package: **B7A1 (誉12型)** → **B7A1 (NK9C)**.
        - **Ki 102 Otsu**: Statcard name → **Kawasaki Kōkūki Kōgyō | 5 Shiki Sōhatsu Shūgekiki | Ki 102 Otsu**.
            - Japanese package: Statcard name → **川崎航空機工業 | 五式双発襲撃機 | キ102乙**.
        - **Ki 44-II / 61-I** folder → **Ki 44-II Hei / 61-I Otsu**.
            - Japanese package: **キ44-II / 61-I** → **キ44-II丙 / 61-I乙**.
        - **Ki 43-I / II** folder → **Ki 43-I Hei / II (late)**.
            - Japanese package: **キ43-I丙 / II甲** → **キ43-I丙 / II (late)**.
        - **D4Y3 Kō**: Statcard name → **Aichi Kōkūki | Suisei 33 Gata Kō | D4Y3 Kō** (changed from 12 Gata to 33 Gata).
            - Japanese package: Statcard name → **彗星三三型甲 | D4Y3甲**.
        - **A7He1**: Statcard name → **Heinkel Flugzeugwerke | Hainkeru 112 Gata Rikujō Sentōki | A7He1**.
            - Japanese package: Statcard name → **Heinkel Flugzeugwerke | ハインケル112型陸上戦闘機 | A7He1**.
        - **F4U-1A** (Japan): Statcard name → **Vought-Sikorsky Aircraft V-166B | F4U-1A "Shikorusukī"**.
            - Japanese package: Statcard name → **Vought-Sikorsky Aircraft V-166B | F4U-1A「シコルスキー」**.
        - **J2M4 (21 Kai Kō)** → **J2M4 (21 Kai Kō Shō)**.
            - Japanese package: **J2M4 (21海航)** → **J2M4 (二一海航廠)**. Statcard name → **三菱重工業 / 第二一海軍航空廠 | 雷電三二型 | J2M4**.
        - **Ha Gō (late) (94 Shiki) (1 Sen Ren)** → **Ha Gō (Shiki) (94 Shiki) (1 Sen Ren)**.
            - Japanese package: **ハ号 (late) (94式) (1戦連)** → **ハ号 (指揮) (九四式) (一戦連)**.
        - **Ke Ni A**:
            - Japanese package: **ケニ甲** → **ケニA**. Statcard name → **ケニA**. This change was made a long time ago in English but I forgot to make it in Japanese.
        - **Chi Ha Kai** (Standard & Twitch drop) → **Chi Ha (1 Shiki)**. Statcard name → **97 Shiki Chū Sensha | Chi Ha (1 Shiki 47 Mirimētoru Sensha Hō)**.
            - Japanese package: **チハ改** → **チハ (一式)**. Statcard name → **三菱重工業 | 九七式中戦車 | チハ (一式四七粍戦車砲)**.
        - **Chi Nu (5 Shiki II Gata)**:
            - Japanese package: **チヌ (5式II型)** → **チヌ (五式II型)**. Statcard name → **三式中戦車 | チヌ (試製五式七糎半戦車砲 (長) II型)**.
        - **Chi To (Shi 2 Gō)** → **Chi To (2 Gō)**. Statcard name → **Mitsubishi Jū Kōgyō | Shisei Chū Sensha (Kō) | Chi To (Shisei 2 Gōsha)**.
            - Japanese package: **チト (試2号)** → **チト (二号)**. Statcard name → **三菱重工業 | 試製中戦車 (甲) | チト (試製二号車)**.
        - **Chi Ri**: Statcard name → **Mitsubishi Jū Kōgyō | Shisei Chū Sensha (Otsu) | Chi Ri**.
            - Japanese package: Statcard name → **三菱重工業 | 試製中戦車 (乙) | チリ**.
        - **SUB-I-2 (MK20)** → **SUB-I-2 (MK 20 DM 6 A1)**.
        - **Ho Ri**: Statcard name → **Shisei Shin Hō Sensha (Kō) | Ho Ri**.
            - Japanese package: Statcard name → **試製新砲戦車 (甲) | ホリ**.
        - **Ho Ri (10 Senchi Han)** → **Ho Ri (late)**. Statcard name → **Shisei Shin Hō Sensha (Kō) | Ho Ri (late)**. It's a fake tank, it's never gonna be right. This is the third time I've done this dance of trying to figure out wtf I do with this damn thing and ngl, idc anymore. Gaijoobles made it up anyway.
            - Japanese package: **ホリ (10糎半)** → **ホリ (late)**. Statcard name → **試製新砲戦車 (甲) | ホリ (late)**.
        - **Sōkō Tei Dai 1 Gō** → **Sakigake**. Statcard name → **Sōkō Tei Dai 1 Gō | Sakigake**.
            - Japanese package: **装甲艇第1号** → **さきがけ**. Statcard name → **装甲艇第一號 | さきがけ**.
        - **Ka Ro 4 Gata**:
            - Japanese package: Statcard name → **横浜ヨット | 四式四型驅逐艇 | カロ四型** (it previously was accidentally listed as the 2型).
        - **Dai 2 Gō**: Statcard name → **Ishikawajima Zōsensho | Dai 1 Gō Gata Kusen Tei (K-3) | Dai 2 Gō** (the class was previously listed as the Dai 1 Gō Gata).
            - Japanese package: Statcard name → **石川島造船所 | 第一號型驅潜艇 (K-3) | 第二號**.
        - **Furutaka/Aoba** folder → **Furutaka / Aoba**.
            - Japanese package: **Furutaka/Aoba** folder → **古鷹 / 青葉**.
    - **M47E2** (Italy) → **M47 RKM**. Statcard name → **Detroit Arsenal / Israel Military Industries + 'Ordan Ta'ashiyot Matekhet Viṣikot Pledah M47 RKM**. Gaijin wanted it to be the Italian 105/51 M47, thought the tank they were modeling off of was the Spanish M47E2, and accidentally made the Israeli M47 RKM. bruh ._.
    - **F-5A(G)-45-NO** (Sweden / Norway) → **F-5A(G)-40-NO (EoT)**. Statcard name → **Northrop Corperation N-156F | F-5A(G)-40-NO Freedom Fighter (Eye of the Tiger)**.
    - **Mārut Mk. 1** → **Mārut Mk I**.
    - **Ersatz Yorck**: Statcard name → **Stettiner Maschinenbau Actien-Gesellschaft Vulcan | großer Kreuzer Ersatz Yorck-Klasse | großer Kreuzer Ersatz Yorck**.
    - **Scharnhorst**: Statcard name → **Kriegsmarinewerft Wilhelmshaven | Schlachtschiff Scharnhorst-Klasse | Scharnhorst (1943)**.
    - **Gneisenau**: Statcard name → **Deutsche Werke Kiel / Deutsche Werke Gotenhafen | Schlachtschiff Scharnhorst-Klasse | Gneisenau (1943)**.
    - **Bismarck**: Statcard name → **Blohm & Voss | Schlachtschiff Bismarck-Klasse | Bismarck**.
    - **T-72B3A**: Statcard name → **Ural'skij vagonostroityel'nyj zavod im. F. È. Dzyeržinskogo | Ob"yekt 184-5 | Tank T-72B3A obr. 2024 g.** (this change is a result of me not understanding that Russian has an instrumental case and thus it should be вагоностроительный завод as opposed to вагоностроительным заводом, also why tf does Russian have 6 cases jesus christ).
    - **F-111A**: Statcard name → **General Dynamics Corporation + Grumman Aircraft Engineering Corporation | F-111A "Aardvark"**.
    - **F-111F**: Statcard name → **General Dynamics Corporation + Grumman Aerospace Corporation | F-111F "Aardvark"**.
    - **F-111C**: Statcard name → **General Dynamics Corporation + Grumman Aerospace Corporation | F-111C "Aardvark"**.
    - **Aconit (K 58)**: Statcard name → **Ailsa Shipbuilding Company | Corvette de la classe Flower | Aconit (K 58)**.
    - **Arras (AS)**: Statcard name → **Arsenal de Brest | Aviso de 1re classe de la classe Arras | Arras (AS)**.
    - **Amiens (7)**: Statcard name → **Société Nouvelle des Forges et Chantiers de la Méditerranée / Arsenal de Cherbourg | Aviso de 1re classe de la classe Arras | Amiens (7) (1940)**.
    - **La Marne**: Statcard name → **Arsenal de Lorient | Aviso de 1re classe de la classe La Marne | La Marne (1925)**.
    - **Dunkerque**: Statcard name → **Arsenal de Brest | Cuirassé de la classe Dunkerque | Dunkerque (1939)**.
    - **Strasbourg**: Statcard name → **Ateliers et Chantiers de la Loire | Cuirassé de la classe Dunkerque | Strasbourg (1942)**.
    - **Richelieu**: Statcard name → **Arsenal de Brest / Brooklyn Navy Yard | Cuirassé de la classe Richelieu | Richelieu (1943)**.
    - **La Galissonnière**: Statcard name → **Arsenal de Brest | Croiseur léger de la classe La Galissonnière | La Galissonnière**.
    - **Bye-2**: Statcard name → **Czyentral'noye konstruktorskoye bûro morskogo samolëtostroyeniâ | Samolyet Bye-2**.
    - **MiG-21bis**: Statcard name → **Moskovskij mašinostroityel'nyj zavod im. A. I. Mikoâna | izd. 75 | Samolyet MiG-21bis**.
    - **Su-24M**: Statcard name → **AO «Kompaniâ Sukhoj» | izd. T-6M2 | Samolyet Su-24M2**.
    - **Su-27**: Statcard name → **AO «Kompaniâ Sukhoj» | izd. T-10S | Samolyet Su-27**.
    - **Su-27SM3**: Statcard name → **AO «Kompaniâ Sukhoj» | izd. T-10SM3 | Samolyet Su-27SM3**.
    - **Su-30SM**: Statcard name → **AO «Kompaniâ Sukhoj» | izd. T-10PU | Samolyet Su-30SM**.
    - **Su-33 (SVP-24-33)**: Statcard name → **AO «Kompaniâ Sukhoj» | izd. T-10K | Samolyet Su-33 (SVP-24-33)**.
    - **Su-34**: Statcard name → **AO «Kompaniâ Sukhoj» | izd. T-10V | Samolyet Su-34NVO**.
    - **Mi-8AMTŠ-VN**: Statcard name → **AO «Moskovskij vyertolëtnyj zavod im. M. L. Milâ» | Vyertolyet Mi-8AMTŠ-VN "Sapsan"**.
    - **BMD-4**: Statcard name → **OAO «Kurganskij mašinostroityel'nyj zavod» | Ob"yekt 960 | Boyevaâ mašina dyesanta BMD-4 obr. 2004 g.**.
    - **9A33BM2** (Germany & UK / India): Statcard name → **Naučno-isslyedovatyel'skij èlyektromyekhaničyeskij institut | Boyevaâ mašina 9A33BM2 "Osa-AK"**.
    - **9A33BM3** (USSR & Italy / Romania): Statcard name → **Naučno-isslyedovatyel'skij èlyektromyekhaničyeskij institut | Boyevaâ mašina 9A33BM3 "Osa-AKM"**.
    - **TKA №164** → **TKA № 164**. Statcard name → **Sudostroityel'nyj zavod № 194 im. Marti | Torpyednyj katyer proyekta 103 tip SM-4 | TKA № 164**.
    - **Leipzig/Nurnberg** folder → **Leipzig / Nürnberg**.
    - **St.-Chamond Mle. 1918** → **St.-Chamond mle. 1918**.
    - **Mosquito F.B. Mk. VI / XVIII** folder → **Mosquito F.B. Mk. VI / XVIII / N.F. Mk. II / T.R. Mk. 33** (yeah ik its very long but 2 new mossies).

### Weaponry:

- #### Additions:
    - Update "Tusk Force" additions:
        - **X-4**
        - **RN-28**
        - **B61**
        - **KGGB**
        - **BA-FG-230-Lizard-3**
        - **CLDP**
        - **Drop tank (300 gal.)** (for the **F-2A-MIT (C10)**)
        - **CFT** (for the **F-16I**)
        - **Drop tank (275 gal.)**
        - **45-54VT**
        - **M118 3000 lb** (another one)
        - **20 mm FlaK38 cannon**
        - **37 mm Gerät 341 cannon**
        - **Pzgr.** (for the new **Gerät 341**)
        - **Sprgr.** (for the new **Gerät 341**)
        - **DHL-1** (explosive type)
        - **Nipolit** (explosive type)
        - **PBXN-9** (explosive type)
        - **9M317MA AAM** (launcher weapon for the **9A317M**)
        - **9M317MA**
        - **Aster-30 AAM** (launcher weapon for the **SAMP/T (MLT)**)
        - **Aster-30**
        - **CAMM AAM**
        - **CAMM**
        - **CAMM-ER**
        - **125 mm KBA-3 cannon**
        - **7.62 mm KT-7.62 machine gun**
        - **12.7 mm KT-12.7 machine gun**
        - **Fire Snake 70A**
        - **AGM-179 JAGM-MR (IR)**
        - **AGM-179 JAGM-MR (SAL)**
        - **AIM-7F** (another one)
        - **AIM-7M** (another one)
        - **CM-502KG**
        - **BTA4**
        - **4.7 inch/45 Mk.IX cannon**
        - **203 mm M47 cannon**
        - **155 mm T180 cannon**
        - **T152**
        - **T267**
        - **100 mm 2A70 cannon**
        - **356 mm No5 APC**
        - **LMUR**
        - **Mk.11**
        - **OSA-M**
        - **9M33**
        - **152 mm/55 model 1930** (new one for **Montcalm**)
    - "Black Hussar" event additions:
        - **35 cm/45 SK L/45 cannon**
        - **350 mm Spr.gr. L/4,2 Bdz.**
        - **350 mm Psgr. L/3,6 APCBC**
    - **Fuel tank for SEPR 841** (forgot to add this last update)

- #### Changes:

    - Update "Tusk Force" changes:
        - **X-4** → **X 4**. Long name → **X 4**.
        - **RN-28**: Long name → **izd. 28 | RN-28**.
        - **B61** → **B61-8**. Long name → **Bomb, 2000lb, B61 Mod 8**.
        - **BA-FG-230-Lizard-3** → **BAFG-230 (Lizard 3)**. Long name → **Bombas Aéreas de Fins Gerais 230 (Lizard 3)**.
        - **CLDP**: Long name → **Convertible Laser Designation Pod**.
        - **Drop tank (300 gal.)** → **Drop tank (300 gal)**.
        - **Drop tank (275 gal.)** → **Drop tank (275 gal)**.
        - **45-54VT**: Long name → **Torpyeda vysotnogo torpyedomyetaniâ 45-54VT**.
        - **M118 3000 lb** → **M118**. Long name → **Bomb, 3000lb, GP, M118**.
        - **20 mm FlaK38 cannon** → **2cm Flugzeugabwehrkanone-Zwilling 38**.
        - **37 mm Gerät 341 cannon** → **3,7cm Gerät 341**.
        - **Pzgr.** (for the new **Gerät 341**) → **3,7cm Pz.Spr.Gr.Patr.L'spur.o.Zerl.**.
            - Full Ammunition Names package: **Pzgr.** → **3,7cm Panzersprenggranate Patrone Leuchtspur ohne Zerleger**.
        - **Sprgr.** (for the new **Gerät 341**) → **3,7cm Bd.-Spr.Gr.Patr. L/4,1 (Lh. 37)**.
            - Full Ammunition Names package: **Sprgr.** → **3,7cm Brand-Sprenggranate Patrone Lange/4,1 (Leuchtspurhülse 37)**.
        - **DHL-1** → **DHL1**.
        - **9M317MA AAM** (launcher weapon for the **9A317M**) → **9P331M**. Long name → **Puskovoye ustrojstvo 9P331M**.
        - **9M317MA**:
            - Full Ammunition Names package: **9M317MA** → **Zyenitnaâ upravlâyemaâ rakyeta 9M317MA**.
        - **Aster-30 AAM** (launcher weapon for the **Aster 30 Block 0**) → **SYLVER A50**. Long name → **Système de Lancement Vertical A50**.
        - **Aster-30** → **Aster 30 Block 1**.
        - **CAMM AAM** (launcher weapon for the **Sky Sabre (iLauncher)**) → **iLauncher**. Long name → **Intelligent Launcher**.
        - **CAMM**:
            - Full Ammunition Names package: **CAMM** → **Common Anti-Air Modular Missile**.
        - **CAMM-ER**:
            - Full Ammunition Names package: **CAMM-ER** → **Common Anti-Air Modular Missile Extended Range**.
        - **125 mm KBA-3 cannon** → **KBA-3**.
            - Ukrainian package: **125 mm KBA-3 cannon** → **КБА-3**.
        - **7.62 mm KT-7.62 machine gun** → **KT-7,62**.
            - Ukrainian package: **7.62 mm KT-7.62 machine gun** → **КТ-7,62**.
        - **12.7 mm KT-12.7 machine gun** → **KT-12,7**.
            - Ukrainian package: **12.7 mm KT-12.7 machine gun** → **КТ-12,7**.
        - **Fire Snake 70A** → **FS70A**. Long name → **FS70A Hángkōng Zhìdao Huojiàndàn**.
        - **AGM-179 JAGM-MR (IR)** → **JAGM-MR (IR)**. Long name → **Lockheed Martin Corporation Joint Air-to-Ground Missile-Medium Range (IR)**. The AGM-179 is complicated. The AGM-179C and D designations exist, but we do not know what they are for. The timeline is that in 2021, the AGM-179C designation is assigned. Then, in November of 2022, Lockheed Martin tests their *self-funded* JAGM-MR. Finally, in 2024, the AGM-179D designation is assigned. The lack of US DoD (or ig now it's DoW if you're crazy) involvement in the development of the JAGM-MR and then the assigning of an AGM-179D designation to something a bit under 2 years later leads me to believe that the AGM-179C is probably something else and the JAGM-MR got assigned the designation of AGM-179D. However, we are not sure and so are playing it safe and using Lockheed Martin's internal name for the project of **JAGM-MR**.
        - **AGM-179 JAGM-MR (SAL)** → **JAGM-MR (SAL)**. Long name → **Lockheed Martin Corporation Joint Air-to-Ground Missile-Medium Range (SAL)**.
        - **AIM-7F** (another one): → **Air-Launched, Intercept-Aerial, Guided Missile, AIM-7F Sparrow**.
        - **AIM-7M** (another one): → **Air-Launched, Intercept-Aerial, Guided Missile, AIM-7M Sparrow**.
        - **CM-502KG** → **CM502KG**. Long name → **CM502KG Qīngxíng Jìn Chéng Kōng Miàn Daodàn Wuqì Xìtong**.
        - **BTA4** → **BTA4-125**.
            - Full Ammunition Names package: **BTA4** → **BTA4 Shì 125 Háomi Chuān Jia Dàn**.
        - **4.7 inch/45 Mk.IX cannon** → **Gun, Q.F., 4.7-inch, Mk. IX**.
        - **203 mm M47 cannon** → **Howitzer, 8-Inch, M47**.
        - **155 mm T180 cannon** → **Gun, 155mm, T180**.
        - **T152** → **T152E5**.
            - Full Ammunition Names package: **T152** → **Cartridge, 155mm: HEP, T152E5**.
        - **T267**:
            - Full Ammunition Names package: **T267** → **Cartridge, 155mm: HEAT, T267**.
        - **M106**:
            - Full Ammunition Names package: **M106** → **Projectile, 8-Inch: HE, M106**.
        - **100 mm 2A70 cannon** → **2A70**.
        - **356 mm No5 APC** → **36 Sanchi 5 Gō Tekkō Dan**.
            - Full Ammunition Names package: **356 mm No5 APC** → **三六糎五號徹甲弾**.
        - **LMUR** → **Kh-39**. Long name → **9-A-7755 | izd. 305 | Kh-39**.
        - **Mk.11** → **Mk 11 Mod 0**. Long name → **Guided Missile Launching System Mk 11 Mod 0**.
        - **OSA-M** → **ZIF-122**. Long name → **Puskovoye ustrojstvo ZIF-122**.
        - **9M33** → **9M33M**.
            - Full Ammunition Names package: **9M33** → **Zyenitnaâ upravlâyemaâ rakyeta 9M33M**.
        - **152 mm/55 model 1930** (the new one for **Montcalm**) → **Canon de 152 mm/55 mle. 1930**. Long name → **Canon de 152 mm/55 modèle 1930**.
    - "Black Hussar" event changes:
        - **35 cm/45 SK L/45 cannon** → **35cm Schnelladekanone Lange/45**
        - **350 mm Spr.gr. L/4,2 Bdz.** → **35cm Spr.Gr. L/4,2 (Bd.Z.)**.
            - Full Ammunition Names package: **350 mm Spr.gr. L/4,2 Bdz.** → **35cm Sprenggranate Lange/4,2 (Bodenzünder)**
        - **350 mm Psgr. L/3,6 APCBC** → **35cm Pz.Spr.Gr. L/3,6**.
            - Full Ammunition Names package: **350 mm Psgr. L/3,6 APCBC** → **35cm Panzersprenggranate Lange/3,6**
    - **L/QJG1977 Shì 12.7 Háomi Gāoshè Jīqiāng** → **1977 Shì 12.7 Háomi Gāoshè Jīqiāng**.
    - **75 mm 43.M cannon** → **7,5 cm 43 M. harckocsiágyú**.
    - **L/PW1975 Shì 105 Háomi Wú Hòuzuòlì Pào** → **1977 Shì 12.7 Háomi Gāoshè Jīqiāng**.
    - **JM61A2** → **JM61A2** (not all of them, just the one that was supposed to be the **JM61A2** the whole time but I mislabeled it).
    - **150 mm Wgr.41 Spr rocket** (the one used on the **44 M. Zrínyi (sorozatvető)**, not the one used on the **15 cm Pz.W.42**) → **43 M. rakéta sorozatvető**.
    - Japan changes that happened with the move to Japanese numerals:
        - **Senchi** and **Sanchi** have been changed to **Senchimētoru** and **Sanchimētoru** respectively. It's a pain in the ass to list all the guns changed, so here it is.
        - **94 Shiki 37 Mirimētoru Sensha Hō**:
            - Japanese package: **陸軍技術本部 | 94式37粍戦車砲** → **九四式三七粍戦車砲** (why tf did it have the manufacturer in it anyway, and why only in Japanese?? what was i smoking????).
        - **47 mm Type 1 cannon** → **1 Shiki 47 Mirimētoru Sensha Hō**.
            - Japanese package: **47 mm Type 1 cannon** → **一式四七粍戦車砲**.
        - **60 Kōkei 3 Nen Shiki 15.5 Sanchi Hō** → **60 Kōkei 3 Nen Shiki 15 Sanchimētoru Han Hō**.
        - **60 Kōkei 3 Nen Shiki 15.5 Sanchi Hō** → **60 Kōkei 3 Nen Shiki 15 Sanchimētoru Han Hō**.
    - Corrected the missing type tag on the **SNEB F1 Type 26P** (it's unused anyway).
    - **8,8cm Sprgr.Patr.L/4,5 (Kz)** → **8,8cm Spr.Gr.Patr. L/4,5 (Kpf.Z.)**.
        - Full Ammunition Names package: **8,8cm Sprenggranate Patrone Ladung/4,5 (Kopfzunder)** → **8,8cm Sprenggranate Patrone Lange/4,5 (Kopfzünder)** (the incorrect use of "Ladung" was based on an American document from 1953 misunderstanding what L/ stood for).
    **M118**: Mass tag → 1369.8 kg.
    - **2cm Pzsprgr.Patr.L'spur.o.Zerl.** → **2cm Pz.Spr.Gr.Patr.L'spur.o.Zerl.**.
    - **1,5cm Sprgr.Patr.Üb.o.Zerl.** → **1,5cm Spr.Gr.Patr.Üb.o.Zerl.**.
    - **3,7cm Sprgr.Patr. 18** → **3,7cm Spr.Gr.Patr. 18**.
    - **3,7cm Pzgr.Patr. 18** → **3,7cm Pz.Gr.Patr. 18**.
    - **4cm Pzgr.Patr.L'spur.** → **4cm Pz.Gr.Patr.L'spur.**.
    - **9K33M3** launcher → **Puskovoye ustrojstvo 9P35M2**.
    - **FS70**: Long name → **FS70 Hángkōng Huojiàndàn**.
    - Corrected quotation formatting on the **Kh-36 (A1)**.
    - **Canon de 100 mm/45 Mle. 1930** → **Canon de 100 mm/45 mle. 1930**.
    - **Canon de 380 mm/45 Mle. 1935** → **Canon de 380 mm/45 mle. 1935**.
    - **152 mm/55 model 1930** (the existing one for **La Galissonnière**) → **Canon de 152 mm/55 mle. 1930**. Long name → **Canon de 152 mm/55 modèle 1930**.
    - **Octogel** (explosive type) → **HMX**
    - **105 mm LRF cannon** → **Royal Ordnance Nottingham + Cadillac Gage 105 mm Low Recoil Force Tank Gun**.

### Modifications

- #### Additions:

    - Update "Tusk Force" additions:
        - **GBU-38/62**
        - **JDAM**
        - **GBU-31/64**
        - **SPICE 250/1000**
        - **SPICE 1000/2000**
        - **SPICE 2000**
        - **GBU-38/62 JDAM** (a-fucking-nother one the JDAMs never end)
        - **GBU-31/64 JDAM** (JDAMs are my life now)
        - **MAW BOZ**

- #### Changes:

    - Update "Tusk Force" changes:
        - **GBU-38/62** → **GBU-38(V)1/B / 62(V)1/B**.
        - **GBU-38/62 JDAM** → **GBU-38(V)1/B / 62(V)1/B**.
        - **JDAM** → **GBU-31(V)1/B / 38(V)1/B / 62(V)1/B / 64(V)1/B**.
        - **GBU-31/64** → **GBU-31(V)1/B / 64(V)1/B**.
        - **GBU-31/64 JDAM** → **GBU-31(V)1/B / 64(V)1/B**.
        - **SPICE 1000/2000** → **SPICE 1000 / 2000**.
        - **MAW BOZ** → **BOZ-102-EC**.
    - **GBU-15(V)1/B** → **GBU-15(V)1/B / 2/B**.
    - **HF7D (Type 70)** → **FS70**.

### Engines:

- #### Additions:

    - Update "Tusk Force" additions:
        - **Detroit** (manufacturer)
        - **8V92TA**
        - **6TD-2**
        - **V-84-2S1**
        - **UTD-29T-01**
        - **Dxi 11**
        - **WJ-6**
        - **Weijiang** (manufacturer)
        - **Sakae 22** (unused)
        - **Derwent 1** (unused)
        - **Ha-25 type 99** (unused)
        - **J71-A-13**
        - **T700-GE-701D**

- #### Changes:

    - Update "Tusk Force" changes:
        - **Detroit** (manufacturer) → **Detroit Diesel Corporation**.
        - **8V92TA** → **8V-92TA**.
        - **6TD-2**:
            - Ukrainian package: **6TD-2** → **6ТД-2**.
        - **V-84-2S1** → **V-84MS**. I'm not 100% sure, but it appears what happened is that the GM-569A chassis can mount the V-46-2S1M, V-84DT, or V-84MS engines. I cannot find the stats for the V-84DT, but the visual model of the engine and the ingame stats do appear to line up with at least the V-84MS, but Gaijin fused those engines into the hybrid name of V-84-2S1.
        - **Dxi 11** → **DXi 11 Euro 4**.
        - **WJ-6** → **WJ6 Fādòngjī**.
        - **Weijiang** → **Zhōngguó Nánfāng Hángkōng Dònglì Jīxiè Gōngsī** (idk wtf Weijiang is, I can't find any record of this manufacturer ever existing, so its name has been chanegd to what the actual manufacturer is).
        - **Sakae 22** → **Ha 35-22 | Sakae 22 Gata | NK1G**.
            - Japanese package: **Sakae 22** → **ハ35-22 | 栄二二型 | NK1G**.
        - **Derwent 1** → **Rolls-Royce RB.37 | Derwent Mk. 1**.
        - **Ha-25 type 99** → **99 Shiki 950 Bariki Hatsudōki | Ha 25**.
            - Japanese package: **Ha 25 type 99** → **九九式九五〇馬力発動機 | ハ25**.
    - **4 Shiki 1850 Bariki Hatsudōki | Ha 45-12 | Homare 12 Gata** → **4 Shiki 1850 Bariki Hatsudōki | Ha 45-12 | Homare 12 Gata | NK9C**.
        - Japanese package: **4式1850馬力発動機 | ハ45-12 | 誉12型** → **四式一八五〇馬力発動機 | ハ45-12 | 誉一二型 | NK9C**.

### Sensors:

- #### Additions:

    - Update "Tusk Force" additions:
        - Tracking & search types:
            - **ATT** (Gaijin calls it a model of sight, it's not)
            - **Air Search**
            - **Surface Search**
            - **GTM**
            - **Sea**
            - **GMTI**
        - **Giraffe AMB**
        - **Thales Arabel**
        - **9S18M3**
        - **Viking**
        - **AN/APG-78**
        - **AN/APG-78(V6)**
        - **SPS-3000**
        - **RWR** (for the **Z10**s and **Z19**s)
        - **Varta**

- #### Changes:

    - Update "Tusk Force" changes:
        - **Giraffe AMB** → **Giraffe Agile Multi Beam**.
        - **Thales Arabel** → **Arabel**.
        - **9S18M3** → **Radiolokaczionnaâ stancziâ 9S18M3 "Kupol-M3"**.
        - **Viking** → **Radiolokaczionnaâ stancziâ 9S35M3**.
        - **AN/APG-78** → **AN/APG-78 Longbow**.
        - **AN/APG-78(V6)** → **AN/APG-78(V)6 Longbow**.
        - **SPS-3000** → **SPS-3000(V)**.
        - **RWR** → **YH96**.
        - **Varta**:
            - Ukrainian package: **Varta** → **Варта**.

### Materials:

- #### Additions:

    - Update "Tusk Force" additions:
        - **"Nizh" ERA**
        - **"Duplet" ERA**

- #### Changes:

    - Update "Tusk Force" changes:
        - **"Nizh" ERA** → **Nìž-1M**.
            - Ukrainian package: **"Nizh" ERA** → **Ніж-1М**.
        - **"Duplet" ERA** → **Duplyet-2M**.
            - Ukrainian package: **"Duplet" ERA** → **Дуплет-2М**.

### Loading screens:

- #### Additions:

    - Update "Tusk Force" additions:
        - **HMS Nelson**
        - **M55**
        - **BM Oplot-T**
        - **Attack helicopters**
    - jesus christ i missed so many from before tusk force:
        - **WZ-141-1**
        - **IJN Shisaka**
        - **Mackensen**

- #### Changes:

    - Update "Tusk Force: changes:
        - **HMS Nelson** → **HMS Nelson (28)**.
        - **BM Oplot-T** → **Th.Hlạk 57**.
            - Thai package: **BM Oplot-T** → **ถ.หลัก 57**.
        - **Attack helicopters** → **AH-64E Apache (v6), Mi-28NM, and Z10ME-02**.
    - **WZ-141-1** → **141 (1 Hào)**.
    - **IJN Shisaka** → **Shisaka**.
        - Japanese package: **IJN Shisaka** → **四阪**.
    - **F-14A-65-GR Tomcat** → **F-14A-110-GR Tomcat**.
    - **AMX 40** → **AMX 40 P4**.
    

## 1.13.02 — 13-08-2025

### General:

- #### Changes:

    - Simplified the format of `userlang.csv` by removing the requirement for the extra semicolons. They were unnecessary anyway and I'm not sure why I included them in there.
    - Corrected the loading tip on the Anglo-Zanzibar War.

### Vehicles:

- #### Additions:

    - **F-106A**

- #### Changes:

    - **F-106A** → **F-106A-100-CO (Polhemus)**. Statcard name → **Convair Model 8-31 | F-106A-100-CO Delta Dart (Project Six Shooter) (Project Speedline) (Polhemus Helmet-Mounted Sight)**.
    - **Ki 43-III Kō** (China): Statcard name → **Nakajima Hikōki / Tachikawa Hikōki | 1 Shiki Sentōki 3 Gata Kō | Ki 43-III Kō "Hayabusa"** (corrected a missing space).
    - **Ki 44-II Otsu** (Japan): Statcard name → **Nakajima Hikōki | 2 Shiki Sentōki 2 Gata Otsu | Ki 44-II Hei "Shōki"** (corrected from "1 Gata" to "2 Gata").
    - **Ki 44-II Hei** (Japan & China): Statcard name → **Nakajima Hikōki | 2 Shiki Sentōki 2 Gata Hei | Ki 44-II Hei "Shōki"** (corrected from "1 Gata" to "2 Gata").
    - **CS/SA5 (2022)**: Statcard name → **CS/SA5 Xíng 30 Háomi Lún Shì Zì Xíng Gāo Pào (2022)**.
    - **NF-5A** (France / Netherlands): Statcard name → **Northrop Corporation N-156F / Canadair CL-226-1A10 | NF-5A Freedom Fighter**.
    - **Ho Ro**: Statcard name → **Mitsubishi Jū Kōgyō | 4 Shiki 15 Senchimētoru Jisō Hō | Ho Ro**.
    - **Shi 12 Senchi Ji Hashi** → **Shi 12 Senchi Ji Hō**. Statcard name → **Mitsubishi Jū Kōgyō | Shisei 12 Senchimētoru Jisō Hō**.
    - **Ho No I**: Statcard name → **Rikugun Yasen Hōhei Gakkō | 1 Shiki 7 Senchi Han Jisō Hō | Ho Ni I**.
    - **12 Senchi Ji Hashi** → **12 Senchi Ji Hō**. Statcard name → **Kaigun Kansei Honbu Dai 1 Bu | 12 Senchimētoru Jisō Hō**.
    - **M16** (Japan): Statcard name → **White Motor Company | M16 Jisō Kōsha Kikan Hō**.
    - **Na To**: Statcard name → **Dai 4 Rikugun Gijutsu Kenkyūjo | Shisei 7 Senchi Han Tai Sensha Jisō Hō | Na To**.
    - **M44A1** (Japan): Statcard name → **Massey-Harris | M44A1 155mm Jisō Ryūdanhō**.
    - **M19A1** (Japan): Statcard name → **Cadillac Motor Company | M19A1 Jisō Kōsha Kikan Hō**.
    - **M42** (Japan): Statcard name → **GM Defense | M42 Jisō Kōsha Kikan Hō "Dasutā"**.
    - **60SP (C)**: Statcard name → **Komatsu Seisaku | 60 Shiki Jisō 106mm Muhandō Hō C Gata "Mametan"**.
    - **75HSP**: Statcard name → **Mitsubishi Jū Kōgyō + Nihon Sei Kōgyō | 75 Shiki Jisō 155mm Ryūdanhō**.
    - **99HSP**: Statcard name → **Mitsubishi Jū Kōgyō + Nihon Sei Kōgyō | 99 Shiki Jisō 155mm Ryūdanhō "Rongunōzu"**.
    - **75MSSR**: Statcard name → **Komatsu Seisaku | 75 Shiki Jisō 130mm Tarensō Rokettodan Hasshaki**.
    - **87AW**: Statcard name → **Mitsubishi Jū Kōgyō + Nihon Sei Kōgyō | 87 Shiki Jisō Kōsha Kikanhō "Sukaishūtā"**.
    - **Z 4 (D 178)**: Statcard name → **Consolidated Steel Corporation | Zerstörer 1-Klasse (Typ 119) | Z 4 (D 178)**.
    - **T77E1 MGMC**: Statcard name → **United States Army Ordnance Department | Carriage, Motor, Multiple Caliber .50 Gun, T77E1**.
    - **LV IRIS-T SLM (Radarfahrzeug)**: Statcard name → **Diehl Defence | Luftverteidigungssystem IRIS-T SLM auf Lkw 15t mil gl Kat 1 A1.1 (Radarfahrzeug)** (removed the accidental e at the end of Luftverteidigungssystem because this is not plural).
    - **LV IRIS-T SLM (Startfahrzeug)**: Statcard name → **Diehl Defence | Luftverteidigungssystem IRIS-T SLM auf Lkw 15t mil gl Kat 1 A1.1 (Startfahrzeug)** (removed the accidental e at the end of Luftverteidigungssystem because this is not plural).
    - Corrected the multi-vehicle pack folder names (they were not working because I forgot an extra pair of quotes like a dumbass).

### Weaponry:

- #### Additions:

    - **AIM-4F**
    - **AIM-4G**
    - **HBX-3** (explosive type)
    - **M61A1** (another one)
    - **Drop tank** (for the **F-106A-100-CO (Polhemus)**)

- #### Changes:

    - **AIM-4F**: Long name → **Air-Launched, Intercept-Aerial, Guided Missile, AIM-4F Super Falcon**.
    - **AIM-4G**: Long name → **Air-Launched, Intercept-Aerial, Guided Missile, AIM-4G Super Falcon**.
    - **M61A1**: Long name → **Cannon, 20mm, M61A1 Vulcan**.
    - **Drop tank** (for the **F-106A-100-CO (Polhemus)**) → **Drop tank (358 gal)**.
    - **Browning Machine Gun, Caliber .30, HB, M1919A4** → **Machine Gun, Caliber .30, Browning, M1919A4, Heavy Barrel**.
    - **Browning Machine Gun, Caliber .30, AN/M2** → **Machine Gun, Caliber .30, Browning, AN/M2, Aircraft, Fixed**.
    - **Browning Machine Gun, Caliber .30, AN/M2** (the turret one) → **Machine Gun, Caliber .30, Browning, AN/M2, Aircraft, Flexible**.
    - **Browning Machine Gun, Caliber .50, HB, M2** → **Machine Gun, Caliber .50, Browning, M2, Heavy Barrel, Flexible**.
    - **Browning Machine Gun, Caliber .50, AN/M2** → **Machine Gun, Caliber .50, Browning, AN/M2, Aircraft, Fixed**.
    - **Browning Machine Gun, Caliber .50, AN/M2** (the turret one) → **Machine Gun, Caliber .50, Browning, AN/M2, Aircraft, Flexible With Fixed Back Plate**.
    - **Browning Machine Gun, Caliber .50, AN/M3** → **Machine Gun, Caliber .50, Browning, AN/M3, Aircraft, Fixed**.
    - Corrected the type tag of the **UPAB-500B** from BMB-LG to BMB-GNSS.
    - Corrected the caliber tag of the **L/PW1975** from 75 mm to 105 mm.

### Engines:

- #### Additions:

    - **VK-1F** (forgot to add this earlier)
    - **J75-P-17**

### Decals:

- #### Additions:

    - **Emblem of the 112th Fighter Squadron**
    - **Emblem of the 159th Fighter Squadron**
    - **Emblem of the California Air National Guard**

### Skins:

- #### Additions:

    - **"City of Jacksonville" anniversary camouflage**
    - **"Jersey Devils" camouflage**

- #### Changes:

    - **"City of Jacksonville" anniversary camouflage** → **F-106A-95-CO — "City of Jacksonville", 58-0760, 159th FIS, 125th FIG, FL ANG, 1976**.
    - **"Jersey Devils" camouflage** → **F-106A-110-CO — 59-0031, 119th FIS, 177th FIG, NJ ANG, 1987**.
    - **B-25K — M-433, 18 Squadron, ML-KNIL** → **B-25K — M-433, 18 Squadron, ML-KNIL, 1949**.

## 1.13.01 - 24-07-2025

### General:

- #### Additions:

    - Added 11 new loading tips (one of them is about the Emu War hehe):
        - General: 3
        - Air: 7
        - Ground: 1
        - Naval: 0

### Vehicles:

- #### Additions:

    - **SB-25J** (France / Netherlands) (jesus christ smh)
    - **WZ141-1**
    - **Shisaka**

- #### Changes:

    - **SB-25J** (France / Netherlands) → **B-25K**. Statcard name → **North American Aviation NA-108 | B-25K Mitchell**.
    - **WZ141-1** → **141 (1 Hào)**. Statcard name → **141 Chāo Qīngxíng Fan Tankè Zhàn Chē (Yàngchē 1 Hào)**.
    - **Shisaka**: Statcard name → **Hitachi Zōsen | Kō Gata Kaibōkan | Hiburi Gata Kaibōkan (E-20B) | Shisaka**.
        - Japanese package: **Shisaka** → **四阪**. Statcard name → **日立造船 | 甲型海防艦 | 日振型海防艦 (E-20B) | 四阪**.
    - **M1097A2 (AN/MPQ-64)**: Statcard name → **Raytheon Technologies Corporation | Truck, Utility: Heavy Variant, 4x4, M1097A2 (AN/MPQ-64 Sentinel)**
    - **M1097A2 (SLAMRAAM)**: Statcard name → **Raytheon Technologies Corporation | Truck, Utility: Heavy Variant, 4x4, M1097A2 (Surface-Launched Advanced Medium-Range Air-to-Air Missile)**
    - **T86 GMC (early)**: Statcard name → **Marmon-Herrington Company | Carriage, Motor, Amphibious, 76mm Gun, T86 (early)**
    - **Z10ME-02**: Statcard name → **Chānghé Fēijī Gōngyè (Jítuán) | Z10ME-02 Xíng Wuzhuāng Zhíshēngjī** (changed because it's supposed to be "Wǔzhuāng" but the ǔ would not render properly).
    - **L/Z10 (2018)**: Statcard name → **Chānghé Fēijī Gōngyè (Jítuán) | L/Z10 Xíng Wuzhuāng Zhíshēngjī (2018)** (changed because it's supposed to be "Wǔzhuāng" but the ǔ would not render properly).
    - **Chi Ha Kai**: Mid distance name → **Chi Ha Kai**.
        - Japanese package: Mid distance name → **チハ改**.
    - **M3 / M5** (China) folder → **M3A3 / 5A1**
    - **HMS Brave Borderer (P 1011)** now appears properly (it was in the files before but I never removed the unchanged base game one from the files and that overrid the redone one).
    - **Begleitpanzer 57** → **BgPz 57**. Statcard name → **Thyssen Henschel | Begleitpanzer 57**.
    - **He 100 D-1** → **He 100 A-0**. Statcard name → **Heinkel Flugzeugwerke | He 100 A-0**.
    - Period (typo) removed from the end of the mid distance name of the **Lightning Mk. 53**.

### Weaponry:

- #### Additions:

    - **105 mm Recoilless Rifle Type 75**
    - **Type 75 HEAT**
    - **Type 75 HESH**
    - **12.7 mm Type 77 machine gun**
    - **IR+IOG+DL** (forgot to add in last update)
    - **Flare** (some random text, forgot to add in last update)
    - **Chaff** (some random text, forgot to add in last update)
    - **1.1 inch Mk.1 HE-T** (forgot to add in last update)
### Weaponry:

- #### Additions:

    - **105 mm Recoilless Rifle Type 75**
    - **Type 75 HEAT**
    - **Type 75 HESH**
    - **12.7 mm Type 77 machine gun**
    - **IR+IOG+DL** (forgot to add in last update)
    - **Flare** (some random text, forgot to add in last update)
    - **Chaff** (some random text, forgot to add in last update)
    - **1.1 inch Mk.1 HE-T** (forgot to add in last update)

- #### Changes:

    - **105 mm Recoilless Rifle Type 75** → **L/PW1975 Shì 105 Háomi Wú Hòuzuòlì Pào**.
    - **Type 75 HEAT** → **DTP/PW75-105**.
        - Full Ammo Names package: **Type 75 HEAT** → **DTP/PW75 Shì 105 Háomi Pò Jia Dàn**.
    - **Type 75 HESH** → **DTJ/PW75-105**.
        - Full Ammo Names package: **Type 75 HESH** → **DTJ/PW75 Shì 105 Háomi Suì Jia Dàn**.
    - **12.7 mm Type 77 machine gun** → **L/QJG1977 Shì 12.7 Háomi Gāoshè Jīqiāng**.
    - **1.1 inch Mk.1 HE-T** → **1.1" A.A. Mk S.D. 1**.
    - **IR+IOG+DL** → **IR + IOG + DL**.
    - **Surface-Launched Advanced Medium-Range Air-to-Air Missile (AIM-9X-2))** → **Surface-Launched Advanced Medium-Range Air-to-Air Missile (AIM-9X-2)** (the accidental extra parentheses was removed).
    - **ML-20S** → **ML-20S obr. 1937/43 gg.**.
    - Weird **Launcher, Tubular, Guided Missile, M220A1** stuff:
        - **Launcher, Tubular, Guided Missile, M220A1** → **Ground-Launched, Surface-Attack, Guided Missile, BGM-71A-3 TOW**.
        - **Launcher, Tubular, Guided Missile, M220A1** → **Ground-Launched, Surface-Attack, Guided Missile, BGM-71C ITOW**.
        - **Launcher, Tubular, Guided Missile, M220A1** → **Launcher, Tubular, Guided Missile, M233**.
        - It's all confusing. Different file entries labeled almost exactly the same and used for different things. I don't really understand it and there's no good way to explain it in the changelog. Just roll with it, the point is that the TOW boxes' ammunition loadouts make sense now.

### Decals:

- #### Additions:

    - **Emblem of the Special Forces of the Nanjing Military Region**
    - **Emblem of the 84th Brigade**

- #### Changes:

    - **Emblem of the Special Forces of the Nanjing Military Region** → **Emblem of the Tèzhong Zuòzhàn Dì 73 Lü**.
    - **Emblem of the 84th Brigade** → **Emblem of the Tèzhong Zuòzhàn Dì 84 Lü**.

### Decorations:

- #### Additions:

    - **Type 64**
    - **Automatic grenade launcher (China)**
    - **MRLS (China)**

- #### Changes:

    - **Type 64** → **L/QCW1964 Shì Wēishēng Chōngfēng Qiāng**.
    - **Automatic grenade launcher (China)** → **L/QLZ1987 Shì 35 Háomi Zìdòng Liúdàn Fāshè Qì**.
    - **MRLS (China)** → **L/PH1963 Shì 107 Háomi Lún Shì Huǒjiàn Pào**.

### Skins:

- #### Additions:

    - **Unpainted camouflage** (**B-25K** (France / Netherlands))

- #### Changes:

    - **Unpainted camouflage** (**B-25K** (France / Netherlands)) → **B-25K — M-433, 16 Squadron, ML-KNIL**.

### Loading Screens:

- #### Additions:

    - **IJN Shisaka**

- #### Changes:

    - **IJN Shisaka** → **Shisaka**

## 1.13.00 - 26-06-2025

### General:

- I would like to welcome ph41te to the mod team! ph41te has joined to help on the newly leaked infantry weapons, particularly Soviet guns, and is extremely knowledgable and talented.
- A new Full Ammunition package for Japanese has been added because the Full Ammunition package now puts the full weapon names in the descriptions of modifications.

### Vehicles:

- #### Additions:

    - Update "Leviathans" additions:
        - **SC-1**
        - **RAH-66**
        - **Sherman (Hell)**
        - **Hellcat (Hell)**
        - **Skink (Hell)**
        - **Hell on Wheels** (folder)
        - **T86**
        - **CLAWS (TADS)**
        - **CLAWS (TEL)**
        - **CLAWS** (folder)
        - **PT-95**
        - **USS Iowa**
        - **C-3604**
        - **Hunter F.58A (1971)** (Germany / Switzerland)
        - **Mirage *IIIS C.70** (Germany / Switzerland)
        - **F-5E** (Germany / Switzerland)
        - **F/A-18C** (Germany / Switzerland)
        - **F/A-18C Late** (Germany / Switzerland)
        - **IRIS-T SLM (TADS)**
        - **IRIS-T SLM (TEL)**
        - **IRIS-T SLM** (folder)
        - **Gneisenau**
        - **Bismarck**
        - **L-39ZA Albatros**
        - **IS-1 ('45)**
        - **T-34-85 ('45)**
        - **Hanomag ('45)**
        - **In May 1945** (folder)
        - **T-72B3M**
        - **Sevastopol**
        - **Sovetsky Soyuz**
        - **Carrier** (it's the Admiral Kuznyeczov, but they call it this for some reason)
        - **Firefly (Overlord)**
        - **Avenger (Overlord)**
        - **Crusader AA (Overlord)**
        - **Echoes of Overlord**
        - **Badger**
        - **MTB-460**
        - **HMS Vanguard**
        - **F-2A**
        - **F-2A ADTW**
        - **Tan-SAM kai (TADS)**
        - **Tan-SAM kai (TEL)**
        - **Tan-SAM Kai** (folder)
        - **IJN Yukikaze**
        - **Yamato**
        - **CS/SA5**
        - **Z-10ME**
        - **Z-10A**
        - **MiG-29 Sniper**
        - **Leopard 1A2**
        - **RN Roma**
        - **Fokker D.XXI** (France / Netherlands)
        - **NF-5A** (France / Netherlands)
        - **MSC**
        - **Leopard 2 LES** (France / Netherlands)
        - **VTB-10**
        - **Richelieu**
        - **Saab F-35** (Sweden / Denmark)
        - **F/A-18C MLU 2** (Sweden / Finland)
        - **M24DK** (Sweden / Denmark)
        - **EldE 98**
        - **SPYDER AIO**

- #### Changes:

    - Update "Leviathans" changes (all folders have been adjusted accordingly):
        - **SC-1**: Statcard name → **Curtiss-Wright Corporation | SC-1 Seahawk**.
        - **RAH-66** → **YRAH-66A (2000)**. Statcard name → **Boeing Rotorcraft Systems + Sikorsky Aircraft | Helicopter, Reconnaissance/Attack, YRAH-66A Comanche (2000)**.
        - **Sherman (Hell)** → **M4A3E8(76)W "Hell"**. Statcard name → **United States Army Ordnance Department | G-104 | Tank, Medium, M4A3E8(76)W Sherman "Hell"**.
        - **Hellcat (Hell)** → **M18 GMC "Hell"**. Statcard name → **General Motors' Buick Motor Division | G-163 | Carriage, Motor, 76mm Gun, M18 "Hellcat" "Hell"**.
        - **Skink (Hell)** → **Skink "Hell"**. Statcard name → **Canadian Ministry of Munitions and Supply, Army Engineering Design Branch + Waterloo Manufacturing Company | Tank, Anti-Aircraft, 20mm, Quad, Skink "Hell"**.
        - **Hell on Wheels** (folder) → **"Hell on Wheels"**.
        - **T86** → **T86 GMC (early)**. Statcard name → **General Motors' Buick Motor Division / United States Army Ordnance Department | Carriage, Motor, Amphibious, 76mm Gun, T86 (early)**.
        - **CLAWS (TADS)** → **M1097A2 (AN/MPQ-64)**. Statcard name → **Raytheon Technologies Corporation | M1097A2 High Mobility Multipurpose Wheeled Vehicle (AN/MPQ-64 Sentinel)**.
        - **CLAWS (TEL)** → **M1097A2 (SLAMRAAM)**. Statcard name → **Raytheon Technologies Corporation | M1097A2 High Mobility Multipurpose Wheeled Vehicle (Surface-Launched Advanced Medium-Range Air-to-Air Missile)**.
        - **CLAWS** (folder) → **M1097A2 (AN/MPQ-64) / (SLAMRAAM)**.
        - **PT-95** → **USS PT-95**. Statcard name → **Huckins Yacht Corporation | Huckings 78'-class Motor Torpedo Boat | USS PT-95**.
        - **USS Iowa** → **USS Iowa (BB-61)**. Statcard name → **Brooklyn Navy Yard / Hunters Point Naval Shipyard | Iowa-class Battleship | USS Iowa (BB-61) (1945)**.
        - **C-3604** → **Flz. C-3604**. Statcard name → **Eidgenössisches Flugzeugwerk | Flugzeug C-3604**.
        - **Hunter F.58A (1971)** (Germany / Switzerland) → **Hunter Mk. 58A**. Statcard name → **Hawker Siddeley Aviation | Hunter Mk. 58A**.
        - **Mirage *IIIS C.70** (Germany / Switzerland) → **Mirage III S C.70**. Statcard name → **Avions Marcel Dassault / Eidgenössisches Flugzeugwerk | Mirage III S C.70 "MIRO"**.
        - **F-5E** (Germany / Switzerland): Statcard name → **Northrop Corporation F-5-21 | F-5E Tiger II**.
        - **F/A-18C** (Germany / Switzerland): Statcard name → **McDonnell Douglas Corporation Model 267 / Schweizer Flugzeuge und System | F/A-18C Hornet**.
        - **F/A-18C Late** (Germany / Switzerland) → **F/A-18C (Upgrade 25)**. Statcard name → **McDonnell Douglas Corporation Model 267 / Schweizer Flugzeuge und System / Boeing Defense, Space & Security | F/A-18C Hornet (Upgrade 25)**.
        - **IRIS-T SLM (TADS)** → **LV IRIS-T SLM (Radarfahrzeug)**. Statcard name → **Diehl Defence | Luftverteidigungssysteme IRIS-T SLM auf Lkw 15t mil gl Kat 1 A1.1 (Radarfahrzeug)**.
        - **IRIS-T SLM (TEL)** → **LV IRIS-T SLM (Startfahrzeug)**. Statcard name → **Diehl Defence | Luftverteidigungssysteme IRIS-T SLM auf Lkw 15t mil gl Kat 1 A1.1 (Startfahrzeug)**.
        - **IRIS-T SLM** (folder) → **LV IRIS-T SLM (Radarfahrzeug) / (Startfahrzeug)**.
        - **Gneisenau**: Statcard name → **Deutsche Werke Kiel / Deutsche Werke Gotenhafen | Schlachtschiff Klasse Scharnhorst | Gneisenau (1943)**.
        - **Bismarck**: Statcard name → **Blohm & Voss | Schlachtschiff Klasse Bismarck | Bismarck**.
        - **Carrier** (it's the Admiral Kuznyeczov) → **Admiral Flota Sovyetskogo Soûza Kuznyeczov**. Statcard name → **Čyernomorskij sudostroityel'nyj zavod | Tâžëlyj Avianyesuŝij Kryejsyer Proyekt 1143.5 Kryečyet | Admiral Flota Sovyetskogo Soûza Kuznyeczov**.
        - **L-39ZA Albatros** → **L-39ZA**. Statcard name → **Aero Vodochody | L-39ZA Albatros**.
        - **IS-1 ('45)** → **IS-1 "In May 1945"**. Statcard name → **Kirovskij zavod | Ob""yekt 237 | IS-1 obr. 1943 g. "In May 1945"**.
        - **T-34-85 ('45)** → **T-34-85 (Sep, 1944) "In May 1945"**. Statcard name → **Ural'skij tankovyj zavod №183 | Ob"yekt 35 | T-34-85 obr. 1944 g. (September, 1944) "In May 1945"**.
        - **Hanomag ('45)** → **m.S.P.W. D (M.G. 151 S) "In May 1945"**. Statcard name → **Hannoversche Maschinenbau | mittlerer Schützenpanzerwagen Ausf. D mit 2cm Drilling M.G. 151 S (Sd.Kfz. 251/21) "In May 1945"**.
        - **In May 1945** (folder) → **"In May 1945"**.
        - **T-72B3M** → **T-72B3A**. Statcard name → **Ural'skij vagonostroityel'nym zavodom imyeni F. È. Dzyeržinskogo | Ob"yekt 184-5 | T-72B3A obr. 2024 g.**. There are a lot of T-72B3M variants, and Gaijin added exactly none of them. What Gaijin calls the T-72B3 is actually the T-72B3M obr. 2016 g., and what they are calling the T-72B3M is actually the T-72B3A obr. 2024 g. *sigh*...
        - **Sevastopol** → **Syevastopol'**. Statcard name → **Sudostroityel'nyj zavod № 200 imyeni 61 kommunara | Proyekt 69I | Tâžyelyye kryejsyer tipa Kronštadt | Syevastopol'**.
        - **Sovetsky Soyuz** → **Sovyetskij Soûz**. Statcard name → **Zavod № 189 imyeni Ordžonikidzye | Proyekt 23 | Linyéjnyj korábl' tip Sovyetskij Soûz | Sovyetskij Soûz**.
        - **Firefly (Overlord)** → **Sherman, Mk. Vc "Echoes of Overlord"**. Statcard name → **United States Army Ordnance Department + Royal Ordnance Factory Nottingham | Tank, Medium, Sherman, Mk. Vc "Firefly" "Echoes of Overlord"**.
        - **Avenger (Overlord)** → **Avenger, Mk. I "Echoes of Overlord"**. Statcard name → **Birmingham Railway Carriage and Wagon Company | 17-pdr, Self-Propelled, A.30, Avenger, Mk. I "Echoes of Overlord"**.
        - **Crusader AA (Overlord)** → **Crusader, Mk. III, A.A., Mk. II "Echoes of Overlord"**. Statcard name → **Nuffield Mechanizations and Aero | Tank, Cruiser, Mk. VI, A.15, Crusader, Mk. III, A.A., Mk. II "Echoes of Overlord"**.
        - **Echoes of Overlord** (folder) → **"Echoes of Overlord"**.
        - **Badger** → **Badger SV**. Statcard name → **Denel Land Systems | Badger Section Variant**.
        - **MTB-460** → **HMS MTB 460**. Statcard name → **British Power Boat Co. | BPB 72 ft-class | HMS MTB 460**.
        - **HMS Vanguard** → **HMS Vanguard (23)**. Statcard name → **John Brown & Co. | Vanguard-class | HMS Vanguard (23)**.
        - **F-2A** → **F-2A-MIT (C10)**. Statcard name → **General Dynamics Corporation F-16 Agile Falcon / Mitsubishi Jū Kōgyō | F-2A-MIT (C10 Rotto)**.
            - Japanese package: Statcard name → **General Dynamics Corporation F-16 Agile Falcon / 三菱重工業 | F-2A-MIT (C10ロット)**.
        - **F-2A ADTW** → **XF-2A-MIT (Hi Kai Ji Dan)**. Statcard name → **General Dynamics Corporation F-16 Agile Falcon / Mitsubishi Jū Kōgyō | XF-2A-MIT (Hikō Kaihatsu Jikken Dan)**.
            - Japanese package: Statcard name → **General Dynamics Corporation F-16 Agile Falcon / 三菱重工業 | XF-2A-MIT (飛行開発実験団)**.
        - **Tan-SAM kai (TADS)** → **81 Shiki (C) Sha Tō Sō**: Statcard name → **Gijutsu Kenkyū Honbu + Tōshiba | 81 Shiki Tankyorichi Taikū Yūdōdan C Gata Shageki Tōsei Sōchi "Shōto Arō"**
            - Japanese package: Short name → **81式 (C) 射統装**. Statcard name → **技術研究本部 + 東芝 | 81式短距離地対空誘導弾C型射撃統制装置「ショートアロー」**.
        - **Tan-SAM kai (TEL)** → **81 Shiki (C) Kadaibu**: Statcard name → **Gijutsu Kenkyū Honbu + Tōshiba | 81 Shiki Tankyorichi Taikū Yūdōdan C Gata Kadaibu "Shōto Arō"**
            - Japanese package: Short name → **81式 (C) 架台部**. Statcard name → **技術研究本部 + 東芝 | 81式短距離地対空誘導弾C型架台部「ショートアロー」**.
        - **Tan-SAM Kai** (folder) → **81 Shiki (C) Sha Tō Sō / (C) Kadaibu**.
            - Japanese package: Name → **81式 (C) 射統装 / 架台部**
        - **IJN Yukikaze** → **Yukikaze**. Statcard name → **Sasebo Kaigun Kōshō / Kure Kaigun Kōshō | Ittō Kuchikukan | Kagerō Gata Kuchikukan (F-49) | Yukikaze (1943)**.
            - Japanese package: Short name → **雪風**. Statcard name → **佐世保海軍工廠 / 呉海軍工廠 | 一等駆逐艦 | 陽炎型駆逐艦 (F-49) | 雪風 (1943)**.
        - **IJN Yamato** → **Yamato**. Statcard name → **Kure Kaigun Kōshō | Yamato Gata Senkan (A-140F6) | Yamato (1945)**.
            - Japanese package: Short name → **大和**. Statcard name → **呉海軍工廠 | 大和型戦艦 (A-140F6) | 大和 (1945)**.
        - **CS/SA5** → **CS/SA5 (2022)**. Statcard name → **Zhōngguó Nánfāng Gōngyè Jítuán Gōngsī + Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | CS/SA5 Xíng 30 Háomi Lún Shì Zì Háng Gāo Pào (2022)**.
        - **Z-10ME** → **Z10ME-02**. Statcard name → **Chānghé Fēijī Gōngyè (Jítuán) | Z10ME-02 Xíng Wuzhuāng Zhíshēngjī**.
        - **Z-10A** → **L/Z10 (2018)**. Statcard name → **Chānghé Fēijī Gōngyè (Jítuán) | L/Z10 Xíng Wuzhuāng Zhíshēngjī (2018)**. The "L/" is because of the current Chinese rework in development. That is going to be applied to more stuff later but this is new and I am going to get it right now.
        - **MiG-29 Sniper**: Statcard name → **Mikoấn i Guryévič / Aerostar + Elbit Systems | MiG-29 Sniper**.
        - **Leopard 1A2** (Italy) → **Leopard 1 A2**. Statcard name → **Krauss-Maffei Wegmann | Carro Armato da Combattimento Leopard 1 Versione A2**.
        - **RN Roma** → **Roma**. Statcard name → **Cantieri riuniti dell'Adriatico | Corazzata Classe Littorio | Roma (1943)**.
        - **Fokker D.XXI** (France / Netherlands) → **D.XXI-2**. Statcard name → **N.V. Koninklijke Nederlandse Vliegtuigenfabriek Fokker | D.XXI-2**.
        - **NF-5A** (France / Netherlands): Statcard name → **Canadair CL-226-1A10 | NF-5A Freedom Fighter**.
        - **MSC**: Statcard name → **GIAT Industries | Mulet Système Complet**.
        - **Leopard 2 LES** (France / Netherlands) → **Leopard 2A4 NL (OTCo)**. Statcard name → **Krauss-Maffei Wegmann | Gevechtstank, Rups, Leopard 2A4 NL met kanon 120 mm (Nederlandse Opleidingscommando)**.
        - **VTB-10** → **VTB 10**. Statcard name → **Ateliers et Chantiers de la Loire | Vedette Torpilleur VTB 10**.
        - **Richelieu**: Statcard name → **Arsenal de Brest / Brooklyn Navy Yard | Cuirassé de Classe Richelieu | Richelieu (1943)**.
        - **Saab F-35** (Sweden / Denmark) → **F-35 (WDNS)**. Statcard name → **Saab 35 XD | F-35 Draken (Weapon Delivery and Navigation System)**.
        - **F/A-18C MLU 2** (Sweden / Finland) → **HN (MLU 2)**. Statcard name → **McDonnell Douglas Corporation Model 267 / Patria | HN "Hornet" (Mid-Life Upgrade 2)**.
        - **M24DK** (Sweden / Denmark) → **M24**. Statcard name → **Cadillac Motor Car Division | G-200 | Tank, Light, M24 Chaffee**.
        - **EldE 98** → **elde 98 (Giraffe 1X)**. Statcard name → **BAE Systems Hägglunds | eldenhet 98 (Giraffe 1X)**.
        - **SPYDER AIO** → **SPYDER MFU AiO SR**. Statcard name → **Rafa'el Me'rkhot Leḥimah Mitḳadmot | SPYDER Missile Firing Unit All-in-One Short Range**.
    - **Kronštadt**: Statcard name → **Zavod № 194 | Proyekt 69 | Tâžyelyye kryejsyer tipa Kronštadt | Kronštadt**
    - **FlaRakRad 1 Roland** → **FlaRakRad 1 Roland**: Statcard name → **Rheinmetall MAN Military Vehicles | Flugabwehrraketenradwagen 1 Roland auf Lkw 15t mil gl Kat 1 A1**
    - **CCKW 353 (M1)**: Mid distance name → **CCKW 353 (M1)**. The mid distance name was previously **CCKW 353 (N1)** due to a typo.
    - **Mirage 2000 5F** → **Mirage 2000-5 F**.
    - **Leopard 1 A5** (Italy): Statcard name → **Krauss-Maffei Wegmann | Carro Armato da Combattimento Leopard 1 Versione A5**
    - **HN**: Statcard name → **McDonnell Douglas Corporation Model 267 / Patria | HN "Hornet"**
    - **81 Shiki (C)** → **81 Shiki (C) Kadaibu**: Statcard name → **Gijutsu Kenkyū Honbu + Tōshiba | 81 Shiki Tankyorichi Taikū Yūdōdan C Gata Kadaibu "Shōto Arō"**
        - Japanese package: Short name → **81式 (C) 架台部**. Statcard name → **技術研究本部 + 東芝 | 81式短距離地対空誘導弾C型架台部「ショートアロー」**.
    - **M4A3E8 (76) W HVSS** → **M4A3E8(76)W**: Statcard name → **United States Army Ordnance Department | G-104 | G-104 | Tank, Medium, M4A3E8(76)W Sherman**
    - **M18 GMC**: Statcard name → **General Motors' Buick Motor Division | G-163 | Carriage, Motor, 76mm Gun, M18 "Hellcat"**
    - **M18 GMC (805th TD.Bat.)**: Statcard name → **General Motors' Buick Motor Division | G-163 | Carriage, Motor, 76mm Gun, M18 "Hellcat" (805th Tank Destroyer Battalion) "Black Cat"**
    - **M18 GMC (M3)**: Statcard name → **General Motors' Buick Motor Division | G-163 | Carriage, Motor, 90mm Gun, M18 "Super Hellcat"**
    - **Skink** (USA / Canada & UK / Canada): Statcard name → **Canadian Ministry of Munitions and Supply, Army Engineering Design Branch + Waterloo Manufacturing Company | Tank, Anti-Aircraft, 20mm, Quad, Skink**
    - **Tiger E (früh) "Ostfront" / "Westfront" / Ostwind II "Ostfront"** folder → **"Two Fronts"** to match the new multi-vehicle packs added in update "Leviathans".
    - **M4A2 / A3E8** folder → **M4A2 / 3E8**.
    - **KPz M 41 (1964)** (Germany) → **KPz M 41 (1965)**.
    - **IS-1**: Statcard name → **Kirovskij zavod | Ob""yekt 237 | IS-1 obr. 1943 g.**
    - **Sherman, Mk. Vc**: Statcard name → **United States Army Ordnance Department + Royal Ordnance Factory Nottingham | Tank, Medium, Sherman, Mk. Vc "FireflyZ"**.
    - **Avenger, Mk. I**: Statcard name → **Birmingham Railway Carriage and Wagon Company | 17-pdr, Self-Propelled, A.30, Avenger, Mk. I**.
    - **Crusader, Mk. III, A.A., Mk. I**: Statcard name → **Nuffield Mechanizations and Aero | Tank, Cruiser, Mk. VI, A.15, Crusader, Mk. III, A.A., Mk. I**.
    - **Crusader, Mk. III, A.A., Mk. II**: Statcard name → **Nuffield Mechanizations and Aero | Tank, Cruiser, Mk. VI, A.15, Crusader, Mk. III, A.A., Mk. II**.
    - **Māruta Mk. 1** → **Mārut Mk. 1**. Schwa deletion rules can fuck right off, that shit is so many levels of ass (please Hindi ffs use a goddamn halant to denote it at least please).
    - **F-14A-65-GR** → **F-14A-110-GR**. Statcard name → **Grumman Aerospace Corporation G-303 | F-14A-110-GR Tomcat**.
    - **F-14B-150-GR**: Statcard name → **Grumman Aerospace Corporation G-303 | F-14B-150-GR Tomcat**.
    - **Ki 83 Kō** → **Ki 83**.
        - Japanese package: Short name → **キ83**.
    - **Marne** → **La Marne**. Statcard name → **Arsenal de Lorient | Aviso de 1re Classe | Aviso de Classe La Marne | La Marne (1925)**. While later in its service it was renamed to just Marne, it is in its 1925 fit where it was still named La Marne because the ship isn't named after the Marne River, it is named after the ship Marne which was named after the Marne River. The "La" in La Marne denotes it being named after the ship Marne.

### Weaponry:

- #### Additions:

    - Update "Leviathans" additions:
        - **AP/T** (some random menu text idk)
        - **AIM-9N**
        - **AIM-9X**
        - **AIM-9X Block 2**
        - **AIM-9X SAM**
        - **AIM-120C-5**
        - **AIM-120C-7**
        - **AIM-120 SAM**
        - **GBU-62 JDAM-ER**
        - **GBU-62 LJDAM-ER**
        - **GBU-64 JDAM-ER**
        - **12.7 mm M2HB machine gun** (another one)
        - **M61A2**
        - **20 mm XM301 cannon**
        - **16 inch/50 Mk.7 cannon**
        - **PGU-32**
        - **MK320**
        - **16 inch Mk.8 Mod.6 APCBC**
        - **Flz Lwf LL 63/75**
        - **Flz Lwf LL 64/79**
        - **Flz Lwf LL 97 AMRAAM**
        - **Flz Lwf LL 97 AMRAAM 120C-5**
        - **50 kg Sprengbombe**
        - **Drop tank (880 liters.)** (for the **Mirage III S C.70**)
        - **Fl.Mg.29**
        - **Beob.-Doppel.-Mg.29**
        - **FFK-HS-45**
        - **FMK-HS-45**
        - **Beob.-Doppel.-Mg.29**
        - **Flz Kan 65**
        - **Flz Kan 76**
        - **Flz Kan 92**
        - **20 mm MG151 autocannon**
        - **IRIS-T SLM SAM**
        - **IRIS-T SL**
        - **SC1000L2** (another one)
        - **40 mm HE-T**
        - **40 mm HE-T-PF**
        - **OFAB-100**
        - **OFAB-100MB**
        - **OFAB-100-110TU**
        - **PK**
        - **406 mm/50 B-37 cannon**
        - **76 mm HE-TF**
        - **406 mm SAPCBC patt.1928**
        - **406 mm APCBC patt.1928**
        - **7.62 mm SS-77 machine gun**
        - **30 mm Denel GI-30 cannon**
        - **5.25 inch/50 QF Mark I cannon**
        - **381 mm Mk.XXIIb SC APC**
        - **HERL 520 lb Mk.IN**
        - **1650 lb SNHE**
        - **4 inch HE**
        - **6 inch HE**
        - **JM61A2**
        - **460 mm/45 Type 94 gun**
        - **25 mm HET**
        - **155 mm Type 0 HE** (a new HE-TF one; in reality there is only 1 shell and it's an HE-TF shell but Gaijin added the no fuse and timed fuse as seperate versions for some reason)
        - **460 mm Type 0 common**
        - **460 mm Type 91 APCBC**
        - **AAM-3** (another one)
        - **AAM-4** (another one)
        - **ASM-1**
        - **ASM-2**
        - **Type 81C ARH** (it's another **SAM-1C**)
        - **Type 81 SAM-1C** (it's another launcher for the **SAM-1C**)
        - **30 mm PGZ-625 cannon**
        - **30 mm APT**
        - **30 mm HEI**
        - **30 mm PTFP**
        - **DTC10-30**
        - **FB-10A**
        - **FB-10 SAM**
        - **381 mm/50 Ansaldo-OTO cannon, mod.1934**
        - **Perforante mod.35**
        - **37 mm HE-T**
        - **381 mm Granata Perforante**
        - **380 mm/45 model 1935**
        - **203 mm OPF Mle 1936 APCBC**
        - **380 mm OEA Mle 1949 HE**
        - **380 mm OPF Mle 1936 APCBC**
        - **380 mm OPF Mle 1943 APCBC**
        - **Fuel** (for the **SEPR 844**)
        - **Smoke** (a new one so the **AMX 30 B2 BRENUS**'s smokes finally have a name)
        - **Rbs98 SAM**
        - **Python 5**
        - **I-Derby SR**
        - **SPYDER** (the launcher for the **SPYDER MFU AiO SR**)
        - **Drop tank (600 gal.)**
        - **Drop tank (275 gal.)**
        - **Drop tank (150 gal.)**
        - **Drop tank (50 gal.)**
        - **Drop tank (510 liters.)** (for the **F-35 (WDNS)**)
        - **Oktogel** (explosive type)
        - **TG-50** (explosive type)
        - **ARH+IOG+GNSS+DL**
        - **IR+IOG+GNSS+DL**
        - A bunch of new entires for shit that already exists:
            - **37 mm HE**
            - **37 mm AP-T**
            - **M61 shot**
            - **M594**
            - **Sprgr. L/4.5**
            - **Sprgr. 18**
            - **PzGr**
            - **SprGr**
            - **M-Gesch.**
            - **Pzsprgr.**
            - **40 mm HE-T**
            - **DM11A1**
            - **JATO**
            - **CFT** (unused)
            - **12-inch/52 pattern 1907 cannon**
            - **IAI**
            - **API-T**
            - **AP-I**
            - **T**
            - **14.5 mm AP-I(c)**
            - **API**
            - **OR-281U**
            - **BR-281U**
            - **I**
            - **30 mm HE-TF**
            - **40 mm HE-F**
            - **40 mm HE-TF**
            - **40 mm HEI-T**
            - **40 mm HE-VT**
            - **slpprj m/42**

- #### Changes:

    - Update "Leviathans" changes:
        - **AIM-9N**: Long name → **Air-Launched, Intercept-Aerial, Guided Missile, AIM-9N Sidewinder**.
        - **AIM-9X** → **AIM-9X-1 (OFS 8.212)**. Long name → **Air-Launched, Intercept-Aerial, Guided Missile, AIM-9X-1 Sidewinder (Operational Flight Software 8.212)**.
        - **AIM-9X Block 2** → **AIM-9X-2**. Long name → **Air-Launched, Intercept-Aerial, Guided Missile, AIM-9X-2 Sidewinder**.
        - **AIM-120C-5**: Long name → **Air-Launched, Intercept-Aerial, Guided Missile, AIM-120C-5 AMRAAM**.
        - **AIM-120C-7**: Long name → **Air-Launched, Intercept-Aerial, Guided Missile, AIM-120C-7 AMRAAM**.
        - SLAMRAAM launchers (there's a reason these are grouped together like this):
            - **AIM-120 SAM** → **Surface-Launched Advanced Medium-Range Air-to-Air Missile (AIM-120C-7)**.
            - **AIM-9X SAM** → **Surface-Launched Advanced Medium-Range Air-to-Air Missile (AIM-9X-2)**.
            - In real life, these are the same launcher: the SLAMRAAM. However, Gaijin has decided to count it as 2 seperate launchers for some incomprehensible reason (it's not a technical limitation because the **SPYDER** launcher can fire multiple missiles) and so I am forced to have 2 of them here.
        - **GBU-62 JDAM-ER** → **GBU-62(V)1/B**. Long name → **Bomb, Guided, GBU-62(V)1/B Joint Direct Attack Munition Extended Range**.
        - **GBU-62 LJDAM-ER** → **GBU-62(V)1/B LJDAM-ER**. Long name → **Bomb, Guided, GBU-62(V)1/B Laser Joint Direct Attack Munition Extended Range**.
        - **GBU-64 JDAM-ER** → **GBU-64(V)1/B**. Long name → **Bomb, Guided, GBU-64(V)1/B Joint Direct Attack Munition Extended Range**.
        - **12.7 mm M2HB machine gun** (another one) → **Browning Machine Gun, Caliber .50, HB, M2**.
        - **M61A2**: Long name → **Cannon, 20mm, M61A2**.
        - **20mm XM301 cannon** → **Cannon, 20mm, XM301**.
        - **16 inch/50 Mk.7 cannon** → **16"/50 Mk 7 Mod 0**.
        - **Flz Lwf LL 63/75** → **Flz.Lwf. LL 63/75**. Long name → **Flugzeug Lenkwaffe Luft-Luft 63/75 "SIWA"**.
        - **Flz Lwf LL 64/79** → **Flz.Lwf. LL 64/79**. Long name → **Flugzeug Lenkwaffe Luft-Luft 64/79 "FALCO"**.
        - **Flz Lwf LL 97 AMRAAM** → **Flz.Lwf. LL 97**. Long name → **Flugzeug Lenkwaffe Luft-Luft 97 "AMRAAM"**.
        - **Flz Lwf LL 97 AMRAAM 120C-5** → **Flz.Lwf. LL AMRAAM 120C-5**. Long name → **Flugzeug Lenkwaffe Luft-Luft AMRAAM 120C-5**.
        - **50 kg Sprengbombe**: Long name → **50 kg Sprengbombe**.
        - **PGU-32** → **PGU-32/U**.
        - **16 inch Mk.8 Mod.6 APCBC** → **16" A.P. Mk 8 Mod 6**.
        - **Flz Lwf LB 66** → **Flz.Lwf. LB 66**. Long name → **Flugzeug Lenkwaffe Luft-Boden 66 "NORAS"**.
        - **Fl.Mg.29** → **Flab.-Mg. 29**. Long name → **7,5mm Fliegerabwehr-Maschinengewehr 29**.
        - **Beob.-Doppel.-Mg.29** → **Flab.-D.-Mg. 29**. Long name → **7,5mm Fliegerabwehr-Doppel-Maschinengewehr 29**.
        - **FFK-HS-45** → **H.S.-Flz.F.Kan. 45**. Long name → **20 mm Hispano Suiza-Flugzeugflügelkanone 45**.
        - **FMK-HS-45** → **H.S.-Flz.M.Kan. 45**. Long name → **20 mm Hispano Suiza-Flugzeugmotorkanone 45**.
        - **Flz Kan 65** → **Flz.Kan. 65**. Long name → **30mm Flugzeug Kanone 65**.
        - **Flz Kan 76** → **Flz.Kan. 76**. Long name → **20mm Flugzeug Kanone 76**.
        - **Flz Kan 92** → **Flz.Kan. 92**. Long name → **20mm Flugzeug Kanone 92**.
        - **20 mm MG151 autocannon** → **2cm Maschinengewehr 151 Ausf. S**.
        - **IRIS-T SLM SAM** → **IRIS-T SLM Startgerät**.
        - **IRIS-T SL** → **IRIS-T SLM**.
        - **Sprgr. L/4.5** → **8,8cm Sprgr.Patr. L/4.5 (Kz)**.
            - Full Ammunition Names package: Name → **8,8cm Sprenggranate Patrone Ladung/4.5 (Kopfzunder)**.
        - **Sprgr. 18** → **3,7cm Sprgr.Patr. 18**.
            - Full Ammunition Names package: Name → **3,7cm Sprenggranate Patrone 18**.
        - **PzGr** → **3,7cm Pzgr.Patr. 18**.
            - Full Ammunition Names package: Name → **3,7cm Panzergranate Patrone 18**.
        - **SprGr** → **1,5cm Sprgr.Patr.Üb.o.Zerl.**.
            - Full Ammunition Names package: Name → **1,5cm Sprenggranate Patrone Übungs ohne Zerleger**.
        - **M-Gesch.** → **2cm M.Gesch.Patr.o.Zerl.**.
            - Full Ammunition Names package: Name → **2cm Minengeschoß Patrone ohne Zerleger**.
        - **Pzsprgr.** → **2cm Pzsprgr.Patr.L'spur.o.Zerl.**.
            - Full Ammunition Names package: Name → **2cm Panzersprenggranate Patrone Leuchtspur ohne Zerleger**.
            - This 1 belt for the new Soviet multi-vehicle pack **m.S.P.W. D (M.G. 151 S) "In May 1945"** took me 30 damn minutes to find. Shit like this is why this update is late. I hope you're fucking happy with me.
        - **40 mm HE-T** → **4cm Pzgr.Patr.L'spur.**.
            - Full Ammunition Names package: Name → **4cm Panzergranate Patrone Leuchtspur**.
        - **DM11A1** (the new text for the existing belt) → **DM 11 A1**.
        - **DM 23** (the new text for the existing belt) → **DM 23**.
        - **JATO** → **Flz.Sta.Rak. 69**. Long name → **Flugzeug Start Rakete 69**. Seriously, thank you to Theren for this one because it never would have gotten fixed otherwise.
        - **40 mm HE-T** → **M-DN51**.
        - **40 mm HE-T-PF**  **PFHE Mk 1**.
        - **SC1000L2** → **S.C. 1000 L2**. Long name → **Sprengbombe Cylindrisch 1000 L2**.
        - **OFAB-100** → **OFAB-100-120**. Long name → **OFAB-100-120**.
        - **OFAB-100MB** → **OFAB-100mB**. Long name → **OFAB-100mB**.
        - **OFAB-100-110TU**: Long name → **OFAB-100-110TU "Jupiter"**.
        - **OFAB-250-270**: Long name → **OFAB-250-270**.
        - **PK**: Long name → **6P6 | PK**.
        - **12-inch/52 pattern 1907 cannon** → **305-mm/52 obr. 1907 g.**.
        - **406 mm/50 B-37 cannon** → **406-mm/50 B-37 obr. 1937 g.**.
        - **76 mm HE-TF** → **OF obr. 1915 g.**.
        - **406 mm SAPCBC patt.1928** → **PB obr. 1915/28 gg.**.
        - **406 mm APCBC patt.1928** → **BR obr. 1915/28 gg.**.
        - **7.62 mm SS-77 machine gun** → **Denel Land Systems General Purpose Machine Gun SS77 Mk1**.
        - **30 mm Denel GI-30 cannon** → **Denel Land Systems Linkless CamGun EMAK 30 | GI-30**.
        - **5.25 inch/50 QF Mark I cannon** → **Gun, Q.F., 5.25-inch, Mk. I**.
        - **381 mm Mk.XXIIb SC APC** → **A.P.C., 15-inch, 6-crh., Mk. XXIIb**.
            - Full Ammunition Names package: Name → **Shell, B.L., A.P.C., 15-inch, 6-crh., Mk. XXIIb**.
        - **HERL 520 lb Mk.IN** → **H.E., R.L., 520-lb, Mk. I/N**. Long name → **Bomb, H.E., R.L., 520-lb, Mk. I/N**.
        - **1650 lb SNHE** → **H.E., S.N., 1650-lb**. Long name → **Bomb, H.E., S.N., 1650-lb**.
        - **JM61A2**: Long name → **JM61A2**.
        - **460 mm/45 Type 94 gun** → **45 Kōkei 94 Shiki 40 Senchimētoru Hō**. Long name → **45 Kōkei 94 Shiki 40 Senchimētoru Hō**. And yes, it being listed as 40 cm and not 46 cm is intentional.
            - Japanese package: Name & long name → **45口径94式40糎砲**.
        - **155 mm Type 0 HE** (the new HE-TF one) → **15.5 Sanchi 0 Shiki Tsūjō Dan (TF)**.
            - Japanese package: Name → **15.5糎0式通常弾 (TF)**.
        - **460 mm Type 0 common** → **46 Sanchi 0 Shiki Tsūjō Dan**.
            - Japanese package: Name → **46糎0式通常弾**.
        - **460 mm Type 91 APCBC** → **46 Sanchi 91 Shiki Tekkō Dan**.
            - Japanese package: Name → **46糎91式徹甲弾**.
        - **AAM-3**: Long name → **90 Shiki Sora Taikū Yūdōdan | AAM-3**.
            - Japanese package: Long name → **90式空対空誘導弾 | AAM-3**.
        - **AAM-4**: Long name → **99 Shiki Sora Taikū Yūdōdan | AAM-4**.
            - Japanese package: Long name → **99式空対空誘導弾 | AAM-4**.
        - **ASM-1**: Long name → **80 Shiki Sora Taikan Yūdōdan | ASM-1**.
            - Japanese package: Long name → **80式空対艦誘導弾 | ASM-1**.
        - **ASM-2**: Long name → **93 Shiki Sora Taikan Yūdōdan | ASM-2**.
            - Japanese package: Long name → **93式空対艦誘導弾 | ASM-2**.
        - **Type 81C ARH** (it's another **SAM-1C**) → **SAM-1C (ARH)**.
        - **Type 81 SAM-1C** (it's another launcher for the **SAM-1C**) → **81 Shiki Tankyorichi Taikū Yūdōdan C Gata Hassha Sōchi "Shōto Arō"**.
            - Japanese package: Long name → **81式短距離地対空誘導弾C型発射装置「ショートアロー」**.
            - As an aside, it's file name is weapons/160mm_sam_1c_*slave*_launcher_user_cannon which is... yikes...
        - **30 mm PGZ-625 cannon** → **630 Xíng 30 Háomi Gāoshè Jīguān Pào**.
        - **30 mm HEI** (for the **CS/SA5 (2022)**) → **CS/BAH06-30**.
            - Full Ammunition Names package: Name → **CS/BAH06 Shì 30 Háomi Ahāshāng Bàopò Ránshāo Dàn**.
        - **30 mm APT** (for the **CS/SA5 (2022)**) → **3UBR6 (3BR6)**.
        - **30 mm PTFP** (for the **CS/SA5 (2022)**) → **CS/BAE05-30**.
            - Full Ammunition Names package: Name → **CS/BAE5 Xíng 30 Háomi Dìng Jù Yùzhì Pòpiàn Dàn**.
        - **DTC10-30** → **L/DTC10-30**.
            - Full Ammunition Names package: Name → **L/DTC10 Shì 30 Háomi Chuānjiǎdàn**.
        - **FB-10** → **L/FB10**.
            - Full Ammunition Names package: Name → **L/FB10 Dì Duì Kōng Dǎodàn**.
        - **FB-10A** → **L/FB10A**.
            - Full Ammunition Names package: Name → **L/FB10A Dì Duì Kōng Dǎodàn**.
        - **FB-10 SAM** → **L/FB10 Dì Duì Kōng Daodàn Fāshè Chē**.
        - **381 mm/50 Ansaldo-OTO cannon, mod.1934** → **Cannone Ansaldo-O.T.O. da 381/50 modello 1939**.
        - **Perforante mod.35** → **Granata perforante da 20 mod. 35**.
            - Full Ammunition Names package: Name → **Cartoccio granata perforante da 20 modello 1935**.
        - **381 mm Granata Perforante** → **Granata perforante da 381/50**.
            - Full Ammunition Names package: Name → **Cartoccio granata perforante da 381/50**.
        - **381 mm Palla APCBC** → **Palla perforante da 381/50**.
            - Full Ammunition Names package: Name → **Cartoccio palla perforante da 381/50**.
        - **100 mm/45 model 1930** → **Canon de 100 mm/45 Mle. 1930**. Long name → **Canon de 100 mm/45 modèle 1930**
        - **380 mm/45 model 1935** → **Canon de 380 mm/45 Mle. 1935**. Long name → **Canon de 380 mm/45 modèle 1935**
        - **100 mm OEA Mle 1928 HE-TF** → **100 mm OEA Mle. 1928**.
            - Full Ammunition Names package: Name → **100 mm Obus Explosif en Acier modèle 1928**.
        - **152 mm OEA Mle 1936 HE-TF** → **152 mm OEA Mle. 1936**.
            - Full Ammunition Names package: Name → **152 mm Obus Explosif en Acier modèle 1936**.
        - **203 mm OPF Mle 1936 APCBC** → **203 mm OPf(K) RC Mle. 1936**.
            - Full Ammunition Names package: Name → **203 mm Obus de Perforation dispositif K de Rupture Coiffé modèle 1936**.
        - **380 mm OEA Mle 1949 HE** → **380 mm OEA Mle. 1949**.
            - Full Ammunition Names package: Name → **380 mm Obus Explosif en Acier modèle 1949**.
        - **380 mm OPF Mle 1936 APCBC** → **380 mm OPf(K) RC Mle. 1936**.
            - Full Ammunition Names package: Name → **380 mm Obus de Perforation dispositif K de Rupture Coiffé modèle 1936**.
        - **380 mm OPF Mle 1943 APCBC** → **380 mm OPf(K) RC Mle. 1943**.
            - Full Ammunition Names package: Name → **380 mm Obus de Perforation dispositif K de Rupture Coiffé modèle 1943**.
        - **Smoke** (a new one so the **AMX 30 B2 BRENUS**'s smokes finally have a name) → **GALIX 13**. Long name → **GALIX 13**.
        - **Rbs 98** → **lvrb 98**.
            - Full Ammunition Names package: Name → **luftvärnsrobot 98**.
        - **slpprj m/42** → **20 mm sk ptr m/42 slpprj m/42**.
            - Full Ammunition Names package: Name → **20 mm skarp patron m/42 spårljuspansarprojektil m/42**.
        - **Python 5** → **Piton 5 SR**. Long name → **Piton 5 Short Name**.
        - **Drop tank (600 gal.)** → **Drop tank (600 gal)**. This is not a full rename, just a formatting change.
        - **Drop tank (275 gal.)** → **Drop tank (275 gal)**. This is not a full rename, just a formatting change.
        - **Drop tank (150 gal.)** → **Drop tank (150 gal)**. This is not a full rename, just a formatting change.
        - **Drop tank (50 gal.)** → **Drop tank (50 gal)**. This is not a full rename, just a formatting change.
        - **Drop tank (510 liters.)** → **Drop tank (50 L)**. This is not a full rename, just a formatting change.
        - **Drop tank (880 liters.)** → **RP 825**.
        - **ARH+IOG+GNSS+DL** → **ARH + IOG + GNSS + DL**.
        - **IR+IOG+GNSS+DL** → **IR + IOG + GNSS + DL**.
    - **Gun, 90mm, M54**: Caliber tag corrected from 20 mm to 90 mm.
    - **10,5 cm kanon stridsvagn 101**: Caliber tag corrected from 84 mm to 105 mm.
    - **10,5 cm kanon stridsvagn 104**: Caliber tag corrected from 84 mm to 105 mm.
    - **10,5 cm kanon stridsvagn 105**: Caliber tag corrected from 84 mm to 105 mm.
    - **20 mm automatkanon m/45B**: Caliber tag corrected from 12.7 mm to 20 mm.
    - **UB**: Type tag corrected from ACNN to MG.
    - **UBK**: Type tag corrected from ACNN to MG.
    - **UBT**: Type tag corrected from ACNN to MG.
    - **UBS**: Type tag corrected from ACNN to MG.
    - **GAU-19/A**: Type tag corrected from RCNN to MG.
    - **FN MAG 60-40**: Caliber tag corrected from 7.92 mm to 7.62 mm. One of them that was mistakenly called just the **FN MAG** has also been corrected to the **FN MAG 60-40**.
    - **Flz.Lwf. LL 63**: Long name → **Flugzeug Lenkwaffe Luft-Luft 63 "SIWA"**
    - **Flz.Lwf. LL 63/80**: Long name → **Flugzeug Lenkwaffe Luft-Luft 63/80 "SIWA"**
    - **Flz.Lwf. LB 82**: Long name → **Flugzeug Lenkwaffe Luft-Boden 82 "MAVERICK"**
    - **81 Shiki Tankyorichi Taikū Yūdōdan C Gata "Shōto Arō"** → **81 Shiki Tankyorichi Taikū Yūdōdan C Gata Hassha Sōchi "Shōto Arō"**.
        - Japanese package: Name → **81式短距離地対空誘導弾C型発射装置「ショートアロー」**.
    - **93 Shiki Kinkyorichi Taikū Yūdōdan "Kurōzudo Arō"** → **93 Shiki Kinkyorichi Taikū Yūdōdan Hassha Sōchi "Kurōzudo Arō"**.
        - Japanese package: Name → **93式近距離地対空誘導弾発射装置「クローズドアロー」**.
    - The type tag has been removed from the **SAM-1C** and **SAM-3** because it was in the short names by mistake
    - **Rbs98 SAM** → **Diehl Defence ML-98 | luftvärnsrobotsystem 98**.
    - **M61**: Long name → **Cannon, 20mm, M61 Vulcan**
    - **M61A1**: Long name → **Cannon, 20mm, M61A1 Vulcan**
    - **Shell, A.P., Mk. V** → **A.P., 6-pr. 6-cwt., Mk. V**. The Full Ammunition Names package name has remained the same.
    - **Shell, H.E.T., Mk. I** → **H.E.T., 6-pr. 6-cwt., Mk. I**. The Full Ammunition Names package name has remained the same.
    - **155 mm/60 3rd Year Type cannon** → **60 Kōkei 3 Nen Shiki 15.5 Sanchi Hō**.
        - Japanese package: Name → **60口径3年式15.5糎砲**.
    - **155 mm Type 0 HE** → **15.5 Sanchi 0 Shiki Tsūjō Dan**.
        - Japanese package: Name → **15.5糎0式通常弾**.
    - **155 mm Type 91 APHE** → **15.5 Sanchi 91 Shiki Tekkō Dan**.
        - Japanese package: Name → **15.5糎91式徹甲弾**.
    - **45-36АН** → **45-36AN**. This is not a proper rename, this is just correcting the "АН" part which Gaijin left in Russian characters.
    - **4 cm Bofors Flak 28 cannon** → **4cm Flugabwehrkanone 28**.
    - **40 mm/39 Vickers-Terni mod.1915/1917, Modif.1930 automatic cannon** → **Cannone Vickers-Terni da 40/39 modello 1915/1917**.
    - **BK 27**: Long name → **Bordkanone 27**.
    - Corrected the mass tags for the **SPICE 1000** and **SPICE 2000**.

### Modifications:

- #### Additions:

    - Update "Leviathans" additions:
        - All new weapons added in "Leviathans" have had their modifications added accordingly.
        - **FAB-250/Mk82**
        - **FAB-500/Mk83**
        - **Gun pod PK-3**
        - **Mk82/GBU-38/62**
        - **Mk83/Mk84**
        - **Mk84/GBU-31/64**
        - **SPICE 2000/GBU-31/64**

- #### Changes:

    - Update "Leviathans" changes:
        - All new weapons added in "Leviathans" have had their modifications adjusted accordingly.
        - **FAB-250/Mk82** → **FAB-250M-62 / Mk 82 Mod 0**.
        - **FAB-500/Mk83** → **FAB-500M-62 / Mk 83 Mod 0**.
        - **Gun pod PK-3** → **PK-3**.
        - **Mk82/GBU-38/62** → **Mk 82 Mod 0 / GBU-38(V)1/B / 62(V)1/B**.
        - **Mk83/Mk84** → **Mk 83 Mod 0 / 84 Mod 0**.
        - **Mk84/GBU-31/64** → **Mk 84 Mod 0 / GBU-31(V)1/B / 64(V)1/B**.
        - **SPICE 2000/GBU-31/64** → **SPICE 2000 / GBU-31(V)1/B / 64(V)1/B**.
    - All other weapons changed in this update have had their modifications adjusted accordingly
    - **GBU-54(V)1/B** → **GBU-54(V)1/B / 62(V)1/B LJDAM-ER**.

### Engines:

- #### Additions:

    - Update "Leviathans" additions:
        - **Cummins** (manufacturer)
        - **Navistar** (manufacturer)
        - **MAN** (manufacturer)
        - **Ivchenko** (manufacturer)
        - **Orenda** (manufacturer)
        - **Saurer** (manufacturer)
        - **MaxxForce 13**
        - **ISBe 285**
        - **YS-2**
    - **HSWL 295** (forgot to add this forever ago)

- #### Changes:

    - Update "Leviathans" changes:
        - **Navistar** (manufacturer) → **Navistar International Corporation**.
        - **MAN** (manufacturer) → **MAN Truck & Bus**.
        - **Ivchenko** (manufacturer) → **Zaporožskoye mašinostroityel'noye konstruktorskoye bûro "Progryess" imyeni akadyemika A. G. Ivčyenko**.
        - **Orenda** (manufacturer) → **Orenda Engines**.
        - **Saurer** (manufacturer) → **Adolph Saurer**.
        - **ISBe 285** → **ISBe6.7 285**. Why did I get involved in renaming engines? These little fuckers have no rhyme or reason.
        - **YS-2** → **Flugmotor YS-2**.

### Sensors:

- #### Additions:

    - Update "Leviathans" additions:
        - **AN/AAS-38B**
        - **AN/APG-60**
        - **AN/APG-61**
        - **AN/MPQ-64**
        - **CR**
        - **AN/ALR-56A**
        - **AN/AAQ-33**
        - **TRML-4D**
        - **L-370-5**
        - **Arena-M**
        - **J/AAQ-2**
        - **J/APG-1**
        - **J/APG-2**
        - **Type 81 TA**
        - **PGZ-625 TA**
        - **PGZ-625 TT**
        - **DIRCM** (unnamed (as in, the name isn't publically known) DIRCM for the **Z10ME-02**)
        - **Giraffe 1X**
        - **exMHR**

- #### Changes:
    
    - Update "Leviathans" changes: 
        - **AN/AAS-38B**: Long name → **AN/AAS-38B NITE Hawk**.
        - **AN/MPQ-64** → **AN/MPQ-64 Sentinel**.
        - **CR** → **Comanche Radar**.
        - **AN/AAQ-33**: Long name → **AN/AAQ-33 Sniper Advanced Targeting Pod**.
        - **TRML-4D** → **TRML 4D**.
        - **L-370-5** → **L-370-5L**.
        - **Arena-M** → **KAZ Aryena-M**.
        - **J/AAQ-2**: Long name → **J/AAQ-2**.
        - **Type 81 TA** → **81 Shiki Tankyorichi Taikū Yūdōdan C Gata Ta Kinō Rēdā**.
            - Japanese package: Name → **81式短距離地対空誘導弾C型多機能レーダー**.
        - **DIRCM** → **LDIRCM**.
        - **exMHR** → **Enhanced & Extended Multi-Mission Hemispheric Radar**.
    - Formatting corrected for the **M-82FN** engine.

### Maps:

- #### Changes:

    - Minor file changes and removing unneeded quotations; no affect on appearance ingame.

## 1.12.05 - 22-05-2025

### General

- #### Additions:

    - **HF-24**
    - Added 1 new loading tip:
        - General: 0
        - Air: 0
        - Ground: 1
        - Naval: 0

### Vehicles:

- #### Changes:

    - **HF-24** → **Māruta Mk. 1**. Long name → **Hindusthān Ēyaronāṭiksa Limiṭeḍ HF-24 | Māruta Mk. 1**.
    - **PAO Kompaniâ Sukhoj** added as the manufacturer to the **Su-27**.
    - **Chéngdū Fēijī Gōngyè Jítuán** added as the manufacturer to the **J10A**.
    - **Nakajima Hikōki** added as the manufacturer to the **M7N1-J Kō**. It existed in the Japanese package but was left out of the standard mod by mistake.
    - **Aconit (K 58)**: Long name → **Ailsa Shipbuilding Company | Corvette de Classe Flower | Aconit (K 58)**.
    - **Arras (AS)**: Long name → **Arsenal de Brest | Aviso de 1re Classe | Aviso de Classe Arras | Arras (AS)**.
    - **Amiens (7)**: Long name → **Société Nouvelle des Forges et Chantiers de la Méditerranée / Arsenal de Cherbourg | Aviso de 1re Classe | Aviso de Classe Arras | Amiens (7) (1940)**.
    - **Marne**: Long name → **Arsenal de Lorient | Aviso de 1re Classe | Aviso de Classe Marne | Marne (1925)**.
    - **Dunkerque**: Long name → **Arsenal de Brest | Cuirassé de Classe Dunkerque | Dunkerque (1939)**.
    - **Strasbourg**: Long name → **Ateliers et Chantiers de la Loire | Cuirassé de Classe Dunkerque | Strasbourg (1942)**.
    - **Scharnhorst**: Long name → **Kriegsmarinewerft Wilhelmshaven | Schlachtschiff Klasse Scharnhorst | Scharnhorst (1943)**.
    - **Hunter Mk. 58A (80/2)**: Long name → **Hawker Siddeley Aviation | Hunter Mk. 58A (Hunter 80/2)**.

### Weaponry:

- #### Additions:

    - **SNEB type 23** (a new one for the **Māruta Mk. 1**)
    - **Nasser 240**
    - **OFL 105 G2**
    - **L52A1**
    - **Drop tank (100 gal.)** (for the **Māruta Mk. 1**)

- #### Changes:

    - **SNEB type 23** → **SNEB F1 Type 23**.
    - **SNEB type 26** (in files but unused) → **SNEB F1 Type 26P**.
    - **Nasser 240** → **Naṣr 240**.
    - **Drop tank (100 gal.)** → **Drop tank (100 gal)**.

### Modifications:

- #### Additions:

    - **Matra T10 121**

### Sensors:

- #### Changes:

    - **N001K** radar → **RLPK-27K Myeč**.

### Engines:

- #### Additions:

    - **Orpheus MK.703**

- #### Changes:

    - **Orpheus MK.703** → **Orpheus Mk. 703**.

### Decals & decorations:

- #### Changes:

    - Corrected the description of the **Emblem of Ṭayeset 107 (1971-2005)** decal to include the squadron's name in Hebrew.

## 1.12.04 - 10-05-2025

### General:

The basic infrastructure has been added for modifying the names and descriptions of decals and skins, and in the future, potentially more content in the regional files. Other mods, notably [leroyonly's](https://github.com/leroyonly/warthunder-lang), have previously figured out how to edit the regional files using the adding files method that this mod, as well as [InFerNos1's mod](https://www.nexusmods.com/warthunder/mods/2162), [leroyonly's mod](https://github.com/leroyonly/warthunder-lang), and the [Localization Overhaul Project](https://live.warthunder.com/post/1135601/en/) use. That method involves breaking the base reference to the regional file and then re-referencing it to a custom file. Leroyonly taught me how to do this. However, this comes with an issue: it means things need to be added to the mod's regional file every time a new decal is added or event starts or anything. This would mean a mod update every few days, something this mod cannot sustain. However, this mod is now the first to figure out how to modify the regional files with the adding files method while avoiding that issue. It is done by still breaking the original regional reference by setting it a fake file, but then you re-reference the original regional file in `locTable` with `file:t` instead of `regional:t`. Then you add your own file on top of it as normal.

You do not need to actually know how this works. I am including this in here in case you are curious. The point is that it is now possible to edit decal and skin names while avoiding the previously present issues.

- #### Additions:

    - Added new 2 loading tips:
        - General: 1
        - Air: 0
        - Ground: 0
        - Naval: 1

### Vehicles:

- #### Additions:

    - **T-34-85 "Partisan"**

- #### Changes:

    - **T-34-85 "Partisan"** → **T-34-85 (Sep, 1944) (64-â Gv.T.Br.)**. Long name → **Ural'skij tankovyj zavod №183 | Ob"yekt 35 | T-34-85 obr. 1944 g. (September, 1944) (64-â gvardyejskaâ tankovaâ brigada)**.
    - British helicopter rework:
        - **Scout A.H. Mk. 1**: Long name → **Westland Helicopters Sprite | Scout A.H. Mk. 1**.
        - **Wasp H.A.S. Mk. 1**: Long name → **Westland Helicopters Sprite | Wasp H.A.S. Mk. 1**.
        - **Wessex H.U. Mk. 5**: Long name → **Sikorsky Aircraft Corporation S-58 / Westland Helicopters | Wessex H.U. Mk. 5**.
        - **Lynx A.H. Mk. 1**: Long name → **Westland Helicopters WG.13 | Lynx A.H. Mk. 1**.
        - **G-LYNX** → **G-Lynx**. Long name → **Westland Helicopters WG.13 G-Lynx**.
        - **Apache A.H. Mk. 1**: Long name → **Boeing Rotorcraft Systems / AugustaWestland | Apache A.H. Mk. 1**.
    - US bluewater fleet rework:
        - **USS Litchfield (DD-336)**: Long name → **Mare Island Naval Shipyard | Clemson-class Destroyer | USS Litchfield (DD-336) (1922)**.
        - **USS Barker (DD-213)**: Long name → **Cramp Shipbuilding / Mare Island Naval Shipyard | Clemson-class Destroyer | USS Barker (DD-213) (1942)**.
        - **USS Welborn C. Wood (DD-195)**: Long name → **Newport News Shipbuilding and Dry Dock Company / Mare Island Naval Shipyard | Clemson-class Destroyer | USS Welborn C. Wood (DD-195) (1922)**.
        - **USS Aylwin (DD-355)**: Long name → **Philadelphia Naval Shipyard / Mare Island Naval Shipyard | Farragut-class Destroyer | USS Aylwin (DD-355) (1942)**.
        - **USS Allan M. Sumner (DD-692)**: Long name → **Federal Shipbuilding and Drydock Company | Allen M. Sumner-class Destroyer | USS Allen M. Sumner (DD-692)**.
        - **USS Gearing (DD-710)**: Long name → **Federal Shipbuilding and Drydock Company | Gearing-class Destroyer | USS Gearing (DD-710)**.
        - **USS Frank Knox (DD-742)**: Long name → **Bath Iron Works | Gearing-class Destroyer | USS Frank Knox (DD-742)**.
        - **USS Bagley (DD-386)**: Long name → **Norfolk Naval Shipyard | Bagley-class Destroyer | USS Bagley (DD-386)**.
        - **USS Fletcher (DD-445)**: Long name → **Federal Shipbuilding and Drydock Company | Fletcher-class Destroyer | USS Fletcher (DD-445)**.
        - **USS Cowell (DD-547)**: Long name → **Bethlehem Shipbuilding Corporation, Terminal Island, California | Fletcher-class Destroyer | USS Cowell (DD-547)**.
        - **USS Bennion (DD-662)**: Long name → **Boston Naval Shipyard | Fletcher-class Destroyer | USS Bennion (DD-662)**.
        - **USS Mitscher (DL-2)**: Long name → **Bath Iron Works | Mitscher-class Destroyer Leader | USS Mitscher (DL-2)**.
        - **USS Wilkinson (DL-5)**: Long name → **Fore River Shipyard / Long Beach Naval Shipyard | Mitscher-class Destroyer Leader | USS Wilkinson (DL-5) (1958)**.
        - **USS Porter (DD-356)**: Long name → **New York Shipbuilding Corporation / Long Beach Naval Shipyard | Porter-class Destroyer | USS Porter (DD-356) (1939)**.
        - **USS Moffett (DD-362)**: Long name → **Fore River Shipyard / Charleston Naval Shipyard | Porter-class Destroyer | USS Moffett (DD-362) (1942)**.
        - **USS Phelps (DD-360)**: Long name → **Fore River Shipyard / Charleston Naval Shipyard | Porter-class Destroyer | USS Phelps (DD-360) (1944)**.
        - **USS Somers (DD-381)**: Long name → **Federal Shipbuilding and Drydock Company | Somers-class Destroyer | USS Somers (DD-381)**.
        - **USS Davis (DD-395)**: Long name → **Bath Iron Works | Somers-class Destroyer | USS Davis (DD-395)**.
        - **USS Raleigh (CL-7)** → **USS Raleigh (CL-7) (1932)**. Long name → **Fore River Shipyard | Omaha-class Light Cruiser | USS Raleigh (CL-7) (1932)**.
        - **USS Memphis (CL-13)** → **USS Raleigh (CL-7) (1942)**. Long name → **Fore River Shipyard / Mare Island Naval Shipyard | Omaha-class Light Cruiser | USS Raleigh (CL-7) (1942)**.
        - **USS Detroit (CL-8)**: Long name → **Fore River Shipyard / Mare Island Naval Shipyard | Omaha-class Light Cruiser | USS Detroit (CL-8) (1942)**.
        - **USS Atlanta (CL-51)**: Long name → **Federal Shipbuilding and Drydock Company | Atlanta-class Light Cruiser | USS Atlanta (CL-51)**.
        - **USS Portland (CA-33)**: Long name → **Fore River Shipyard / Mare Island Naval Shipyard | Portland-class Heavy Cruiser | USS Portland (CA-33) (1943)**.
        - **USS Pensacola (CA-24)**: Long name → **Brooklyn Navy Yard | Pensacola-class Heavy Cruiser | USS Pensacola (CA-24)**.
        - **USS Northampton (CA-26)**: Long name → **Fore River Shipyard / Pearl Harbor Naval Shipyard and Intermediate Maintenance Facility | Northampton-class Heavy Cruiser | USS Northampton (CA-26) (1940)**.
        - **USS New Orleans (CA-32)**: Long name → **Brooklyn Navy Yard / Mare Island Naval Shipyard | New Orleans-class Heavy Cruiser | USS New Orleans (CA-32) (1945)**.
        - **USS Helena (CL-50)**: Long name → **Brooklyn Navy Yard / Mare Island Naval Shipyard | Brooklyn-class Light Cruiser | USS Helena (CL-50) (1942)**.
        - **USS Brooklyn (CL-40)**: Long name → **Brooklyn Navy Yard | Brooklyn-class Light Cruiser | USS Brooklyn (CL-40)**.
        - **USS Fargo (CL-106)**: Long name → **New York Shipbuilding Corporation | Fargo-class Light Cruiser | USS Fargo (CL-106)**.
        - **USS Roanoke (CL-145)**: Long name → **New York Shipbuilding Corporation | Worcester-class Light Cruiser | USS Roanoke (CL-145)**.
        - **USS Cleveland (CL-55)**: Long name → **New York Shipbuilding Corporation | Cleveland-class Light Cruiser | USS Cleveland (CL-55)**.
        - **USS North Dakota (BB-29)**: Long name → **Fore River Shipyard | Delaware-class Battleship | USS North Dakota (BB-29) (1917)**.
        - **USS Wyoming (BB-32)**: Long name → **William Cramp & Sons Ship & Engine Building Company / Philadelphia Naval Shipyard | Wyoming-class Battleship | USS Wyoming (BB-32) (1927)**.
        - **USS Arkansas (BB-33)**: Long name → **New York Shipbuilding Corporation / Norfolk Naval Shipyard | Wyoming-class Battleship | USS Arkansas (BB-33) (1942)**.
        - **USS Pittsburgh (CA-72)**: Long name → **Fore River Shipyard / Norfolk Naval Shipyard | Baltimore-class Heavy Cruiser | USS Pittsburgh (CA-72) (1953)**.
        - **USS Baltimore (CA-68)**: Long name → **Fore River Shipyard | Baltimore-class Heavy Cruiser | USS Baltimore (CA-68)**.
        - **USS Newport News (CA-148)**: Long name → **Newport News Shipbuilding and Dry Dock Company / Norfolk Naval Shipyard | Des Moines-class Heavy Cruiser | USS Newport News (CA-148) (1968)**.
        - **USS Des Moines (CA-134)**: Long name → **Fore River Shipyard | Des Moines-class Heavy Cruiser | USS Des Moines (CA-134)**.
        - **USS Texas (BB-35)**: Long name → **Newport News Shipbuilding and Dry Dock Company / Brooklyn Navy Yard | New York-class Battleship | USS Texas (BB-35) (1945)**.
        - **USS Arizona (BB-39)**: Long name → **Brooklyn Navy Yard / Puget Sound Naval Shipyard and Intermediate Maintenance Facility | Pennsylvania-class Battleship | USS Arizona (BB-39) (1938)**.
        - **USS Nevada (BB-36)**: Long name → **New York Shipbuilding Corporation / Fore River Shipyard | Nevada-class Battleship | USS Nevada (BB-36) (1944)**.
        - **USS Tennessee (BB-43)**: Long name → **Brooklyn Navy Yard / Puget Sound Naval Shipyard and Intermediate Maintenance Facility | Tennessee-class Battleship | USS Tennessee (BB-43) (1943)**.
        - **USS Alaska (CB-1)**: Long name → **New York Shipbuilding Corporation | Alaska-class Large Cruiser | USS Alaska (CB-1)**.
        - **USS Mississippi (BB-41)**: Long name → **Newport News Shipbuilding and Dry Dock Company / Pearl Harbor Naval Shipyard and Intermediate Maintenance Facility | New Mexico-class Battleship | USS Mississippi (BB-41) (1945)**.
    - **Ram, Mk.II "B"** → **Ram, Mk. II "B"** (this was a typo).
    - **Su-27SM** → **Su-27SM3**. Long name → **PAO Kompaniâ Sukhoj | izd. T-10SM3 | Su-27SM3**. It has **AL-31FM1** engines, the **L-150 Pastyel'** RWR, 12 hardpoints instead of 10, and the **RPLK-27VEŠ** radar, making it the SM3.

### Engines:

- #### Changes:

    - **Ishikawa-Harima** manufacturer → **Ishikawajima Harima Jū Kōgyō**.
        - Japanese package: Short name → **石川島播磨重工業株式会社**.
    - **Mitsubishi** manufacturer → **Mitsubishi Jū Kōgyō**.
        - Japanese package: Short name → **三菱重工業**.
    - **Mitsubishi Automotive Industry Company** manufacturer → **Mitsubishi Jidōsha Kōgyō**.
        - Japanese package: Short name → **三菱自動車工業株式会社**.
    - **TF40-801A** → **TF40-IHI-801A**.
    - **10ZG32WT** → **10ZG 32WT**.
    - **J79-IHI-11** → **J79-IHI-11A**.

### Sensors:

- #### Changes:

    - **SPO-32 Pastyel' | L-150** RWR → **L-150 Pastyel'**. **SPO-32** is a fictional name.
    - **N001** radar → **RLPK-27 Myeč**.
    - **N001VEP** radar → **RLPK-27VEŠ Myeč-M**.

### Decals & decorations:

- #### Changes:

    - Note: All decals with transliterated names have descriptions with the English meanings.
    - **"Winged Tiger" emblem** decal → **Emblem of Ṭayeset 107 (1971-2005)**.
    - **"We won!" decal** → **"My pobyedili! Victory is ours!" poster**.
    - **"Victory is ours" text** decal → **"Pobyeda za nami." text**.
    - **"Victory over Berlin" text** decal → **"Pobyeda nad Byerlinom" decal**.

## 1.12.03 - 26-04-2025

### Vehicles:

- #### Additions:

    - **T-44(FM)**
    - **Amiens**

- #### Changes:

    - **T-44(FM)** → **T-44 №1**. Long name → **Ural'skij tankovyj zavod №183 imyeni Komintyerna | Ob"yekt 136 | T-44 №1**.
    - **Amiens** → **Amiens (7)**. Long name → **Société Nouvelle des Forges et Chantiers de la Méditerranée / Arsenal de Cherbourg | Aviso de 1re Classe | Aviso Classe Arras | Amiens (7) (1940)**.
    - **Arras (AS)**: Long name → **Arsenal de Brest | Aviso de 1re Classe | Aviso Classe Arras | Arras (AS)**.
    - **F3D-1**: Long name → **Douglas Aircraft Company D-561 | F3D-1 Skyknight**.
    - **Ram, Mk. II (early)** (UK / Canada & USA / Canada) → **Ram, Mk. II "B"**. Long name → **Montreal Locomotive Works | Tank, Cruiser, Ram, Mk. II "B"**. It's actually the second of 4 configurations, none of which had official names, but Mk. IIA, B, C, and D were what railway workers called it.
    - **Ram, Mk. II (3.7-inch)** (UK / Canada) → **Ram, Mk. II (O.Q.F., 3.7-inch, Mk. II)**. Long name → **Montreal Locomotive Work | Tank, Cruiser, Ram, Mk. II (Gun, O.Q.F., 3.7-inch, Mk. II)**.
    - Changes to SEAD event launchers so the short names aren't overly long in the killfeed:
        - **Konstruktorskoye bûro №1 | ZRK SM-90** → **SM-90**
        - **Spyeczial'noye konstruktorskoye bûro №197 | P-12 "Yenisyej"** → **P-12**
    - **Typhoon F.B. Mk. Ib (Mar 1943)** → **Typhoon F.B. Mk. Ib (Mar, 1943)**.
    - **Sudostroityel'nyj zavod № 194 imyeni Marti** manufacturer → **Sudostroityel'nyj zavod №194 imyeni Marti**.
    - **Ural'skij zavod transportnogo mašinostroyeniâ im. Â.M. Svyerdlova** manufacturer → **Ural'skij zavod transportnogo mašinostroyeniâ imyeni Â.M. Svyerdlova**.
    - **Omskij Zavod im. Lyenina, Zavod №174** manufacturer → **Omskij zavod №174 imyeni Lyenina**.
    - **Stalingradskij Traktornyj Zavod im. F.È. Dzyeržinskogo** manufacturer → **Stalingradskij traktornyj zavod imyeni F.È. Dzyeržinskogo**.
    - **TKA №164**: Long name → **Sudostroityel'nyj zavod №194 imyeni Marti | Torpyednyj katyer proyekt 103, Tip SM-4 | TKA №164**.
    - **VLT 1**: Long name → **Société des Constructions navales de Meulan | Vedette Lance Torpille VLT 1**.
    - **VLT 2**: Long name → **Société des Constructions navales de Meulan | Vedette Lance Torpille VLT 2**.

### Weaponry:

- #### Additions:

    - **37 mm/70 model 1935**
    - **37 mm OEA Mle 1935**

- #### Changes:

    - **37 mm/70 model 1935** → **Canon antiaérien de 37 mm/70 Mle. 1935**. Long name → **Canon antiaérien de 37 mm/70 modèle 1935**.
    - **37 mm OEA Mle 1935** → **37 mm OEA Mle. 1935**.
        - Full Ammunition Names package: → **37 mm Obus Explosif en Acier modèle 1935**
    - **Mk. 101** (originally **MK 101** but it was mistakenly renamed **Mk. 101** by a find and replace) → **M.K. 101**. Long name → **Maschinenkanone 101**.
    - **30 mm Mk. 103 cannon** (originally **MK 103** but it was mistakenly renamed **Mk. 103** by a find and replace) → **Maschinenkanone 103**.
    - **30 mm Mk. 103 cannon (secondary)** (originally **MK 103** but it was mistakenly renamed **Mk. 103** by a find and replace) → **Maschinenkanone 103**.
    - **30 mm Mk. 108 cannon** (originally **MK 108** but it was mistakenly renamed **Mk. 108** by a find and replace) → **Maschinenkanone 108**.
    - **30 mm Mk. 108 cannon (secondary)** (originally **MK 108** but it was mistakenly renamed **Mk. 108** by a find and replace) → **Maschinenkanone 108**.

### Loading screens & profile backgrounds:

- #### Additions:

    - **T-44 First Modification** (loading screen)
    - **T-44(FM)** (profile background)

- #### Changes:

    - **T-44 First Modification** loading screen → **T-44 №1**.
    - **T-44(FM)** profile background → **T-44 №1**.
    - **Wiesel 1 A4 MK20, Wiesel 1 A2 TOW, and LeFlaSys Ozelot** loading screen → **Wiesel 1 A4 MK, Wiesel 1 A2 TOW, and leFlaSys Ozelot**.
    - **VBCI 2 (MCT-30), VBM Freccia C/C, and BTR-80A** loading screen → **VBCI MK2 (MCT-30), VBM Freccia C/C, and BTR-80A**.
    - **Su-34** loading screen → **Su-34NVO**.
    - **F-4F KWS LV** loading screen → **F-4F KWS-LV**.
    - **IJN Yamashiro** loading screen → **Yamashiro**.
    - **10 TK** loading screen → **10TK**.
    - **Rooikat Mk. 1D** loading screen → **Rooikat Mk1D**.
    - **F-4C-25-MC Phantom** loading screen → **F-4C-24-MC Phantom II**.
    - **AH-1S Cobra (FMC)** loading screen → **AH-1S Cobra (MC) (CN)**.
    - **IJN Furutaka and IJN Yugumo** loading screen → **Furutaka and Yūgumo**.
    - **T-2 (late)** loading screen → **T-2 (1979)**.
    - **USSR Ground Forces** loading screen → **Soviet Ground Forces**.
    - **Tiger E (früh) and Fw 190 D-9 vs T-34-85** loading screen → **Tiger E (früh) and Fw 190 D-9 vs T-34-85 (Sep, 1944)**.
    - **T-34-85 vs Panther D** loading screen → **T-34-85 (Sep, 1944) vs Panther D**.
    - **T-34-85 and La-5-41** loading screen → **T-34-85 (Sep, 1944) and La-5-41**.
    - **T-34-85 and Il-2M (NS-37) vs Pz.Kpfw. IV F2** loading screen → **T-34-85 (Sep, 1944) and Il-2M (NS-37) vs Pz.Kpfw. IV F2**.
    - **Centurion, Mk. I* and Typhoon Mk. Ib (Mar 1943) vs Panther F** loading screen → **Centurion, Mk. I* and Typhoon Mk. Ib (Mar, 1943) vs Panther F**.

## 1.12.02 - 17-04-2025

### General:

- I would like to welcome czartraktheprotogen to the mod team! czartraktheprotogen has been working on the F-4 Phantom IIs and has been a massive help on figuring out the confusing nightmare hellspawn of satan that is this thing's production history.

### Vehicles:

- #### Additions:

    - **Meteor FR.9** (Israel)
    - **F-4E Phantom II** (new one for the upcoming SEAD test event)
    - **AH-1F** (new one for the upcoming SEAD test event)
    - **MiG-21bis** (new one for the upcoming SEAD test event)
    - **SM-90 SAM S-75 launcher** (for the upcoming SEAD test event)
    - **P-12 SAM S-75 acquisition radar** (for the upcoming SEAD test event)

- #### Changes:

    - **Meteor FR.9** (Israel) → **Meteor F.R. Mk. 9**. Long name → **Gloster Aircraft Company G.41L | Meteor F.R. Mk. 9**.
    - **Meteor F. Mk. 8** (UK & Israel): Long name → **Gloster Aircraft Company G.41K | Meteor F. Mk. 8**.
    - **Meteor F. Mk. 8** (France / Belgium): Long name → **Gloster Aircraft Company G.41K / Avions Fairey | Meteor F. Mk. 8**.
    - **Meteor F. Mk. 3**: Long name → **Gloster Aircraft Company G.41D | Meteor F. Mk. 3**.
    - **Meteor F. Mk. 3 (EE337)**: Long name → **Gloster Aircraft Company G.41D | Meteor F. Mk. 3 (EE337) (Derwent Mk. 5)**.
    - **Meteor F. Mk. 3/4 (EE360)**: Long name → **Gloster Aircraft Company G.41E | Meteor F. Mk. 3/4 (EE360) (Derwent Mk. 5)**.
    - **Meteor F. Mk. 4**: Long name → **Gloster Aircraft Company G.41G | Meteor F. Mk. 4**.
    - **Meteor N.F. Mk. 13** (Israel): Long name → **Gloster Aircraft Company G.47 / Armstrong Whitworth | Meteor N.F. Mk. 13**.
    - **ML 345**: Long name → **Diesel Constructors / U.S. Naval Base No. 18 | Fairmile Type B-class | HMS ML 345 (1943)** (the refit location was added).
    - F-4 Phantom rework:
        - **F-4C-25-MC** → **F-4C-24-MC**. Long name → **McDonnell Aircraft Corporation Model 98DJ | F-4C-24-MC Phantom II**.
        - **F-4E Phantom II** (new one for the upcoming SEAD test event) → **F-4E-48-MC**.
        - **F-4E-48-MC** (tech tree and SEAD event): Long name → **McDonnell Douglas Corporation Model 98HO | F-4E-48-MC Phantom II**.
        - **F-4E-48-MC** (Israel): Long name → **McDonnell Douglas Corporation Model 98HO | F-4E-48-MC Ḳurnas**.
        - **F-4F-59-MC** (Germany): Long name → **McDonnell Douglas Corporation Model 98NQ | F-4F-59-MC**.
        - **F-4F-63-MC (PR)** (Germany) → **F-4F-59-MC (PR)**. Long name → **McDonnell Douglas Corporation Model 98NQ | F-4F-59-MC (Peace Rhine (Stage 2))**.
        - **F-4F KWS-LV** (Germany): Long name → **McDonnell Douglas Corporation Model 98NQ | F-4F Kampfwertsteigerung Luftverteidigung**.
        - **F-4J-34-MC** → **F-4J-46-MC**. Long name → **McDonnell Douglas Corporation Model 98NC | F-4J-46-MC Phantom II**.
        - **F-4S-33-MC**: Long name → **McDonnell Douglas Corporation Model 98 | F-4S-33-MC Phantom II**.
        - **Phantom F.G. Mk. 1**: Long name → **McDonnell Douglas Corporation Model 98FB / British Aerospace Corporation | Phantom F.G. Mk. 1**.
        - **Phantom F.G.R. Mk. 2**: Long name → **McDonnell Douglas Corporation Model 98KD / British Aerospace Corporation | Phantom F.G.R. Mk. 2**.
        - **Phantom F. Mk. 3**: Long name → **McDonnell Douglas Corporation Model 98NC / Naval Air Rework Facility | Phantom F. Mk. 3**.
        - **F-4EJ-MIT** → **F-4EJ-MIT (C3)**: Long name → **McDonnell Douglas Corporation Model 98MB / Mitsubishi Jū Kōgyō | F-4EJ-MIT "Fantomu" (C3 Rotto)**.
            - Japanese package: Long name → **McDonnell Douglas Corporation Model 98MB / 三菱重工業 | F-4EJ-MIT「ファントム」(C3ロット)**.
        - **F-4EJ-MIT (Hi Kai Ji Dan)** → **F-4EJ-MIT (C3) (Hi Kai Ji Dan)**: Long name → **McDonnell Douglas Corporation Model 98MB / Mitsubishi Jū Kōgyō | F-4EJ-MIT "Fantomu" (C3 Rotto) (Hikō Kaihatsu Jikken Dan)**.
            - Japanese package: **F-4EJ-MIT (飛開実団)** → **F-4EJ-MIT (C3) (飛開実団)**. Long name → **McDonnell Douglas Corporation Model 98MB / 三菱重工業 | F-4EJ-MIT「ファントム」(C3ロット) (飛行開発実験団)**.
        - **F-4EJ-MIT Kai**: Long name → **McDonnell Douglas Corporation Model 98MB / Mitsubishi Jū Kōgyō | F-4EJ-MIT Kai "Fantomu"**.
            - **- Japanese package: Long name → **McDonnell Douglas Corporation Model 98MB / 三菱重工業 | F-4EJ-MIT改「ファントム**.
    - **AH-1F**: Long name → **Bell Helicopter Textron Model 209 | Helicopter, Attack, AH-1F Cobra**.
    - **MiG-21bis**: Long name → **OKB Mikoâna i Guryeviča | izd. 75 | MiG-21bis**.
    - **SM-90 SAM S-75 launcher** → **Konstruktorskoye bûro №1 | ZRK SM-90**.
    - **P-12 SAM S-75 acquisition radar** → **Spyeczial'noye konstruktorskoye bûro №197 | P-12 "Yenisyej"**.
    - **SNR-75 SAM S-75 target tracking radar** → **SNR-75** (unable to find manufacturer).
    - **F-16C-50-CF CCIP (2007)** → **F-16C-50-CF (CCIP) (2007)**: Long name → **F-16C-50-CF Fighting Falcon (Common Configuration Implementation Program) (2007)**.

### Weaponry:

- The new Full Ammunition Names package has been released. It currently only applies to 4 rounds, but will apply to more types of ammunition going forward, including the upcoming British weaponry rework that is currently in its sourcing phase. Certain ammunition names, especially those that list the cartridge seperately, either have shortened forms that do not fully describe the ammunition, or in the case of British ammuniton, do not have shortened forms at all. The base mod will have names shortened to be as accurate as they can while still short, but in the case of British ammuniton, the shortened forms will have to be ahistorical. The new Full Ammunition Names package will contain the complete names for ammunition. This is because, unlike with missiles and bombs, the game does not have long and short names for ammunition for guns.

- #### Additions:

    - **Zuni Mk34 (Smoke)** (for the upcoming SEAD test event)
    - **SM-90 SAM S-75 launcher** (for the upcoming SEAD test event)
    - **V-759** (for the upcoming SEAD test event)

- #### Changes:

    - **Belgische 5.7cm Kanone** → **Belgische 5,7cm Kanone**.
    - **Matériel de 75 mm Mle 1897** → **Matériel de 75 mm modèle 1897**.
    - **6-pr., Steel Shell, Mk. XIII** → **Shell, A.P., Mk. V**
        - Full Ammunition Names package: → **Cartridge, Q.F., 6-pr., Cordite M.D., Steel Shell, Mk. XIV (Shell, Q.F., A.P., 6-pr. 6-cwt., Mk. V)**.
    - **6-pr., Common Shell, Mk. III** → **Shell, H.E.T., Mk. I**.
        - Full Ammunition Names package: → **Cartridge, Q.F., 6-pr., Cordite M.D., Common Shell, Mk. III (Shell, Q.F., H.E.T., 6-pr. 6-cwt., Mk. I)**.
    - **5,7cm Gr.m.P. (P.)** → **5,7cm Gr.m.P.**.
        - Full Ammunition Names package: → **5,7cm Granate mit Panzerkopf**.
    - **5,7cm Gr. (P.)** → **5,7cm Gr.**.
        - Full Ammunition Names package: → **5,7cm Granate**.
    - **20 mm Rh202 cannon** → **Rheinmetall Rh202 | MK 20 DM 6 A1**.
    - **Gun-Launcher, 152mm, M81** → **Gun-Launcher, 152mm, M81E1**.
    - **7.92 mm BESA machine gun** → **Gun, Machine, Besa, 7.92-mm, Mk. III\***.
    - **Hispano Mk. I** → **Gun, Automatic, Hispano, 20-mm, Mk. I**.
    - **Hispano Mk. II** → **Gun, 20mm, Hispano, Mk. II**. Short name (only on the tutorial one) → **Hispano, Mk. II**.
    - **Hispano Mk. V** → **Gun, 20mm, Hispano, Mk. V**.
    - **Zuni Mk34 (Smoke)** → **5-inch FFAR, Mk 16 Mod 0 (Mk 34 Mod 0)**. Long name → **Rocket Motor, 5-inch FFAR, Mk 16 Mod 0 (Rocket Head, 5-inch, Mk 34 Mod 0 (Smoke WP))**.
    - **SM-90 SAM S-75 launcher** → **ZRK SM-90**.
    - **V-759**: Long name → **ZUR 5Ya23 | V-759**.
    - **5-inch FFAR Mk 32 Mod 0** → **5-inch FFAR, Mk 16 Mod 0 (Mk 32 Mod 0)**. Long name → **Rocket Motor, 5-inch FFAR, Mk 16 Mod 0 (Rocket Head, 5-inch, Mk 32 Mod 0 (ATAP))**.

### Sensors:

- #### Changes:
 
    - All pulse doppler radars that are not also PESA or AESA and currently have type tags have had their type tags changed from **RDR** to **RDR-PD**. This changed applies to the following radars:
        - **AN/APG-59**
        - **AN/APG-59U**
        - **AN/APG-63**
        - **AN/APG-63 (Programmable Signal Processor)**
        - **AN/APG-63(V)1**
        - **AN/APG-65(GY)**
        - **AN/APG-65Q**
        - **AN/APG-66**
        - **AN/APG-66(V)1**
        - **AN/APG-66(V)3**
        - **AN/APG-66(V)5**
        - **AN/APG-66(V)7**
        - **AN/APG-66(V)9**
        - **AN/APG-67**
        - **AN/APG-70**
        - **AN/APG-70I**
        - **AN/APG-76**
    - **AN/APQ-120** → **AN/APQ-120(V)5**.

## 1.12.01 - 03-04-2025

### General:

- #### Additions:

    - Added new loading tips (6 total: 2 general, 2 air, 1 ground, 1 naval)

### Vehicles:

- #### Additions:

    - "The Great War" additions:
        - **Artillery** (AI)
        - **MG08** (AI)
        - **Hotchkiss Mle 1909** (AI)
        - **Garford** (USSR & UK (only for the event gamemode for the UK))
        - **Garford-Beute** (Germany)
        - **Beutepanzer IV**
        - **A7V**
        - **Mark V**
        - **St-Chamond** (France & UK (only for the event gamemode for the UK))
        - **Zeppelin**
        - **Fokker D.VII**
        - **SPAD S.XIII**
        - **H.P.12**
    - **AMC/H.35/FCM** group
    - **PA-200** added as the **Panavia Aircraft** manufacturer designation for the following vehicles:
        - **Tornado G.R. Mk. 1**
        - **Tornado G.R. Mk. 4**
        - **Tornado F. Mk. 3** (UK & Italy)
        - **Tornado F. Mk. 3 (AOP)**
        - **A-200A**
        - **A-200A (1995)**
        - **IDS-Tornado (MFG)**
        - **IDS-Tornado (WTD 61)**
        - **IDS-Tornado (ASSTA 3)**
    - **EF-2000** added as the **Eurofighter Jagdflugzeug** manufacturer name for the following vehicles:
        - **Eurofighter (T2 B10)**
        - **F-2000A (T2 B15)**
        - **Typhoon F.G.R. Mk. 4**

- #### Changes:

    - "The Great War" changes:
        - **MG08** → **MG 08**. Long name → **Maschinengewehr 08**.
        - **Garford** (USSR & UK (UK one is event gamemode only)): Long name → **Garford Motor Truck Company / Putilovskij zavod | Bronirovannyj 4-tonnyj avtomobil' "Garford"**.
        - **Garford-Beute** (Germany) → **Pzw. Garford (Beute)**. Long name → **Garford Motor Truck Company / Putilovskij zavod | Panzerwagen Garford (Beute)**.
        - **Beutepanzer IV** → **s.Kpfw. (Beute)**. Long name → **William Foster & Co. | schwerer Kampfwagen (Beute)**.
        - **A7V** → **s.Kpfw. A7V**. Long name → **Daimler Motoren Gesellschaft | schwerer Kampfwagen A7V**.
        - **Mark V** → **Mk. V (Male)**. Long name → **Metropolitan Amalgamated Railway Carriage and Wagon Company | Tank, Mk. V (Male)**.
        - **St-Chamond** → **St.-Chamond Mle. 1918**. Long name → **Compagnie des forges et aciéries de la marine et d'Homécourt | Char d'assaut Saint-Chamond modèle 1918**.
        - **Zeppelin** → **L 30**. Long name → **Luftschiffbau Zeppelin LZ 62 | Militärluftschiff Typ R | L 30**.
        - **Fokker D.VII** → **D.VII**. Long name → **Fokker-Flugzeugwerke | D.VII**.
        - **SPAD S.XIII** → **S.XIII**. Long name → **Société pour l'aviation et ses dérivés | S.XIII**.
        - **H.P.12** → **O/400**. Long name → **Handley Page Aircraft Company H.P.12 | O/400**.
    - British coastal fleet rework:
        - **MTB-1 (1)** → **HMS MTB 7**. Long name → **British Power Boat Co. | BPB 60 ft-class | HMS MTB 7**.
        - **MTB-1 (2)** → **HMS MTB 16**. Long name → **British Power Boat Co. | BPB 60 ft-class | HMS MTB 16**.
        - **Fairmile A (ML100)** → **HMS ML 100**. Long name → **Woodnutt & Co. / Bembridge Harbour | Fairmile Type A-class | HMS ML 100 (1940)**.
        - **Fairmile B (ML345)** → **HMS ML 345**. Long name → **Diesel Constructors | Fairmile Type B-class | HMS ML 345 (1943)**.
        - **Fairmile C (312)** → **HMS MGB 312**. Long name → **Woodnutt & Co. | Fairmile Type C-class | HMS MGB 312**.
        - **Fairmile C (332)** → **HMS MGB 332**. Long name → **James A. Silver | Fairmile Type C-class | HMS MGB 332**.
        - **Fairmile D (697)** → **HMS MTB 697**. Long name → **Woodnutt & Co. | Fairmile Type D-class | HMS MTB 697**.
        - **Fairmile D (601)** → **HMS MGB 601**. Long name → **Tough Bros | Fairmile Type D-class | HMS MGB 601**.
        - **Fairmile D (617)** → **HMS MGB 617**. Long name → **William Osbourne | Fairmile Type D-class | HMS MGB 617**.
        - **Fairmile D (5001)** → **HMS MTB 5001**. Long name → **Woodnutt & Co. | Fairmile Type D-class | HMS MTB 5001**.
        - **LCS(L)(2) 257** → **HMS LCS(L)(2) 257**. Long name → **Austins of East Ham | Fairmile Type H-class | HMS LCS(L)(2) 257**.
        - **MGB-61** → **HMS MGB 61**. Long name → **British Power Boat Co. | BPB 70 ft-class | HMS MGB 61**.
        - **MTB Vosper (1)** → **HMS MTB 23**. Long name → **Vosper & Co. | Vosper 70 ft-class | HMS MTB 23**.
        - **MTB Vosper (2)** → **HMS MTB 234**. Long name → **Vosper & Co. | Vosper 72 ft-class | HMS MTB 234**.
        - **HMS ML 1383** → **HMS HDML 1383**. Long name → **Anderson Rigden & Perkins | HDML-class | HMS HDML 1383**.
        - **Dark Adventurer (FPB1101)** → **HMS Dark Adventurer (P 1101)**. Long name → **Saunders-Roe | Dark-class | HMS Dark Adventurer (P 1101)**.
        - **Dark Aggressor (FPB1102)** (Standard & Twitch drop) → **HMS Dark Aggressor (P 1102)**. Long name → **Saunders-Roe | Dark-class | HMS Dark Aggressor (P 1102)**.
        - **HMS Liscomb (T285)** → **HMS Orsay (J 450) (Q.F., 4-inch, Mk. V)**. Long name → **Cochrane & Sons | Isles-class | HMS Orsay (J 450) (Gun, Q.F., 4-inch, Mk. V)**. Gaijin bade an awful hybrid of one of the danlayer-fit Isles-classes, most likely HMS Orsay, with an unshielded version of the armament from a Dance-class, a subclass of the Isles-class, grafted onto it.
        - **HMCS Brantford (K218)** → **HMCS Brantford (K 218)**. Long name → **Midland Shipyards / Cockatoo Island Dockyard | Flower-class | HMCS Brantford (K 218) (1944)**.
        - **MGB-75** → **MGB 75**. Long name → **British Power Boat Co. | BPB 72 ft-class | HMS MGB 75**.
        - **HMS Gay Archer (P1041)** → **HMS Gay Archer (P 1041)**. Long name → **Vosper & Co. | Gay-class | HMS Gay Archer (P 1041)**.
        - **SGB Grey Goose (S309)** → **HMS Grey Goose (S 309)**. Long name → **J. Samuel White & Co. | SGB-class | HMS Grey Goose (S 309)**.
        - **SGB Grey Fox (S304)** → **HMS Grey Fox (S 304)**. Long name → **Yarrow & Co. | SGB-class | HMS Grey Fox (S 304)**.
        - **MTB-422** → **HMS MTB 422**. Long name → **Higgins Industies | Higgins 78'-class | HMS MTB 422**.
        - **HMAS Arrow (P88)** → **HMAS Arrow (P 88)**. Long name → **John Walker & Co. | Attack-class | HMAS Arrow (P 88)**.
        - **HMAS Fremantle (FCPB 203)**: Long name → **Brooke Marine | Fremantle-class | HMAS Fremantle (FCPB 203)**.
        - **LÉ Orla (P 41)** → **L.É. Orla (P 41)**. Long name → **Hall, Russell & Co. / Cork Dockyard | Peacock-class | L.É. Orla (P 41) (2008)**.
        - **HMS Peacock (P239)** → **HMS Peacock (P 239)**. Long name → **Hall, Russell & Co. | Peacock-class | HMS Peacock (P 239)**.
        - **HMS Whitby (F36)** → **HMS Whitby (F 36)**. Long name → **Cammell Laird & Co. | Whitby-class | HMS Whitby (F 36)**.
        - **HMS Blackpool (F77)** → **HMS Blackpool (F 77)**. Long name → **Harland & Wolff Group Holdings | Whitby-class | HMS Blackpool (F 77)**.
        - **HMS Spey (K246)** → **HMS Spey (K 246)**. Long name → **Smiths Dock Co. / Sir Lanka Navy Dockyard | River-class | HMS Spey (K 246) (1944)**.
        - **Brave Borderer (P1011)** → **HMS Brave Borderer (P 1011)**. Long name → **Vosper & Co. | Brave-class | HMS Brave Borderer (P 1011)**.
        - **HMCS Terra Nova (DDE 259)**: Long name → **Brooke Marine | Fremantle-class | HMAS Fremantle (FCPB 203)**.
        - **HMS Leopard (F14)** → **HMS Leopard (F 14)**. Long name → **Portsmouth Royal Dockyard | Leopard-class | HMS Leopard (F 14)**.
    - Some vehicle types (the ones on the stat cards that appear in colors right underneath the vehicle name) have been reworked to be actually sensible:
        - **Attacker (fighter with anti-tank weapons)** (whatever this even is) → **Strike Fighter**
        - **Attacker** → **Strike Fighter**
        - **Twin-engine Fighter** → **Twin-Engine Fighter**
        - **Strike Aircraft** → **Strike Fighter**
        - **Torpedo-Bomber** → **Torpedo Bomber**
        - **Anti-tank missile carrier** → **Anti-Tank Missile Carrier**
        - **Bluewater ship** → **Bluewater Vessel**
        - **Coastal vessel** → **Coastal Vessel**
        - **Motor Gun Boat** → **Motor Gunboat**
        - **Motor Torpedo Gun Boat** → **Motor Torpedo Gunboat**
        - **Sub-chaser** → **Submarine Chaser**
        - **Armored Sub-chaser** → **Armored Submarine Chaser**
        - **Anti-air Ferry** → **Anti-Air Ferry**
    - **Mirage 4000 (1986)**: Long name → **Avions Marcel Dassault-Breguet Aviation | Mirage 4000 (1986)**.
    - **Harrier T. Mk. 10**: Long name → **British Aerospace / McDonnell Douglas Corporation | Harrier T. Mk. 10**.
    - **Harrier G.R. Mk. 7**: Long name → **British Aerospace / McDonnell Douglas Corporation | Harrier G.R. Mk. 7**.
    - **2S19M1**: Long name → **Ural'skij zavod transportnogo mašinostroyeniâ im. Â.M. Svyerdlova | Ob"yekt 316 | 2S19M1 "Msta-S"**.
    - **2S19M2**: Long name → **Ural'skij zavod transportnogo mašinostroyeniâ im. Â.M. Svyerdlova | Ob"yekt 316 | 2S19M2 "Msta-S"**.
    - **Ayanami**: Long name → **Fujinagata Zōsensho | Toku Gata Kuchikukan | Ayanami Gata Kuchikukan (F-43) | Ayanami (1936)**.
    - **le.Pz.Spw. 204 (f) (Pa.K.)** (Germany & France) → **le.Pz.Spw. 204 (f) (Kw.K. 39/1)**. Long name → **Panhard | leichter Panzerspähwagen 204 (f) m. 5cm Kw.K. 39/1 L/60**.
    - **T-80UM2** → **T-80U (Drozd)**. Long name → **Kirovskij zavod | Ob"yekt 219AS | T-80U obr. 1995 g. (KAZ Drozd)**.
    - **SPz Puma S0**: Long name → **KNDS Deutschland | Schützenpanzer Puma S0**.
    - **SPz Puma S1** → **SPz Puma VJTF**. Long name → **KNDS Deutschland | Schützenpanzer Puma Very High Readiness Joint Task Force**. The folder has been adjusted accordingly.
    - **Eurofighter (T2 B10)** (Germany): Long name → **Eurofighter Jagdflugzeug EF-2000 | Eurofighter (Tranche 2 Block 10)**.
    - **UH Tiger** → **KH Tiger**. Long name → **Eurocopter EC-665 | Kampfhubschrauber Tiger**.
    - **Jiélíng** → **Jiàn-1 FFX**. Long name → **Guójiā Zhōngshān Kēxué Yán Jiù Yuàn | Chēzai Jiàn-1 Fángkōng Fēidàn Xìtong**.
    - **Wirraway Mk. I**: Long name → **North American Aviation NA-16-2K / Commonwealth Aircraft Corporation CA-1 | Wirriway Mk. I**.
    - **Boomerang Mk. I**: Long name → **Commonwealth Aircraft Corporation CA-12 | Boomerang Mk. I**.
    - **Boomerang Mk. II**: Long name → **Commonwealth Aircraft Corporation CA-13 | Boomerang Mk. II**.
    - **A-11B** → **A-11A**. Long name → **AMX International AMX | A-11A Ghibli**.
    - **Tigre HAD/E (Bloque 1)** (Germany / Spain) → **HA.28 HAD/E (Bloque 1)**. Long name → **HA.28 Tigre, Helicóptero de Ataque y Destrucción (Bloque 1)**.
    - **S.M.79 B (1936)** (Italy / Romania & Germany / Romania) → **S.79-B**. Long name → **Savoia-Marchetti / Industria Aeronautică Română | S.79-B**. The folders have been adjusted accordingly.
    - **B-29A-45-BN** (Swedish nuclear killstreak vehicle): Long name → **B-29A-45BN Superfortress**. An extra dash that was there as a typo was removed.
    - **F/A-18C-51-MC** → **F/A-18C-52-MC**. It has JHMCS, datalink, and the LITENING II pod which makes it a Block 52.
    - **Meteor / Sea Meteor F. Mk. 3** folder renamed to **Meteor F. Mk. 3 / 3 (EE337)**.
    - **Meteor F. Mk. 4 G.41F / G / K** folder renamed to **Meteor F. Mk. 3/4 / 4 / 8**.
    - **J11 / 11A (MLU)** folder renamed to **Su-27SK / J11A**.
    - **F4F-3 / 4 / F6F-5** folder renamed to **F4F-3 / 4 / 6F-5**.
    - **Venom F.B. Mk. 4**: Long name → **Venom F.B. Mk. 4**.
    - **LCM(6)(F)** → **Z-2**. Long name → **Fincantieri Marinette Marine | Landing Craft, Mechanized, (Mk. 6) (Flamethrower) "Zippo" | Z-2**.
    - **Bf 109 Z-1** → **Bf 109 Z**.
    - **S 9 C**: Long name → **Republic Aviation Corporation EP-106 | S 9 C**.
    - **AMC/H.35/FCM** group → **AMC 34 / H 35 / FCM 36**.
    - **KPz M 41 G** → **KPz M 41 (1964)**. Long name → **Cadillac Motor Car Division | leichter Kampfpanzer M 41 (1964)**.

### Weaponry:

- #### Additions:
    - "The Great War" additions:
        - **Artillery** (the 203 mm artillery piece in the event gamemode)
        - **7.7 mm Vickers Mk.I machine gun**
        - **7.92 mm MG08 machine gun**
        - **7.92 mm LMG 08/15 machine gun**
        - **7.92 mm MG 14 machine gun**
        - **300 kg SC AG**
        - **H.E. R.F.C. 230 lb**
        - **7.72 mm Lewis machinegun 1916** (another one)
        - **7.62 mm Maxim`s machine gun** (a new one for the **Gárford-Putílov**)
        - **57 mm 6pdr OQF Hotchkiss Mk.I cannon**
        - **57 mm Maxim-Nordenfelt cannon**
        - **76,2 mm Model 1910 cannon**
        - **76 mm Shrapnel**
        - **76 mm Granata**
        - **QF AP**
        - **QF HE**
        - **Gr.m.P.**
        - **Gr.**
    - Missing texts:
        - **AN-M57 250 lb**
        - **Drop speed range**

- #### Changes:

    - "The Great War" changes:
        - **Artillery** (the 203 mm artillery piece in the event gamemode) → **B.L., 8-inch, Mk. VI**. Long name → **Carriage, Traveling, Howitzer, B.L., 8-inch, Mk. VI**.
        - **7.7 mm Vickers Mk.I machine gun** → **Gun, Machine, Vickers, .303-inch, Mk. I**.
        - **7.92 mm MG08 machine gun** → **Maschinengewehr 08**.
        - **7.92 mm LMG 08/15 machine gun** → **leichter Maschinengewehr 08/15**.
        - **7.92 mm MG 14 machine gun** → **Maschinengewehr 14**.
        - **300 kg SC AG** → **300 kg P.u.W.**. Long name → **300 kg Prufanstalt und Werft der Fliergertruppe**.
        - **H.E. R.F.C. 230 lb** → **H.E., R.F.C., 230-lb, Mk. III**. Long name → **Bomb, H.E., R.F.C., 230-lb, Mk. III**.
        - **7.62 mm Maxim`s machine gun** → **PM-10 obr. 1910 g.**.
        - **57 mm 6pdr OQF Hotchkiss Mk.I cannon** → **Gun, Q.F., Hotchkiss, 6-pr. 6-cwt., Mk. I**.
        - **57 mm Maxim-Nordenfelt cannon** → **Belgische 5.7cm Kanone**.
        - **76,2 mm Model 1910 cannon** → **76,2-mm protivošturmovaâ puška obr. 1910 g.**.
        - **76 mm Shrapnel** → **Šrapnyeli 76-mm**.
        - **76 mm Granata** → **Granaty 76-mm**.
        - **QF AP** → **6-pr., Steel Shell, Mk. XIII**.
        - **QF HE** → **6-pr., Common Shell, Mk. III**.
        - **Gr.m.P.** → **5,7cm Gr.m.P. (P.)**.
        - **Gr.** → **5,7cm Gr. (P.)**.
    - **7.72 mm Lewis machinegun 1916** → **Gun, Machine, Lewis, .303-inch, Mk. II**. It has recieved its caliber and type tags.
    - **4 in QF Mark V cannon** → **Gun, Q.F., 4-inch, Mk. V**. It has recieved its caliber and type tags.
    - **50 mm KwK.39/1 cannon** → **5cm Kampfwagenkanone 39/1 L/60**. It has recieved its caliber and type tags.
    - The **2A64** and **2A64M2** have had their caliber tags corrected to not accidentally display the color formatting tags instead of the colored text.
    - The **Bomb, 250lb, GP, AN/M57** has recieved its short name of **AN/M57**.

### Modifications:

- #### Additions:

    - **PL-8B** (forgot to add this in Hornet's Sting)

- #### Changes:

    - **PL8B**

### Engines:

- #### Additions:

    - "The Great War" additions:
        - **Eagle VIII**
        - **IIIa**
        - **Bd**
    - **Pegasus Mk.107** (forgot to add this in Hornet's Sting)

- #### Changes:

    - "The Great War" changes:
        - **Eagle VIII** → **Eagle Mk. VIII**.
        - **Bd** → **8Bd**.
    - **Pegasus Mk.107** → **Pegasus Mk. 107**.

### Loading screens

- #### Additions:

    - **The Great War**
    - A bunch of loading screens I forgot to add:
        - **F/A-18C**
        - **2S19M1**
        - **Su-30SM**
        - **Char Moyen Type "Patton" M46**
        - **Tank Football — What a kick!**
        - **Strasbourg**

- #### Changes:

    - **F/A-18C** loading screen → **F/A-18C-52-MC**.
    - **Char Moyen Type "Patton" M46** loading screen → **M46**.

## 1.12.00 - 18-3-2025

### General:

- #### Additions:

    - Added Colombia (forgot to add this during the Winter Tales event for the **Kfir Block 60**).

- #### Changes:

    - The "Sound modification enabled" text has had its color changed to match the color of the lang mod's version text.
    - The Colombia renamed to **Republic of Colombia / República de Colombia**.

### Vehicles:

- #### Additions:

    - Update "Hornet's Sting" additions:
        - **AMD.35 (PaK)**
        - **Pz.Sp.Wg.P204(f) PaK**
        - **Harry Hopkins I**
        - **J-11B**
        - **XM246**
        - **Rapier**
        - **Ariete Сertezza**
        - **Su-30SM**
        - **F/A-18A**
        - **F/A-18C Early**
        - **F/A-18C Late**
        - **Netz** (premium)
        - **EC-665 Tiger HAC** (France)
        - **Tiger HAD** (Germany / Spain)
        - **DF105** (France)
        - **CLOVIS** (Germany & France)
        - **Marne**
        - **Aconit**
        - **IJN Matsu**
        - **HMS Warspite**
        - **Grecale**
        - **MTB-35**
        - **VTB-12**
        - **VTB-18**
        - **Type T-14 (mod. 2)**
        - **SM-4**
        - **2S19M1**
        - **2S19M2**
        - **VT-5**
        - **Schütze**
        - **Type 74 Red Star**
        - **Harrier T.10**
        - **USS Colorado**
    - **Avions Marcel Dassault** added as the manufacturer to the following vehicles:
        - **Mirage III C**
        - **Mirage III CJ** (Israel)
        - **Mirage III E**
    - **Avions Marcel Dassault-Breguet Aviation** added as the manufacturer to the following vehicles:
        - **Mirage 5 F**
        - **Milan S 01**
        - **Mirage F1 C**
        - **Mirage F1 C-200**
        - **Mirage 2000 C S4**
        - **Mirage 2000 C S5**
        - **Super Étendard M (S4)**
    - **Dassault Aviation** added as the manufacturer for the following vehicles:
        - **Mirage F1 CT**
        - **Mirage 2000 5F**
        - **Mirage 2000 5EI**
        - **Mirage 2000 D R1**
        - **Mirage 2000 D RMV**
        - **Mirage 4000 (1986)**
    - **ha-Ta'asiyah ha-'Avirit le-Yisra'el** added as the manufacturer for the following vehicles:
        - **Kfir Gderot**
        - **Kfir C.2**
        - **Kfir C.7**
        - **Kfir Block 60**

- #### Changes:

    - Update "Hornet's Sting" changes (all folders have been adjusted accordingly):
        - **AMD.35 (PaK)** → **le.Pz.Spw. 204 (f) (Pa.K.)**. Long name → **Panhard | leichter Panzerspähwagen 204 (f) m. 5cm Pa.K. 38 L/60**.
        - **Pz.Sp.Wg.P204(f) PaK** → **le.Pz.Spw. 204 (f) (Pa.K.)**. Long name → **Panhard | leichter Panzerspähwagen 204 (f) m. 5cm Pa.K. 38 L/60**.
        - **Harry Hopkins I** → **Harry Hopkins, Mk I**. Long name → **Vickers-Armstrongs | Tank, Light, Mk. VII, A.25, Harry Hopkins, Mk. I**.
        - **J-11B** → **J11B**. Long name → **Shěnyáng Fēijī Gōngyè (Jítuán) | J11B ""Yìng Lóng"**.
        - **XM246**: Long name → **General Dynamics Land Systems | Gun, Air Defence Artillery, Self-Propelled: 35 mm, XM246**.
        - **Rapier** → **RCM 748, Mk. 1B**. Long name → **British Aircraft Corporation | Tracked Rapier Launcher Vehicle, RCM 748, Mk. 1B**.
        - **Ariete Сertezza** → **Ariete (WAR) (20° Corso)**. Long name → **Consorzio Iveco Oto Melara | C1 Ariete (Kit WAR) (20° Corso "Certezza")**.
        - **Su-30SM**: Long name → **PAO Kompaniâ Sukhoj | izd. T-10PU | Su-30SM**.
        - **F-18C** (Finland) → **HN**. Long name → **McDonnell Douglas Corporation Model 267 | HN "Hornet"**.
        - **F/A-18A** → **F/A-18A-18-MC**. Long name → **McDonnell Douglas Corporation Model 267 | F/A-18A-18-MC Hornet**.
        - **F/A-18C Early** → **F/A-18C-25-MC**. Long name → **McDonnell Douglas Corporation Model 267 | F/A-18C-25-MC Hornet**.
        - **F/A-18C Late** → **F/A-18C-51-MC**. Long name → **McDonnell Douglas Corporation Model 267 | F/A-18C-51-MC Hornet**.
        - **Netz** (premium) → **F-16A-15OCU-CF (1987)**. Long name → **General Dynamics Corporation | F-16A-15OCU-CF Neṣ (1987)**.
        - **EC-665 Tiger HAC** (France) → **Tigre HAC**. Long name → **Eurocopter EC-665 | Tigre, Hélicoptère Anti Char**.
        - **Tiger HAD** (Germany / Spain) → **Tigre HAD/E (Bloque 1)**. Long name → **Eurocopter EC-665 | HA-28 Tigre, Helicóptero de Ataque y Destrucción (Bloque 1)**.
        - **Tornado IDS MLU (RET.8)** (Italy) → **A-200C (RET8)**. Long name → **Panavia Aircraft PA-200 | A-200C Tornado (Retro Enabling Task 8)**.
        - **DF105** (France) → **DF 105**. Long name → **Thyssen Henschel DF 105**.
        - **CLOVIS** (Germany & France): Long name → **Thyssen Henschel CLOVIS, FL 20, 105 mm**.
        - **Marne**: Long name → **Arsenal de Lorient | Aviso de 1re Classe | Aviso Classe Marne | Marne (1925)**.
        - **Aconit** → **Aconit (K 58)**. Long name → **Ailsa Shipbuilding Company | Corvette Classe Flower | Aconit (K 58)**.
        - **IJN Matsu** → **Matsu**. Long name → **Maizuru Kaigun Kōshō | Ittō Kuchikukan | Matsu Gata Kuchikukan (F-55) | Matsu**.
        - **HMS Warspite** → **HMS Warspite (03)**. Long name → **Devonport Royal Dockyard / Naval Station Durban | Queen Elizabeth-class | HMS Warspite (03) (1943)**.
        - **Grecale** → **Grecale (GR)**. Long name → **Cantieri Navali del Tirreno e Riuniti / Arsenale militare marittimo della Spezia | Cacciatorpediniere Classe Maestrale | Gercale (GR) (1949)**.
        - **MTB-35** → **HMS MTB 35**. Long name → **Vosper & Co. | Vosper 70 ft-class | HMS MTB 35**.
        - **VTB-12** → **VTB 12**. Long name → **Ateliers et Chantiers de la Loire | Vedette Torpilleur VTB 12**.
        - **VTB-18** → **VTB 18**. Long name → **Chantiers Jouët | Vedette Torpilleur VTB 18**.
        - **Type T-14 (mod. 2)** → **Dai 1101 Gō**. Long name → **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Otsu Gata Gyorai Tei | Dai 538 Gō Gata Gyorai Tei (T-14) | Dai 1101 Gō**.
        - **SM-4** → **TKA №164**. Long name → **Sudostroityel'nyj zavod № 194 imyeni Marti | Torpyednyj Katyer Proyekt 103, Tip SM-4 | TKA №164**.
        - **2S19M1**: Long name → **Ural'skij zavod transportnogo mašinostroyeniâ im. Â.M. Svyerdlova | Object 316 | 2S19M1 "Msta-S"**.
        - **2S19M2**: Long name → **Ural'skij zavod transportnogo mašinostroyeniâ im. Â.M. Svyerdlova | Object 316 | 2S19M2 "Msta-S"**.
        - **VT-5** → **VT5**. Long name → **Abeking & Rasmussen | schnelles Minensuchboot Schütze-Klasse (Typ 340) | Schütze (M 1062)**.
        - **Schütze** → **Schütze (M 1062)**. Long name → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī | VT5 Qīngxíng Tankè**.
        - **Type 74 Red Star** → **74TK (C) (304 Sen Chū)**. Long name → **Mitsubishi Jū Kōgyō | 74 Shiki Sensha C Gata "Nana Yon" (Dai 304 Sensha Chūtai)**.
        - **Harrier T.10** → **Harrier T. Mk. 10**. Long name → **Hawker Siddeley Aviation | Harrier T. Mk. 10**.
        - **USS Colorado** → **USS Colorado (BB-45)**. Long name → **New York Shipbuilding Corporation / Puget Sound Naval Shipyard and Intermediate Maintenance Facility | Colorado-class | USS Colorado (BB-45) (1942)**.
        - **FIROS 6** → **Fiat 6614 (FIROS 6)**. Long name → **Fiat OTO Melara Tipo 6614 (FIROS 6)**.
    - **Leopard 2A4NL** → **Leopard 2A4 NL**. Long name → **Krauss-Maffei Wegmann | Gevechtstank, Rups, Leopard 2A4 NL met kanon 120 mm**.
    - **Leopard 2A5NL** → **Leopard 2A5 NL**. Long name → **Krauss-Maffei Wegmann | Gevechtstank, Rups, Leopard 2A5 NL met kanon 120 mm**.
    - **Leopard 2A6NL** → **Leopard 2A6 NL**. Long name → **Krauss-Maffei Wegmann | Gevechtstank, Rups, Leopard 2A6 NL met kanon 120 mm**.
    - **CV9035NL**: Long name → **BAE Systems Hägglunds Combat Vehicle 9035NL | Infanteriegevechtsvoertuig, Pantser, Rups, CV9035NL met kanon 35 mm**.
    - **Wiesel 1 A4 (MK20)** → **Wiesel 1 A4 MK** (yes, this is undoing a change from just 1 patch earlier).
    - **F-84F-51-GK (200 Tayeset)** → **F-84F-51-GK (Ṭayeset 200)**.
    - **Dai 838 Gō** → **Dai 871 Gō**. Long name → **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Otsu Gata Gyorai Tei | Dai 538 Gō Gata Gyorai Tei (T-14) | Dai 871 Gō**.
    - **DF 105** (Germany): Long name → **Thyssen Henschel DF 105**. It has also recieved a roundel to differentiate it from the new French one.
    - The **A6M3 (22 Gata)** and the **A6M3 Kō** now display properly. Previously, their file names were written incorrectly which caused the corrected names for them to not show.
    - Manufacturer **Zhōngguó Běifāng Gōngyè Gōngsī** → **Zhōngguó Bīngqì Gōngyè Jítuán Youxiàn Gōngsī**.
    - **ZSU-23-4** (USSR & Israel) → **ZSU-23-4V**.
    - **Ke Ni Kō** → **Ke Ni A**. Long name → **Tōkyō Jidōsha Kōgyō | Ke Ni A**.
    - **60APC (ATM-1)**: long distance tag corrected from SPG to ATMC (anti-tank missile carrier).
    - **Fiat 6614 (M40A1)**: Long name → **Fiat OTO Melara Tipo 6614 (M40A1)**.
    - **Fiat 6616 (90/38)**: Long name → **Fiat OTO Melara Tipo 6616 con torretta OTO T 90 CKL equipaggiata con cannone Cockerill Mk. 3 da 90/38**.
    - **Fiat 6616 (60/70)**: Long name → **Fiat OTO Melara Tipo 6616 con torretta OTO Breda T 60M da 60/70**.
    - **Leopard 1 A2 (40/70)**: Long name → **Semovente contraereo da 40/70 Bofors su scafo Leopard 1 Versione A2**.
    - **Dunkerque**: Long name → **Arsenal de Brest | Cuirassé Classe Dunkerque | Dunkerque (1939)**.
    - **Strasbourg**: Long name → **Ateliers et Chantiers de la Loire | Cuirassé Classe Dunkerque | Strasbourg (1942)**.
    - **Nešer S**: Long name → **Avions Marcel Dassault-Breguet Aviation / ha-Ta'asiyah ha-'Avirit le-Yisra'el | Nešer S**.
    - **Mirage 5 BA**: Long name → **Avions Marcel Dassault-Breguet Aviation / Sociétés Anonyme Belge de Constructions Aéronautiques | Mirage 5 BA**.
    - **Super Étendard** → **Super Étendard M (S4)**.
    - **Rafale C (F4.1)** → **Rafale C (F3R)**.
    - **F-4EJ Kai** → **F-4EJ-MIT Kai**.
    - **T 18 B (akan m/47)** → **T 18 B (57 mm akan m/47)**. Long name → **Saab 18 | T 18 B (57 mm automatkanon m/47)**. The folder has been adjusted accordingly.
    - **T-34 (K-65)** (China & USSR) → **A24**. Long name → **Nhà Máy Q153 | Xe Phòng Không Too Hành 2 Nòng 37mm, A24**.
    - **Mirage 2000 5EI** (China / Taiwan) → **Huànxiàng 2000‑5**. Long name → **Dassault Aviation | Huànxiàng 2000-5 Xíng Zhànjī**.
    - **Chung 28 Chia** → **Zhōng 28 Jia**. Long name → **CzKB-39 Ob"yedinënnoye gosudarstvyennoye političyeskoye upravlyeniye imyeni Myenžinskogo / Zhōngyāng Nánchāng Fēijī Zhìzào Chang | Zhōng 28 Jia**.
    - **Jiélíng FFX** → **Jiélíng**. Long name → **Guójiā Zhōngshān Kēxué Yán Jiù Yuàn | Jiélíng Fángkōng Fēidàn Xìtong**.
    - **A-35B-VU** → **A-35B-1-VN**.
    - **Heinkel | He 112 A-0** → **He 112 A-0**. Long name → **Heinkel | He 112 A-0**. Basically, the short and long names were reversed.
    - **P1Y1** (China / Taiwan): Long name → **Nakajima Hikōki | Ginga 11 Gata | P1Y1**.
    - **Scimitar**: Long name → **Alvis | F.V.107 | Combat Vehicle, Reconnaissance, Tracked, 30mm Gun, Scimitar**. The manufacturer **Alvis** had been left out by mistake.

### Weaponry:

- #### Additions:

    - Update "Hornet's Sting" additions:
        - **Te-4**
        - **SC250JA** (a new one, not the one already ingame)
        - **FAB-500 UMPK**
        - **GBU-32 JDAM** (Navy one)
        - **AGM-62 ER/DL**
        - **Drop tank (330 gal.)** (for the **F/A-18**s)
        - **250 lb AN-M57 bomb**
        - **3OF45**
        - **3OF45 (PF)**
        - **Cyclonite** (explosive type)
        - **Trianilite** (explosive type)
        - **Rapier** (launcher)
        - **Rapier Mk.1E**
        - **Rapier Mk.2**
        - **7.62 mm FN MAG 60-40 machine gun** (another one)
        - **Type 30-4**
        - **AIM-7P**
        - **R-77-1**
        - **PL-8B**
        - **120 mm IMI MG251-LR cannon**
        - **FIROS 6**
        - **105 mm CN105 G1 cannon**
        - **ARF/8M3**
        - **381 mm Mk.XVIIb APC**
        - **100 mm/45 model 1917**
        - **100 mm M1902 common**
        - **100 mm M1913 AP**
        - **65 mm/50 model 1902**
        - **65 mm M1892 common**
        - **65 mm M1902 AP**
        - **152 mm 2A64 cannon**
        - **152 mm 2A65M2 cannon**
        - **20 mm CN20 F2 automatic cannon**
        - **TRIGAT-LR**
        - **105 mm ZPL151A cannon**
        - **SPICE 250**
        - **SPICE 1000**
        - **SPICE 2000**
        - **GBU-54B LJDAM** (another one)
        - **35 mm Oerlikon KDA cannon** (new one for the **XM246**)
        - **406 mm/45 Mk.5**
        - **406 mm Mk.13 HC**
        - **406 mm Mk.3 APCBC**
        - **406 mm Mk.5 APCBC**

- #### Changes:

    - Update "Hornet's Sting" changes (all modifications have been adjusted accordingly; all caliber and type tags have been added accordingly):
        - **FAB-500 UMPK** → **FAB-500M-62 (UMPK)**. Long name → **FAB-500M-62 (Unificzirovannyj Modul' Planirovaniâ i Korryekczii)**.
        - **GBU-32 JDAM** (new Navy one) → **GBU-32(V)2/B**. Long name → **Bomb, Guided, GBU-32(V)2/B Joint Direct Attack Munition**.
        - **AGM-62 ER/DL** → **Guided Weapon, MK 23 MOD 0**. Long name → **Guided Weapon, MK 23 MOD 0 Walleye II ERDL**.
        - **Drop tank (330 gal.)** → **FPU-8/A**.
        - **250 lb AN-M57 bomb** → **Bomb, 250lb, GP, AN/M57**.
        - **Rapier** (launcher) → **Tracked Rapier Launcher**.
        - **Rapier Mk.1E** → **Rapier Mk. 1E**.
        - **Rapier Mk.2** → **Rapier Mk. 2A**.
        - **7.62 mm FN MAG 60-40 machine gun** (the new one) → **FN MAG 60-40**.
        - **Type 30-4** → **30-4 Xíng**. Long name → **30-4 Xíng 30 Háomi Hángkōng Jīpào**.
        - **AIM-7P** → **AIM-7P-2**. Long name → **Guided Missile, Air to Air, AIM-7P-2 Sparrow**.
        - **R-77-1**: Long name → **R-77-1**.
        - **PL-8B** → **PL8B**. Long name → **PL8B**.
        - **120 mm IMI MG251-LR cannon** → **MG251-LR**.
        - **152 mm 2A64 cannon** → **2A64**.
        - **152 mm 2A65M2 cannon** → **2A64M2 | Dil'yemma-2A64**.
        - **105 mm ZPL151A cannon** → **ZPL151A 105 Háomi Tankè Pào**.
        - **SPICE 250**: Long name → **SPICE 250**.
        - **SPICE 1000**: Long name → **SPICE 1000**.
        - **SPICE 2000**: Long name → **SPICE 2000**.
        - **GBU-54B LJDAM** (the new one) → **GBU-54(V)2/B**. Long name → **Bomb, Guided, GBU-54(V)2/B Laser Joint Direct Attack Munition**.
    - **AGM-62A** → **Guided Weapon, MK 1 MOD 0**. Long name → **Guided Weapon, MK 1 MOD 0 Walleye I**.
    - **AGM-62A ER** → **Guided Weapon, MK 3 MOD 0**. Long name → **Guided Weapon, MK 3 MOD 0 Walleye I ER**.
    - The **GBU-54(V)1/B** has had its missing type and mass tags added.
    - All missiles of the **AIM-7**, **AIM-9**, **AIM-54**, and **AIM-120** series have had their names corrected from **Guided Missile, Air to Air, [missile name]** to **Air-Launched, Intercept-Aerial, Guided Missile, [missile name]**.
    - All missiles of the **AGM-65**, **AGM-114**, **AGM-123**, and **AGM-130** series have had their names corrected from **Guided Missile, Air to Surface, [missile name]** to **Air-Launched, Surface-Attack, Guided Missile, [missile name]**.
    - All missiles of the **BGM-71** series have had their names corrected from **Guided Missile, Surface Attack, [missile name]** to **Ground-Launched, Surface-Attack, Guided Missile, [missile name]**.

### Modifications:

- #### Additions:

    - Update "Hornet's Sting" additions:
        - **UPAB-500B**
        - **UPAB-1500**
        - **KAB-L**
        - **KAB-L** (a different one for China)
        - **KAB-TV**
        - **AGM-62 ER/DL**
        - **LGBU**
        - **GBU-32/31 JDAM**
        - **GBU-31 JDAM**
        - **GBU-32 JDAM**
        - **AN/AAS-38**
        - **AN/AAS-38A**
        - **ATFLIR**
        - **T220**
        - **AIM-7P**
        - **AGM-65F**
        - **15-inch 6crh Mark XVIIb APC**
        - **R-77-1**
        - **100 mm M1913 AP**
        - **65 mm M1902 SAP**
        - **NVD** (new one for the **Panther II (8,8cm)**)
        - **TRIGAT-LR**
        - **Camouflage net** (new one for the **Ariete (WAR) (20° Corso)**)
        - **Net+War kit** (for the **Ariete (WAR) (20° Corso)**)
        - **Tires** (new one for the **74TK (C) (304 Sen Chū)**)
        - **406 mm Mk.13 HC**
        - **406 mm Mk.3 APCBC**
        - **406 mm Mk.5 APCBC**
    - **AGM-119A Penguin** (somehow forgot to add this last update)

- #### Changes:

    - Update "Hornet's Sting" changes (all modifications have been adjusted accordingly; all type tags have been added accordingly):
        - **UPAB-1500** → **UPAB-1500B**.
        - **KAB-L** → **KAB-250LG / 500LG / 1500LG**.
        - **KAB-L** (the different one for China) → **TS250**.
        - **KAB-TV** → **KAB-500Kr / 1500Kr**.
        - **AGM-62 ER/DL** → **Guided Weapon, MK 23 MOD 0**.
        - **LGBU** → **GBU-10/B / 16/B / 24E/B**.
        - **GBU-32/31 JDAM** → **GBU-31(V)2/B / 32(V)2/B**.
        - **GBU-31 JDAM** → **GBU-31(V)1/B**.
        - **GBU-32 JDAM** → **GBU-32(V)1/B**.
        - **ATFLIR** → **AN/ASQ-228**.
        - **T220** → **T-220**.
        - **AIM-7P** → **AIM-7P-2**.
        - **Net+War kit** → **Camouflage net + Kit WAR** (for the **Ariete (WAR) (20° Corso)**)
    - **AGM-62A** → **Guided Weapon, MK 1 MOD 0 / 3 MOD 0**.
    - Description of the **rb 75T**'s modification has been corrected.
    - **AGM-119A Penguin** → **Penguin MK3**.
    - **AGR-20** → **AGR-20A**.

### Sensors:

- #### Additions:

    - Update "Hornet's Sting" additions:
        - **AN/AAS-38**
        - **AN/AAS-38A**
        - **ATFLIR**
        - **T220**
        - **Rapier TA**
        - **Rapier TT**
        - **TWS+** (tracking mode)
        - **TWS ESA** (tracking mode)
        - **L-150-30SM**
        - **Sapphire-23E/TP-23-1**
        - **AN/ALR-45F(V)**
        - **AN/ALR-67(V)3**
        - **AN/APG-73**
        - **NCTR, types** (general sensor text)
        - **Type** (MLWS text)
        - **Radar** (MLWS text)
        - **Optic** (MLWS text)
        - **Range** (MLWS text)
        - **Range-finder** (MLWS text)
        - **Auto C/M** (CM text)
        - **RWR** (CM text)
        - **MLWS** (CM text)
        - **Sensors** (CM text)
        - **Prorams** (CM text) (definitely a typo because the file name says "programs")

- #### Changes:

    - Update "Hornet's Sting" changes (all modifications have been adjusted accordingly; all type tags have been added accordingly):
        - **AN/AAS-38**: Long name → **AN/AAS-38 NITE Hawk**.
        - **AN/AAS-38A**: Long name → **AN/AAS-38A NITE Hawk**.
        - **ATFLIR** → **AN/ASQ-228**. Long name → **AN/ASQ-228 Advanced Targeting Forward-Looking Infrared**.
        - **T220** → **T-220**.
        - **Prorams** (CM text with a typo) → **Programs** (typo corrected).
    - Description of the **rb 75T**'s modification has been corrected.

### Engines:

- #### Additions:

    - Update "Hornet's Sting" additions:
        - **D13**
        - **V-84АМС**
        - **04-C20**
        - **14N-35**
        - **AL-31FP**
        - **F404-GE-400**
        - **F404-GE-402**
        - **WS-10A**

- #### Changes:

    - Update "Hornet's Sting" changes (all modifications have been adjusted accordingly; all type tags have been added accordingly):
        - **F404-GE-402** → **F404-GE-402 Enhanced Performance Engine**.

## 1.11.02 - 26-02-2025

### Vehicles:

- #### Additions:

    - **F-5A(G)**
    - **Strasbourg**
    - New original language packages have been added that allow you to put different nations' vehicles and weapons into their original languages for languages with non-Latin scripts. In this update, packages for Japanese, Thai, and Farsi have been added. More are in development.

- #### Changes:

    - Japan rework (all folders have been adjusted accordingly):
        - Aircraft:
            - The **F1M2**'s long name has been changed to **Mitsubishi Jū Kōgyō | 0 Shiki Kansokuki | F1M2**.
            - The **A5M4**'s long name has been changed to **Mitsubishi Jū Kōgyō | 96 Shiki 4 Gō Kanjō Sentōki 4 Gata | A5M4**.
            - The **Hagiri's**'s long name has been changed to **Mitsubishi Jū Kōgyō | Matsuo Hagiri's 96 Shiki 4 Gō Kanjō Sentōki 4 Gata | A5M4**.
            - The **Ki 10-I**'s long name has been changed to **Kawasaki Kōkūki Kōgyō | 95 Shiki Sentōki 1 Gata | Ki 10-I**.
            - The **Ki 10-II**'s long name has been changed to **Kawasaki Kōkūki Kōgyō | 95 Shiki Sentōki 2 Gata | Ki 10-II**.
            - **Ki 10-I (Dai 1 Sentai)** renamed to **Ki 10-I (1 Sentai)**. The long name has been changed to **Kawasaki Kōkūki Kōgyō | 95 Shiki Sentōki 1 Gata | Ki 10-I (Hikō Dai 1 Sentai)**.
            - **Ki 10-II (Dai 77 Sentai)** renamed to **Ki 10-II (77 Sentai)**. The long name has been changed to **Kawasaki Kōkūki Kōgyō | 95 Shiki Sentōki 2 Gata | Ki 10-II (Hikō Dai 77 Sentai)**.
            - **Ki 27 otsu** (Japan and China) renamed to **Ki 27 Otsu**. The long name has been chanegd to **Nakajima Hikōki | 97 Shiki Sentōki Otsu | Ki 27 Otsu**.
            - **Ki 27 otsu (Dai 4 Sentai)** renamed to **Ki 27 Otsu (4 Sentai)**. The long name has been chanegd to **Nakajima Hikōki | 97 Shiki Sentōki Otsu | Ki 27 Otsu (Hikō Dai 4 Sentai)**.
            - **Ki 43-I hei** renamed to **Ki 43-I Hei**. The long name has been changed to **Nakajima Hikōki | 1 Shiki Sentōki 1 Gata Hei | Ki 43-I Hei "Hayabusa"**.
            - **Ki 43-II kō** renamed to **Ki 43-II (late)**. The long name has been changed to **Nakajima Hikōki | 1 Shiki Sentōki 2 Gata | Ki 43-II "Hayabusa" (late)**.
            - **Ki 43-II kō** (USA) renamed to **Ki 43-II (early)**. The long name has been changed to **Nakajima Hikōki | 1 Shiki Sentōki 2 Gata | Ki 43-II "Hayabusa" (early)**.
            - **Ki 43-III otsu** renamed to **Ki 43-III Otsu**. The long name has been changed to **Nakajima Hikōki / Tachikawa Hikōki | 1 Shiki Sentōki 3 Gata Otsu | Ki 43-III Otsu "Hayabusa"**.
            - **Ki 43-III kō** (China) renamed to **Ki 43-III Kō**. The long name has been changed to **Nakajima Hikōki / Tachikawa Hikōki | 1 Shiki Sentōki 3 Gata Kō| Ki 43-III Kō "Hayabusa"**.
            - **Ki 45 kai tei** renamed to **Ki 45 Kai Hei (Tei)**. The long name has been changed to **Kawasaki Kōkūki Kōgyō | 2 Shiki Fukuza Sentōki Hei | Ki 45 Kai Hei "Toryu" (Tei Sōbi)**.
            - **Ki 45 kai otsu** renamed to **Ki 45 Kai Otsu**. The long name has been chanegd to **Kawasaki Kōkūki Kōgyō | 2 Shiki Fukuza Sentōki Otsu | Ki 45 Kai Otsu "Toryu"**.
            - **Ki 45 kai kō** renamed to **Ki 45 Kai Kō**. The long name has been chanegd to **Kawasaki Kōkūki Kōgyō | 2 Shiki Fukuza Sentōki Kō | Ki 45 Kai Kō "Toryu"**.
            - **Ki 45 kai kō (tei)** renamed to **Ki 45 Kai Kō (Tei)**. The long name has been chanegd to **Kawasaki Kōkūki Kōgyō | 2 Shiki Fukuza Sentōki Kō | Ki 45 Kai Kō "Toryu" (Tei Sōbi)**. This vehicle only exists in the files and is unused ingame.
            - **Ki 45 kai hei** renamed to **Ki 45 Kai Hei**. The long name has been chanegd to **Kawasaki Kōkūki Kōgyō | 2 Shiki Fukuza Sentōki Hei | Ki 45 Kai Hei "Toryu"**.
            - **Ki 45 kai hei (tei)** (China) renamed to **Ki 45 Kai Hei (Tei)**. The long name has been chanegd to **Kawasaki Kōkūki Kōgyō | 2 Shiki Fukuza Sentōki Hei | Ki 45 Kai Hei "Toryu" (Tei Sōbi)**.
            - **Ki 45 kai hei (tei)** renamed to **Ki 45 Kai Hei (Tei)**. The long name has been chanegd to **Kawasaki Kōkūki Kōgyō | 2 Shiki Fukuza Sentōki Hei | Ki 45 Kai Hei "Toryu" (Tei Sōbi)**.This vehicle only exists in the files and is unused ingame. It is different from the **Ki 45 Kai Hei (Tei)** actually ingame.
            - The **Ki 109**'s long name has been changed **Mitsubishi Jū Kōgyō | Ki 109**.
            - The **B5N2**'s long name has been changed **Nakajima Hikōki | 97 Shiki Kanjō Kōgekiki 12 Gata | B5N2**.
            - The **D3A1**'s long name has been changed **Aichi Kōkūki | 99 Shiki Kanjō Bakugekiki 11 Gata | D3A1**.
            - The **B6N1**'s long name has been changed **Nakajima Hikōki | Tenzan 11 Gata | B6N1**.
            - The **B6N2**'s long name has been changed **Nakajima Hikōki | Tenzan 12 Gata | B6N2**.
            - **B6N2 kō** renamed to **B6N2 Kō**. The long name has been changed to **Nakajima Hikōki | Tenzan 12 Gata Kō | B6N2 Kō**.
            - The **Ki 32**'s long name has been changed **Kawasaki Kōkūki Kōgyō | 98 Shiki Kei Bakugekiki | Ki 32**.
            - **Ki 21-I kō** renamed to **Ki 21-I Kō**. The long name has been changed to **Mitsubishi Jū Kōgyō | 97 Shiki Jū Bakugekiki 1 Gata Kō | Ki 21-I Kō**.
            - **Ki 21-I hei** renamed to **Ki 21-I Hei**. The long name has been changed to **Mitsubishi Jū Kōgyō | 97 Shiki Jū Bakugekiki 1 Gata Hei | Ki 21-I Hei**.
            - The **H6K4**'s long name has been changed to **Kawanishi Kōkūki | 97 Shiki Hikōtei 22 Gata | H6K4**.
            - The **E7K2**'s long name has been changed to **Kawanishi Kōkūki | 94 Shiki 2 Gō Suijō Teisatsuki | E7K2**.
            - The **E8N2**'s long name has been changed to **Nakajima Hikōki | 95 Shiki 2 Gō Suijō Teisatsuki | E8N2**.
            - The **E13A1**'s long name has been changed to **Aichi Kōkūki | 95 Shiki Suijō Teisatsuki 11 Gata | E13A1**.
            - The **A6M2-N**'s long name has been changed to **Nakajima Hikōki | 2 Shiki Suijō Sentōki | A6M2-N**.
            - **A6M2 (11 gata)** renamed to **A6M2 (11 Gata)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 0 Shiki Kanjō Sentōki 11 Gata | A6M2 "Rei Sen"**.
            - **A6M2 (21 gata)** (Japan, USA, and China) renamed to **A6M2 (21 Gata)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 0 Shiki Kanjō Sentōki 21 Gata | A6M2 "Rei Sen"**.
            - **A6M3 (32 gata)** renamed to **A6M3 (32 Gata)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 0 Shiki Kanjō Sentōki 32 Gata | A6M3 "Rei Sen"**.
            - **A6M3 (22 gata)** renamed to **A6M3 (22 Gata)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 0 Shiki Kanjō Sentōki 22 Gata | A6M3 "Rei Sen"**.
            - **A6M3 kō** renamed to **A6M3 Kō**. The long name has been changed to **Mitsubishi Jū Kōgyō | 0 Shiki Kanjō Sentōki 22 Gata Kō | A6M3 Kō "Rei Sen"**.
            - The **A6M5**'s (Japan and China) long name has been chanegd to **Mitsubishi Jū Kōgyō | 0 Shiki Kanjō Sentōki 52 Gata | A6M5 "Rei Sen"**.
            - **A6M5 kō** renamed to **A6M5 Kō**. The long name has been changed to **Mitsubishi Jū Kōgyō | 0 Shiki Kanjō Sentōki 52 Gata Kō | A6M5 Kō "Rei Sen"**.
            - **A6M5 otsu** renamed to **A6M5 Otsu**. The long name has been changed to **Mitsubishi Jū Kōgyō | 0 Shiki Kanjō Sentōki 52 Gata Otsu | A6M5 Otsu "Rei Sen"**.
            - **A6M5 hei** renamed to **A6M5 Hei**. The long name has been changed to **Mitsubishi Jū Kōgyō | 0 Shiki Kanjō Sentōki 52 Gata Hei | A6M5 Hei "Rei Sen"**.
            - The **A6M6**'s long name has been chanegd to **Mitsubishi Jū Kōgyō | 0 Shiki Kanjō Sentōki 53 Gata | A6M6**.
            - The **N1K1**'s long name has been chanegd to **Kawanishi Kōkūki | Kyōfū | N1K1**.
            - The **N1K1-J**'s long name has been chanegd to **Kawanishi Kōkūki | Shiden 11 Gata | N1K1-J**.
            - The **N1K2-J**'s long name has been chanegd to **Kawanishi Kōkūki | Shiden 12 Gata | N1K2-J**.
            - **N1K2-J kō** renamed to **N1K2-J Kō**. The long name has been changed to **Kawanishi Kōkūki | Shiden 12 Gata Kō | N1K2-J Kō**.
            - The **Ki 44-I**'s long name has been chanegd to **Nakajima Hikōki | 2 Shiki Sentōki 1 Gata | Ki 44-I "Shōki"**.
            - The **Ki 44-I (Dai 47 Chūtai)**'s long name has been chanegd to **Nakajima Hikōki | 2 Shiki Sentōki 1 Gata | Ki 44-I "Shōki" (Dokuritsu Hikō Dai 47 Chūtai)**.
            - **Ki 44-II otsu** renamed to **Ki 44-II Otsu**. The long name has been changed to **Nakajima Hikōki | 2 Shiki Sentōki 1 Gata Otsu | Ki 44-II Otsu "Shōki"**.
            - **Ki 44-II hei** (Japan and China) renamed to **Ki 44-II Hei**. The long name has been changed to **Nakajima Hikōki | 2 Shiki Sentōki 1 Gata Hei | Ki 44-II Hei "Shōki"**.
            - **Ki 61-I kō** renamed to **Ki 61-I Kō**. The long name has been changed to **Kawasaki Kōkūki Kōgyō | 3 Shiki Sentōki 1 Gata Kō | Ki 61-I Kō "Hien"**.
            - **Ki 61-I otsu** (Japan, USA, and China) renamed to **Ki 61-I Otsu**. The long name has been changed to **Kawasaki Kōkūki Kōgyō | 3 Shiki Sentōki 1 Gata Otsu | Ki 61-I Otsu "Hien"**.
            - **Ki 61-I hei** renamed to **Ki 61-I Hei**. The long name has been changed to **Kawasaki Kōkūki Kōgyō | 3 Shiki Sentōki 1 Gata Hei | Ki 61-I Hei "Hien"**.
            - **Tada's Ki 61-I hei** renamed to **Tada's Ki 61-I Hei**. The long name has been changed to **Kawasaki Kōkūki Kōgyō | Takeichi Tada's 3 Shiki Sentōki 1 Gata Hei | Ki 61-I Hei "Hien"**.
            - **Ki 61-I tei** renamed to **Ki 61-I Tei**. The long name has been changed to **Kawasaki Kōkūki Kōgyō | 3 Shiki Sentōki 1 Gata Tei | Ki 61-I Tei "Hien"**.
            - **Ki 61-II kai kō** renamed to **Ki 61-II Kai Kō**. The long name has been changed to **Kawasaki Kōkūki Kōgyō | 3 Shiki Sentōki 2 Gata Kai Kō | Ki 61-II Kai Kō "Hien"**.
            - The **J1N1**'s long name has been chanegd to **Nakajima Hikōki | 13 Shi Sōhatsu Rikujō Sentōki | J1N1**.
            - **Ki 102 otsu** renamed to **Ki 102 Otsu**. The long name has been changed to **Kawasaki Kōkūki Kōgyō | 5 Shiki Sō | Ki 102 Otsu**.
            - The **D4Y1**'s long name has been chanegd to **Aichi Kōkūki | Suisei 11 Gata | D4Y1**.
            - The **D4Y2**'s long name has been chanegd to **Aichi Kōkūki | Suisei 12 Gata | D4Y2**.
            - **D4Y3 kō** renamed to **D4Y3 Kō**. The long name has been changed to **Aichi Kōkūki | Suisei 12 Gata Kō | D4Y3 Kō**.
            - The **G4M1**'s long name has been chanegd to **Mitsubishi Jū Kōgyō | 1 Shiki Rikujō Kōgekiki 11 Gata | G4M1**.
            - The **H8K2**'s long name has been chanegd to **Kawanishi Kōkūki | 2 Shiki Hikōtei 12 Gata | H8K2**.
            - The **H8K3**'s long name has been chanegd to **Kawanishi Kōkūki | 2 Shiki Hikōtei 22 Gata | H8K3**.
            - The **Ki 49-I**'s long name has been chanegd to **Nakajima Hikōki | 100 Shiki Jū Bakugekiki 1 Gata | Ki 49-I "Donryu"**.
            - **Ki 49-II kō** renamed to **Ki 49-II Kō**. The long name has been changed to **Nakajima Hikōki | 100 Shiki Jū Bakugekiki 2 Gata Kō | Ki 49-II Kō "Donryu"**.
            - **Ki 49-II otsu** renamed to **Ki 49-II Otsu**. The long name has been changed to **Nakajima Hikōki | 100 Shiki Jū Bakugekiki 2 Gata Otsu | Ki 49-II Otsu "Donryu"**.
            - **Ki 49-II otsu (late)** renamed to **Ki 49-II Otsu (late)**. The long name has been changed to **Nakajima Hikōki | 100 Shiki Jū Bakugekiki 2 Gata Otsu | Ki 49-II Otsu "Donryu" (late)**.
            - The **A7He1**'s long name has been chanegd to **Heinkel Flugzeugwerke | Inkeru 112 Gata Rikujō Sentōki | A7He1**.
            - **Ki 48-II otsu** renamed to **Ki 48-II Otsu**. The long name has been changed to **Kawasaki Kōkūki Kōgyō | 99 Shiki Sōhatsu Kei Bakugekiki 2 Gata Otsu | Ki 48-II Otsu**.
            - The **F4U-1A**'s (Japan) long name has been changed to **Vought-Sikorsky Aircraft V-166B | F4U-1A Korusea "Shikorusukī"**.
            - **Ki 100-I kō** renamed to **Ki 100-I (early)**. The long name has been changed to **Kawasaki Kōkūki Kōgyō | Ki 100-I (early)**.
            - The **Ki 100-II**'s long name has been changed to **Kawasaki Kōkūki Kōgyō | Ki-100-II**.
            - **Ki 108 kai** renamed to **Ki 108 Kai**. The long name has been chanegd to **Kawasaki Kōkūki Kōgyō | Ki 108 Kai**.
            - The **J2M2**'s long name has been changed to **Mitsubishi Jū Kōgyō | Raiden 11 Gata | J2M2**.
            - The **J2M3**'s long name has been changed to **Mitsubishi Jū Kōgyō | Raiden 21 Gata | J2M3**.
            - **J2M4 (21 kaigun kōkūshō)** renamed to **J2M4 (21 Kai Kō)**. The long name has been changed to **Mitsubishi Jū Kōgyō / Dai 21 Kaigun Kōkūshō | Raiden 32 Gata | J2M4**.
            - The **J2M5**'s long name has been changed to **Mitsubishi Jū Kōgyō | Raiden 33 Gata | J2M5**.
            - **J2M5 kō** renamed to **J2M5 (5 Shiki)**. The long name has been changed to **Mitsubishi Jū Kōgyō | Raiden 33 Gata | J2M5 (5 Shiki 30 Mirimētoru Kotei Kijū)**.
            - The **J5N1**'s long name has been changed to **Nakajima Hikōki | 18 Shi Sōhatsu Rikujō Sentōki | Shisei Tenrai | J5N1**.
            - The **P1Y1**'s long name has been changed to **Nakajima Hikōki | Ginga 11 Gata | P1Y1**.
            - **B7A1** renamed to **B7A1 (Homare 12 Gata)**. The long name has been changed to **Aichi Kōkūki | Shisei Ryusei | B7A1 (Homare 12 Gata)**.
            - The **B7A2**'s long name has been changed to **Aichi Kōkūki | Shisei Ryusei Kai | B7A2**.
            - The **G5N1**'s long name has been changed to **Nakajima Hikōki | 13 Shi Rikujō Kōgekiki | Shisei Shinzan | G5N1**.
            - The **G5N2**'s long name has been changed to **Nakajima Hikōki | 13 Shi Rikujō Kōgekiki | Shisei Shinzan | G5N2**.
            - **Ki 67-I kō** renamed to **Ki 67-I Kō**. The long name has been changed to **Mitsubishi Jū Kōgyō | 4 Shiki Jū Bakugekiki 1 Gata Kō | Ki 67-I Kō "Hiryū"**.
            - **Ki 67-I otsu** renamed to **Ki 67-I Otsu**. The long name has been changed to **Mitsubishi Jū Kōgyō | 4 Shiki Jū Bakugekiki 1 Gata Otsu | Ki 67-I Otsu "Hiryū"**.
            - The **A7M1**'s long name has been changed to **Mitsubishi Jū Kōgyō | 17 Shi Kō Kanjō Sentōki | Shisei Reppū | A7M1**.
            - The **A7M2**'s long name has been changed to **Mitsubishi Jū Kōgyō | Reppū 11 Gata | A7M1**.
            - The **Ki 84-I**'s long name has been changed to **Nakajima Hikōki | 4 Shiki Sentōki 1 Gata | Ki 84-I "Hayate"**.
            - **Ki 84-I kō** (Japan and China) renamed to **Ki 84-I Kō**. The long name has been changed to **Nakajima Hikōki | 4 Shiki Sentōki 1 Gata Kō | Ki 84-I Kō "Hayate"**.
            - **Ki 84-I otsu** renamed to **Ki 84-I Otsu**. The long name has been changed to **Nakajima Hikōki | 4 Shiki Sentōki 1 Gata Otsu | Ki 84-I Otsu "Hayate"**.
            - **Ki 84-I hei** renamed to **Ki 84-I Hei**. The long name has been changed to **Nakajima Hikōki | 4 Shiki Sentōki 1 Gata Hei | Ki 84-I Hei "Hayate"**.
            - The **J7W1**'s long name has been changed to **Kaigun Kōkū Gijutsushō + Kyūshū Hikōki | 18 Shi Otsu Rikujō Sentōki | Shisei Shinden | J7W1**.
            - **Ki 83** renamed to **Ki 83 Kō**. The long name has been changed to **Mitsubishi Jū Kōgyō | Ki 83 Kō**.
            - The **G8N1**'s long name has been changed to **Nakajima Hikōki | 18 Shi Rikujō Kōgekiki | Shisei Renzan | G8N1**.
            - The **G8N2**'s long name has been changed to **Nakajima Hikōki | 18 Shi Rikujō Kōgekiki | Shisei Renzan Kai | G8N2**.
            - The **Ki 87**'s long name has been changed to **Nakajima Hikōki | Ki 87**.
            - The **J6K1**'s long name has been changed to **Kawanishi Kōkūki | 18 Shi Kō Rikujō Sentōki | Shisei Jinpū | J6K1**.
            - **M7N1-J kō** renamed to **M7N1-J Kō**. The long name has been changed to **Shisei Kikka Kai 21 Gata Kō | M7N1-J Kō**.
            - The **Ki 200**'s long name has been changed to **Mitsubishi Jū Kōgyō | Ki 200**.
            - **R2Y2-G (11 gata)** renamed to **R2Y2-G (11 Gata)**. The long name has been changed to **Shisei Keiun Kai 11 Gata | R2Y2-G**.
            - **R2Y2-G (22 gata)** renamed to **R2Y2-G (22 Gata)**. The long name has been changed to **Shisei Keiun Kai 22 Gata | R2Y2-G**.
            - **R2Y2-G (32 gata)** renamed to **R2Y2-G (32 Gata)**. The long name has been changed to **Shisei Keiun Kai 32 Gata | R2Y2-G**.
            - **F-86F-30-NA** (Japan) renamed to **F-86F-30-MIT**. The long name has been changed to **North American Aviation / Mitsubishi Jū Kōgyō | F-86F-30-MIT "Kyokkō"**.
            - **F-86F-40-NA** (Japan) renamed to **F-86F-40-MIT**. The long name has been changed to **North American Aviation / Mitsubishi Jū Kōgyō | F-86F-40-MIT "Kyokkō"**.
            - **F-86F-40-NA (Dai 6 Hikōtai)** (Japan) renamed to **F-86F-40-MIT (6 Hitai)**. The long name has been changed to **North American Aviation / Mitsubishi Jū Kōgyō | F-86F-40-MIT "Kyokkō" (Dai 6 Hikōtai)**.
            - **F-104J** (Japan) renamed to **F-104J-MIT (C2)**. The long name has been changed to **Lockheed Corporation / Mitsubishi Jū Kōgyō | F-104J-MIT "Eikō" (C2 Rotto)**.
            - **T-2 (late)** renamed to **T-2 (1979)**. The long name has been changed to **Mitsubishi Jū Kōgyō | T-2 (1979)**.
            - **T-2 (late) (ADTW)** renamed to **T-2 (1979) (Hi Kai Ji Dan)**. The long name has been changed to **Mitsubishi Jū Kōgyō | T-2 (1979) (Hikō Kaihatsu Jikken Dan)**.
            - The **F-1**'s long name has been changed to **Mitsubishi Jū Kōgyō | F-1**.
            - **F-4EJ** (Japan) renamed to **F-4EJ-MIT**. The long name has been changed to **McDonnell Douglas Corporation / Mitsubishi Jū Kōgyō | F-4EJ "Fantomu"**.
            - **F-4EJ (ADTW)** (Japan) renamed to **F-4EJ-MIT (Hi Kai Ji Dan)**. The long name has been changed to **McDonnell Douglas Corporation / Mitsubishi Jū Kōgyō | F-4EJ-MIT "Fantomu" (Hikō Kaihatsu Jikken Dan)**.
            - The **F-4EJ Kai**'s (Japan) long name has been changed to **McDonnell Douglas Corporation / Mitsubishi Jū Kōgyō | F-4EJ Kai "Fantomu"**.
            - **F-15J (1983)** (Japan) renamed to **F-15J-MIT (C4)**. The long name has been changed to **McDonnell Douglas Corporation / Mitsubishi Jū Kōgyō | F-15J-MIT "Īguru" (C4 Rotto)**.
            - **F-15J (2003)** (Japan) renamed to **F-15J(M)-MIT**. The long name has been changed to **McDonnell Douglas Corporation / Mitsubishi Jū Kōgyō | F-15J(M)-MIT "Īguru"**.
            - The **F-16AJ**'s (Japan) long name has been changed to **General Dynamics Corporation F-16AJ Fighting Falcon** (the lack of separator between the company and vehicle name is intentional).
        - Helicopters:
            - The **UH-1B**'s (Japan) long name has been changed to **Bell Helicopter Company / Fuji Jū Kōgyō | UH-1B Ta Yōto Herikoputā "Hiyodori"**.
            - The **AH-1S (ECAS)**'s (Japan) long name has been changed to **Bell Helicopter Textron / Fuji Jū Kōgyō | AH-1S Kōgeki Herikoputā (Enhanced Cobra Armament System)**.
            - **AH-1S (FMC)** (Japan) renamed to **AH-1S (MC) (CN)**. The long name has been changed to **Bell Helicopter Textron / Fuji Jū Kōgyō | AH-1S Kōgeki Herikoputā (Modernized Cobra) (Cobra Night Imaging Thermal Equipment)**.
            - **AH-1S (FMC) (Dai 4 TSH)** (Japan) renamed to **AH-1S (MC) (CN) (4 Tai Sen Heri)**. The long name has been changed to **Bell Helicopter Textron / Fuji Jū Kōgyō | AH-1S Kōgeki Herikoputā (Fully Modernized Cobra) (Cobra Night Imaging Thermal Equipment) (Dai 4 Tai Sensha Herikoputātai)**.
            - The **AH-64D**'s (Japan) long name has been changed to **Boeing Rotorcraft Systems AH-64DJP / Fuji Jū Kōgyō + Sojitz Kabushiki Gaisha | AH-64D Sentō Herikoputā "Apatchi Rongubou"**.
        - Ground vehicles:
            - **Ha Gō (late) (94 shiki)** renamed to **Ha Gō (late) (94 Shiki)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 95 Shiki Kei Sensha | Ha Gō (late) (94 Shiki 37 Mirimētoru Sensha Hō)**.
            - **Ha Gō (commander) (94 shiki)** renamed to **Ha-Gō (late) (94 Shiki) (1 Sen Ren)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 95 Shiki Kei Sensha | Ha Gō (Shiki) (94 Shiki 37 Mirimētoru Sensha Hō) (Dai 1 Sensha Rentai)**.
            - **Ke-Ni** renamed to **Ke Ni Kō**. The long name has been changed to **Tōkyō Jidōsha Kōgyō | Shisei Kei Sensha Kō | Ke Ni Kō**.
            - **Ka-Mi** renamed to **Ka Mi**. The long name has been changed to **Kure Kaigun Kōshō + Rikugun Gijutsu Honbu | Toku 2 Shiki Naikatei | Ka Mi**.
            - **I-Gō Kō (late)** renamed to **I Gō Kō (late)**. The long name has been changed to **Mitsubishi Kōkūki | 89 Shiki Chū Sensha Kō | I Gō Kō (late)**.
            - **Chi-Ha** renamed to **Chi Ha**. The long name has been changed to **Mitsubishi Jū Kōgyō | 97 Shiki Chū Sensha | Chi Ha**.
            - **Chi-Ha Kai** renamed to **Chi Ha Kai**. The long name has been changed to **Mitsubishi Jū Kōgyō | 97 Shiki Chū Sensha Kai | Chi Ha Kai**.
            - **Chi-Ha Kai** (Twitch drop) renamed to **Chi Ha Kai** (Twitch drop). The long name has been changed to **Mitsubishi Jū Kōgyō | 97 Shiki Chū Sensha Kai | Chi Ha Kai** (Twitch drop).\
            - **Ho-I** renamed to **Ho I**. The long name has been changed to **Mitsubishi Jū Kōgyō | 2 Shiki Hō Sensha | Ho I**.
            - **Ho-Ro** renamed to **Mitsubishi Jū Kōgyō | 4 Shiki 15 Senchimētoru Ji Hashihō | Ho Ro**.
            - **shisei 12 senchi JH** renamed to **Shi 12 Senchi Ji Hashi**. The long name has been changed to **Mitsubishi Jū Kōgyō | Shisei 12 Senchimētoru Ji Hashihō**.
            - **94 shiki (98 shiki)** renamed to **94 Shiki (98 Shiki)**. The long name has been changed to **Tōkyō Jidōsha Kōgyō | 94 Shiki 6 Rin Jidō Kasha (98 Shiki 20 Mirimētoru Kōsha Kikanhō)**.
            - **Ta-Se** renamed to **Ta Se**. The long name has been changed to **Tōkyō Jidōsha Kōgyō | Shisei Taikū Sensha | Ta Se**.
            - **Ro-Gō** renamed to **Ro Gō**. The long name has been changed to **Ōsaka Hōhei Kōshō | 95 Shiki Jū Sensha | Ro Gō**.
            - **Ka-Chi** renamed to **Ka Chi**. The long name has been changed to **Kure Kaigun Kōshō + Rikugun Gijutsu Honbu | Toku 3 Shiki Naikatei | Ka Chi**.
            - **Chi-He** renamed to **Chi He**. The long name has been changed to **Mitsubishi Jū Kōgyō | 1 Shiki Chū Sensha | Chi He**.
            - **Chi-He (Dai 5 Sensha Rentai)** renamed to **Chi He (5 Sen Ren)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 1 Shiki Chū Sensha | Chi He (Dai 5 Sensha Rentai)**.
            - **Ho-Ni I** renamed to **Ho Ni I**. The long name has been changed to **Rikugun Yasen Hōhei Gakkō | 1 Shiki 7 Senchi Han Ji Hashihō | Ho Ni I**.
            - **Ho-Ni III** renamed to **Ho Ni III**. The long name has been changed to **Rikugun Yasen Hōhei Gakkō | 3 Shiki Hō Sensha | Ho Ni III**.
            - **naga 12 sanchi JH** renamed to **12 Senchi Ji Hashi**. The long name has been changed to **Kaigun Kansei Honbu Dai 1 Bu | 12 Senchimētoru Ji Hashihō**.
            - **tan 12 sanchi JH** renamed to **12 Senchi Hō Sen**. The long name has been changed to **Kaigun Kansei Honbu Dai 1 Bu | 12 Senchimētoru Hō Sensha**.
            - **M16 AAG** (Japan) renamed to **M16**. The long name has been changed to **White Motor Company | M16 Ji Hashi Kōsha Kikan Hō**.
            - **So-Ki** renamed to **So Ki**. The long name has been changed to **Tōkyō Jidōsha Kōgyō | Shisei Taikū Sensha | So Ki**.
            - The **M24**'s (Japan) long name has been chanegd to **Cadillac Motor Company | M24 Sensha "Chāfī"**.
            - **Chi-Nu** renamed to **Chu Nu**. The long name has been changed to **Mitsubishi Jū Kōgyō | 3 Shiki Chū Sensha | Chi Nu**.
            - **Chi-Nu (5 shiki II gata)** renamed to **Chi Nu (5 Shiki II Gata)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 3 Shiki Chū Sensha | Chi Nu (Shisei 5 Shiki 7 Senchi Han Sensha Hō (Naga) II Gata)**.
            - **Chi-To (prototype No. 2)** renamed to **Chi To (Shi 2 Gō)**.
            - **Na-To** renamed to **Na To**. The long name has been changed to **Dai 4 Rikugun Gijutsu Kenkyūjo | Shisei 7 Senchi Han Tai Sensha Ji Hashihō | Na To**.
            - The **M44A1**'s (Japan) long name has been changed to **Massey-Harris | M44A1 155mm Ji Hashi Ryūdanhō**.
            - **M19A1 40AAG** (Japan) renamed to **M19A1**. The long name has been changed to **Cadillac Motor Company | M19A1 Ji Hashi Kōsha Kikan Hō**.
            - The **M42**'s (Japan) long name has been changed to **GM Defense | M42 Ji Hashi Kōsha Kikan Hō "Dasutā"**.
            - The **M4A3E8 (76) W HVSS** (Japan) renamed to **M4A3E8**. The long name has been chanegd to **United States Army Ordnance Department / Detroit Tank Arsenal | M4A3E8 Sensha "Shāman"**.
            - The **M41A1**'s (Japan) long name has been changed to **Cadillac Motor Company | M41A1 Sensha "Wōkā Burudoggu"**.
            - **60 SP (C)** renmamed to **60SP (C)**. The long name has been changed to **Komatsu Seisaku | 60 Shiki Ji Hashi 106mm Muhandō Hō C Gata "Mametan"**.
            - **60 APC (ATM-1)** renamed to **60APC (ATM-1)**. The long name has been changed to **60 Shiki Sōkō Sha (ATM-1)**.
            - **STA-1** renamed to **ST-A1**. The long name has been changed to **Mitsubishi Jū Kōgyō | ST-A1**.
            - **STA-2** renamed to **ST-A2**. The long name has been changed to **Mitsubishi Jū Kōgyō | ST-A2**.
            - **STA-3** renamed to **ST-A3**. The long name has been changed to **Mitsubishi Jū Kōgyō | ST-A3**.
            - **61 TK (B)** renmamed to **61TK (B)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 61 Shiki Sensha B Gata**.
            - The **M36B2**'s (Japan) long name has been changed to **GM Defense | G-237 | Carriage, Motor, 90mm Gun, M36B2 "Jackson"**.
            - **75 HSP** renamed to **75HSP**. The long name has been changed to **Mitsubishi Jū Kōgyō + Nihon Sei Kōgyō | 75 Shiki Ji Hashi 155mm RyūdanhōP**.
            - **SUB-II-2** renamed to **SUB-I-2 (MK20)**. The long name has been changed to **Mitsubishi Jū Kōgyō | SUB-I-2 (MK20 Rh202)**.
            - **Ho-Ri (prototype)** renamed to **Ho Ri**. The long name has been changed to **Mitsubishi Jū Kōgyō | Shisei Shin Hō Sensha Kō | Ho Ri**.
            - **Ho-Ri** renamed to **Ho Ri (10 Senchi Han)**. The long name has been changed to **Shisei 10 Senchi Han Hō Sensha | Ho Ri**.
            - **RCV (prototype No. 1)** renamed to **RCV (Shi 1 Gō)**. The long name has been changed to **Komatsu Seisaku | Teisatsu Keikaisha (Shisaku 1 Gōsha)**.
            - The **M47**'s (Japan) long name has been changed to **American Locomotive Company | G-262 | Tank, Combat, Full Tracked: 90mm Gun, M47 Patton**.
            - The **STB-0002**'s long name has been changed to **Mitsubishi Jū Kōgyō | STB-0002**.
            - **74 TK (C)** renamed to **74TK (C)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 74 Shiki Sensha C Gata "Nana Yon"**.
            - **74 TK (E)** renamed to **74TK (E)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 74 Shiki Sensha E Gata "Nana Yon"**.
            - **74 TK (F)** renamed to **74TK (F)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 74 Shiki Sensha F Gata "Nana Yon"**.
            - **74 TK (G)** renamed to **74TK (G)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 74 Shiki Sensha G Gata "Nana Yon"**.
            - **99 HSP** renamed to **99HSP**. The long name has been changed to **Mitsubishi Jū Kōgyō + Nihon Sei Kōgyō | 99 Shiki Ji Hashi 155mm Ryūdanhō "Rongunōzu"**.
            - **75 MSSR** renamed to **75MSSR**. The long name has been changed to **Komatsu Seisaku | 75 Shiki Ji Hashi 130mm Tarensō Rokettodan Hasshaki**.
            - **87 RCV** renamed to **87RCV**. The long name has been changed to **Komatsu Seisaku | 87 Shiki Teisatsu Keikaisha "Burakkuai"**.
            - **89 FV** renamed to **89FV**. The long name has been changed to **Mitsubishi Jū Kōgyō | 89 Shiki Sōkō Sentō Sha "Raito Taigā"**.
            - **MCV (prototype No. 3)** renamed to **MCV (Shi 3 Gō)**. The long name has been changed to **Mitsubishi Jū Kōgyō | Kidō Sentō Sha (Shisaku 3 Gōsha)**.
            - **16 MCV (15th STR)** renamed to **16MCV (C1) (15 Soku Ki)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 16 Shiki Kidō Sentō Sha (C1 Rotto) (Dai 15 Sokuō Kidō Rentai)**.
            - **16 MCV** renamed to **16MCV (C1)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 16 Shiki Kidō Sentō Sha (C1 Rotto)**.
            - **24 WAFV** renamed to **24WAFV**. The long name has been changed to **Mitsubishi Jū Kōgyō | 24 Shiki Sōwa Sōkō Sentō Sha**.
            - **shin TK (prototype No. 3) (2006)** renamed to **Shin TK 3 Gō (2006)**. The long name has been changed to **Gijutsu Kenkyū Honbu + Mitsubishi Jū Kōgyō | Shin Sensha 3 Gōsha (2006)**.
            - **shin TK (prototype No. 3) (2009)** renamed to **Shin TK 3 Gō (2009)**. The long name has been changed to **Gijutsu Kenkyū Honbu + Mitsubishi Jū Kōgyō | Shin Sensha 3 Gōsha (2009)**.
            - **90 TK** renamed to **90TK**. The long name has been changed to **Mitsubishi Jū Kōgyō | 90 Shiki Sensha**.
            - **90 TK (B)** renamed to **90TK (B)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 90 Shiki Sensha B Gata**.
            - **90 TK (B) (Fuji School)** renamed to **90TK (B) (Fuji Gakkō)**. The long name has been changed to **Mitsubishi Jū Kōgyō | 90 Shiki Sensha B Gata (Rikujō Jieitai Fuji Gakkō, Kikō Kyōdō Rentai, Dai 3 Sensha Chūtai)**.
            - **HMV (SAM-3)** renamed to **93 Shiki**. The long name has been changed to **Tōshiba | 93 Shiki Kinkyorichi Taikū Yūdōdan "Kurōzudo Arō"**.
            - **3½ t torakku (81 shiki)** renamed to **81 Shiki (C)**. The long name has been changed to **Gijutsu Kenkyū Honbu + Tōshiba | 81 Shiki Tankyorichi Taikū Yūdōdan C Gata "Shōto Arō"**.
            - **RCV** renamed to **CTWV (RCV)**. The long name has been changed to **Mitsubishi Jū Kōgyō | Kyōtsū Senjutsu Sō Washa (Teisatsu Sentō Gata)**.
            - **10 TK** renamed to **10TK**. The long name has been changed to **Gijutsu Kenkyū Honbu + Mitsubishi Jū Kōgyō | 10 Shiki Sensha**.
        - Coastal fleet:
            - The **Dai 538 Gō**'s long name has been chanegd to **Maizuru Kaigun Kōshō | Otsu Gata Gyorai Tei | Dai 538 Gō Gata Gyorai Tei (T-14) | Dai 538 Gō**.
            - The **Dai 838 Gō**'s long name has been chanegd to **Maizuru Kaigun Kōshō | Otsu Gata Gyorai Tei | Dai 838 Gō Gata Gyorai Tei (T-14) | Dai 838 Gō**.
            - **Ke-I kō** renamed to **Ke I Kō**. The long name has been changed to **Haganesei Dai Goeikan | Ke I Kō**.
            - The **Dai 1 Gō**'s long name has been chanegd to **Yokohama Yotto | Otsu Gata Gyorai Tei | Dai 1 Gō Gata Gyorai Tei (T-1) | Dai 1 Gō**.
            - **Sōkōtei Dai 1 Gō** renamed to **Sōkō Tei Dai 1 Gō**. The long name has been changed to **Sōkō Tei Dai 1 Gō "Sakigake"**.
            - **Sōkōtei Dai 4 Gō** renamed to **Sōkō Tei Dai 4 Gō**. The long name has been changed to **Sōkō Tei Dai 3 Gō Gata | Sōkō Tei Dai 4 Gō**.
            - **Ka-Ro 2 gata** renamed to **Ka Ro 2 Gata**. The long name has been changed to **Yokohama Yotto | 4 Shiki 2 Gata Kuchiku Tei | Ka Ro 2 Gata**.
            - **Ka-Ro 4 gata** renamed to **Ka Ro 4 Gata**. The long name has been changed to **Yokohama Yotto | 4 Shiki 4 Gata Kuchiku Tei | Ka Ro 4 Gata**.
            - **Ha-Go 1 gata** renamed to **Se Ha 1 Gata**. The long name has been changed to **Shisei Ha Gō Sentō Tei 1 Gata | Se Ha 1 Gata**.
            - The **Dai 241 Gō**'s long name has been chanegd to **Yokosuka Kaigun Kōshō | Otsu Gata Gyorai Tei | Dai 241 Gō Gata Gyorai Tei (T-38) | Dai 241 Gō**.
            - **Gyoraitei 2 Gō** renamed to **Gyorai Tei 2 Gō (PT-802)**. The long name has been changed to **Hitachi Zōsen | 1 Gō Gata Gyorai Tei | Gyorai Tei 2 Gō (PT-802)**.
            - The **Dai 18 Gō**'s long name has been changed to **Tsurumi Zōsensho | Dai 13 Gō Gata Kusen Tei (K-8) | Dai 18 Gō**.
            - The **Dai 18 Gō (1944)**'s long name has been changed to **Tsurumi Zōsensho | Dai 13 Gō Gata Kusen Tei (K-8) | Dai 18 Gō (1944)**.
            - The **Dai 10 Gō**'s long name has been changed to **Yokohama Yotto | Kō Gata Gyorai Tei | Dai 10 Gō Gata Gyorai Tei (T-51A) | Dai 10 Gō**.
            - The **Dai 11 Gō**'s long name has been changed to **Yokohama Yotto | Kō Gata Gyorai Tei | Dai 11 Gō Gata Gyorai Tei (T-51B) | Dai 11 Gō**.
            - The **Dai 2 Gō**'s long name has been changed to **Ishikawajima Zōsensho | Dai 2 Gō Gata Kusen Tei (K-3) | Dai 2 Gō**.
            - The **Dai 8 Gō**'s long name has been changed to **Tama Zōsensho | Dai 4 Gō Gata Kusen Tei (K-7) | Dai 8 Gō**.
            - **Gyoraitei 8 Gō** renamed to **Gyorai Tei 8 Gō (PT-808)**. The long name has been changed to **Mitsubishi Jū Kōgyō Shimonoseki Zōsensho | 7 Gō Gata Gyorai Tei | Gyorai Tei 8 Gō (PT-808)**.
            - **Gyoraitei 15 Gō** renamed to **Gyorai Tei 15 Gō (PT-815)**. The long name has been changed to **Mitsubishi Jū Kōgyō Shimonoseki Zōsensho | 11 Gō Gata Gyorai Tei | Gyorai Tei 15 Gō (PT-815)**.
            - **JDS Ikazuchi (DE-202)** renamed to **Ikazuchi (DE-202)**. The long name has been changed to **Kawasaki Zōsensho | Otsu Gata Goeikan | Ikazuchi Gata Goeikan (E-102) | Ikazuchi (DE-202)**.
            - **JDS Tokachi (DE-218)** renamed to **Tokachi (DE-218)**. The long name has been changed to **Mitsui Zōsen Enjiniaringu | Otsu Gata Goeikan | Chikugo Gata Goeikan (E-106) | Tokachi (DE-218)**.
            - **JDS Akebono (DE-201)** renamed to **Akebono (DE-201)**. The long name has been changed to **Ishikawajima Jūkōgyō | Otsu Gata Goeikan | Akebono Gata Goeikan (E-102) | Akebono (DE-201)**.
            - **Misairutei 2 Gō (PG-822)** renamed to **Misairu Tei 2 Gō (PG-822)**. The long name has been changed to **1 Gō Gata Misairu Tei | Misairu Tei 2 Gō (PG-822)**.
            - The **Shōnan**'s long name has been changed to **Hitachi Zōsen | Kō Gata Kaibōkan | Hiburi Gata Kaibōkan (E-20B) | Shōnan**.
            - **Asagao (YTE-01)** renamed to **Asagao**. The long name has been changed to **George Lawley & Son | Yuri Gata Keibitei | Asagao**.
            - **Hatsukari** renamed to **Tomozuru**. The long name has been changed to **Maizuru Kaigun Kōshō | Chidori Gata Suiraitei (F-46) | Tomozuru**.
            - **JDS Isuzu (DE-211)** renamed to **Isuzu (DE-211)**. The long name has been changed to **Mitsui Zōsen Enjiniaringu | Otsu Gata Goeikan | Isuzu Gata Goeikan (E-103) | Isuzu (DE-211)**.
            - **JDS Ayanami (DD-103)** renamed to **Ayanami (DD-103)**. The long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Kō Gata Goeikan 1 Gata | Ayanami Gata Goeikan (F-102) | Ayanami (DD-103)**.
        - Bluewater fleet:
            - **Momi**'s long name has been changed to **Yokosuka Kaigun Kōshō | Nitō Kuchikukan | Momi Gata Kuchikukan (F-37) | Momi (1930)**. 
            - **Mutsuki**'s long name has been changed to **Sasebo Kaigun Kōshō | Ittō Kuchikukan | Mutsuki Gata Kuchikukan (F-41E1) | Mutsuki (1941)**.
            - **Satsuki**'s long name has been changed to **Fujinagata Zōsensho | Ittō Kuchikukan | Mutsuki Gata Kuchikukan (F-41E1) | Satsuki (1935)**.
            - **Ayanami**'s long name has been changed to **Fujinagata Zōsensho | Toku Gata Kuchikukan | Ayanami Gata Kuchikukan 2 Gata (F-43) | Ayanami (1936)**.
            - **JDS Harukaze (DD-101)** renamed to **Harukaze (DD-101)**. The long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Kō Gata Goeikan | Harukaze Gata Goeikan (F-101) | Harukazec (DD-101)**.
            - **JDS Murasame (DD-107)** renamed to **Murasame (DD-107)**. The long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Kō Gata Goeikan 2 Gata | Murasame Gata Goeikan (F-103) | Murasame (DD-107) (1975)**.
            - **Yūgumo**'s long name has been changed to **Maizuru Kaigun Kōshō | Ittō Kuchikukan | Yūgumo Gata Kuchikukan (F-50) | Yūgumo**.
            - **Hayanami**'s long name has been changed to **Maizuru Kaigun Kōshō | Ittō Kuchikukan | Yūgumo Gata Kuchikukan (F-50) | Hayanami**.
            - **Kiyoshimo**'s long name has been changed to **Uraga Senkyo | Ittō Kuchikukan | Yūgumo Gata Kuchikukan (F-50) | Kiyoshimo**.
            - **Hatsuharu**'s long name has been changed to **Sasebo Kaigun Kōshō | Ittō Kuchikukan | Hatsuharu Gata Kuchikukan (F-50) | Hatsuharu**.
            - **Nenohi**'s long name has been changed to **Uraga Senkyo | Ittō Kuchikukan | Hatsuharu Gata Kuchikukan (F-50) | Nenohi**.
            - **JDS Yūgure (DD-184)** renamed to **Yūgure (DD-184)**. The long name has been changed to **Boston Navy Yard / Ishikawajima Jūkōgyō | Kō Gata Goeikan | Airake Gata Goeikan | Yūgure (DD-184)**.
            - **Akizuki**'s long name has been changed to **Maizuru Kaigun Kōshō | Ittō Kuchikukan | Akizuki Gata Kuchikukan (F-51) | Akizuki**.
            - **Kako**'s long name has been changed to **Kawasaki Zōsensho | Ittō Junyōkan | Furutaka Gata Junyōkan | Kako (1932)**.
            - **Furutaka**'s long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Ittō Junyōkan | Furutaka Gata Junyōkan | Furutaka (1942)**.
            - **Isuzu**'s long name has been changed to **Uraga Senkyo / Kure Kaigun Kōshō | Nitō Junyōkan | Nagara Gata Junyōkan | Isuzu (1944)**.
            - **Tama**'s long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Nitō Junyōkan | Kuma Gata Junyōkan | Tama (1939)**.
            - **Sendai**'s long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Nitō Junyōkan | Sendai Gata Junyōkan | Sendai (1942)**.
            - **Yūbari**'s long name has been changed to **Sasebo Kaigun Kōshō / Yokosuka Kaigun Kōshō | Nitō Junyōkan | Yūbari Gata Junyōkan | Yūbari (1944)**.
            - **Shimakaze**'s long name has been changed to **Maizuru Kaigun Kōshō | Ittō Kuchikukan | Shimakaze Gata Kuchikukan | Shimakaze (1944)**.
            - **Yūdachi**'s long name has been changed to **Sasebo Kaigun Kōshō | Ittō Kuchikukan | Shiratsuyu Gata Kuchikukan (F-45D) | Yūdachi**.
            - **Aoba**'s long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Ittō Junyōkan | Aoba Gata Junyōkan (C-41) | Aoba (1944)**.
            - **Haguro**'s long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo / Kure Kaigun Kōshō | Ittō Junyōkan | Myōkō Gata Junyōkan (C-42) | Haguro (1944)**.
            - **Myōkō**'s long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo / Kure Kaigun Kōshō | Ittō Junyōkan | Myōkō Gata Junyōkan (C-42) | Myōkō (1944)**.
            - **Agano**'s long name has been changed to **Sasebo Kaigun Kōshō | Nitō Junyōkan | Agano Gata Junyōkan (C-41-II) | Agano (1943)**.
            - **Ikoma**'s long name has been changed to **Kure Kaigun Kōshō | Ittō Junyōkan | Tsukuba Gata Junyōkan | Ikoma (1912)**.
            - **Tone**'s long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Ittō Junyōkan | Tone Gata Junyōkan | Tone (1945)**.
            - **Settsu**'s long name has been changed to **Kure Kaigun Kōshō | Kawachi Gata Senkan (A-30) | Settsu**.
            - **Suzuya**'s long name has been changed to **Yokosuka Kaigun Kōshō | Nitō Junyōkan | Mogami Gata Junyōkan (C-37) | Suzuya**.
            - **Mogami**'s long name has been changed to **Kure Kaigun Kōshō | Nitō Junyōkan | Mogami Gata Junyōkan (C-37) | Mogami**.
            - **Mikuma**'s long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Nitō Junyōkan | Mogami Gata Junyōkan (C-37) | Mikuma**.
            - **Yamashiro**'s long name has been changed to **Yokosuka Kaigun Kōshō | Fusō Gata Senkan (A-64) | Yamashiro**.
            - **Fusō**'s long name has been changed to **Kure Kaigun Kōshō | Fusō Gata Senkan (A-64) | Fusō**.
            - **Kurama**'s long name has been changed to **Yokosuka Kaigun Kōshō | Ittō Junyōkan | Kurama Gata Junyōkan (B-17) | Kurama (1919)**.
            - **Haruna**'s long name has been changed to **Kawasaki Zōsensho | Kongō Gata Senkan (B-46) | Haruna (1945)**.
            - **Kirishima**'s long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo / Sasebo Kaigun Kōshō | Kongō Gata Senkan (B-46) | Kirishima (1942)**.
            - **Kongō**'s long name has been changed to **Vickers-Armstrongs / Sasebo Kaigun Kōshō | Kongō Gata Senkan (B-46) | Kongō (1944)**.
            - **Hyūga**'s long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo | Ise Gata Senkan (A-92) | Hyūga**.
            - **Ise**'s long name has been changed to **Kawasaki Zōsensho | Ise Gata Senkan (A-92) | Ise (1937)**.
            - **Amagi**'s long name has been changed to **Yokosuka Kaigun Kōshō | Amagi Gata Junyōsenkan (B-64) | Amagi**.
            - **Mutsu**'s long name has been changed to **Yokosuka Kaigun Kōshō | Nagato Gata Senkan (A-114) | Mutsu (1922)**.
    - **F-5A(G)** renamed to **F-5A(G)-45-NO**. The long name has been changed to **Northrop Corperation N-156F | F-5A(G)-45-NO Freedom Fighter**.
    - The **Strasbourg**'s long name has been changed to **Ateliers et Chantiers de la Loire | Classe Dunkerque | Strasbourg (1942)**.
    - The **Dunkerque**'s long name has been changed to **Arsenal de Brest | Classe Dunkerque | Dunkerque (1939)**.
    - All manufacturers have been reworked. Vehicles with a manufacturer designation no longer have the manufacturer repeated and instead have the manufacturer's name directly attached to the manufacturer designation. The "/" character is now only used to separate upgrades and kit builds, while joint ventures are now denoted by the "+" character being used to separate the manufacturers. The full list of vehicles affected is not listed here because it would be hundreds of lines long.
    - The **T-80UD (478DU1)**'s (China / Pakistan) long name has been changed to **Ob'êkt 478DU1 | T-80UD Ṭaink**.
    - **T-55AMD-1** renamed to **T-55AD-1**. The long name has been changed to **Ob"yekt 155AD-1 | T-55AD-1**.
    - The **hkp 2**'s long name has been changed to **Sud-Aviation | helikopter 2**.
    - The **hkp 3C**'s long name has been changed to **Agusta 204B | helikopter 3C**.
    - The **hkp 9A**'s long name has been changed to **Messerschmitt-Bölkow-Blohm | helikopter 9A**.
    - The **hkp 9A (HeliTOW)**'s long name has been changed to **Messerschmitt-Bölkow-Blohm / Försökscentralen | helikopter 9A (HeliTOW)**.
    - The **Merkavah Mk. 3D**'s (USA / Israel) long name has been changed to **Merkavah Siman 3 Dalet Baz**.
    - The **Merkavah Mk. 3D (Ra'am Segol)**'s (USA / Israel) long name has been changed to **Merkavah Siman 3 Dalet Baz (Ra'am Segol)**.
    - **Challenger 2 ATD** renamed to **ATD Challenger 2**. The long name has been changed to **Rheinmetall BAE Systems Land | Advanced Technology Demonstrator Challenger 2 Platform**.
    - The **K9 (VIDAR)** and the **KPz Leopard 1 A5 NO2** have had their roundel changed to the new Norwegian roundel added for the **F-5A(G)-45-NO**.
    - The **Vauquelin (X 53)**'s long name has been corrected to **Vauquelin-class, Vauquelin (X 53), 1941**. Basically, a typo was fixed.
    - The **M 48 A2 G A2**'s long name has been changed to **mittlerer Kampfpanzer M 48 A2 G A2**.
    - The **strv 103C**'s long name has been changed to **stridsvagn 103C**.
    - **HMS Orion (52)**, **HMS Marlborough (66)**, and **HMS Barham (97)** have been reclassified as "super dradnoughts" based on their Royal Navy classification.
    - Manufacturer **Mitsubishi Jūkōgyō** renamed to **Mitsubishi Jū Kōgyō**.
    - **AH-1S (FMC)** (Israel) renamed to **AH-1S (MC) (CN)**. The long name has been changed to **AH-1S Ṣefa Dalet (Modernized Cobra) (Cobra Night Imaging Thermal Equipment)**.
    - The **25 psv PZ IV**'s long name has been changed to **Ps. 221 | 25 tonnin panssarivaunu PZ IV**.
    - **M44** (UK) renamed to **Cardinal**. The long name has been changed to **Massey-Harris | 155mm, Self-Propelled, Cardinal**.
    - **F-117A-1-LO (OCIP II)** renamed to **F-117A-1-LO (MIPS)**. The long name has been changed to **Lockheed Corporation | F-117A-1-LO Nighthawk (Midlife Improvement Study)**.
    - **Su-33 (2016)** renamed to **Su-33 (SVP-24-33)**.
    - **Wiesel 1 A4 MK** renamed to **Wiesel 1 A4 (MK20)**. The long name has been changed to **Waffenträger Wiesel 1 A4 (MK20 Rh202)**.
    - The **IKK 9035**'s long name has been changed to **infanterikampkøretøj 9035**.
    - **F-104A / C** folder renamed to **F-104A-10 / C-5**.
    - **A-7D / E** folder renamed to **A-7D-8 / E-4**.
    - **F-86A / F-25** folder renamed to **F-86A-5 / F-25**.
    - **B-57A / B** folder renamed to **B-57A / B-0**.
    - **F-84B / G** folder renamed to **F-84B-26 / G-21**.
    - **B-17G / B-24D** folder renamed to **B-17G-60 / B-24D-25**.
    - **P-38J / L-5** folder renamed to **P-38J-15 / L-5**.
    - **P-38E / G** folder renamed to **P-38E / G-1**.
    - **P-63A-10 / C** folder renamed to **P-63A-10 / C-5**.
    - **P-40E / F** folder renamed to **P-40E-1 / F-10**.
    - **P-39N / Q** folder renamed to **P-39N-0 / Q-5**.
    - **F-5A / E** (China) folder renamed to **F-5A-25 / E**.

### Weaponry:

- #### Additions:

    - **AGM-119A**

- #### Changes:

    - **AGM-119A** renamed to **Penguin MK2 MOD 7**.
    - The following Japanese weapons have been renamed and recieved their correct caliber and type tags:
        - **30 mm Type 5 cannon** renamed to **5 Shiki 30 Mirimētoru Kotei Kijū**.
        - **94 shiki 37 miri sensha hō** renamed to **94 Shiki 37 Mirimētoru Sensha Hō**.
        - **98 shiki 20 miri kōsha kikanju** renamed to **98 Shiki 20 Mirimētoru Kōsha Kikanhō**.
        - **shisei 5 shiki 7.5 senchi sensha hō (naga) I gata** renamed to **Shisei 5 Shiki 7 Senchi Han Sensha Hō (Naga) I Gata**.
        - **shisei 5 shiki 7.5 senchi sensha hō (naga) II gata** renamed to **Shisei 5 Shiki 7 Senchi Han Sensha Hō (Naga) II Gata**.
        - **Type 64 MAT** renamed to **ATM-1**. The long name has been changed to **64 Shiki Tai Sensha Yūdōdan**.
        - **81 shiki tankyorichi taikū yūdōdan Tan-SAM ranchā "Shōtoarō"** renamed to **81 Shiki Tankyorichi Taikū Yūdōdan C Gata "Shōto Arō"**.
        - **Type 91 Kin-SAM Launcher** renamed to **93 Shiki Kinkyorichi Taikū Yūdōdan "Kurōzudo Arō"**.
        - The **SAM-3** has recieved its type tag.

### Modifications:

- #### Changes:

    - The **Exhaust smokescreen** modification has had chemical formulas added in parentheses to the chemicals listed in its description.

### Engines:

- #### Changes:

    - **Homare 12** renamed to **Nakajima BA | 4 Shiki 1850 Bariki Hatsudōki | Ha 45-12 || Homare 12 Gata**. The double "||" is intentional, it is used to separate the army and navy names.
    - **Homare 21** renamed to **Nakajima BA | 4 Shiki 1850 Bariki Hatsudōki | Ha 45-21 || Homare 21 Gata | NK9H**. The double || is intentional, it is used to separate the army and navy names.
    - **Homare 23** renamed to **Nakajima BA | 4 Shiki 1850 Bariki Hatsudōki | Ha 45-23 || Homare 23 Gata | NK9H-S**. The double || is intentional, it is used to separate the army and navy names.
    - **Homare 42** renamed to **Nakajima BA | 4 Shiki 1850 Bariki Hatsudōki | Ha 45-42 || Homare 42 Gata | NK9A-O**. The double || is intentional, it is used to separate the army and navy names.
    - **Ne-20 kai** renamed to **Ne 20 Kai**.

## 1.11.01 - 20-01-2025

### Vehicles:

- #### Additions:

    - **FV4030/3**
    - **SB2C-5** (Japan / Thailand)
    - **M46** (France)
    - **Aktiebolaget Landsverk** added as the manufacturer for the following vehicles:
        - **Lago I**
        - **strv m/42 EH**
        - **strv m/42 TM (DT)**

- #### Changes:

    - **FV4030/3** renamed to **Shir 2**. The long name has been changed to **F.V.4030/3 | Shir 2**. "Shir 2" is written with the English spelling rather than a a transliterated form of شیر 2 with diacritics because the vehicle never actually made it to Iran and so only the British name, Shir 2, applies.
    - **SB2C-5** (Japan / Thailand) renamed to **B.J.3**. The long name has been changed to **Curtiss-Wright Corporation | Ekhrụxng Bin Jomtī Bæb Thī 3**.
    - The **M46**'s (France) long name has been changed to **Char moyen M46**.
    - Manufacturer **China North Industries Corperation** transliterated to **Zhōngguó Běifāng Gōngyè Gōngsī**
    - **A-200** renamed to **A-200A**.
    - **A-200A** renamed to **A-200A (1995)**.
    - **T-26 (1933)** (China) renamed to **T-26 (1937)**. Thanks to Gszabi99 for informing me of this.
    - **T-26 (1933) (Dì 200 Shī)** (China) renamed to **T-26 (1937) (Dì 200 Shī)**. Thanks to Gszabi99 for informing me of this.
    - **Rafale C (F3R)** renamed to **Rafale C (F4.1)**. This was done because with the new addition of the 2 extra missile pylons for the Rafale, it sufficiently resembles the F4.1 standard. Rafales have been able to carry 8 MICAs in testing since 2009, images exist from at least 2004 of French ones carrying 8 MICAs, and Indian F3R Rafales carry 8 MICAs operationally. That, combined with the Scorpion HMCS present on the ingame Rafale, makes it sufficiently resemble an F4.1 standard Rafale, albeit a neutered one.
    - **Su-33** renamed to **Su-33 (2016)**. This was done because it has CCRP meaning it has the SVP-24-33 navigation and strike package which was only introduced in 2016.
    - **Su-25TM (MAKS-2003)** renamed to **Su-25TM**.
    - **strv 81 (C III) (Rb 52)** renamed to **strv 81 (C III) (rb 52A)**. The long name has been changed to **stridsvagn 81 (C III) (robot 52A)**.
    - **strv 81 (C III) (Rb 52)** (UK) renamed to **strv 81 (C III) (rb 52A)**. The long name has been changed to **stridsvagn 81 (C III) (robot 52A)**.
    - Finnish ground capitalization corrections (all folders have been adjusted accordingly):
        - **9 Psv T 26 E** renamed to **9 psv T 26 E**.
        - **10 It.psv./Anti** renamed to **10 it.psv./Anti**. Its long distance tag has been changed to **SPAAG**.
        - **15 Ryn.tyk.psv./BT42** renamed to **15 ryn.tyk.psv./BT42**.
        - **25 Psv PZ IV** renamed to **25 psv PZ IV**.
        - **26 Psv T 34 B** renamed to **26 psv T 34 B**.
        - **31 Psv T 34/85** renamed to **31 psv T 34/85**.
        - **44 Psv KW 1 A** renamed to **44 psv KW 1 A**. The long name has been changed to **Ps. 271 | 44 tonnin panssarivaunu KW 1 A "Klimi"**.
        - **44 Psv KW 1 B** renamed to **44 psv KW 1 B**.
        - **ItO 90M ohjusvaunu** renamed to **ito 90M ohjusvaunu**. The long name has been changed to **Ps. 477 | ilmatorjuntaohjus 90M ohjusvaunu XA-181**. Its long distance tag has been changed to **SPAAM**.
        - **ItO 90M ohjusvaunu** (France) renamed to **ito 90M ohjusvaunu**. The long name has been changed to **Ps. 477 | ilmatorjuntaohjus 90M ohjusvaunu XA-181**. Its long distance tag has been changed to **SPAAM**.
        - **ItPsv SU-57-2** renamed to **itpsv SU-57-2**. The long name has been changed to **Ps. 461 | ilmatorjuntapanssarivaunu SU-57-2**. Its long distance tag has been changed to **SPAAG**.
        - **ItPsv 90** renamed to **itpsv 90**. The long name has been changed to **Ps. 473 | ilmatorjuntapanssarivaunu 90**. Its long distance tag has been changed to **SPAAG**.
        - **Psv Comet** renamed to **psv Comet**. The long name has been changed to **Ps. 252 | panssarivaunu Comet**.
        - **RPSv BMP-2MD** renamed to **rpsv BMP-2MD**. The long name has been changed to **Ps. 153 | rynnäkköpanssarivaunu BMP-2MD**.
        - **RPsv CV9030** renamed to **rpsv CV9030**. The long name has been changed to **Ps. 171 | rynnäkköpanssarivaunu CV9030**. Its long distance tag has been changed to **IFV**.
        - **TstPsv Charioteer** renamed to **tstpsv Charioteer**. The long name has been changed to **Ps. 251 | taistelupanssarivaunu Charioteer**.
        - **TstPsv T 54** renamed to **tstpsv T 54**. The long name has been changed to **Ps. 261 | taistelupanssarivaunu T 54**.
        - **TstPsv T 55M** renamed to **tstpsv T 55M**. The long name has been changed to **Ps. 262 | taistelupanssarivaunu T 55M**.
        - **TstPsv T 72M1** renamed to **tstpsv T 72M1**. The long name has been changed to **Ps. 264 | taistelupanssarivaunu T 72M1**.
        - **TstPsv Leopard 2A4** renamed to **tstpsv Leopard 2A4**. The long name has been changed to **Ps. 273 | taistelupanssarivaunu Leopard 2A4**.
        - **TstPsv Leopard 2A6** renamed to **tstpsv Leopard 2A6**. The long name has been changed to **Ps. 274 | taistelupanssarivaunu Leopard 2A6**.
    - The **ASP (late) (EX 35)**'s long name has been changed to **Teledyne Continental Motors | TCM Armored Support Platform (late) (Gun, 105mm, EX 35 MOD 0)**.
    - **T-80UD** (China / Pakistan) renamed to **T-80UD (DU1)**. The long name has been changed to **Ob'êkt 478DU1 | T-80UD Byeryeza**.
    - **Yanšuf Ḥamuš** renamed to **ABH Demonstrator**. The long name has been changed to **Sikorsky Aircraft Corperation + Elbit Systems Armed Blackhawk Demonstrator "Yanšuf Ḥamuš"**.
    - **IDS-Tornado (Marineflieger)** renamed to **IDS-Tornado (MFG)**.
    - **B.KhL.1 (early)** renamed to **B.KhL.1K (early)**.
    - **B.KhL.1 (late)** renamed to **B.KhL.1K (late)**.
    - **AMX 30 Au F1** renamed to **AMX 30 Au F1 TM**. Its long name has been changed to **Canon de 155mm Automoteur Modèle F1 TM sur châssis AMX 30**.
    - **VA / J 28** folder renamed to **J 28 B / VA**.
    - Thai aircraft rework (I went down a big rabbit hole for a bug report and I ended up here, ok? fml) (and yes, I am completely aware that the new long names are incomprehensible nightmares, but welcome to Thai naming):
        - The **B.Kh.16**'s long name has been changed to **Ekhrụxng Bin Khạb Lị Bæb Thī 16**.
        - The **B.Kh.18**'s long name has been changed to **Ekhrụxng Bin Khạb Lị Bæb Thī 18**.
        - The **B.Kh.18Kh (1988)**'s long name has been changed to **Ekhrụxng Bin Khạb Lị Bæb Thī 18Kh (1988)**.
        - The **B.Kh.18Kh (2003)**'s long name has been changed to **Ekhrụxng Bin Khạb Lị Bæb Thī 18Kh (2003)**.
        - The **B.Kh.19**'s long name has been changed to **Ekhrụxng Bin Khạb Lị Bæb Thī 19**.
        - The **B.Kh.20**'s long name has been changed to **Ekhrụxng Bin Khạb Lị Bæb Thī 20**.
        - The **B.J.7**'s long name has been changed to **Ekhrụxng Bin Jomtī Bæb Thī 7**.
        - The **B.J.7 (2004)**'s long name has been changed to **Ekhrụxng Bin Jomtī Bæb Thī 7 (2004)**.
        - The **B.JT.1K**'s long name has been changed to **Ekhrụxng Bin Jomtī Bæb Thī 1K**.
        - The **B.KhL.1K (early)**'s long name has been changed to **Ekhrụxng Bin Khạb Lị Bæb Thī 1K (early)**.
        - The **B.KhL.1K (late)**'s long name has been changed to **Ekhrụxng Bin Khạb Lị Bæb Thī 1K (late)**.
    - **bkan 1C** renamed to **15,5 cm bkan 1C**.
    - **pvlvv fm/42** renamed to **20 mm pvlvblav**. The long name has been changed to **20 mm pansarvärnsluftvärnsbandlavettage**.
    - **F-4F-63-MC (Peace Rhine)** renamed to **F-4F-63-MC (PR)**.
    - The **DKS (1993)**'s long name has been changed to **Saab / Valmet | Saab 35 XS | DKS "Silitysrauta" (1993)** (the date was moved to after the nickname).
    - The **strv m/42 EH**'s long name has been changed to **Aktiebolaget Landsverk Lago IV | stridsvagn m/42 EH**.
    - The **strv m/42 TM (DT)**'s long name has been changed to **Aktiebolaget Landsverk Lago II | stridsvagn m/42 TM (Delat Torn)**.
    - The **M1A1AIM SA**'s mid distance name has been changed to **M1A1**.
    - The **J11A (MLU)**'s long name has been changed to **J11 "Yìng Lóng" (Mid-Life Update)**.
    - **JF-17A Block 1** renamed to **JF-17 Blāk I**. The long name has been changed to **Chéngdū Phējī Udyoga Samūha + Pākistān Aironāṭikal Kampḷiks | JF-17 Blāk I Thaṇḍar**.
    - **Al-Khalid 1** renamed to **al-Khālid I**. The long name has been changed to **Zhōngguó Běifāng Gōngyè Gōngsī / Hēvī Inḍasṭrīz Ṭaksalā | al-Khālid I Ṭaink**.
    - **strf 9040A (Rb 56)** renamed to **strf 9040A (rbs 56)**. The long name has been changed to **stridsfordon 9040A (robotsystem 56)**.
    - The **Namer Ṣariaḥ**'s long name has been changed to **Nagmaš Merkavah Ṣariaḥ**.

### Weaponry:

- #### Additions:

    - The **BLU-10/B** and **BLU-23/B** have had their missing mass tags added.

- #### Changes:

    - Swedish weapon rework:
        - Every single weapon listed here has had its proper tags added (mass, type, volume, caliber, etc.). All modifications have been adjusted accordingly.
        - Rockets:
            - **m/55** renamed to **srak m/55**. The long name has been changed to **7,5 cm sprängraket m/55 "Frida"**.
            - **m/57B** renamed to **srak m/57B**. The long name has been changed to **7,5 cm sprängraket m/57B "Gerda"**.
            - **m/56D** renamed to **srak m/56D**. The long name has been changed to **13,5 cm sprängraket m/56D**.
            - **m/70** renamed to **psrak m/70 (ö hk sar m/70)**. The long name has been changed to **13,5 cm pansarsprängraket m/70 "Moses" (ögonblickligt högkänsligt spetsanslagsrör m/70)**.
            - **m/49B** renamed to **psrak m/49B**. The long name has been changed to **14,5 cm pansarsprängraket m/49B**.
            - **m/49/56** renamed to **psrak m/49/56**. The long name has been changed to **14,5 cm pansarsprängraket m/49/56**.
            - **m/51** renamed to **srak m/51**. The long name has been changed to **15 cm sprängraket m/51**.
            - **m/49** renamed to **hprak m/49**. The long name has been changed to **18 cm halvpansarraket m/49B**.
        - Missiles:
            - **Rb 05A** renamed to **rb 05A**. The long name has been changed to **robot 05A**.
            - **Rb 24** renamed to **rb 24**. The long name has been changed to **robot 24**.
            - **Rb 24J** renamed to **rb 24J**. The long name has been changed to **robot 24J**.
            - **Rb 52** renamed to **rb 52A**. The long name has been changed to **robot 52A**.
            - **Rb 53** renamed to **rb 53**. The long name has been changed to **robot 53 Bantam**.
            - **Rb 55 A** renamed to **robot 55A**. This missile is not used ingame but is in the files.
            - **Rb 55 B** renamed to **rb 55B**. The long name has been changed to **Saab HeliTOW | robot 55B**.
            - **Rb 55 B** (the ATGM) renamed to **robot 55B**.
            - **Rb 55 C** renamed to **rb 55C**. The long name has been changed to **Saab HeliTOW | robot 55C**.
            - **Rb 55 C** (the ATGM) renamed to **robot 55C**.
            - **Rb 56** renamed to **robot 56A BILL I**. This missile is not used ingame but is in the files.
            - **Rb 56 B** renamed to **rb 56B**. The long name has been changed to **robot 56B BILL II**.
            - **Rb 71** renamed to **rb 71**. The long name has been changed to **robot 71**.
            - **Rb 74** renamed to **rb 74**. The long name has been changed to **robot 74**.
            - **AIM-9M-4** ("RB 74(M)") renamed to **rb 74 (REMO)**. The long name has been changed to **robot 74 (Renovation, Modifikation)**.
            - **Rb 75** renamed to **rb 75**. The long name has been changed to **robot 75**.
            - **Rb 75T** renamed to **rb 75T**. The long name has been changed to **robot 75T**.
            - **Rb 99** renamed to **rb 99**. The long name has been changed to **robot 99**.
            - **Rbs 55** renamed to **rbs 55**. The long name has been changed to **robotsystem 55**.
            - **Rbs 56 ATGM** renamed to **robotsystem 56**.
            - **Rbs 70 SAM** renamed to **robotsystem 70**.
        - Guns (yes, the caliber in milimeters is part of the designation in Swedish, that is not the mod's colored caliber tag):
            - **6.5 mm ksp m/14-29 machine gun** renamed to **6,5 mm kulspruta m/14-29**.
            - **Ksp m/22** renamed to **fplksp m/22**. The long name has been changed to **8 mm flygplanskulspruta m/22**.
            - **Ksp m/22-37 R** renamed to **fplksp m/22-37R**. The long name has been changed to **8 mm flygplanskulspruta m/22-37R**.
            - **Ksp m/22 Fh** renamed to **fplksp m/22Fh**. The long name has been changed to **8 mm flygplanskulspruta m/22Fh**.
            - **Ksp m/22 Fv** renamed to **fplksp m/22Fv**. The long name has been changed to **8 mm flygplanskulspruta m/22Fv**.
            - **8 mm ksp m/36 machine gun** renamed to **8 mm kulspruta m/36**.
            - **7.62 mm ksp m/39B machine gun** renamed to **7,62 mm kulspruta m/39B**.
            - **7.62 mm ksp 39 C machine gun** renamed to **7,62 mm kulspruta m/39C**.
            - **7.62 mm ksp 58 machine gun** renamed to **7,62 mm kulspruta m/58**.
            - **12.7 mm ksp 88 machine gun** renamed to **12,7 mm kulspruta m/88**.
            - **7.62 mm ksp 94 machine gun** renamed to **7,62 mm kulspruta m/94**.
            - **Akan m/39A** (the 12.7 mm one) renamed to **akan m/39A**. The long name has been changed to **12,7 mm automatkanon m/39A**.
            - **Akan m/39** (the 13.2 mm one) renamed to **akan m/39**. The long name has been changed to **13,2 mm automatkanon m/39**.
            - **Akan m/39A** (the 13.2 mm one) renamed to **akan m/39A**. The long name has been changed to **13,2 mm automatkanon m/39A**.
            - **Akan m/40** renamed to **akan m/40**. The long name has been changed to **12,7 mm automatkanon m/40**.
            - **20 mm Pvlvkan m/40 cannon** renamed to **20 mm automatkanon m/40**.
            - **20 mm lvakan m/40B cannon** renamed to **20 mm automatkanon m/40**.
            - **Akan m/41A** renamed to **akan m/41A**. The long name has been changed to **20 mm automatkanon m/41A**.
            - **Akan m/45** (the 12.7 mm one) renamed to **akan m/45**. The long name has been changed to **12,7 mm automatkanon m/45**.
            - **Akan m/45** (the 20 mm one) renamed to **akan m/45**. The long name has been changed to **20 mm automatkanon m/45**.
            - **20 mm Akan m/45B cannon** renamed to **20 mm automatkanon m/45B**.
            - **Akan m/47** renamed to **akan m/47**. The long name has been changed to **57 mm automatkanon m/47**.
            - **Akan m/47B** renamed to **akan m/47B**. The long name has been changed to **20 mm automatkanon m/47B**.
            - **Akan m/47C** renamed to **akan m/47C**. The long name has been changed to **20 mm automatkanon m/47C**.
            - **20 mm Akan m/47D cannon** renamed to **20 mm automatkanon m/47D**.
            - **Akan m/49** renamed to **akan m/49**. The long name has been changed to **20 mm automatkanon m/49**.
            - **Akan m/55** renamed to **akan m/55**. The long name has been changed to **30 mm automatkanon m/55**.
            - **Akan m/75** renamed to **akan m/75**. The long name has been changed to **30 mm automatkanon m/75**.
            - **Akan m/85** renamed to **akan m/85**. The long name has been changed to **27 mm automatkanon m/85**.
            - **40 mm Akan m/70B cannon** renamed to **40 mm automatkanon m/70B**.
            - **37 mm kan m/38 cannon** renamed to **37 mm kanon m/38**.
            - **75 mm lvkan m/37 A cannon** renamed to **7,5 cm luftvärnskanon m/37A**.
            - **75 mm kan m/41 cannon** renamed to **7,5 cm kanon m/41**.
            - **57 mm Pvkan m/43 cannon** renamed to **57 mm pansarvärnskanon m/43**.
            - **75 mm Pvkan m/43 cannon** renamed to **7,5 cm pansarvärnskanon m/43**.
            - **40 mm lvakan m/36 cannon** renamed to **40 mm luftvärnsautomatkanon m/36**
            - **40 mm lvakan m/48 cannon** renamed to **40 mm luftvärnsautomatkanon m/48**
            - **150 mm fsthaub m/02 recoiless rifle** renamed to **15 cm fästningshaubits m/02**.
            - **105 mm kan m/44 cannon** renamed to **10,5 cm kanon m/44**.
            - **105 mm kan Ikv 103 cannon** renamed to **10,5 cm kanon infanterikanonvagn 103**.
            - **75 mm kan Strv 74** renamed to **7,5 cm kanon stridsvagn 74**.
            - **155 mm kan m/60 cannon** renamed to **15,5 cm bandkanon 1**.
            - **90 mm kan Ikv 91** renamed to **9 cm kanon infanterikanonvagn 91**.
            - **84 mm kan Strv 81** renamed to **8,4 cm kanon stridsvagn 81**.
            - **105 mm kan Strv 101** renamed to **10,5 cm kanon stridsvagn 101**.
            - **105 mm kan Strv 101** (the **strv 104**'s one) renamed to **10,5 cm kanon stridsvagn 104**.
            - **105 mm kan Strv 101** (the **strv 105**'s one) renamed to **10,5 cm kanon stridsvagn 105**.
            - **105 mm L74 cannon** renamed to **10,5 cm kanon stridsvagn 103**.
            - **120 mm CTG cannon** renamed to **RUAG Defence 120 mm Compact Tank Gun**.
            - **120 mm kan Strv 121** renamed to **12 cm kanon stridsvagn 121**.
            - **120 mm kan Strv 122** renamed to **12 cm kanon stridsvagn 122**.
        - Bombs:
            - **m/37a** renamed to **mb m/37AT**. The long name has been changed to **50 kg minbomb m/37AT**.
            - **m/42** renamed to **sb m/42**. The long name has been changed to **50 kg sprängbomb m/42**.
            - **m/47** renamed to **sb m/47**. The long name has been changed to **50 kg sprängbomb m/47**.
            - **m/61** renamed to **sb m/61**. The long name has been changed to **120 kg sprängbomb m/61**.
            - **m/71** renamed to **sb m/71**. The long name has been changed to **120 kg sprängbomb m/71 "Virgo"**.
            - **m/71** (the high drag one) renamed to **sb m/71 (bfask m/61)**. The long name has been changed to **120 kg sprängbomb m/71 "Virgo" (bombfallskärm m/61)**.
            - **m/37b** renamed to **mb m/37BT**. The long name has been changed to **250 kg minbomb m/37BT**. This bomb is not used on anything ingame and is just in the files.
            - **m/40** renamed to **mb m/40**. The long name has been changed to **250 kg minbomb m/40**.
            - **m/50** renamed to **mb m/50**. The long name has been changed to **250 kg minbomb m/50**.
            - **m/41** renamed to **mb m/41**. The long name has been changed to **500 kg minbomb m/41**.
            - **m/56** renamed to **mb m/56**. The long name has been changed to **500 kg minbomb m/56 "Lyra"**.
            - **m/50** renamed to **mb m/50**. The long name has been changed to **600 kg minbomb m/50 "Hercules"**.
            - **m/58** renamed to **brandb m/50**. The long name has been changed to **500 kg brandbomb m/58 "Norma"**.
        - Torpedoes:
            - **m/36** renamed to **torp m/36**. The long name has been changed to **45 cm torped m/36**. This torpedo is not used on anything ingame and is just in the files.
            - **m/38** renamed to **torp m/38**. The long name has been changed to **45 cm torped m/38**.
            - **m/41** renamed to **torp m/41**. The long name has been changed to **45 cm torped m/41**.
        - Fuel tanks:
            - **Drop tank (1250 L)** renamed to **X-tank**.
    - **AGM-130A-2** renamed to **AGM-130A-12**. Also the name actually displays now. Previously it didn't because Gaijin just changed the file name from the dev server to the live server because they replaced it with a new variant. The modification has been corrected.
    - The **M-10T obr. 1938/40 gg.** has had its caliber tag corrected from 130 mm to 152 mm.
    - The **ML-20S** has had its caliber tag corrected from 130 mm to 152 mm.
    - **Gun, 75mm, XM274** renamed to **75mm Advanced Design Mobility and Agility Gun System**.
    - **7,70 LKk/36** renamed to **7,70 lkk/36**. The long name has been changed to **7,70 mm lentokonekivääri mallia 1936**.
    - **12,70 LKk/42** renamed to **12,70 lkk/42**. The long name has been changed to **12,70 mm lentokonekivääri mallia 1942**.
    - The **3-K** has had its type tag corrected from **MG** to **CNN**.
    - The **M40A1** and **M40A1C** have had their type tags changed from **CNN** to **CNN-RCL** ("RCL" stands for "recoiless").
    - **M-845** renamed to **Soltam Systems M-845**.

### Engines:

- #### Changes:

    - Fixed a missing quotation mark after the **D12** engine that caused all other text in the file to be shown afterwards (the **VBCI VCI** had this issue).

## 1.11.00 - 17-12-2024

### Vehicles:

- #### Additions:

    - Update "Storm Warning" additions:
        - **Max/Emil** folder
        - **Flak Sfl/M44** folder
        - **Ostwind/Wirbelwind** folder
        - **Osa/Strela** (UK) folder
        - **ARL/M4A3E2** folder
        - **AuF/ACRA** folder
        - **Osa/Strela** (Italy) folder
        - **Rochev/Tager** folder
        - **M44** (France / Belgium)
        - **HQ17**
        - **Rafale C F3**
        - **VBCI**
        - **EF-2000** (Germany)
        - **F-2000A**
        - **Typhoon FGR.4**
        - **Strela-10M** (Germany)
        - **Strela-10M** (UK / India)
        - **Strela-10M** (Italy / Hungary)
        - **PzH 2000**
        - **PzH 2000HU**
        - **M44** (USA)
        - **M44** (UK)
        - **M44** (Germany)
        - **M44** (Japan)
        - **M44** (Italy)
        - **Z4 Zerstörer**
        - **Namer Tsrikhon**
        - **AH-64D** (France / Netherlands)
        - **CV 90 Mk.IV**
        - **Alpha Jet A** (Japan / Thailand)
        - **Alpha Jet TH** (Japan / Thailand)
        - **A-7E** (Japan / Thailand)
        - **F-84G-21-RE** (Japan / Thailand)
        - **F-5A** (Japan / Thailand)
        - **F-5T SCU** (Japan / Thailand)
        - **F-16A OCU** (Japan / Thailand)
        - **AV-8S Late** (Japan / Thailand)
        - **HMS Rodney**
        - **RDF/LT**
        - **Su-33**
        - **BMD-4M**
        - **Archangelsk**
        - **RN Ghibli**
        - **La Galissoniere**
        - **Tiger Ost**
        - **Tiger West**
        - **Ostwind Ost**
        - **Two Fronts** (folder)
        - **Tor/HQ** (folder)
        - **Ersatz Yorck**
        - **Kfir C.10**
        - **M.B.151C.1**
        - **T-80UD/BE**
        - **IJN Kirishima**

- #### Changes:

    - Update "Storm Warning" changes:
        - **Max/Emil** folder renamed to **Pz.Sfl. IVa**.
        - **Flak Sfl/M44** folder renamed to **Flak 37 Sfl. / PzH M 44**.
        - **Ostwind/Wirbelwind** folder renamed to **Ostwind / Wirbelwind**.
        - **Osa/Strela** folder renamed to **9A33BM3 / 35M**.
        - **ARL/M4A3E2** folder renamed to **ARL 44 / M4A3E2**.
        - **AuF/ACRA** folder renamed to **AMX 30 Au F1 / (T 142)**.
        - **Rochev/Tager** folder renamed to **Rokhev A / Zaḥalam Tager**.
        - The **M44**'s (France / Belgium) long name has been changed to **G-279 | Howitzer, Self-Propelled, Full Tracked: 155mm, M44**.
        - The **HQ17**'s long name has been changed to **HQ17 Dìduìkōng Fēidàn Xìtong**.
        - **Rafale C F3** renamed to **Rafale C (F3R)**. The long name has been changed to **Dassault Aviation | Rafale C (F3R)**.
        - **VBCI** renamed to **VBCI VCI**. The long name has been changed to **Véhicule Blindé de Combat d'Infanterie, Véhicule de Combat d'Infanterie**.
        - **EF-2000** (Germany) renamed to **Eurofighter (T2 B10)**. The long name has been changed to **Eurofighter Jagdflugzeug | Kampfflugzeug Eurofighter (Tranche 2 Block 10)**.
        - **F-2000A** renamed to **F-200A (T2 B15)**. The long name has been changed to **Eurofighter Jagdflugzeug | F-2000A Typhoon (Tranche 2 Block 15)**.
        - **Typhoon FGR.4** renamed to **Typhoon F.G.R. Mk. 4**. The long name has been changed to **Eurofighter Jagdflugzeug | Typhoon F.G.R. Mk. 4**.
        - **Strela-10M** (Germany) renamed to **9A35M**. The long name has been changed to **BM 9A35M "Strela-10M"**.
        - **Strela-10M** (UK / India) renamed to **9A35M**. The long name has been changed to **BM 9A35M "Strela-10M"**.
        - **Strela-10M** (Italy / Hungary) renamed to **9A35M**. The long name has been changed to **BM 9A35M "Strela-10M"**.
        - **PzH 2000** renamed to **PzH 2000 A1**. The long name has been changed to **Panzerhaubitze 2000 A1**.
        - **PzH 2000HU** renamed to **PzH 2000 HU**. The long name has been changed to **Panzerhaubitze 2000 HU**.
        - The **M44**'s (USA) long name has been changed to **G-279 | Howitzer, Self-Propelled, Full Tracked: 155mm, M44**.
        - The **M44**'s (UK) long name has been changed to **G-279 | Howitzer, Self-Propelled, Full Tracked: 155mm, M44**.
        - **M44** (Germany) renamed to **PzH M 44**. The long name has been changed to **Panzerhaubitze M 44**.
        - **M44** (Japan) renamed to **M44A1**. The long name has been changed to **M44A1 155mm Ji Hashi Ryūdanhō**.
        - **M44** (Italy) renamed to **155/23 M44**. The long name has been changed to **Semovente da 155/23 M44**.
        - **Z4 Zerstörer** renamed to **Z 4 (D 178)**. The long name has been changed to **Klasse 119 | Z 4 (D 178) (1960)**.
        - **Namer Tsrikhon** renamed to **Namer Ṣariaḥ**.
        - The **AH-64D**'s (France / Netherlands) long name has been changed to **Helicopter, Attack, AH-64D Longbow Apache**.
        - **CV 90 Mk.IV** renamed to **CV90 MkIV**. The long name has been changed to **BAe Systems | BAe CV90 MkIV**.
        - **Alpha Jet A** (Japan / Thailand) renamed to **B.J.7**. The long name has been changed to **Avions Marcel Dassault-Breguet Aviation / Dornier Flugzeugwerke | B.J.7**.
        - **Alpha Jet TH** (Japan / Thailand) renamed to **B.J.7 (2004)**. The long name has been changed to **Avions Marcel Dassault-Breguet Aviation / Dornier Flugzeugwerke | B.J.7 (2004)**.
        - **A-7E** (Japan / Thailand) renamed to **B.JT.1K**. The long name has been changed to **LTV Corperation | B.JT.1K**.
        - **F-84G-21-RE** (Japan / Thailand) renamed to **B.Kh.16**. The long name has been changed to **North American Rockwell | B.Kh.16**.
        - **F-5A** (Japan / Thailand) renamed to **B.Kh.18**. The long name has been changed to **Northrop Corporation | Northrop N-156F | B.Kh.18**.
        - **F-5T SCU** (Japan / Thailand) renamed to **B.Kh.18Kh (2003)**. The long name has been changed to **Northrop Corporation / Elbit Systems | Northrop F-5-21 / Elbit F-5T Tigris | B.Kh.18Kh (2003)**.
        - **F-16A OCU** (Japan / Thailand) renamed to **B.Kh.19**. The long name has been changed to **General Dynamics Corporation | B.Kh.19**.
        - **JAS39C** (Japan / Thailand) renamed to **B.Kh.20**. The long name has been changed to **Saab | Saab 39 C | B.Kh.20**.
        - **AV-8S Late** (Japan / Thailand) renamed to **B.KhL.1 (late)**. The long name has been changed to **Hawker Siddeley Aviation | B.KhL.1 (late)**.
        - **HMS Rodney** renamed to **HMS Rodney (29)**. The long name has been changed to **Cammell Laird & Co. / Rosyth Dockyard | Nelson-class | HMS Rodney (29) (1940)** (also part of the British naval rework).
        - **RDF/LT** renamed to **14.8 Ton RDF/LT**. The long name has been changed to **AAI Corperation | AAI 14.8 Ton Rapid Deployment Force Light Tank**.
        - The **Su-33**'s long name has been changed to **PAO Kompaniâ Sukhoj | izd. T-10K | Su-33**.
        - The **BMD-4M**'s long name has been changed to **Ob"yekt 960M | BMD-4M**.
        - **Archangelsk** renamed to **Arkhangyel'sk**. The long name has been changed to **Portsmouth Royal Dockyard / Philadelphia Navy Yard | Linkor Tip Rojâl Sovyeryen | Arkhangyel'sk**.
        - **RN Ghibli** renamed to **Ghibli (GH)**. The long name has been changed to **Cantiere navale di Castellammare di Stabia | Torpediniera Classe Ciclone | Ghibli (GH)**.
        - **La Galissoniere** renamed to **La Galissonnière**. The long name has been changed to **Arsenal de Brest | Classe La Galissonnière | La Galissonnière**.
        - **Tiger Ost** renamed to **Tiger E (früh) "Ostfront"**. The long name has been changed to **Panzerkampfwagen Tiger Ausf. E (früh) "Ostfront"**.
        - **Tiger West** renamed to **Tiger E (früh) "Westfront"**. The long name has been changed to **Panzerkampfwagen Tiger Ausf. E (früh) "Westfront"**.
        - **Ostwind Ost** renamed to **Ostwind II "Ostfront"**. The long name has been changed to **Flakpanzerkampfwagen IV (3,7cm Fla.K.-Zwilling) | Ostwind II "Ostfront"**.
        - **Two Fronts** (folder) renamed to **Tiger E (früh) "Ostfront" / "Westfront" / Ostwind II "Ostfront"**.
        - **Tor/HQ** (folder) renamed to **9A331 / HQ17**.
        - The **Ersatz Yorck**'s long name has been changed to **Stettiner Maschinenbau Actien-Gesellschaft Vulcan | großer Kreuzer Klasse Ersatz Yorck | Ersatz Yorck**.
        - **T-26-1** (China) renamed to **T-26 (1933)**. The long name has been changed to **T-26 obr. 1933 g.**. This is counted as a change for Storm Warning because the Chinese **T-26**s got a new model in this update.
        - **T-26-1 (200th Div.)** (China) renamed to **T-26 (1933) (Dì 200 Shī)**. The long name has been changed to **T-26 obr. 1933 g. (Dì 200 Shī)**. This is counted as a change for Storm Warning because the Chinese **T-26**s got a new model in this update.
        - **Kfir C.10** renamed to **Kfir Block 60**.
        - **M.B.151C.1** renamed to **M.B.151-C1**. The long name has been changed to **Société des Avions Marcel Bloch | M.B.151-C1**.
        - **T-80UD/BE** renamed to **T-80UD**. The long name has been changed to **Ob'êkt 478BYe | T-80UD Byeryeza**.
        - **IJN Kirishima** renamed to **Kirishima**. The long name has been changed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo / Sasebo Kaigun Kōshō | Kongō Gata Senkan (B-46) | Kirishima (1942)**.
    - British bluewater fleet rework:
        - **HMS Abdiel (M39)** renamed to **HMS Abdiel (M 39)**. The long name has been changed to **J. Samuel White & Co. / Palmers Shipyard | Abdiel-class | HMS Abdiel (M 39) (1942)**. Its long distance tag has been changed to **Minelayer**.
        - The **HMS Arethusa (26)**'s long name has been changed to **Chatham Royal Dockyard / Charleston Naval Shipyard | Arethusa-class | HMS Arethusa (26) (1943)**.
        - **HMS Armada (D14)** renamed to **HMS Armada (R 14)**. The long name has been changed to **R. & W. Hawthorn, Leslie & Co. | Battle-class | HMS Armada (R 14)**.
        - The **HMS Barham (97)**'s long name has been changed to **John Brown & Co. / Cromarty Harbour | Queen Elizabeth-class | HMS Barham (97) (1917)**. Its long distance tag has been changed to **Dreadnought**.
        - **HMS Belfast (C35)** renamed to **HMS Belfast (C 35)**. The long name has been changed to **Harland & Wolff Group Holdings / Devonport Royal Dockyard | Town-class | HMS Belfast (C 35) (1959)**.
        - **HMS Brissenden (L79)** renamed to **HMS Brissenden (L 79)**. The long name has been changed to **John I. Thornycroft & Co. / Pembroke Dockyard | Type IV Hunt-class | HMS Brissenden (L 79) (1945)**.
        - **HMS Cadiz (D79)** renamed to **HMS Cadiz (D 79)**. The long name has been changed to **Fairfield Shipbuilding & Engineering Co. | Battle-class | HMS Cadiz (D 79)**.
        - **HMS Calpe (L71)** renamed to **HMS Calpe (L 71)**. The long name has been changed to **Swan Hunter & Wigham Richardson / Malta Dockyard | Type II Hunt-class | HMS Calpe (L 71) (1945)**.
        - **HMS Churchill (I45)** renamed to **HMS Churchill (I 45)**. The long name has been changed to **Newport News Shipbuilding and Dry Dock Co. / Charleston Naval Shipyard | Town-class | HMS Churchill (I 45) (1943)**.
        - **HMS Colossus** renamed to **HMS Colossus (93)**. The long name has been changed to **Scotts Shipbuilding & Engineering Co. | Colossus-class | HMS Colossus (93) (1917)**. Its long distance tag has been changed to **Dreadnought**.
        - **HMS Daring (D05)** renamed to **HMS Daring (D 05)**. The long name has been changed to **Swan Hunter & Wigham Richardson | Daring-class | HMS Daring (D 05)**.
        - **HMS Diamond (D35)** renamed to **HMS Diamond (D 35)**. The long name has been changed to **John Brown & Co. | Daring-class | HMS Diamond (D 35)**.
        - **HMS Diana (D126)** renamed to **HMS Diana (D 126)**. The long name has been changed to **Yarrow & Co. | Daring-class | HMS Diana (D 126) (1959)**.
        - The **HMS Dido (37)**'s long name has been changed to **Cammell Laird & Co. / Brooklyn Navy Yard | Dido-class | HMS Dido (37) (1941)**.
        - **HMS Dreadnought** renamed to **HMS Dreadnought (00)**. The long name has been changed to **Portsmouth Royal Dockyard | Dreadnought-class | HMS Dreadnought (00) (1917)**. Its long distance tag has been changed to **Dreadnought**.
        - **HMS Enterprise (D52)** renamed to **HMS Enterprise (D 52)**. The long name has been changed to **John Brown & Co. / Devonport Royal Dockyard | Emerald-class | HMS Enterprise (D 52) (1944)**.
        - **HMS Eskimo (F75)** renamed to **HMS Eskimo (G 75)**. The long name has been changed to **Vickers-Armstrongs / Barrow-in-Furness | Tribal-class | HMS Eskimo (G 75) (1940)**. Also, just a little reminder for y'all that "Eskimo" is a slur and you should not call Inuit people that.
        - The **HMS Glorious (77)**'s long name has been changed to **Harland & Wolff Group Holdings | Courageous-Class | HMS Glorious (77) (1917)**.
        - **HMS Grafton (H89)** renamed to **HMS Grafton (H 89)**. The long name has been changed to **John I. Thornycroft & Co. | G-class | HMS Grafton (H 89)**.
        - **HMCS Haida (G63)** renamed to **HMCS Haida (G 63)**. The long name has been changed to **Vickers-Armstrongs | Tribal-class | HMCS Haida (G 63)**.
        - **HMS Hawkins (D86)** renamed to **HMS Hawkins (D 86)**. The long name has been changed to **Chatham Royal Dockyard / Portsmouth Royal Dockyard | Hawkins-class | HMS Hawkins (D 86) (1942)**.
        - The **HMS Hood (51)**'s long name has been changed to **John Brown & Co. / Rosyth Dockyard | Admiral-class | HMS Hood (51) (1941)**.
        - The **HMS Invincible (85)**'s long name has been changed to **Sir W G Armstrong Whitworth & Co. / Devonport Royal Dockyard | Invincible-class | HMS Invincible (85) (1914)**.
        - The **HMS Iron Duke (18)**'s long name has been changed to **Portsmouth Royal Dockyard | Iron Duke-class | HMS Iron Duke (18) (1929)**. Its long distance tag has been changed to **Dreadnought**.
        - **HMS Jervis (F00)** renamed to **HMS Jervis (G 00)**. The long name has been changed to **R. & W. Hawthorn, Leslie & Co. / Belfast Dry Dock | J-class | HMS Jervis (G 00) (1945)**.
        - **HMS Kelvin (F37)** renamed to **HMS Kelvin (F 37)**. The long name has been changed to **Fairfield Shipbuilding & Engineering Co. | K-class | HMS Kelvin (F 37)**.
        - The **HMS Kent (54)**'s long name has been changed to **Chatham Royal Dockyard | County-class | HMS Kent (54) (1934)**.
        - The **HMNZS Leander (75)**'s long name has been changed to **Vickers-Armstrongs / Auckland Dockyard | Leander-class | HMNZS Leander (75) (1941)**.
        - **HMS Liverpool (C11)** renamed to **HMS Liverpool (C 11)**. The long name has been changed to **Fairfield Shipbuilding & Engineering Co. / Rosyth Dockyard | Town-class | HMS Liverpool (C 11) (1944)**.
        - The **HMS London (69)**'s long name has been changed to **Fairfield Shipbuilding & Engineering Co. / Rosyth Dockyard | County-class | HMS London (69) (1944)**.
        - **HMS Marlborough (79)** renamed to **HMS Marlborough (66)**. The long name has been changed to **Devonport Royal Dockyard | Iron Duke-class | HMS Marlborough (66) (1929)**.
        - **HMS Mohawk (L31)** renamed to **HMS Mohawk (L 31)**. The long name has been changed to **John I. Thornycroft & Co. | Tribal-class | HMS Mohawk (L 31)**.
        - **HMS Montgomery (G95)**. The long name has been changed to **HMS Montgomery (G 95)**. The long name has been changed to **Bath Iron Works / Barrow-in-Furness | Town-class | HMS Montgomery (G 95) (1941)**.
        - **HMAS Nepal (G25)** renamed to **HMS Nepal (G 25)**. The long name has been changed to **John I. Thornycroft & Co. / HMAS Kuttabul | N-class | HMAS Nepal (G 25) (1943)**.
        - The **HMS Norfolk (78)**'s long name has been renamed to **Fairfield Shipbuilding & Engineering Co. / Portsmouth Royal Dockyard | County-class | HMS Norfolk (78) (1943)**.
        - The **HMS Orion (52)**'s long name has been changed to **Portsmouth Royal Dockyard | Orion-class | HMS Orion (52)**. Its long distance tag has been changed to **Dreadnought**.
        - The **HMS Queen Mary (14)**'s long name has been changed to **Palmers Shipbuilding and Iron Co. | Queen Mary-class | HMS Queen Mary (14)**.
        - The **HMS Renown (72)**'s long name has been changed to **Fairfield Shipbuilding & Engineering Co. / Rosyth Dockyard | Renown-class | HMS Renown (72) (1943)**.
        - The **HMS Repulse (34)**'s long name has been changed to **John Brown & Co. / Rosyth Dockyard | Renown-class | HMS Repulse (34) (1941)**.
        - **HMS Southamptom (C83)** renamed to **HMS Southampton (C 83)**. The long name has been changed to **John Brown & Co. / Tyne Shipyard | Town-class | HMS Southampton (C 83) (1940)**.
        - **HMS Tiger (C20)** renamed to **HMS Tiger (C 20)**. The long name has been changed to **John Brown & Co. | Tiger-class | HMS Tiger (C 20)**.
        - **HMAS Tobruk (D37)** renamed to **HMAS Tobruk (D 37)**. The long name has been changed to **Cockatoo Docks and Engineering Co. | Battle-class | HMAS Tobruk (D 37)**.
        - **HMS Valhalla (G45)** renamed to **HMS Valhalla (D 44)**. The long name has been changed to **Cammell Laird & Co. / Port Edgar | Admiralty V-class | HMS Valhalla (D 44) (1923)**.
        - **HMS Vega (L41)** renamed to **HMS Vega (L 41)**. The long name has been changed to **William Doxford & Sons / Chatham Royal Dockyard | Admiralty V-class | HMS Vega (L 41) (1939)**.
        - **HMS Verdun (L93)** renamed to **HMS Verdun (L 93)**. The long name has been changed to **R. & W. Hawthorn, Leslie & Co. / Chatham Royal Dockyard | Admiralty V-class | HMS Verdun (L 93) (1940)**.
        - The **HMS York (90)**'s long name has been changed to **Palmers Shipbuilding and Iron Co. / Royal Albery Dockyard | York-class | HMS York (90) (1940)**.
        - The **ORP Garland (H 37)**'s long name has been changed to **Fairfield Shipbuilding & Engineering Co. / Smiths Dockyard | G-class | ORP Garland (H 37) (1942)**.
    - The **I.A.R.93-B**'s long name has been changed to **Avioane Craiova | I.A.R.93-B Vultur**. This was supposed to be done in 1.10.02 and "Vultur" was in the spreadsheet for this mod, but I forgot to add it.
    - **IAR-316B** renamed to **I.A.R.316-B**. The long name has been changed to **Industria Aeronautică Română | I.A.R.316-B**.
    - **VBCI 2 (MCT-30)** renamed to **VBCI MK2 (MCT-30)**. The long name has been changed to **Véhicule Blindé de Combat d'Infanterie MK2 (MCT-30)**. The long distance tag has been changed to **IFV**.
    - The **CV9035NL**'s long distance name has been changed from **Light tank** to **IFV**.
    - The **B.Kh.18Kh**'s long name has been changed to **Northrop Corporation | Northrop F-5-21 | B.Kh.18Kh (1988)**.
    - The **Ostwind II**'s long name has been changed to **Flakpanzerkampfwagen IV (3,7cm Fla.K.-Zwilling) | Ostwind II**.
    - **Inf.-Pz.Kpfw. 750 (e)** renamed to **I.Pz.Kpfw. 750 (e)**.

### Weaponry:

- #### Additions:

    - Update "Storm Warning" additions:
        - **30 mm NEXTER 30M791 cannon**
        - **25 mm CN25 M811 cannon**
        - **FAB-1500M-54**
        - **FAB-3000M-54**
        - **FAB-3000 UMPK**
        - **GBU-22 Paveway III**
        - **AGM-130A**
        - **AASM 250 (SBU 38)**
        - **AASM 250 (SBU 64)**
        - **AASM 250 (SBU 54)**
        - **AASM 500** (IR-guided)
        - **AASM 500** (laser-guided)
        - **Drop tank (2000 liters.)** (for the **Rafale C (F3R)**)
        - **Flares (countermeasure)** (just new flare text)
        - **TGAG-5**
        - **IR+IOG+GNSS** (guidance type)
        - **Countermeasures** (a new BOL pod MAW or something)
        - **Flares (countermeasure)** (some new flare MAW thing idk)
        - **AIM-9P-4** (new one for Thai stuff)
        - **R-27ER** (new one for the **Su-33**)
        - **155 mm M45 cannon**
        - **155 mm Rheinmetall L/52 howitzer**
        - **25 mm/60 Hotchkiss automatic cannon**
        - **6 inch/50 BL Mark XXII cannon**
        - **622 mm Mk.I torpedo**
        - **16 inch/45 BL Mark I cannon**
        - **16 inch/45 BL Mark I mod. 2 cannon**
        - **16 inch HE**
        - **16 inch Mark Ia APCBC**
        - **Drop tank (1000 liters.)** (for the **Typhoon F.G.R. Mk. 4**)
        - **AIM-9L/I-1**
        - **4.7 inch/40 Mk.XII cannon**
        - **HQ17 SAM**
    - The following guns have had their caliber and type tags added:
        - **30M791**
        - **M811**
        - **M45**
    - The following bombs and fuel tanks have had their mass and type tags added:
        - **FAB-1500M-54**
        - **FAB-3000M-54**
        - **FAB-3000M-54 (UMPK)**
        - **GBU-22/B**
        - **RPL 741**
    - The following missiles have had their type tags added:
        - **AGM-130A-2**
        - **AASM 250 (SBU 38)**
        - **AASM 250 (SBU 64)**
        - **AASM 250 (SBU 54)**
        - **AASM 500 (SBU 64)**
        - **AASM 500 (SBU 54)**
        - **AIM-9P-4** (new one for Thai stuff)
        - **R-27ER** (new one for the **Su-33**)
        - **AIM-9L/I-1**
    - The caliber tag has been added to the new countermeasure BOL whatever thingy.

- #### Changes:

    - Update "Storm Warning" changes:
        - **30 mm NEXTER 30M791 cannon** renamed to **30M791**.
        - **25 mm CN25 M811 cannon** renamed to **M811**.
        - **1500 kg FAB-1500M-54 bomb** renamed to **FAB-1500M-54**.
        - **3000 kg FAB-3000M-54 bomb** renamed to **FAB-3000M-54**.
        - **FAB-3000 UMPK** renamed to **FAB-3000M-54 (UMPK)**. The long name has been changed to **FAB-3000M-54 (Unificzirovannyj Modul' Planirovaniâ i Korryekczii)**.
        - **GBU-22 Paveway III** renamed to **GBU-22/B**. The long name has been changed to **Bomb, Guided, GBU-22/B Paveway III**.
        - **AGM-130A** renamed to **AGM-130A-2**. The long name has been changed to **Guided Missile, Air to Surface, AGM-130A-2**.
        - The **AASM 250 (SBU 38)**'s long name has been changed to **AASM HAMMER | AASM 250 (SBU 38)**.
        - The **AASM 250 (SBU 64)**'s long name has been changed to **AASM HAMMER | AASM 250 (SBU 64)**.
        - The **AASM 250 (SBU 54)**'s long name has been changed to **AASM HAMMER | AASM 250 (SBU 54)**.
        - **AASM 500** (IR-guided) renamed to **AASM 500 (SBU 64)**. The long name has been changed to **AASM HAMMER | AASM 500 (SBU 64)**.
        - **AASM 500** (laser-guided) renamed to **AASM 500 (SBU 54)**. The long name has been changed to **AASM HAMMER | AASM 500 (SBU 54)**.
        - **Drop tank (2000 liters.)** renamed to **RPL 741**.
        - **IR+IOG+GNSS** renamed to **IR + IOG + GNSS**.
        - The **AIM-9P-4**'s (new one for Thai stuff) long name has been changed to **Guided Missile, Air to Air, AIM-9P-4 Sidewinder**.
        - **R-27ER** (new one for the **Su-33**) renamed to **R-27ÈR**.
        - **155 mm M45 cannon** renamed to **Howitzer, 155mm, M45**.
        - **Drop tank (1000 liters.)** (for the **Typhoon F.G.R. Mk. 4**) renamed to **Drop tank (1000 L)**.

### Modifications:

- #### Additions:

    - Update "Storm Warning" additions:
        - **GBU-54** (a new one)
        - **GBU-55**
        - **AASM 250 (SBU 38)**
        - **AASM 250 (SBU 64)**
        - **AASM 250 (SBU 54)**
        - **GBU-12/22**
        - **GBU-48**
        - **Additional ERA Kit** (for the **BMD-4M**)
        - **AIM-9P-4**
        - **FAB-3000 UMPK**

- #### Changes:

    - Update "Storm Warning" changes:
        - **GBU-54** renamed to **GBU-54(V)1/B**
        - **GBU-55** renamed to **GBU-55(V)1/B**
        - **GBU-12/22** renamed to **GBU-12/B / 22/B**.
        - **GBU-48** renamed to **GBU-48(V)1/B**
        - **Additional ERA Kit** renamed to **Additional armor**
        - **FAB-3000 UMPK** renamed **FAB-3000M-54 (UMPK)**

### Engines:

- #### General:

    - All transmissions have been moved over to the engines file.

- #### Additions:

    - Update "Storm Warning" additions:
        - **General Motors** (manufacturer)
        - **EuroJet** (manufacturer)
        - **Volvo** (manufacturer)
        - **ZF** (manufacturer)
        - **MTU 881 Ka-500**
        - **6V53T**
        - **Viper Mk 633-47**
        - **M88-2**
        - **AL-31F series 3**
        - **D12**
        - **7HP902** (transmission)

- #### Changes:

    - Update "Storm Warning" changes:
        - **EuroJet** renamed to **EuroJet Turbo**.
        - **ZF** renamed to **ZF Friedrichshafen**.
        - **AL-31F series 3** renamed to **AL-31F3**.

### Sensors:

- #### Additions:

    - Update "Storm Warning" additions:
        - **RBE2 AESA**
    - The **RBE2-AA** radar has had its type tag added.

- #### Changes:

    - Update "Storm Warning" changes:
        - **RBE2 AESA** renamed to **RBE2-AA**.

### Loading screens:

- #### Additions:

    - Update "Storm Warning" additions:
        - **Typhoon and Rafale**
        - **PzH 2000***

- #### Changes:

    - Update "Storm Warning" changesL:
        - **Typhoon and Rafale** renamed to **Eurofighter (T2 B10) and Rafale C (F3R)**.
        - **PzH 2000** renamed to **PzH 2000 A1**.

## 1.10.02 - 09-12-2024

### Vehicles:

- #### Additions:

    - **Société Nouvelle des Forges et Chantiers de la Méditerranée** has been added as the manufacturer for the following vehicles:
        - **2C**
        - **2C bis**

- #### Changes:

    - Italian naval rework:
        - Bluewater fleet:
            - The **Aquila (AQ)**'s long name has been changed to **Cantieri navali Pattison | Cacciatorpediniere Classe Aquila | Aquila (AQ)**.
            - The **Comandante Margottini (MA)**'s long name has been changed to **Odero-Terni-Orlando Cantieri di Livorno | Cacciatorpediniere Classe Comandanti Medaglie d'Oro, 1ª Serie | Comandante Margottini (MA)**.
            - The **Impetuoso (D 558)**'s long name has been changed to **Cantiere navale di Riva Trigoso | Cacciatorpediniere Classe Indomito | Impetuoso (D 558)**.
            - The **Geniere (D 555)**'s long name has been changed to **Seattle-Tacoma Shipbuilding Corporation | Cacciatorpediniere Classe Fante | Geniere (D 555)**.
            - The **Dardo (DR)**'s long name has been changed to **Cantiere navale di Sestri Ponente | Cacciatorpediniere Classe Freccia | Dardo (DR)**.
            - The **Giovanni da Verazzano (DV)**'s long name has been changed to **Cantieri navali del Quarnaro | Cacciatorpediniere Classe Navigatori | Giovanni da Verazzano (DV) (1940)**.
            - The **Aviere (AV)**'s long name has been changed to **Odero-Terni-Orlando Cantieri di Livorno | Cacciatorpediniere Classe Soldati, 1ª Serie | Aviere (AV)**.
            - The **Camicia Nera (CN)**'s long name has been changed to **Odero-Terni-Orlando Cantieri di Livorno | Cacciatorpediniere Classe Soldati, 1ª Serie | Camicia Nera (CN)**.
            - The **Geniere (GE)**'s long name has been changed to **Odero-Terni-Orlando Cantieri di Livorno | Cacciatorpediniere Classe Soldati, 1ª Serie | Geniere (GE) (1942)**.
            - The **Aquilone (AL)**'s long name has been changed to **Cantiere navale di Sestri Ponente / Cantieri navali del Quarnaro | Cacciatorpediniere Classe Turbine | Aquilone (AL) (1939)**.
            - The **Turbine (TB)**'s long name has been changed to **Cantiere navale di Sestri Ponente | Cacciatorpediniere Classe Turbine | Turbine (TB)**.
            - The **Conte di Cavour**'s long name has been changed to **Arsenale militare marittimo della Spezia / Cantiere navale Triestino | Corazzata Classe Conte di Cavour | Conte di Cavour (1944)**.
            - The **Leonardo da Vinci**'s long name has been changed to **Cantiere della Foce | Corazzata Classe Conte di Cavour | Leonardo da Vinci**.
            - The **Andrea Doria**'s long name has been changed to **Arsenale militare marittimo della Spezia / Cantiere navale Triestino | Corazzata Classe Duilio | Andrea Doria (1925)**.
            - The **Duilio**'s long name has been changed to **Cantiere navale di Castellammare di Stabia / Cantieri navali del Tirreno e Riuniti | Corazzata Classe Duilio | Duilio (1942)**.
            - The **Francesco Caracciolo**'s long name has been changed to **Cantiere navale di Castellammare di Stabia | Corazzata Classe Francesco Caracciolo | Francesco Caracciolo**.
            - The **Dante Alighieri**'s long name has been changed to **Regio arsenale / Cantiere navale Triestino | Corazzata Dante Alighieri | Dante Alighieri (1923)**.
            - The **Leone (LE)**'s long name has been changed to **Cantiere navale di Sestri Ponente | Esploratore Classe Leone | Leone (LE) (1936)**.
            - The **Attilio Regolo**'s long name has been changed to **Odero-Terni-Orlando Cantieri di Livorno | Incrociatore Leggero Classe Capitani Romani | Attilio Regolo**.
            - The **Bartolomeo Colleoni**'s long name has been changed to **Cantiere navale di Sestri Ponente | Incrociatore Leggero Classe Condottieri Tipo Alberto di Giussano | Bartolomeo Colleoni**.
            - The **Eugenio di Savoia**'s long name has been changed to **Cantiere navale di Sestri Ponente / Cantiere navale di Castellammare di Stabia | Incrociatore Leggero Classe Condottieri Tipo Emanuele Filiberto Duca d'Aosta | Eugenio di Savoia (1943)**.
            - The **Luigi di Savoia Duca degli Abruzzi**'s long name has been changed to **Cantiere navale del Muggiano / Port of Freetown | Incrociatore Leggero Classe Condottieri Tipo Luigi di Savoia Duca degli Abruzzi | Luigi di Savoia Duca degli Abruzzi (1944)**.
            - The **Raimondo Montecuccoli**'s long name has been changed to **Cantiere navale di Sestri Ponente / Arsenale militare marittimo della Spezia | Incrociatore Leggero Classe Condottieri Tipo Raimondo Montecuccoli | Raimondo Montecuccoli (1943)**.
            - The **Etna**'s long name has  been changed to **Cantiere navale Triestino | Incrociatore Leggero Classe Etna | Etna**.
            - The **Bolzano**'s long name has been changed to **Cantiere navale di Sestri Ponente | Incrociatore Pesante Bolzano | Bolzano (1937)**.
            - The **Trento**'s long name has been changed to **Odero-Terni-Orlando Cantieri di Livorno / Arsenale militare marittimo della Spezia | Incrociatore Pesante Trento | Trento (1937)**.
            - The **Pola**'s long name has been changed to **Odero-Terni-Orlando Cantieri di Livorno / Cantiere navale Triestino | Incrociatore Pesante Zara | Pola (1937)**.
            - The **Zara**'s long name has been changed to **Cantiere navale del Muggiano / Cantiere navale Triestino | Incrociatore Pesante Zara | Zara (1937)**.
        - Coastal fleet:
            - The **Sparviero (P 420)**'s long name has been changed to **Cantiere navale del Muggiano | Aliscafo Missilistico Sparviero (P 420)**.
            - The **Albatros (F 543)**'s long name has been changed to **Cantiere navale di Castellammare di Stabia | Corvetta Classe Albatros | Albatros (F 543)**.
            - The **Alcione (F 544)**'s long name has been changed to **Cantiere navale di Castellammare di Stabia | Corvetta Classe Albatros | Alcione (F 544)**.
            - **Folaga (FG)** renamed to **Folaga (F 576)**. The long name has been changed to **Cantiere navale di Sestri Ponente | Corvetta Classe Gabbiano, 1ª Serie | Folaga (F 576) (1953)**.
            - The **Gabbiano (GB)**'s long name has been changed to **Cantiere navale di Voltri | Corvetta Classe Gabbiano, 1ª Serie | Gabbiano (GB)**.
            - The **MAS 441**'s long name has been changed to **Cantieri Baglietto | Motoscafo Antisommergibili Tipo Baglietto 1934 | MAS 441**.
            - The **Stefano Turr**'s long name has been changed to **Cantieri Baglietto | Motoscafo Armato Silurante Tipo Sperimentale Diesel | Stefano Turr**.
            - The **MAS 555**'s long name has been changed to **Cantiere navale Picchiotti | Motoscafo Armato Silurante Tipo Velocissimo Classe 500, 3ª Serie | MAS 555**.
            - The **MAS 561**'s long name has been changed to **Cantieri Baglietto | Motoscafo Armato Silurante Tipo Velocissimo Classe 500, 3ª Serie | MAS 561**.
            - The **MAS 569**'s long name has been changed to **Cantieri Baglietto | Motoscafo Armato Silurante Tipo Velocissimo Classe 500, 4ª Serie | MAS 569**.
            - The **Alano (L 9851)**'s long name has been changed to **Commercial Iron Works | Motocannoniera Classe Alano | Alano (L 9851)**.
            - The **MC 490**'s long name has been changed to **Cantiere navale Triestino | Motocannoniera Convertibile Tipo Sperimentale CRDA | MC 490**.
            - The **Freccia (P 493)**'s long name has been changed to **Cantieri navali del Tirreno e Riuniti | Motocannoniera Convertibile Classe 590 | Freccia (P 493)**.
            - The **Saetta (P 494)**'s long name has been changed to **Cantiere navale Triestino | Motocannoniera Convertibile Classe 590 | Saetta (P 494)**.
            - The **MS 15**'s long name has been changed to **Cantiere navale di Monfalcone | Motosiluranti Tipo CRDA 60 t, 1ª Serie | MS 15**.
            - The **MS 53**'s long name has been changed to **Cantiere navale di Monfalcone | Motosiluranti Tipo CRDA 60 t, 2ª Serie | MS 53**.
            - The **MS 74**'s long name has been changed to **Cantiere navale di Monfalcone | Motosiluranti Tipo CRDA 60 t, 2ª Serie | MS 74**. The **MS 74** is only in the files, but it is still there so I added it.
            - The **MS 472**'s long name has been changed to **Cantiere navale di Monfalcone | Motosiluranti Tipo CRDA 60 t, 2ª Serie | MS 472**.
            - The **MS 473**'s long name has been changed to **Cantiere navale di Monfalcone | Motosiluranti Tipo CRDA 60 t, 2ª Serie | MS 473**.
            - The **MS 444**'s long name has been changed to **Cantiere navale di Monfalcone | Motosiluranti Tipo Higgins da 78 Piedi | MS 444**.
            - The **MC 485**'s long name has been changed to **Lürssen Werft | Motosiluranti Tipo Lürssen S 26 | MC 485**.
            - **GIS 811** renamed to **MS 461**. The long name has been changed to **Robert Jacob Shipyard | Motosiluranti Tipo Vosper da 72 Piedi e 6 Pollici | MS 461**.
            - The **VAS 201**'s long name has been changed to **Cantieri Baglietto | Motovedette Antisommergibili Tipo Baglietto 68 t, 1ª Serie | VAS 201**.
            - The **MV 611**'s long name has been changed to **Cantiere navale di Monfalcone | Motovedette Tipo CRDA 60 t, 1ª Serie | MV 611**.
    - The **99 HSP**'s long name has been changed to **99 Shiki Ji Hashi 155mm Ryūdanhō "Rongunōzu"**.
    - The **75 HSP**'s long name has been changed to **75 Shiki Ji Hashi 155mm Ryūdanhō**.
    - The **75 MSSR**'s long name has been changed to **75 Shiki Ji Hashi 130mm Tarensō Rokettodan Hasshaki**.
    - **24 ICV** renamed to **24 WAFV**. The long name has been changed to **24 Shiki Sōwa Sōkō Sentō Sha**.
    - **Sabra Mk. 1** renamed to **Sabrah Mk. 1**.
    - **S.199 (batch 2)** renamed to **S.199**. The long name has been changed to **Avia Motors | Avia C.210 | S.199 "Sakin" (batch 2)**.
    - **B.KhJ.1** renamed to **B.KhL.1 (early)**. There is no real "early" variant, but Gaijin made it up and is now adding a "late" version, so I guess this is the "early" variant now.
    - **FCM 2C** renamed to **2C**.
    - **FCM 2C bis** renamed to **2C bis**.
    - **B1 bis / FCM 2C** folder renamed to **B1 bis / 2C**.
    - **T-34-85 (S-53)** (China) renamed to **T-34-85 (Sep, 1944)**. The long name has been changed to **Ural'skij Tankovyj Zavod, Zavod №183 | Ob"yekt 35 | Т-34-85 obr. 1944 g. (September, 1944)**.
    - **T-34-85 (2nd T.Div.)** (China) renamed to **T-34-85 (Sep, 1944) (Zhàn Chē Dì 2 Shī)**. The long name has beeb changed to **Ural'skij Tankovyj Zavod, Zavod №183 | Ob"yekt 35 | Т-34-85 obr. 1944 g. (September, 1944) (Zhàn Chē Dì 2 Shī)**.
    - The **T-34-85 (1960s)**'s (China) long name has been changed to **Ural'skij Tankovyj Zavod, Zavod №183 / 674 Gōngchǎng | Ob"yekt 35 | Т-34-85 obr. 1944 g. (1960s) "58 Xíng"**.
    - **IS-2 (1-j) (3rd T.Div.)** (China) renamed to **IS-2 (1-j) (Zhàn Chē Dì 3 Shī)**.

### Weaponry:

- #### Changes:

    - The **Mk 83 Mod 0**'s mass tag has been corrected from 446.79 kg to 446.8 kg.
    - The **Mk 83 Mod 1**'s mass tag has been corrected from 446.79 kg to 446.8 kg.
    - The **GBU-16/B**'s mass tag has been corrected from 495 kg to 495.3 kg.
    - The **Mk 84 Mod 0**'s mass tag has been corrected from 893.58 kg to 893.6 kg.
    - The **Mk 84 Mod 1 (BSU-50/B)**'s mass tag has been corrected from 893.58 kg to 893.6 kg.
    - The **GBU-19/B**'s mass tag has been corrected from 957 kg to 943.93 kg.
    - The **GBU-12/B**'s mass tag has been corrected from 277 kg to 277.14 kg.
    - The **Mk 82 Mod 0**'s mass tag has been corrected from 240.86 kg to 240.9 kg.
    - The **Mk 82 Mod 1**'s mass tag has been corrected from 240.86 kg to 254 kg.
    - The **Mk 82 Mod 1 (BSU-49/B)**'s mass tag has been corrected from 138.3 kg to 240.9 kg.
    - The **Mk 81 Mod 1**'s mass tag has been corrected from 117.93 kg to 117.9 kg.

### Loading screens:

- #### Additions:

    - **IAR-93B** (forgot to add this in the last update)

- #### Changes:

    - **IAR-93B** renamed to **I.A.R.93-B**.

## 1.10.01 - 27-11-2024

### Vehicles:

- #### Additions:

    - **IAR-93B**

- #### Changes:

    - The **PLZ05**'s long name has been changed to **PLZ05 155 háomi zìxíngjiā liúpào**.
    - The **TstPsv Leopard 2A4**'s long name has been changed to **Krauss-Maffei Wegmann | Ps. 273 | Taistelupanssarivaunu Leopard 2A4**.
    - The **TstPsv Leopard 2A6**'s long name has been changed to **Krauss-Maffei Wegmann | Ps. 274 | Taistelupanssarivaunu Leopard 2A6**.
    - **IAR-81C** renamed to **I.A.R.81-C**. The long name has been changed to **Industria Aeronautică Română | I.A.R.81-C**.
    - **IAR-93B** renamed to **I.A.R.93-B**. The long name has been changed to **Avioane Craiova | I.A.R.93-B**.
    - The **Su-24M2**'s mid distance name has been changed to **Su-24M**.
    - The **Su-34** has been renamed to the **Su-34NVO**.

### Weaponry:

- #### Additions:

    - Update "Firebirds" additions (forgot to add these before):
        - **Laser+IOG+GNSS** guidance type
        - **TV+IOG** guidance type
        - **PGM 500/3**
        - **PGM 2000/3**
        - **Drop tank (330 gal.)** (for the **Tornado G.R. Mk. 4**)
    - The following bombs have recieved their mass and type tags:
        - **PGM 500**
        - **PGM 500/3**
        - **PGM 2000**
        - **PGM 2000/3**
        - **BA-100**
        - **BA-250**
        - **BA-500**
        - **BA-50**
    - The following rockets and missiles have recieved their type tags:
        - **PRN-122**
        - **A-91**
    - **BA-100**
    - **BA-250**
    - **BA-500**
    - **BA-50**
    - **Drop tank (540 liters.)** (for the **I.A.R.93-B**)
    - **PRN-122**
    - **A-91**

- #### Changes:

    - Update "Firebirds" changes (forgot to change these before):
        - **Laser+IOG+GNSS** renamed to **Laser + IOG + GNSS**.
        - **TV+IOG** renamed to **TV + IOG***.
        - The **PGM 500/3**'s long name has been changed to **PGM 500/3**.
        - The **PGM 2000/3**'s long name has been changed to **PGM 2000/3**.
        - **Drop tank (330 gal.)** renamed to **Drop tank (330 gal)** (this is not a proper rename, just a formatting change).
    - The **PGM 500**'s long name has been changed to **PGM 500**.
    - The **PGM 2000**'s long name has been changed to **PGM 2000**.
    - **Drop tank (540 liters.)** renamed to **Drop tank (540 L)** (this is not a proper rename, just a formatting change).

### Modifications:

- #### Additions:

    - **BA-250**
    - **BA-500**
    - **PRN-122**
    - **A-91**

- #### Changes:

    - **AIM-120A** modification renamed to **AIM-120B**. This is not all modifications for the **AIM-120**. A while ago, both the **AIM-120A** and **AIM-120B** were modeled as the **AIM-120A** and when they were finally actually differentiated, we forgot to change this modification over. The modification for the actual **AIM-120A** is still called the **AIM-120A**.

### Engines:

- #### Additions:

    - **viper Mk 633-41**

- #### Changes:

    - **viper Mk 633-41** renamed to **Viper Mk 633-41** (this is not a proper rename, just a formatting change).

### Loading screens

- #### Additions:

    - Update "Firebirds" additions (forgot to add these in 1.10.00):
        - **Superhind MK IV**
        - **F-117**
        - **Su-34**
        - **Luchs A2 and Scimitar**
        - **12th Anniversary of War Thunder**

- #### Changes:

    - Update "Firebirds" changes:
        - **Superhind MK IV** renamed to **Night Hawk**.
        - **F-117** renamed to **F-117A-1-LO (OCIP II)**.
        - **Luchs A2** and Scimitar renamed to **SpPz Luchs A2 and Scimitar**.
    - **RN Duca degli Abruzzi** renamed to **Luigi di Savoia Duca degli Abruzzi**.

## 1.10.00 - 19-11-2024

### Vehicles:

- #### Additions:

    - Update "Firebirds" additions:
        - **T77E1**
        - **Ram II** (UK / Canada)
        - **KV-7 (U-13)**
        - **Osa-AKM**
        - **Osa-AK** (Germany)
        - **Osa-AKM** (Italy / Romania)
        - **Osa-AK** (UK / India)
        - **Scimitar**
        - **Skink** (USA / Canada)
        - **Bf 109 C-1** (WTM)
        - **Su-34**
        - **F-117**
        - **Leopard 2A4NL** (France / Netherlands)
        - **Leopard 2A5NL** (France / Netherlands)
        - **Leopard 2A6NL** (France / Netherlands)
        - **Sabra Mk.I**
        - **Super Hind** (UK / South Africa)
        - **Mi-8AMTSh-VN**
        - **F-15E**
        - **F-15I Ra'am**
        - **Tornado GR.4**
        - **AV-8S** (Japan / Thailand)
        - **PLZ05**
        - **Luchs A2**
        - **Pr.253L**
        - **MS 444**
        - **Dunkerque**
        - **HMS Repulse**
        - **Object 140**
        - **BMP-2MD**
        - **CTWV ICV**
        - **JDS Murasame (DD-107)**
        - **RN Francesco Caracciolo**
        - **Su-22M4 WTD61** (Germany)
        - **Mirage 2000-5Ei** (China / Taiwan)
        - **Mirage 2000D-RMV**
        - **Roland/Osa** (folder)
        - **JA37DI**
        - **JA37DI F21**
        - **Mi-35M** (China / Pakistan)
        - **JA37D/DI** (folder)
    - **Israeli Military Industries** added as the manufacturer for the **Sabra Mk. 1**.
    - **McDonnell Douglas Corporation** added as the manufacturer for the following vehicles:
        - **F-15A-18-MC (MSIP)**
        - **F-15C-40-MC (MSIP II)**
        - **F-15E-43-MC**
    - **Panavia Aircraft** added as the manufacturer for the following vehicles:
        - **Tornado G.R. Mk. 1**
        - **A-200**
        - **A-200A**
        - **Tornado F. Mk. 3**
        - **Tornado F. Mk. 3 (AOP)**
        - **Tornado F. Mk. 3** (Italy)
    - **Panavia Aircraft / BAE Systems** added as the manufacturer for the **Tornado G.R. Mk. 4**.
    - **Bayerische Flugzeugwerke** added as the manufacturer for the following aircraft:
        - **Bf 109 B-1 (spät)**
        - **Bf 109 C-1**
        - **Bf 109 C-1** (WTM)
        - **Flegel's Bf 109 A-2**
    - **Messerschmitt** added as the manufacturer for the following aircraft:
        - **Bf 109 E-1**
        - **Bf 109 E-3**
        - **Bf 109 E-4**
        - **Bf 109 E-7/U2**
        - **Bf 109 F-1**
        - **Bf 109 F-2**
        - **Bf 109 F-4**
        - **Bf 109 F-4/trop**
        - **Bf 109 G-2** (Germany / Romania)
        - **Bf 109 G-2/trop**
        - **Bf 109 G-6**
        - **Bf 109 G-14/AM**
        - **Bf 109 G-10**
        - **Bf 109 K-4**
        - **Bf 109 Z-1**
        - **Bf 109 E-7** (Japan)
        - **Bf 109 F-4** (Italy / Hungary)
        - **MT (G-6/R6) (Tp)**
        - **MT (G-6/R6 Erla)**
        - **MT (G-2)**

- #### Changes:

    - Update "Firebirds" changes:
        - **T77E1** renamed to **T77E1 MGMC**. The long name has been changed to **Carriage, Motor, Multiple Gun, T77E1**.
        - **Ram II** (UK) renamed to **Ram, Mk. II (early)**. The long name has been changed to **Tank, Cruiser, Ram, Mk. II (early)**.
        - **Ram, Mk. II (early)** (USA / Canada) has recieved a US roundel because the new **Ram, Mk. II (early)** in the British tree matches where other Canadian vehicles go.
        - The **KV-7 (U-13)**'s long name has been changed to **Ob"yekt 227 | KV-7 (U-13)**.
        - **Osa-AKM** renamed to **9A33BM3**. The long name has been changed to **BM 9A33BM3 "Osa-AKM"**.
        - **Osa-AK** (Germany) renamed to **9A33BM2**. The long name has been changed to **BM 9A33BM2 "Osa-AK"**.
        - **Osa-AKM** (Italy / Romania) renamed to **9A33BM3**. The long name has been changed to **BM 9A33BM3 "Osa-AKM"**.
        - **Osa-AK** (UK / India) renamed to **9A33BM2**. The long name has been changed to **BM 9A33BM2 "Osa-AK"**.
        - The **Scimitar**'s long name has been changed to **F.V.107 | Combat Vehicle, Reconnaissance, Tracked, 30mm Gun, Scimitar**.
        - The **Skink** (USA / Canada) has recieved a US roundel because the new **Skink** in the British tree matches where other Canadian vehicles go.
        - The **Bf 109 C-1** (WTM) has had the War Thuder Mobile roundel added.
        - The **Su-34**'s long name has been changed to **izd. T-10V | Su-34**.
        - **F-117** renamed to **F-117A-1-LO (OCIP II)**. The long name has been changed to **F-117A-1-LO Nighthawk (Offensive Capability Improvement Program II)**.
        - The **Leopard 2A4NL**'s long name has been changed to **Krauss-Maffei Wegmann | Leopard 2A4NL-gevechtstank**
        - The **Leopard 2A5NL**'s long name has been changed to **Krauss-Maffei Wegmann | Leopard 2A5NL-gevechtstank**
        - The **Leopard 2A6NL**'s long name has been changed to **Krauss-Maffei Wegmann | Leopard 2A6NL-gevechtstank**
        - **Sabra Mk.I** renamed to **Sabra Mk. 1**. The long name has been changed to **Israel Military Industries | Sabra Siman 1**.
        - **Super Hind** renamed to **Night Hawk**. The long name has been changed to **Paramount Group | Paramount Night Hawk**.
        - **Mi-8AMTSh-VN** renamed to **Mi-8AMTŠ-VN**. The long name has been changed to **Mi-8AMTŠ-VN "Sapsan"**.
        - **F-15E** renamed to **F-15E-43-MC**. The long name has been changed to **McDonnell Douglas Corporation | F-15E-43-MC Strike Eagle**.
        - **F-15I Ra'am** renamed to **F-15I**. The long name has remained the same.
        - **Tornado GR.4** renamed to **Tornado G.R. Mk. 4**. The long name has been changed to **Panavia / BAE Systems | Tornado G.R. Mk. 4**.
        - **AV-8S** (Japan / Thailand) renamed to **B.KhJ.1**. The long name has been changed to **Hawker Siddeley Aviation | B.KhJ.1**.
        - **Luchs A2** renamed to **SpPz Luchs A2**.
        - **Pr.253L** renamed to **T-351**. The long name has been changed to **Proyekt 253L | T-351**. This is a placeholder name because it is the first vessel in the class and sources list the class as having the armament ingame. This name will likely be changed later.
        - **HMS Repulse** renamed to **HMS Repulse (34)**.
        - **Object 140** renamed to **Ob. 140**. The long name has been changed to **Ob"yekt 140**.
        - **BMP-2MD** renamed to **RPsv BMP-2MD**. The lone name has been changed to **Ps. 153 | Rynnäkköpanssarivaunu BMP-2MD**.
        - **ICV (P)** renamed to **24 ICV**. The long name has been changed to **24 shiki hohei sentō gata**.
        - The **JDS Murasame (DD-107)**'s long name has been changed to **Murasame gata goeikan (F-103) | JDS Murasame (DD-107) (1975)**.
        - **RN Francesco Caracciolo** renamed to **Francesco Caracciolo**. The long name has been changed to **Classe Francesco Caracciolo | Francesco Caracciolo**.
        - **Su-22M4 WTD61** renamed to **Su-22M4 (WTD 61)**. The long name has been changed to **izd. S-54K | Su-22M4 Fitter-K (Wehrtechnische Dienststelle 61)**.
        - **Mirage 2000-5Ei** renamed to **Mirage 2000 5EI**.
        - **Mirage 2000D-RMV** renamed to **Mirage 2000 D RMV**. The long name has been changed to **Mirage 2000 D Rénovation Mi-Vie**.
        - **USS Bagley** renamed to **USS Bagley (DD-386)**. The long name has been changed to **Bagley-class, USS Bagley (DD-386)**.
        - **Roland/Osa** folder renamed to **FlaRakPz 1 / ◊ 9A33BM2** ("◊" is the East German roundel).
        - **JA37DI** renamed to **JA 37 DI**. The long name has been changed to **Saab | Saab 37 | JA 37 DI Viggen**.
        - **JA37DI F21** renamed to **JA 37 DI (F 21)**. The long name has been changed to **Saab | Saab 37 | JA 37 DI Viggen (Norrbottens flygflottilj (F 21))**.
        - **Mi-35M** (China / Pakistan) renamed to **Mi-35M3**.
        - **JA37D/DI** (folder) renamed to **JA 37 D / DI**.
        - **IDS-Tornado** (Germany) renamed to **IDS-Tornado (ASSTA 3)**. The long name has been changed to **IDS-Tornado (Avionics System Software Tornado in ADA 3)**. This is listed as a change for Firebirds because it was made due to Gaijin giving it the **GBU-54/B** in Firebirds.
    - "▄", the roundel used for the UK and Italy, has been changed to "⛨" for the symbol on the WWII Italian flag. The UK still uses the original symbol. It only has been changed for Italy. It has not changed for the Spanish **M47E2** because that tank is using it as a Spanish roundel.
    - **Gripen C (2011)** renamed to **Gripen C (Cobra)**. This is the missile test version from the testing of ARH missiles and will never actually be used ingame, it was only changed because it was annoying me.
    - The **Tornado F. Mk. 3**'s (Italy) long name has been changed to **Tornado F. Mk. 3 (Batch 2)**.
    - The **RCV**'s long distance name has been changed from **Light tank** to **IFV**.
    - The manufacturer **Mitsubishi Jū Kōgyō Kabushiki Gaisha Nagasaki Zōsenjo** has been renamed to **Mitsubishi Jū Kōgyō Nagasaki Zōsenjo**.
    - **AMX 40** renamed to **AMX 40 P4**.
    - South African "Mk" changes (The **SuperHind Mk. IV** does not follow this system because that was a venture by ATE, not a South African military project, and so ATE's designation applies):
        - **Rooivalk Mk. 1F** renamed to **Rooivalk Mk1**.
        - **SARC Mk. IVA** renamed to **SARC MkIVA**.
        - **SARC Mk. VI (2-pdr)** renamed to **SARC MkVI (2-pdr)**.
        - **SARC Mk. VI (6-pdr)** renamed to **SARC MkVI (6-pdr)**.
        - **Ratel 20 Mk. 3 (MILAN)** renamed to **Ratel 20 Mk3 (MILAN)**.
        - **Ratel ZT3 Mk. 3** renamed to **Ratel ZT3 Mk3**.
        - **Ratel 90 Mk. 3** renamed to **Ratel 90 Mk3**.
        - **Eland 90 Mk. 7** renamed to **Eland 90 Mk7**.
        - **Rooikat Mk. 1D** renamed to **Rooikat Mk1D**.
        - **Olifant Mk. 2** renamed to **Olifant Mk2**.
        - **Olifant Mk. 1A** renamed to **Olifant Mk1A**. Its mid distance name has been changed to **Olifant Mk1**.
    - The Chinese **LVT(A)(4) (ZiS-2)** in the American tree has recieved a Chinese roundel in addition to its American one to reflect that it is a Chinese modification of an American vehicle that appears in the American tree as well as the Chinese tree, mich in the same was as was done for the old French premium Israeli planes (I know it's complicated).
    - The **Centaur**'s long name has been changed to **F.V.4005 | Tank, Heavy Gun, Stage II, Centaur**.
    - The **Mirage 2000 C S4**'s mid distance name has been changed to **Mirage 2000 C**. The long distance name has been changed to **Mirage 2000**.
    - The **Mirage 2000 C S5**'s mid distance name has been changed to **Mirage 2000 C**. The long distance name has been changed to **Mirage 2000**.
    - The **Mirage 2000 5F**'s mid distance name has been changed to **Mirage 2000 5**. The long distance name has been changed to **Mirage 2000**.
    - The **Mirage 2000 D R1 (ECLAIR-M)**'s mid distance name has been changed to **Mirage 2000 D**. The long distance name has been changed to **Mirage 2000**.
    - The **Mirage 4000**'s long distance name has been changed to **Mirage 4000**.
    - French roundel removed from the **SK105-A2** in the French tree because the one in the French tree is the Austrian variant and Austria made the **SK105** in the first place.
    - Farsi transliteration rework according to ISO 233-3:
        - The **F14**'s (USA / Iran) long name has been changed to **F14 Tāmkat**.
    - **B.Kh.11** (only in the files) renamed to **Thịp 16**. The long name has been changed to **Curtiss-Wright Corperation | Curtiss Hawk Model 75N | B.Kh.11 | Thịp 16**.
    - **T-34 (Sep, 1942) / (Èkranirovannyj) (STZ)** (folder) renamed to **T-34 (Sep, 1942) / (Èkran.) (STZ)**.
    - **T-34 (Èkranirovannyj) (№112)** renamed to **T-34 (Èkran.) (№112)**. The long name has remained the same.
    - **T-26-1 (Èkranirovannyj)** renamed to **T-26-1 (Èkran.)**. The long name has remained the same.
    - **T-28 (Èkranirovannyj)** renamed to **T-28 (Èkran.)**. The long name has remained the same.
    - **T-34-85 (Èkranirovannyj) (36-â T.Br.)** renamed to **T-34-85 (Èkran.) (36-â T.Br.)**. The long name has remained the same.
    - **T-34 (Èkranirovannyj) (STZ)** renamed to **T-34 (Èkran.) (STZ)**. The long name has remained the same.
    - **KV-1 (Èkranirovannyj)** renamed to **KV-1 (Èkran.)**. The long name has remained the same.
    - **Bf 109 F-4/trop** renamed to **Bf 109 F-4 (Trop.)**. The long name has been changed to **Bf 109 F-4 (Tropenausrüstung)**.
    - **Bf 109 G-2/trop** renamed to **Bf 109 G-2 (Trop.)**. The long name has been changed to **Bf 109 G-2 (Tropenausrüstung)**.
    - **MT (G-6/R6) (Tp)** renamed to **MT (G-6/R6) (Trop.)**. The long name has been changed to **Messerschmitt | MT (G-6/R6) (Tropenausrüstung) "Mersu"**.
    - **Bf 109 F-4 / 4/trop** (folder) renamed to **Bf 109 F-4 / 4 (Trop.)**.
    - **Bf 109 G-2/trop / G-6** (folder) renamed to **Bf 109 G-2 (Trop.) / G-6**.
    - The **strv 122B+**'s long name has been changed to **Åkers Krutbruk Protection | ÅKP MBT 122B Evolution | stridsvagn 122B+**.
    - The **M551 (M32A1)**'s long name has been changed to **Cadillac Motor Car Division | G-310 | Armored Reconnaissance / Airborne Assault Vehicle, Full Tracked: 76mm Gun, M551 Sheridan**.
    - The **M551**'s long name has been changed to **Cadillac Motor Car Division | G-310 | Armored Reconnaissance / Airborne Assault Vehicle, Full Tracked: 152mm Gun-Launcher, M551 Sheridan**.
    - The **Yanšuf Ḥamuš**'s long name has been changed to **Sikorsky Aircraft Corperation / Elbit Systems / Israeli Air Force | Yanšuf Ḥamuš**. The mid disance name has been changed to **Yanšuf Ḥamuš** and the long distance name has been changed to **Yanšuf**. Previously the Hebrew transliteration rework with diacritics has been forgotten in the long, mid distance, and long distance names.
    - **IDS-Tornado (WTD61)** renamed to **IDS-Tornado (WTD 61)**.
    - **Duca degli Abruzzi** renamed to **Luigi di Savoia Duca degli Abruzzi**. The long name has been changed to **Classe Condottieri Tipo Luigi di Savoia Duca degli Abruzzi | Luigi di Savoia Duca degli Abruzzi (1944)**. A full italian naval rework will come later, I just realized that **Duca degli Abruzzi** was not the full name and the full name is **Luigi di Savoia Duca degli Abruzzi**, and I wanted to fix it so I fixed the whole vessel.

### Weaponry:

- #### Additions:

    - Update "Firebirds" additions:
        - **BT-20**
        - **SB2500**
        - **KAB-500Kr-M**
        - **UPAB-1500B**
        - **KAB-1500LG**
        - **GBU-39**
        - **EGBU-24B Paveway III**
        - **Paveway IV**
        - **GBU-32 JDAM**
        - **AM-M66 2000 lb**
        - **Drop tank (800 liters.)** (new entries and an old one that was missing)
        - **Drop tank (3000 liters.)** (new one for the **Su-34**)
        - **Grom-1** (I know the **Grom-1** was removed, but it was on the dev server and its text and file entries still exist so I still added it)
        - **Grom-2**
        - **37 mm Type 98 cannon**
        - **12.7 mm M2HB machine gun** (yet another one, this time for the **T77E1 MGMC**)
        - **M.C. 250 lb**
        - **PBXN-109**
        - **AFX-757**
        - **9M33M3**
        - **7.62 mm Beretta MG42/59 machine gun** (another one)
        - **Kord**
        - **Hydra-70 M247** (another one)
        - **ZT3A2 Ingwe**
        - **9M33M3 SAM** (launcher for the **9M33M3**)
        - **D-54TS**
        - **D-54 APDS**
        - **D-54 HE**
        - **D-54 AP**
        - **D-54 HEAT**
        - **Rh202** (a new one for the **Luchs A2**)
        - **330 mm/52 model 1931**
        - **330 mm OEA Mle 1935 HE**
        - **330 mm OPF Mle 1935 SAPCBC**
        - **130 mm/45 model 1932**
        - **130 mm OEA Mle 1934 HE** (2 seperate ones)
        - **130 mm OPF Mle 1933 SAP**
        - **PL05**
        - **Type 05 HE**
        - **Type 05 HE(VT)**
        - **BEA1-155**
        - **2A42** (the **RPsv BMP-2MD**'s cannon)
        - **JHL-2**
        - **5 inch/54 Mk.16 cannon**
        - **102 mm/35 S.A.V. cannon, mod.1915**
        - **102 mm HE-TF**
        - **381 mm/40 Armstrong cannon, mod.1914**
        - **381 mm SAPCBC**
        - **KAB-500LG**
        - **UPAB-500B**
        - **Mk.15 "Hedgehog" mortar**
        - **GBU-49 Paveway II**
        - **LITENING III**
        - **JM61A1** (a new one because of the new rounds for the cannons for the **F-15**s)
        - **M61A1** (a new one because of the new rounds for the cannons for the **F-15**s)
        - **KAB-250LG**
        - **GBU-54B LJDAM**
        - **GBU-48 Paveway II**
        - **GBU-50 Paveway II**
        - **GBU-27 Paveway III**
    - Caliber and type tags have been added to the following guns:
        - **BT-20**
        - **Browning Machine Gun, Caliber .50, HB, M2**
        - **Kord**
        - **XM150E6**
        - **D-54TS**
        - **2A42**
        - **JM61A1** (the new one)
        - **M61A1** (the new one)
    - Type tags have been added to the following missiles:
        - **Kh-36 (A)**
        - **9M33M3**
        - **9M336**
    - Mass and type tags have been added to the following bombs:
        - **SB 2500**
        - **KAB-500Kr-M**
        - **UPAB-1500B**
        - **KAB-1500LG**
        - **GBU-39/B**
        - **GBU-24E/B**
        - **Paveway Mk. IV**
        - **GBU-32(V)1/B**
        - **AN/M66A2**
        - **Kh-36 (A1)**
        - **KAB-500LG**
        - **UPAB-500B**
        - **GBU-49(V)1/B**
        - **KAB-250LG**
        - **GBU-54(V)1/B**
        - **GBU-48(V)1/B**
        - **GBU-50/B**
        - **GBU-27/B**
    - Volume and type tags have been added to the following fuel tanks:
        - **FYX800B**
        - **FYX1400E**
        - **FYX1700**
        - **PTB-3000**
        - **RPL 522**
        - **RP 35**
        - **RP 36**
        - **RP 62**
        - **RP 825**
    - Type tags have been added to the following launchers:
        - **9K33M3**
    - Added the **XM150E6** (this isn't actually a "Firebirds" change, this happened ages ago and I forgot to add it; there's a whole thing with the **XM803**'s gun but I'll deal with that later).
    - Type tags have been added to the following targeting pods:
        - **K/PZS01**
        - **K/JDC03A**

- #### Changes:

    - Update "Firebirds" changes:
        - **20 mm BT-20 cannon** renamed to **BT-20**.
        - **2500 kg SB2500 bomb** renamed to **SB 2500**.
        - **500 kg KAB-500Kr-M bomb** renamed to **KAB-1500Kr-M**.
        - **1500 kg UPAB-1500B bomb** renamed to **UPAB-1500B**.
        - **1500 kg KAB-1500LG bomb** renamed to **KAB-1500LG**.
        - **GBU-39/B (SDB I) guided bomb** renamed to **Bomb, Guided, GBU-39/B Small Diameter Bomb I**.
        - **EGBU-24B Paveway III guided bomb** renamed to **Bomb, Guided, GBU-24E/B Paveway III**.
        - **Paveway IV guided bomb** renamed to **Paveway Mk. IV**.
        - **GBU-32 JDAM guided bomb** renamed to **Bomb, Guided, GBU-32(V)1/B Joint Direct Attack Munition**.
        - **2000 lb AN-M66A2 bomb** renameed to **Bomb, 2000lb, GP, AN/M66A2**.
        - **Drop tank (800 liters.)** (Chinese one) renamed to **FYX800B**. The long name has been changed to **FYX800B fùyóuxiāng**.
        - **Drop tank (3000 liters.)** (new one for the **Su-34**) renamed to **PTB-3000**.
        - **Grom-1** renamed to **Kh-36 (A)**. The long name has been changed to **9-A-7759 | Kh-36 "Grom-E1"**.
        - **Grom-2** renamed to **Kh-36 (A1)**. The long name has been changed to **9-A1-7759 | Kh-36 "Grom-E2"**.
        - **12.7 mm M2HB machine gun** (the new one for the **T77E1 MGMC**) renamed to **Browning Machine Gun, Caliber .50, HB, M2**.
        - **Kord** renamed to **Kord-T**. The long name has been changed to **6P49 | Kord-T**.
        - **9M33M3 SAM** renamed to **9K33M3**.
        - **100 mm D-54TS cannon** renamed to **2A24 | U-8TS | D-54TS**.
        - **155 mm PL05 cannon** renamed to **PL2005 155 háomi jiānóng liúdànpào**.
        - **30 mm 2A42 cannon** renamed to **2A42**.
        - The **9M336**'s long name has been changed to **9M336 Vyerba**.
        - **5 inch/54 Mk.16 cannon** renamed to **5 inch/54 Mk. 16 cannon**. This is not an official rename, just a formatting change for standardization.
        - The **KAB-500LG**'s long name has been changed to **KAB-500LG**.
        - The **UPAB-500B**'s long name has been changed to **UPAB-500B**.
        - **GBU-49 Paveway II** renamed to **GBU-49(V)1/B**. The long name has been changed to **Bomb, Guided, GBU-49(V)1/B Paveway II**.
        - **20 mm JM61A1 cannon** (the new one) renamed to **JM61A1**.
        - **20 mm M61A1 cannon** (the new one) renamed to **Cannon, 20mm, M61A1**.
        - The **KAB-250LG**'s long name has been changed to **KAB-250LG**.
        - **GBU-54B** renamed to **GBU-54(V)1/B**. The long name has been changed to **Bomb, Guided, GBU-54(V)1/B Laser Joint Direct Attack Munition**.
        - **GBU-48 Paveway II** renamed to **GBU-48(V)1/B**. The long name has been changed to **Bomb, Guided, GBU-48(V)1/B Paveway II**.
        - **GBU-50 Paveway II** renamed to **GBU-50/B**. The long name has been changed to **Bomb, Guided, GBU-50/B Paveway II**.
        - **GBU-27 Paveway III** renamed to **GBU-27/B**. The long name has been changed to **Bomb, Guided, GBU-27/B Paveway III**.
    - **GBU-38** (USAF variant) renamed to **GBU-38(V)1/B**. The long name has been changed to **Bomb, Guided, GBU-38(V)1/B Joint Direct Attack Munition**. Its mass tag has been corrected to 253.1 kg.
    - **GBU-38** (USN variant) renamed to **GBU-38(V)2/B**. The long name has been changed to **Bomb, Guided, GBU-38(V)2/B Joint Direct Attack Munition**. Its mass tag has been corrected to 253.1 kg.
    - The **GBU-31(V)1/B**'s long name has been changed to **Bomb, Guided, GBU-31(V)1/B Joint Direct Attack Munition**.
    - The **GBU-31(V)2/B**'s long name has been changed to **Bomb, Guided, GBU-31(V)2/B Joint Direct Attack Munition**.
    - The **Bomb, 2000lb, GP, AN/M66A1** has had its short name corrected to **AN/M66A1**. Its mass tag has been corrected to 996.3 kg.
    - **Drop tank (1600 L)** (Chinese one) renamed to **FYX1700**. The long name has been changed to **FYX1700 fùyóuxiāng**. It's called the **FYX1700** instead of the **FYX1600** because Gaijin modeled it incorrectly and it should be 1700 L.
    - **Drop tank (1400 L)** (Chinese one) renamed to **FYX1400E**. The long name has been changed to **FYX1400E fùyóuxiāng**.
    - **152 mm XM150E6 gun/launcher** renamed to **Gun-Launcher, 152mm, XM150E6**.
    - **PTP86 100 háomi huátáng fǎn tankè pào** renamed to **PTP86 100 háomi huátáng fan tankè pào**. The original was correct, but the game does not render "ǎ" with that diacritic.
    - **PTP89 120 háomi huátáng fǎn tankè pào** renamed to **PTP89 120 háomi huátáng fan tankè pào**. The original was correct, but the game does not render "ǎ" with that diacritic.
    - **Drop tank (1300 L)** (French one for the **Mirage 2000**) renamed to **RPL 522**.
    - **Drop tank (1200 L)** (French one) renamed to **RP 35**.
    - **Drop tank (1200 L)** (a different French one) renamed to **RP 36**.
    - **Drop tank (1300 L)** (French and Israeli ones) renamed to **RP 62**.
    - **Drop tank (1700 L)** (French and Belgian ones) renamed to **RP 30**.
    - **Drop tank (880 L)** (Israeli one) renamed to **RP 825**.
    - **Ahead** renamed to **AHEAD**.
    - **AIM-120A** renamed to **AIM-120B** (not all the **AIM-120A**s, just the file entry for the **AIM-120B** that this mod previously had named as the **AIM-120A**).
    - Corrected the **S-25LD**'s file entry so it actually renders the text.
    - Farsi transliteration rework according to ISO 233-3 (all modifications have been adjusted accordingly):
        - **Yasser** renamed to **Yāsir**.
        - The **AIM-23B**'s long name has been changed to **AIM-23B Fakūr-90**.
        - The **AIM-23C**'s long name has been changed to **AIM-23C Sajīl**.
    - **K/PZS-01** renamed to **K/PZS01**.
    - **K/ADC03A** renamed to **K/JDC03A**. This does create an issue where the **JH7A**'s pod now has the wrong name because it uses the **K/ADC03A**'s text entry but has the model of the **K/PZS01**, but the **JH7A** is supposed to have the real **K/JDC03A** so I went with this.
    - **ASELPOD** renamed to **K/PZS01**. **ASELPOD** is a real thing, but ingame it has the model of the **K/PZS01**.
    - The **GBU-24/B**'s mass tag has been corrected to 1079.55 kg.
    - The **GBU-15(V)1/B**'s mass tag has been corrected to 1140.8 kg.
    - The **GBU-15(V)2/B**'s mass tag has been corrected to 1140.8 kg.
    - The **GBU-8/B**'s long name has been changed to **Bomb, Guided, GBU-8/B Homing Bomb System**. Its mass tag has been corrected to 1027 kg.

### Modifications:

- #### Additions:

    - Update "Firebirds" additions:
        - **DER-19PK**
        - **DER-19U**
        - **FAB-1500/UPAB-1500**
        - **EGBU-24**
        - **GBU-39**
        - **Paveway IV**
        - **Kh-25/29L**
        - **Grom**
        - **S-25/S-13**
        - **Type 250/LS-6 250**
        - **Type 500/LS-6 500**
        - **MAW** (new one for the **Tornado G.R. Mk. 4**)
        - **Brimstone (SAL)**
        - **ZT3A2 Ingwe**
        - **130 mm 1933 SAP** (2 of them)
        - **130 mm 1934 HE-TF** (2 of them)
        - **330 mm 1935 SAPCBC** (2 of them)
        - **9M336**
        - **FAB-500/UPAB-500B**
        - **KAB-500LG**
        - **GBU-12/49**
        - **Mk82/GBU-38/GBU-39**
        - **GBU-39/BLU-27/B**
        - **Gun pod CC-422**
        - **GBU-54B**
        - **Mk82/GBU-39**
        - **LITENING III**
        - **ASSTA 3.0 LJDAM**
        - **BGL-400/GBU-48**
    - **FAB 250/500** (this was from "Dance of Dragons" but I forgot to add it)

- #### Changes

    - Update "Firebirds" changes:
        - **FAB-1500/UPAB-1500** renamed to **FAB-1500M-46 / UPAB-1500B**.
        - **EGBU-24** renamed to **GBU-24E/B**.
        - **GBU-39** renamed to **GBU-39/B**.
        - **Paveway IV** renamed to **Paveway Mk. IV**.
        - **Kh-25/29L** renamed to **Kh-25ML / 29L**.
        - **Grom** renamed to **Kh-36 (A) / (A1)**.
        - **S-25/S-13** renamed to **S-13OF / 25O / LD**.
        - **Type 250/LS-6 250** renamed to **Type 250 / LS6**
        - **Type 500/LS-6 500** renamed to **Type 500 / LS6**
        - **Brimstone (SAL)** renamed to **Brimstone**.
        - **FAB-500/UPAB-500B** renamed to **FAB-500M / Sh / UPAB-500B**.
        - **GBU-12/49** renamed to **GBU-12/B / 49(V)1/B**.
        - **Mk82/GBU-38/GBU-39** renamed to **Mk 82 Mod 0 / 38(V)1/B / GBU-39/B**.
        - **GBU-39/BLU-27/B** renamed to **GBU-39/B / BLU-27/B**.
        - **Gun pod CC-422** renamed to **CC422**.
        - **GBU-54B** renamed to **GBU-54(V)1/B**.
        - **Mk82/GBU-39** renamed to **Mk 82 Mod 0 / GBU-39/B**.
        - **ASSTA 3.0 LJDAM** renamed to **GBU-54(V)1/B**.
        - **BGL-400/GBU-48** renamed to **BGL-400 / GBU-48(V)1/B**.
        - **GBU-24/50** renamed to **GBU-24/B / 50/B**.
        - **GBU-27** renamed to **GBU-27/B**.
    - **FAB 250/500** renamed to **OFAB-250 / 250Š / FAB-250M-62 / 500M-62 / 500Š / ZB-500** (yes I know it's an insanely long name)
    - **HF5 (Type 57-2)** renamed to **HF5 (Type 57-1)**. This isn't part of a rework, it's just to match a change Gaijin made.
    - **GBU-38** modification renamed to **GBU-38(V)1/B**.
    - **Gun pod CC-630** renamed to **CC630**.
    - **Gun pod CC-420** renamed to **CC420**.
    - **Airstrike** renamed to **Aerial support**.

### Sensors:

- #### Additions:

    - Update "Firebirds" additions:
        - **SPO-15S**
        - **V004**
        - **AN/APG-70**
        - **AN/APG-70I**
        - **Platan low-light TV pod**
        - **LSZ-8VN**
        - **L-150-28M**
        - **AN/APG-76**
        - **AN/APQ-100**
        - **AN/APG-59**
        - **AN/APG-59U**
        - **AN/APG-68(V)5**
        - **AN/APG-68(V)7**
        - **AN/APG-68(V)9**
        - **AN/APG-63(V)1**
        - **AN/APG-65GY**
        - **AN/APG-65Q**
        - **AN/APG-67**
        - **GEC-Marconi Avionics AI.24 Foxhunter Stage 3G**
        - **Thomson-CSF RDM**
        - **VN001**
    - Type tags have been added to the following sensors:
        - **SPO-32**
        - **V004**
        - **AN/APG-70**
        - **AN/APG-70I**
        - **AN/APG-76**
        - **AN/APQ-100**
        - **AN/APG-59**
        - **AN/APG-59U**
        - **AN/APG-68(V)5**
        - **AN/APG-68(V)7**
        - **AN/APG-68(V)9**
        - **AN/APG-63(V)1**
        - **AN/APG-65(GY)**
        - **AN/APG-65Q**
        - **AN/APG-67**
        - **VN001**

- #### Changes:

    - Update "Firebirds" changes:
        - **AN/APG-65GY** renamed to **AN/APG-65(GY)**.
    - **SPO-150** renamed to **SPO-32 Pastyel' | L-150**.

### Engines:

- #### Additions:

    - Update "Firebirds" additions:
        - **IVECO** (manufacturer)
        - **8V150**
        - **Jaguar J.60 No1 Mk100B**
        - **8262 6V**
        - **AL-31F-M1**
        - **F404-F1D2**
        - **Salut** (manufacturer)
        - **TD-12**
    - Engines I forgot to add a while ago:
        - **TF30-P-109**
        - **F100-IHI-200E**
        - **F100-IHI-220E**

- #### Changes:

    - Update "Firebirds" changes:
        - **AL-31FM1**
        - **Salut** renamed to **Naučno-Proizvodstvyennyj Czyentr Gazoturbostroyeniâ "Salût"**.

### Nations:

- #### Changes:

    - Removed the long nation names for the main nations. This means that if you hover over a nation like the USA, it will simply say "USA", rather than "United States of America". This does not apply to nations that don't have their own trees. For example, this would not happen to Finland, but it would to Sweden because Sweden is the name of the tree. This has been done to avoid a really annoying bug Gaijin introduced where if you enter a battle or test drive while in the research window, when you exit it, the nation names in the bottom bar become the length of the full ones and so a bunch of them are just cut off and inaccessible.

### Version:

- #### Additions:

    - Added credits for the mod team (WarTinder, Theren5534, and Odican).

## 1.09.05 - 23-10-2024

### Vehicles:

- #### Changes:

    - The **Stirling B. Mk. I**'s mid distance name has been changed to **Stirling B. Mk. I**.
    - The **Stirling B. Mk. III**'s mid distance name has been changed to **Stirling B. Mk. III**.
    - The **T114 BAT**'s long name has been changed from **Vehicle, Armored, Full Tracked: Batalion Anti-Tank, T114** to **Vehicle, Armored, Full Tracked: Battalion Anti-Tank, T114**. The word "Battalion" was missing a T.
    - **He 177 A-5** renamed to **He 177 A-5/R3**. The long name has been changed to **He 177 A-5/R3 Greif**.
    - **Machbet** renamed to **Maḥbeṭ** (somehow missed this in the Israeli translit rework).
    - The **Magaḥ 6B Gal Baṭaš**'s long name has been changed to **Magaḥ 6 Bet Gal Baṭaš**.
    - **Merkavah Mk. 2D** renamed to **Merkavah Mk. 2B Baṭaš**. The long name has been changed to **Merkavah Siman 2 Bet Baṭaš**.
    - The **Merkavah Mk. 3D**'s long name has been changed to **Merkavah Siman 3 Dor Dalet**.
    - The **Merkavah Mk. 3D (Ra'am Segol)**'s long name has been changed to **Merkavah Siman 3 Dor Dalet (Ra'am Segol)**.
    - The **M8 LAC**'s mid distance name has been changed to **M8 LAC**.
    - **AH-1E** (Japan) renamed to **AH-1S (ECAS)**. The long name has been changed to **Fuji Jūkōgyō | AH-1S kōgeki herikoputā (Enhanced Cobra Armament System)**.
    - **AH-1S (FMC) (C-NITE)** (Japan) renamed to **AH-1S FMC**. The long name has been changed to **Fuji Jūkōgyō | AH-1S kōgeki herikoputā (Fully Modernized Cobra)**.
    - **AH-1S (FMC) (C-NITE) (4th TSH)** renamed to **AH-1S (FMC) (Dai 4 TSH)**. The long name has been changed to **Fuji Jūkōgyō | AH-1S kōgeki herikoputā (Fully Modernized Cobra) (Dai 4 Tai Sensha Herikoputātai)**.
    - **KOR-1** renamed to **Bye-2**.
    - "☨", the Cross of Lorraine and the symbol used as France's foreign vehicle identifier in front of vehicles like the French **SB2C-5**, has been changed to the "⚜", the fleur-de-lis.

### Weaponry:

- #### Additions:

    - Added missing **Drop tank (1600 L)**.
    - Battle Pass "Guided Fury":
        - Added **HS 293 A-1**.
        - Added type tag for the **Hs 293 A-1**.
    - Type and caliber tags have been added to the following guns:
        - Chinese weapon rework:
            - **ZPL94**
            - **QJC54**
            - **QJT55**
            - **QJT59**
            - **ZPT98**
            - **ZPT98A**
            - **ZPT 125 háomi shíyàn tankè pào**
            - **ZPT90**
            - **QJT01**
            - **QJG02**
            - **ZPT88C**
            - **ZPT83A**
            - **ZPT83**
            - **ZPL59**
            - **ZPT69**
            - **ZPT69-II**
            - **PG59**
            - **PG87**
            - **ZPL98A**
            - **ZPL04**
            - **ZPZ02**
            - **PL66**
            - **PL59A**
            - **PG99**
            - **PTP86**
            - **PTP89**
            - **23-3 xíng**
            - **23-2K xíng**
            - **30-1 xíng**
            - **23-1 xíng**
            - **37-1 xíng**
            - **23L xíng**
        - **PV-1**
    - Added mass and type tags for the **PC 1400 X**.

- #### Changes:

    - **HS 293 A-1** renamed to **Hs 293 A-1**.
    - **PC 1400 X (Fritz X)** renamed to **PC 1400 X "Fritz X".
    - Chinese gun rework:
        - Note: Some transliterations do not have the proper pinyin diacritics because the game cannot render them. For example, the **QJT86 7.62 háomi chēzai jīqiāng** should be the **QJT86 7.62 háomǐ chēzǎi jīqiāng**, but the game does not render the characters "ǐ" and "ǎ".
        - **QJT86 7.62mm Vehicle Machine Gun** renamed to **QJT1986 7.62 háomi chēzai jīqiāng**.
        - **QJC88A 12.7mm Vehicle Anti-Aircraft Machine Gun** renamed to **QJC1988A 12.7 háomi chēzai gāoshè jīqiāng**.
        - **ZPL63 85mm Tank Gun** renamed to **ZPL1963 85 háomi tankè pào**.
        - **105 mm ZPL94 cannon** renamed to **ZPL1994 105 háomi tankè pào**.
        - **12.7 mm Type 54 machine gun** renamed to **QJC1954 12.7 háomi chēzai gāoshè jīqiāng**.
        - **7.62 mm Type 55 machine gun** renamed to **QJT1955 7.62 háomi chēzai jīqiāng**.
        - **7.62 mm Type 59 machine gun** renamed to **QJT1959 7.62 háomi chēzai jīqiāng**.
        - **ZPT98 125mm Tank Gun** renamed to **ZPT1998 125 háomi tankè pào**.
        - **ZPT98A 125mm Tank Gun** renamed to **ZPT1998A 125 háomi tankè pào**.
        - **ZPT 125mm Experimental Tank Gun** renamed to **ZPT 125 háomi shíyàn tankè pào**.
        - **ZPT90 Vehicle-Mounted 25mm Automatic Gun** renamed to **ZPT1990 25 háomi chēzai zìdòng pào**.
        - **5.8 mm QJT machine gun** renamed to **QJT2001 5.8 háomi chēzai jīqiāng**.
        - **14.5 mm QJG02 machine gun** renamed to **QJG2002 14.5 háomi gāoshè jīqiāng**.
        - **125 mm Type 88C cannon** renamed to **ZPT1988C 125 háomi tankè pào**.
        - **105 mm 88B-105T cannon** renamed to **ZPT1983A 105 háomi tankè pào**.
        - **105 mm Type 83 cannon** renamed to **ZPT1983 105 háomi tankè pào**.
        - **100 mm Type 59 cannon** renamed to **ZPL1959 100 háomi tankè pào**.
        - **100 mm Type 69 cannon** renamed to **ZPT1969 100 háomi tankè pào**.
        - **100 mm Type 69-II cannon** renamed to **ZPT1969-II 100 háomi tankè pào**.
        - **57 mm WA318 cannon** renamed to **PG1959 57 háomi gāoshè pào**
        - **25 mm PG87 cannon** renamed to **PG1987 25 háomi gāoshè pào**.
        - **105 mm ZPL98A cannon** renamed to **ZPL1998A 105 háomi tankè pào**.
        - **100 mm ZPL04 cannon** renamed to **ZPL2004 100 háomi tankè pào**.
        - **30 mm ZPZ02 cannon** renamed to **ZPZ2002 30 háomi zìdòng pào**.
        - **PL66 152mm Gun-Howitzer** renamed to **PL1966 152 háomi jiānóng liúdànpào**.
        - **PL59A 130mm Field Gun** renamed to **PL1959A 130 háomi yězhàn pào**.
        - **35 mm PG99-35-2 cannon** renamed to **PG1999 30 háomi gāoshè pào**.
        - **100 mm PTP86 cannon** renamed to **PTP86 100 háomi huátáng fǎn tankè pào**.
        - **120 mm PTZ89 cannon** renamed to **PTP89 120 háomi huátáng fǎn tankè pào**.
        - **105 mm WMA301 cannon** renamed to **ZPL1998A 105 háomi tankè pào**. I can't actually identify what the **WMA301**'s gun is, but it's supposedly a low recoil development of the **ZPL94** and considering that this is definitely not the **ZPL98**, the **ZPL98A** was all that was left. It appears to be a **ZPL98A** with a new sleeve.
        - **23 mm Type 23-3 cannon** renamed to **23-3 xíng 23 háomi hángkōng jīpào**.
        - **23 mm Type 23-2K cannon** renamed to **23-2K xíng 23 háomi hángkōng jīpào**.
        - **30 mm Type 30-1 cannon** renamed to **30-1 xíng 30 háomi hángkōng jīpào**.
        - **37 mm Type 37-1 cannon** renamed to **37-1 xíng 37 háomi hángkōng jīpào**.
        - **23 mm Type 23-1 cannon** renamed to **23-1 xíng 23 háomi hángkōng jīpào**.
        - **23 mm Type 23L cannon** renamed to **23L xíng 23 háomi hángkōng jīpào**.
    - **IMI MG251** renamed to **MG251**.
    - **56-P-421 | Pulyemët Maksima obr. 1910/30 gg.** renamed to **56-P-421 | PM-10 obr. 1910/30 gg.**.
    - **7.62 mm PV-1 machine gun** renamed to **56-P-422 | PV-1 obr. 1928 g.**.

### Loading screens:

- #### Additions:

    - Added **He 177 A-3/R3 Greif** loading screen.

- #### Changes:

    - **He 177 A-3/R3 Greif** loading screen renamed to **He 177 A-3/R3**.
    - **Sholef V1** loading screen renamed to **Šolef V1**.

## 1.09.04 - 02-10-2024

### Vehicles:

- #### Additions:

    - Added the **Boxer MGS**.
    - **General Dynamics Land Systems** added as the manufacturer for the **120S**.
    - **GIAT Industries** added as the manufacturer for the **Vextra 105**.
    - US ground vehicles that had a supply catalog have had their supply catalog added to their name. It has been added after the manufacturer name and in front of the standard name (e.g. **Tank, Heavy, M6A1** becomes **G-118 | Tank, Heavy, M6A1**). The list of changes is in the **Changes** section of this changelog.
    - All Japanese vessels have had their manufacturers added as part of the Japanese naval rework.

- #### Changes:

    - A new naval naming format has been established. The class will now be separated by the "|" separator character instead of a comma. This system will not be implemented to all vessels at once. Instead, it will be implemented as reworks are implemented. The first set of vessels to recieve this new system is the Japanese navy as part of this update's Japanese navy rework.
    - US ground vehicle rework (with supply catalogues added):
        - The **M2A4**'s long name has been changed to **G-86 | Tank, Light, M2A4**.
        - The **M2A4 (1st Arm.Div.)**'s long name has been changed to **G-86 | Tank, Light, M2A4 (1st Armored Division)**.
        - The **M2**'s long name has been changed to **G-81 | Tank, Medium, M2**.
        - The **M2A2**'s long name has been changed to **G-39 | Tank, Light, M2A2**.
        - The **M3**'s long name has been changed to **G-103 | Tank, Light, M3 Stuart**.
        - The **M3A1**'s long name has been changed to **G-103 | Tank, Light, M3A1 Stuart**.
        - The **M3A1 (USMC)**'s long name has been changed to **G-103 | Tank, Light, M3A1 Stuart (United States Marine Corps)**.
        - The **M3A3**'s (China) long name has been changed to **G-103 | Tank, Light, M3A3 Stuart**.
        - The **M3A3 (1st PTG)**'s (China) long name has been changed to **G-103 | Tank, Light, M3A3 Stuart (1st PTG)**.
        - The **M22**'s long name has been changed to **G-148 | Tank, Light, M22 Locust**.
        - The **M22**'s (racing variant) long name has been changed to **G-148 | Tank, Light, M22 Locust**.
        - The **M13 MGMC**'s long name has been changed to **G-102 | Carriage, Motor, Multiple Gun, M13**.
        - The **M15 CGMC**'s long name has been changed to **G-102 | Carriage, Motor, Combination Gun, M15**.
        - The **M8 HMC**'s (USA and China) long name has been changed to **G-127 | Carriage, Motor, 75mm Howitzer, M8 "Scott"**.
        - The **M8 LAC**'s (USA and China) long name has been changed to **G-136 | Car, Armored, Light, M8**.
        - The **M8A1 GMC**'s long name has been changed to **G-127 | Carriage, Motor, 75mm Gun, M8A1 "Scott"**.
        - The **M3 GMC**'s long name has been changed to **G-102 | Carriage, Motor, 75mm Gun, M3**.
        - The **M5A1**'s (USA and China) long name has been changed to **G-103 | Tank, Light, M5A1 Stuart**.
        - The **M5A1 (3rd T.Bat.)**'s (the Twitch drop **M5A1**) long name has been changed to **G-103 | Tank, Light, M5A1 Stuart (3rd Tank Battalion)**.
        - The **M24**'s (USA and China) long name has been changed to **G-200 | Tank, Light, M24 Chaffee**.
        - The **M24**'s (the Thunder League one) long name has been changed to **G-200 | Tank, Light, M24 Chaffee**.
        - The **M24**'s (the tutorial one) long name has been changed to **G-200 | Tank, Light, M24 Chaffee**.
        - The **M3 MT**'s long name has been changed to **G-104 | Tank, Medium, M3 Lee**.
        - The **M4A1**'s long name has been changed to **G-104 | Tank, Medium, M4A1 Sherman**.
        - The **M4**'s long name has been changed to **G-104 | Tank, Medium, M4 Sherman**.
        - The **M4A2**'s long name has been changed to **G-104 | Tank, Medium, M4A2 Sherman**.
        - The **M4A3 (105) HVSS**'s long name has been changed to **G-104 | Tank, Medium, M4A3 (105) HVSS Sherman**.
        - The **M4A1 (76) W**'s long name has been changed to **G-104 | Tank, Medium, M4A1 (76) W Sherman**.
        - The **M4A2 (76) W**'s long name has been changed to **G-104 | Tank, Medium, M4A2 (76) W Sherman**.
        - The **M4A2 (76) W**'s (the tutorial one) long name has been changed to **G-104 | Tank, Medium, M4A2 (76) W Sherman**.
        - The **M4A3E8 (76) W**'s long name has been changed to **G-104 | Tank, Medium, M4A3E8 (76) W HVSS Sherman**.
        - The **M4A3E2 (75) W**'s long name has been changed to **G-104 | Tank, Medium, M4A3E2 (75) W Sherman "Jumbo"**.
        - The **M4 (M3)**'s long name has been changed to **G-104 | Tank, Medium, M4 Sherman (Gun, 90mm, M3)**.
        - The **M4A3E2 (76) W**'s long name has been changed to **G-104 | Tank, Medium, M4A3E2 (76) W Sherman "Jumbo"**.
        - The **M4**'s (the War Thunder Mobile one) long name has been changed to **G-104 | Tank, Medium, M4 Sherman**.
        - The **M4 (T34E1)**'s long name has been changed to **G-104 | Tank, Medium, M4 Sherman (T34E1)**.
        - The **M4A3E2 (75) W (37th T.Bat.)**'s long name has been changed to **G-104 | Tank, Medium, M4A3E2 (75) W Sherman (37th Tank Battalion) "Jumbo" "Cobra King"**.
        - The **M4A2 (1944)**'s long name has been changed to **G-104 | Tank, Medium, M4A2 Sherman (1944)**.
        - The **M4A4**'s (China) long name has been changed to **G-104 | Tank, Medium, M4A4 Sherman**.
        - The **M4A4 (1st PTG)**'s (China) long name has been changed to **G-104 | Tank, Medium, M4A4 Sherman (1st PTG)**.
        - The **M16 MGMC**'s long name has been changed to **G-102 | Carriage, Motor, Multiple Gun, M16**.
        - The **M10 GMC**'s (USA, China, and France) long name has been changed to **G-130 | Carriage, Motor, 3-inch Gun, M10**.
        - The **T18E2 HAC**'s long name has been changed to **G-133 | Car, Armored, Heavy, T18E2 "Boarhound"**.
        - The **M18 GMC**'s (USA and China) long name has been changed to **G-163 | Carriage, Motor, 76mm Gun, M18 "Hellcat"**.
        - The **M18 GMC (805th TD.Bat.)**'s long name has been changed to **G-163 | Carriage, Motor, 76mm Gun, M18 "Hellcat" (805th Tank Destroyer Battalion) "Black Cat"**.
        - The **M18 GMC (M3)**'s long name has been changed to **G-163 | Carriage, Motor, 90mm Gun, M18 "Super Hellcat"**.
        - The **M6A1**'s long name has been changed to **G-118 | Tank, Heavy, M6A1**.
        - The **M6A2E1-1**'s long name has been changed to **G-118 | Tank, Heavy, M6A2E1-1**.
        - The **M19A1**'s long name has been changed to **G-248 | Carriage, Motor, Twin 40mm Gun, M19A1**.
        - The **M42**'s long name has been changed to **G-253 | Gun, Self-Propelled, Full Tracked: Twin 40mm, M42 "Duster"**.
        - The **M36**'s (USA and China) long name has been changed to **G-210 | Carriage, Motor, 90mm Gun, M36 "Jackson"**.
        - The **M36B2**'s (USA, Japan, and France) long name has been changed to **G-237 | Carriage, Motor, 90mm Gun, M36B2 "Jackson"**.
        - The **T14**'s long name has been changed to **Tank, Assault, T14**.
        - The **T55E1**'s long name has been changed to **Carriage, Motor, 3-inch Gun, T55E1**.
        - The **M41A1**'s (USA and Japan) long name has been changed to **G-251 | Tank, Combat, Full Tracked: 76mm Gun, M41A1 Walker Bulldog**. The rename for the Japanese one is temporary. Finding sources on designations for the imported Japanese stuff is hell.
        - The **M41A3**'s (China) long name has been changed to **G-251 | Tank, Combat, Full Tracked: 76mm Gun, M41A3 Walker Bulldog**.
        - The **T25**'s long name has been changed to **Tank, Medium, T25**.
        - The **M26**'s long name has been changed to **G-226 | Tank, Medium, M26**.
        - The **M26 (T99)**'s long name has been changed to **G-226 | Tank, Medium, M26 (T99)**.
        - The **M26E1**'s long name has been changed to **G-226 | Tank, Medium, M26E1**.
        - The **M26**'s (tutorial version) long name has been changed to **G-226 | Tank, Medium, M26**.
        - The **M46**'s long name has been changed to **G-244 | Tank, Medium, M46 Patton**.
        - The **M46 (73rd T.Bat.)**'s long name has been changed to **G-244 | Tank, Medium, M46 Patton (73rd Tank Batalion)**.
        - The **T26E5**'s long name has been changed to **G-198 | Tank, Heavy, T26E5**.
        - The **T34**'s long name has been changed to **Tank, Heavy, T34**.
        - The **M109A1**'s (USA and UK) long name has been changed to **G-296 | Howitzer, Medium, Self-Propelled, 155mm, M109A1**.
        - The **M109**'s (Israel) long name has been changed to **G-296 | Howitzer, Medium, Self-Propelled, 155mm, M109**.
        - The **M56**'s long name has been changed to **G-289 | Gun, Self-Propelled, Full Tracked: 90mm Gun, M56 "Scorpion"**.
        - The **M50**'s long name has been changed to **G-288 | Rifle, Multiple, 106 mm, Self-Propelled, M50 "Ontos"**.
        - The **T20**'s long name has been changed to **G-183 | Tank, Medium, T20**.
        - The **T28 (transport)**'s long name has been changed to **Tank, Super Heavy, T28 (transport)**.
        - The **T28**'s long name has been changed to **Tank, Super Heavy, T28**.
        - The **T29**'s long name has been changed to **Tank, Heavy, T29**.
        - The **M551 (M32A1)**'s long name has been changed to **G-310 | Cadillac Motor Car Division | Armored Reconnaissance / Airborne Assault Vehicle, Full Tracked: 76mm Gun, M551 Sheridan**.
        - The **M551**'s long name has been changed to **G-310 | Cadillac Motor Car Division | Armored Reconnaissance / Airborne Assault Vehicle, Full Tracked: 152mm Gun-Launcher, M551 Sheridan**.
        - The **T30**'s long name has been changed to **Tank, Heavy, T30**.
        - The **M47**'s long name has been changed to **G-262 | Tank, Combat, Full Tracked: 90mm Gun, M47 Patton**.
        - The **M48**'s (USA and China) long name has been changed to **G-254 | Tank, Combat, Full Tracked: 90mm Gun, M48A1**.
        - The **M60**'s (USA and China) long name has been changed to **G-292 | Tank, Combat, Full Tracked: 105mm Gun, M60**.
        - The **M728 CEV**'s (USA and China) long name has been changed to **G-303 | Vehicle, Combat Engineer, Full Tracked: 165mm Gun, M728**.
        - **T114** renamed to **T114 BAT**. The long name has been changed to **Vehicle, Armored, Full Tracked: Batalion Anti-Tank, T114**.
    - Japanese naval rework (I hate myself so I did 2 reworks in 1 update):
        - Bluewtaer fleet:
            - The **Momi**'s long name has been changed to **Yokosuka Kaigun Kōshō | Momi gata (F-37) | Momi (1930)**.
            - The **Mutsuki**'s (standard and EC version) long name has been changed to **Sasebo Kaigun Kōshō | Mutsuki gata (F-41E3) | Mutsuki (1941)**.
            - The **Ayanami**'s (standard and EC version) long name has been changed to **Fujinagata Zōsenjo | Fubuki gata (F-43) | Ayanami (1936)**.
            - The **Yūgumo**'s (standard and EC version) long name has been changed to **Maizuru Kaigun Kōshō | Yūgumo gata (F-50) | Yūgumo**.
            - The **Hatsuharu**'s long name has been changed to **Sasebo Kaigun Kōshō | Hatsuharu gata (F-45) | Hatsuharu**.
            - The **Nenohi**'s long name has been changed to **Uraga Senkyo Kabushiki Kaisha | Hatsuharu gata (F-45) | Nenohi (1942)**.
            - The **Hayanami**'s long name has been changed to **Maizuru Kaigun Kōshō | Yūgumo gata (F-50) | Hayanami**.
            - The **Akizuki**'s (standard and EC version) long name has been changed to **Maizuru Kaigun Kōshō | Akizuki gata (F-51A) | Akizuki (1944)**.
            - The **Hatsuzuki**'s long name has been changed to **Maizuru Kaigun Kōshō | Akizuki gata (F-51A) | Hatsuzuki**.
            - The **Kako**'s (standard and EC version) long name has been changed to **Kawasaki Zōsen Kabushiki Kaisha / Kure Kaigun Kōshō | Furutaka gata | Kako (1932)**.
            - The **Furutaka**'s (standard and EC version) long name has been changed to **Mitsubishi Zōsen Kabushiki Kaisha | Furutaka gata | Furutaka (1942)**.
            - The **Aoba**'s long name has been changed to **Mitsubishi Zōsen Kabushiki Kaisha | Aoba gata | Aoba (1944)**.
            - The **Haguro**'s long name has been changed to **Mitsubishi Zōsen Kabushiki Kaisha / Kure Kaigun Kōshō | Myōkō gata | Haguro (1944)**.
            - The **Myōkō**'s long name has been changed to **Mitsubishi Zōsen Kabushiki Kaisha / Kure Kaigun Kōshō | Myōkō gata | Myōkō (1944)**.
            - The **Isuzu**'s long name has been changed to **Uraga Senkyo Kabushiki Kaisha / Kure Kaigun Kōshō | Nagara gata (C-33) | Isuzu (1944)**.
            - The **Tama**'s (standard and EC version) long name has been changed to **Mitsubishi Zōsen Kabushiki Kaisha | Kuma gata (C-33) | Tama (1937)**.
            - The **Sendai**'s long name has been changed to **Kure Kaigun Kōshō | Sendai gata (C-33) | Sendai (1942)**.
            - The **Yūbari**'s long name has been changed to **Sasebo Kaigun Kōshō / Yokosuka Kaigun Kōshō | Yūbari gata (F-42) | Yūbari (1944)**.
            - The **Kiyoshimo**'s long name has been changed to **Uraga Senkyo Kabushiki Kaisha | Yūgumo gata (F-50) | Kiyoshimo**.
            - The **Yūdachi**'s long name has been changed to **Sasebo Kaigun Kōshō | Shiratsuyu gata (F-45D) | Yūdachi**.
            - The **Agano**'s (standard and EC version) long name has been changed to **Sasebo Kaigun Kōshō | Agano gata (C-41-II) | Agano (1943)**. Gaijin modeled **Agano** as a hybrid, but the 1943 fit is the closest I could get.
            - The **Ikoma**'s long name has been changed to **Kure Kaigun Kōshō | Tsukuba gata (B-12) | Ikoma (1912)**.
            - The **Tone**'s long name has been changed to **Mitsubishi Zōsen Kabushiki Kaisha | Tone gata (C-38) | Tone (1945)**.
            - The **Settsu**'s long name has been changed to **Kure Kaigun Kōshō | Kawachi gata (A-30) | Settsu**.
            - The **Suzuya**'s long name has been changed to **Yokosuka Kaigun Kōshō | Mogami gata (C-37) | Suzuya**.
            - The **Mogami**'s long name has been changed to **Kure Kaigun Kōshō | Mogami gata (C-37) | Mogami (1940)**.
            - The **Mikuma**'s long name has been changed to **Mitsubishi Zōsen Kabushiki Kaisha | Mogami gata (C-37) | Mikuma**.
            - The **Yamashiro**'s long name has been changed to **Yokosuka Kaigun Kōshō | Fusō gata (A-64) | Yamashiro**.
            - The **Kurama**'s long name has been changed to **Yokosuka Kaigun Kōshō | Kurama gata | Kurama (1919)**.
            - The **Haruna**'s long name has been changed to **Kawasaki Zōsen Kabushiki Kaisha | Kongō gata (B-46) | Haruna (1945)**.
            - The **Kongō**'s long name has been changed to **Vickers-Armstrongs / Sasebo Kaigun Kōshō | Kongō gata (B-46) | Kongō (1944)**.
            - The **Fusō**'s long name has been changed to **Kure Kaigun Kōshō | Fusō gata (A-64) | Fusō (1944)**.
            - The **Hyūga**'s long name has been changed to **Mitsubishi Zōsen Kabushiki Kaisha | Ise gata (A-92) | Hyūga**.
            - The **Ise**'s long name has been changed to **Kawasaki Zōsen Kabushiki Kaisha | Ise gata (A-92) | Ise (1937)**.
            - The **Amagi**'s long name has been changed to **Amagi gata (B-64) | Amagi**. **Amagi** was never built, so it doesn't get a manufacturer.
            - The **Mutsu**'s long name has been changed to **Yokosuka Kaigun Kōshō | Nagato gata (A-114) | Mutsu (1922)**.
            - The **Shimakaze**'s long name has been changed to **Maizuru Kaigun Kōshō | Shimakaze gata (F-52) | Shimakaze (1944)**.
            - The **JDS Harukaze (DD-101)**'s long name has been changed to **Mitsubishi Jū Kōgyō Kabushiki Gaisha Nagasaki Zōsenjo | Harukaze gata goeikan (F-101) | JDS Harukaze (DD-101)**.
            - The **JDS Yūgure (DD-184)**'s long name has been changed to **Boston Navy Yard / Ishikawajima Jūkōgyō Tōkyō Dai 2 Kōjō | Ariake gata goeikan | JDS Yūgure (DD-184)**.
        - Coastal fleet (why do I do this to myself ahhhhhh) (thank you to Wiggly_Armed_Man for helping me understand how the IJN's absolutely rancid naming system for small boats works):
            - **Type T-1** renamed to **Dai 1 Gō**. The long name has been changed to **Yokohama Yotto Kabushiki Kaisha | Dai 1 Gō gata gyoraitei (T-1) | Dai 1 Gō**.
            - **Type T-51b** renamed to **Dai 11 Gō**. The long name has been changed to **Yokohama Yotto Kabushiki Kaisha | Kō gata gyoraitei | Dai 11 Gō gata gyoraitei (T-51B) | Dai 11 Gō**.
            - **Type T-51a** renamed to **Dai 10 Gō**. The long name has been changed to **Choshi | Kō gata gyoraitei | Dai 10 Gō gata gyoraitei (T-51A) | Dai 10 Gō**.
            - **Type T-14** renamed to **Dai 538 Gō**. The long name has been changed to **Maizuru Kaigun Kōshō | Otsu gata gyoraitei | Dai 538 Gō gata gyoraitei (T-14) | Dai 538 Gō**.
            - **Type T-14 (mod. 1)** renamed to **Dai 838 Gō**. The long name has been changed to **Maizuru Kaigun Kōshō | Otsu gata gyoraitei | Dai 838 Gō gata gyoraitei (T-14) | Dai 838 Gō**.
            - **Type T-38** renamed to **Dai 241 Gō**. The long name has been changed to **Yokosuka Kaigun Kōshō | Otsu gata gyoraitei | Dai 241 Gō gata gyoraitei (T-38) | Dai 241 Gō**.
            - **Type K-3 No. 1** renamed to **Dai 2 Gō**. The long name has been changed to **Ishikawajima Kaigun Kōshō | Dai 1 Gō gata kusentei (K-3) | Dai 2 Gō (1944)**.
            - **Type K-7 No. 4** renamed to **Dai 8 Gō**. The long name has been changed to **Tama Kaigun Kōshō | Dai 4 Gō gata kusentei (K-7) | Dai 8 Gō (1944)**.
            - **No. 14 (1942)** renamed to **Dai 14 Gō**. The long name has been changed to **Tama Kaigun Kōshō | Dai 13 Gō gata kusentei (K-8) | Dai 14 Gō**.
            - **No. 14 (1944)** renamed to **Dai 14 Gō (1944)**. The long name has been changed to **Tama Kaigun Kōshō | Dai 13 Gō gata kusentei (K-8) | Dai 14 Gō (1944)**.
            - **Type 5** renamed to **Ke-I kō**. The long name has been changed to **haganesei dai goeikan | Ke-I kō**. This vehicle is an unholy hybrid, one of the worst in the game, but the **Ke-I kō** was the best I could get.
            - **Soukou-Tei** renamed to **Sōkōtei Dai 1 Gō**. The long name has been changed to **Sōkōtei Dai 1 Gō "Sakigake"**.
            - **Soukou-Tei №4** renamed to **Sōkōtei Dai 4 Gō**. The long name has been changed to **Sōkōtei Dai 3 Gō gata | Sōkōtei Dai 4 Gō**.
            - **Type 4 (mod. 2)** renamed to **Ka-Ro 2 gata**. The long name has been changed to **4 shiki 2 gata Kuchiku-Tei | Ka-Ro 2 gata**.
            - **Type 4 (Mod 4)** renamed to **Ka-Ro 4 gata**. The long name has been changed to **4 shiki 4 gata Kuchiku-Tei | Ka-Ro 4 gata**.
            - **Ha-Go (mod. 1)** renamed to **Ha-Go 1 gata**. The long name has been changed to **Ha-Go sentōtei 1 gata "Se-Ha"**.
            - The **JDS Tokachi (DE-218)**'s long name has ben changed to **Mitsui Zōsen Kabushiki Gaisha | Chikugo gata goeikan (E-106) | JDS Tokachi (DE-218)**.
            - The **JDS Ikazuchi (DE-202)**'s long name has ben changed to **Kawasaki Jūkōgyō Kabushiki Gaisha | Ikazuchi gata goeikan (E-102) | JDS Ikazuchi (DE-202)**.
            - The **Shōnan**'s long name has ben changed to **Hitachi Zōsen Kabushiki Gaisha | Hiburi gata kaibōkan (E-20B) | Shōnan**.
            - The **JDS Ikazuchi (DE-211)**'s long name has ben changed to **Mitsui Zōsen Kabushiki Gaisha | Isuzu gata goeikan (E-103) | JDS Isuzu (DE-211)**.
            - The **JDS Akebono (DE-201)**'s long name has ben changed to **Ishikawajima Harima Jūkōgyō Kabushiki Gaisha | Akebono gata goeikan (E-102) | JDS Akebono (DE-201)**.
            - **PT-802** renamed to **Gyoraitei 2 Gō**. The long name has been changed to **1 Gō gata gyoraitei | Gyoraitei 2 Gō**.
            - **PT No. 8** renamed to **Gyoraitei 8 Gō**. The long name has been changed to **7 Gō gata gyoraitei | Gyoraitei 8 Gō**.
            - **PT-15** renamed to **Gyoraitei 15 Gō**. The long name has been changed to **11 Gō gata gyoraitei | Gyoraitei 15 Gō**.
            - **PG-02** renamed to **Misairutei 2 Gō (PG-822)**. The long name has been changed to **1 Gō gata misairutei | Misairutei 2 Gō (PG-822)**.
            - The **Hatsukari**'s long name has been changed to **Fujinagata Zōsenjo | Chidori gata goeikan | Hatsukari (1944)**.
            - The **JDS Ayanami (DD-103)**'s long name has ben changed to **Mitsubishi Jū Kōgyō Kabushiki Gaisha Nagasaki Zōsenjo | Ayanami gata goeikan (F-102) | JDS Ayanami (DD-103)**.
            - The **Asagao (YTE-01)**'s long name has ben changed to **George Lawley & Son | Yuri gata renshū zatsusen | Asagao (YTE-01)**.
    - Japanese helicopter rework:
        - **AH-64DJP** (Japan) renamed to **AH-64D**. The long name has been changed to **Fuji Jūkōgyō | AH-64D kōgeki herikoputā "Apatchi Rongubō"**.
        - **AH-1S (FMC)** (Japan) renamed to **AH-1S (FMC) (C-NITE)**. The long name has been changed to **Fuji Jūkōgyō | AH-1S kōgeki herikoputā (Fully Modernized Cobra) (Cobra Night Imaging Thermal Equipment)**.
        - **AH-1S (FMC) (4th ATHU)** (Japan) renamed to **AH-1S (FMC) (C-NITE) (Dai 4 TSH)**. The long name has been changed to **Fuji Jūkōgyō | AH-1S kōgeki herikoputā (Fully Modernized Cobra) (Cobra Night Imaging Thermal Equipment) (Dai 4 Tai Sensha Herikoputātai)**.
        - The **AH-1E**'s (Japan) long name has been changed to **Fuji Jūkōgyō | AH-1E kōgeki herikoputā**.
        - The **UH-1B**'s (Japan) long name has been changed to **Fuji Jūkōgyō | UH-1B "Hiyodori"**.
    - **HMS Barham (04)** renamed to **HMS Barham (97)**. Her pennant number was initially 97, being changed to 10 in January, 1918; 34 in April, 1918; and finally 04 in November, 1919.
    - **Seafire L.F. Mk. III*** (France) renamed to **Seafire Mk. III**.
    - The **Novorossijsk**'s long name has been changed to **Conte di Cavour-class, Novorossijsk, 1955**. Previously, the long name still had Gaijin's original spelling of "Novorossiysk".
    - The **Hampden T.B. Mk. I**'s mid distance name has been changed to **Hampden T.B. Mk. I**.
    - The **Scimitar F. Mk. 1**'s long distance name has been changed to **Scimitar**.
    - The **Sea Gladiator Mk. I**'s mid distance name has been changed to **Sea Gladiator Mk. I**. The long distance name has been changed to **Sea Gladiator**.
    - The **Sea Hurricane F. Mk. Ib** and **Sea Hurricane F. Mk. Ic** have both had their long distance names changed to **Sea Hurricane**.
    - The **MGB (late)**'s long name has been changed to **MGB "Konelan putki" (late)**.
    - The **Striker**'s long name has been changed to **F.V.102 | Striker**.
    - The **Magaḥ 6R (M261)**'s long name has been changed to **Magaḥ 6 Resh (M261 LWL)**.
    - **Su-27S** renamed back to **Su-27**. The long name has been changed to **izd. T-10S | Su-27**.
    - Finnish vehicles with the "Ps." designation scheme have had the "Ps." moved before the longer name in the vehicle's long name to match the formatting of other nations. This change has affected the following vehicles:
        - **44 Psv KW 1 B**
        - **ItO 90M ohjusvaunu** (France and Sweden)
        - **15 Ryn.tyk.psv./BT42**
        - **9 Psv T 26 E**
        - **RPsv CV9030**
        - **Psv Comet**
        - **TstPsv Charioteer**
        - **25 Psv PZ IV**
        - **26 Psv T 34 B**
        - **44 Psv KW 1 A**
        - **31 Psv T 34/85**
        - **TstPsv Leopard 2A6**
        - **TstPsv Leopard 2A4**
        - **TstPsv T 72M1**
        - **ItPsv SU-57-2**
        - **ItPsv 90**
        - **TstPsv T 54**
        - **TstPsv T 55M**
        - **PT-76**
        - **10 It.psv./Anti**
    - The **44 Psv KW 1 B**'s long name has been changed to **Ps. 272 | 44 tonnin panssarivaunu KW 1 B "Klimi"**.
    - The **28 psv T 28 (1938)**'s long name has been changed to **Ps. 241 | 28 tonnin panssarivaunu T 28 (1938)**.
    - **B 3 C** renamed to **B 3 C-2**.
    - **Ki 10-I (No. 1 Sentai)** renamed to **Ki 10-I (Dai 1 Sentai)**.
    - **Ki 10-II (No. 77 Sentai)** renamed to **Ki 10-II (Dai 77 Sentai)**.
    - **Ki 10-I / II / I (No. 1 Sentai) / II (No. 77 Sentai)** folder renamed to **Ki 10-I / II / I (Dai 1 Sentai) / II (Dai 77 Sentai)**.
    - **Ki 27 otsu (No. 4 Sentai)** renamed to **Ki 27 otsu (Dai 4 Sentai)**.
    - **Chi-He (5th Sensha Rentai)** renamed to **Chi-He (Dai 5 Sensha Rentai)**. The mid distance name has been changed to **Chi-He**.
    - **F-86F-40-NA (No. 6 Hikōtai)** renamed to **F-86F-40-NA (Dai 6 Hikōtai)**.
    - **Ki 44-I (No. 47 Chūtai)** renamed to **Ki 44-I (Dai 47 Chūtai)**.
    - **AMX 13 (M24)** renamed to to **AMX 13 (M6)**. The long name has been changed to **AMX 13 (Gun, 75mm, M6)**.
    - The **F-6C-10-NT**'s long name has been changed to **F-6C-10-NT Mustang**.

### Weaponry:

- #### Additions:

    - Added **105 mm Cockerill HP cannon**.
    - Caliber and type tags have been added for the **105 mm Cockerill HP cannon**.

- #### Changes:

    - **KAB-500S** renamed to **KAB-500S-È**.
    - The **Cannon, 20mm, M197** has recieved its caliber and type tags.
    - Israeli weapon transliteration changes (all modifications have been adjusted accordingly):
        - **Python 3** renamed to **Piton 3**.
        - **Python 4** renamed to **Piton 4**.
        - **Sharir** renamed to **Šarir**.
        - **Shafrir** renamed to **Šafrir**.
        - **Shafrir 2** renamed to **Šafrir 2**.
    - **105 mm Cockerill HP cannon** renamed to **Cockerill 105 mm HP Gun**.
    - **Gun, 57mm, M1897A4** renamed to **Gun, 75mm, M1897A4**. "57mm" was a typo.
    - **Gun, 57mm, M32** renamed to **Gun, 75mm, M32**. "57mm" was a typo.
    - **Gun, 57mm, M2** renamed to **Gun, 75mm, M2**. "57mm" was a typo.
    - **Gun, 57mm, M6** renamed to **Gun, 75mm, M6**. "57mm" was a typo.
    - **Gun, 57mm, M3** renamed to **Gun, 75mm, M3**. "57mm" was a typo.

### Modifications:

- #### Additions:

    - Added missing **FAB-500/KAB-500S** modification.

- #### Changes:

    - **Su-24M2** modification renamed to **FAB-500 / KAB-500S-È**.
    - **FAB-500/KAB-500S** modification renamed to **FAB-500 / KAB-500S-È**.
    - **Mk82/LS-6 250** modification renamed to **Mk 82 Mod 0 / LS6**.
    - **Mk83/LS-6 500** modification renamed to **Mk 83 Mod 0 / LS6**.

## 1.09.03 - 18-09-2024

### Vehicles:

- #### Additions:

    - **Alvis** added as the manufacturer for the **Fox**.
    - **Alvis Vickers** added as the manufacturer for the following vehicles:
        - **F.V.4333 (AD)**
        - **F.V.4333 (HVM)**

- #### Changes:

    - **La Suprise (F 08)** renamed to **La Surprise (F 08)** (not sure how I made this typo 3 times lol). The long name has been changed to **Chamois-class, La Surprise (F 08)**
    - The **Arthur Becker (841)**'s distance name has been changed to **Arthur Becker**.
    - **USS Tennessee (BB-43)** moved to the correct place in `units.csv`. This does not affect ingame naming.
    - The format for the dates of naval vehicles have changed. Instead of the previous format of "[class], [name], [date]," the date will now be formatted in parentheses and will only be present for vessels that have been refitted. For example, the **Admiral-class, HMS Hood (51), 1941** becomes the **Admiral-class, HMS Hood (51) (1941)** because it is in its 1941 refit, and the **Worcester-class, USS Roanoke (CL-145), 1949** becomes the **Worcester-class, USS Roanoke (CL-145)** because its 1949 fit was its fit when it was originally constructed, before any refits. Because this change applies to all vessels, I will not list every vessel it applies to. Instead, I will list all vessels that have lost their years due to being in their original configuration and all vessels that have had their year changed. Only US bluewater fleet vessels and the **HMS Hood (51)** have been moved over to this system (I tried to do every naval vehicle and I quickly realized how bad of an idea that was). The list is as follows:
        - Vessels that have lost their dates:
            - **USS Roanoke (CL-145)**
            - **USS Allan M. Sumner (DD-692)**
            - **USS Gearing (DD-710)**
            - **USS Frank Knox (DD-742)**
            - **USS Fletcher (DD-445)**
            - **USS Cowell (DD-547)**
            - **USS Bennion (DD-662)**
            - **USS Mitscher (DL-2)**
            - **USS Somers (DD-381)**
            - **USS Atlanta (CL-51)**
            - **USS Fargo (CL-106)**
            - **USS Cleveland (CL-55)**
            - **USS Baltimore (CA-68)**
            - **USS Des Moines (CA-134)**
            - **USS Alaska (CB-1)**
        - Vessels that have had their dates changed:
            - **USS Porter (DD-356)**: 1941 → 1939
            - **USS Portland (CA-33)**: 1942 → 1943
            - **USS Pensacola (CA-24)**: 1941 → 1931
            - **USS Northampton (CA-26)**: 1941 → 1940
            - **USS Helena (CL-50)**: 1943 → 1942
            - **USS Brooklyn (CL-40)**: 1941 → 1937
            - **USS North Dakota (BB-29)**: 1919 → 1917
            - **USS Newport News (CA-148)**: 1972 → 1968
    - **F.V.4333 (AD)** renamed to **Stormer Air Defense**. The long name has been changed to **Alvis Vickers | Alvis Stormer Air Defense**.
    - The **Fox**'s long name has been changed to **Alvis | F.V.721 | Combat Vehicle, Reconnaissance, Wheeled, 30mm Gun, Fox**.
    - The **Su-25**'s long name has been changed to **Su-25 "Grač"**.
    - The **Su-25K**'s long name has been changed to **Su-25K "Grač"**.
    - The **Su-25T**'s long name has been changed to **Su-25T "Grač"**.
    - The **Su-25TM (MAKS-2003)**'s long name has been changed to **Su-25TM "Grač" (MAKS-2003)**.
    - The **Su-25 (558-j ARZ)**'s long name has been changed to **558-j Aviaczionnyj Ryemontnyj Zavod | Su-25 "Grač"**.
    - The **Su-25SM3**'s long name has been changed to **Su-25SM3 "Grač"**.
    - Israeli transliteration rework (why do I do this to myself) (all folders have been adjusted accordingly):
        - **Merkava Mk. 1** (USA) renamed to **Merkavah Mk. 1**. The long name has been changed to **Merkavah Siman 1**.
        - **Merkava Mk. 1M** renamed to **Merkavah Mk. 1M**. The long name has been changed to **Merkavah Siman 1 Mshupar**.
        - **Merkava Mk. 2B (early)** renamed to **Merkavah Mk. 2B (early)**. The long name has been changed to **Merkavah Siman 2 Bet (early)**.
        - **Merkava Mk. 2B (late)** (USA) renamed to **Merkavah Mk. 2B (late)**. The long name has been changed to **Merkavah Siman 2 Bet (late)**.
        - **Merkava Mk. 2D** (USA) renamed to **Merkavah Mk. 2D**. The long name has been changed to **Merkavah Siman 2 Dor Dalet Kasag**.
        - **Merkava Mk. 3 Ramaqh** (USA) renamed to **Merkavah Mk. 3 Ramaḥ**. The long name has been changed to **Merkavah Siman 3 Ramaḥ**.
        - **Merkava Mk. 3B** (USA) renamed to **Merkavah Mk. 3B**. The long name has been changed to **Merkavah Siman 3 Bet Baz**.
        - **Merkava Mk. 3D** (USA) renamed to **Merkavah Mk. 3D**. The long name has been changed to **Merkavah Siman 3 Dor Dalet Baz Kasag**.
        - **Merkava Mk. 3D (Ra'am Segol)** renamed to **Merkavah Mk. 3D (Ra'am Segol)**. The long name has been changed to **Merkavah Siman 3 Dor Dalet Baz Kasag (Ra'am Segol)**.
        - **Merkava Mk. 4B** renamed to **Merkavah Mk. 4B**. The long name has been changed to **Merkavah Siman 4 Bet**.
        - **Merkava Mk. 4B "LIC"** renamed to **Merkavah Mk. 4B "LIC"**. The long name has been changed to **Merkavah Siman 4 Bet "Low Intensity Conflict"**.
        - **Merkava Mk. 4M** renamed to **Merkavah Mk. 4M**. The long name has been changed to **Merkavah Siman 4 M'il Ruaḥ**.
        - The long name of the **Namer (RCWS-30)** has been changed to **Nagmaš Merkavah (RCWS-30)**.
        - **Giraf** renamed to **Gi'raf**.
        - **Sho't Kal G** renamed to **Shoṭ Ḳal G**.
        - **Sho't Kal A** renamed to **Shoṭ Ḳal A**.
        - **Sho't Kal D** renamed to **Shoṭ Ḳal D**.
        - **Sho't Kal D** (UK) renamed to **Shoṭ Ḳal D**.
        - The **Centurion, Mk. 5**'s (Israel) long name has been changed to **Tank, Medium Gun, Centurion, Mk. 5 "Shoṭ"**
        - **Magach 3 (Baltan)** (USA and Israel) renamed to **Magaḥ 3 (Baltan)**.
        - **Magach 3** renamed to **Magaḥ 3**.
        - **Magach 5** renamed to **Magaḥ 5**.
        - **Magach 6B Gal Batash** renamed to **Magaḥ 6B Gal Baṭaš**.
        - **Magach 6A** renamed to **Magaḥ 6A**.
        - **Magach 6R (M261)** renamed to **Magaḥ 6R (M261)**.
        - **Magach 6R** renamed to **Magaḥ 6R**.
        - **Magach 6G** renamed to **Magaḥ 6G**.
        - **Magach 6M Tadach** renamed to **Magaḥ 6M Tadaḥ**.
        - **Magach 6B Gal** renamed to **Magaḥ 6B Gal**.
        - **Magach 6** renamed to **Magaḥ 6**.
        - **Magach 7G** renamed to **Magaḥ 7G**.
        - **Magach 2** renamed to **Magaḥ 2**.
        - **Magach 1** renamed to **Magaḥ 1**.
        - **M-51 (Tsadeh-814794)** renamed to **M-51 (Ṣ-814794)**.
        - **Zachlam Tager** renamed to **Zaḥalam Tager**. The long name has been changed to **Zaḥeli Lemeḥeṣah Tager**.
        - **Zachlad TCM-20** renamed to **Zaḥalad TCM-20**. The long name has been changed to **Zaḥeli Lemeḥeṣah Diesel TCM-20**.
        - **Rochev A** renamed to **Rokhev A**.
        - The **A-4E (AFC 482)**'s (Israel) long name has been changed to **A-4E Skyhawk "'Ayiṭ" (AFC 482)**.
        - The **A-4E (AFC 418-II)**'s (Israel) long name has been changed to **A-4E Skyhawk "'Ayiṭ" (AFC 418-II)**.
        - The **A-4H**'s (Israel) long name has been changed to **A-4H Skyhawk "'Ayiṭ"**.
        - The **A-4N**'s (Israel) long name has been changed to **A-4N Skyhawk "'Ayiṭ"**.
        - The **Mirage III CJ**'s (Israel) long name has been changed to **Mirage III CJ "Šaḥaḳ"**.
        - The **F-4E-48-MC**'s (Israel) long name has been changed to **F-4E-48-MC Ḳurnas**.
        - **Kurnass 2000** renamed to **Ḳurnas 2000**.
        - **Nesher S** renamed to **Nešer S**.
        - The **F-16D-40-CF**'s (Israel) long name has been changed to **F-16D-40-CF Baraḳ II**.
        - The **F-16C-40L-CF**'s (Israel) long name has been changed to **F-16C-40L-CF Baraḳ II**.
        - The **F-16A-15OCU-CF**'s (Israel) long name has been changed to **F-16A-15OCU-CF Neṣ**.
        - The **F-15C-40-MC (MSIP II)**'s (Israel) long name has been changed to **F-15C-40-MC Baz Mshupar (Multistage Improvement Program II)**.
        - The **AH-64D-I**'s (Israel) long name has been changed to **Boeing Rotorcraft Systems | AH-64D-I Saraf**.
        - **MD 500/Orev** renamed to **MD 500/'Orev**. The long name has been changed to **MD 500/'Orev Lahaṭuṭ**.
        - The **AH-1G**'s (Israel) long name has been changed to **AH-1G Ṣefa Alef**.
        - The **AH-1Q**'s (Israel) long name has been changed to **AH-1Q Ṣefa Bet**.
        - The **AH-1S (FMC)**'s (Israel) long name has been changed to **AH-1S Ṣefa Dalet (Fully Modernized Cobra)**.
        - **Sholef V1** renamed to **Šolef V1**.
    - **P-26A-33 / B** folder renamed to **P-26A (1933) / B**.
    - **P-26A-34-BO (M2)** renamed to **P-26C (M2)**. The **P-26A-34**s ingame have the carbureted **R-1340-33** engine with the new fuel system which makes them the **P-26C**, rather than the **P-26A**.
    - **P-26A-34-BO** renamed to **P-26C**.
    - **P-26A-33-BO** renamed to **P-26A (1933)**. The long name has been changed to **P-26A Peashooter (1933)**.
    - **P-26B-35-BO** renamed to **P-26B**.
    - **P-26A-35-BO** renamed to **P-26A (1935)**. The long name has been changed to **P-26A Peashooter (1935)**. This vehicle is not actually ingame yet, it's just a text entry.
    - The name "project" has been removed from the following vessels long names to fit with the new naval date scheme:
        - **Comandante Margottini (MA)**
        - **Etna**
        - **Kronštadt**
        - **Ŝyerbakov**
        - **Izmail**
        - **Amagi**

### Weaponry:

- #### Changes:

    - The following bombs have had their mass tags corrected to 546.5 kg:
        - **AN/M65A1**
        - **AN/M65A1 (M129)**
    - **AIM-120B** renamed to **AIM-120A** (Gaijin changed the model to the **AIM-120A**). The modifications have been adjusted accordingly.
    - **M839** renamed to **M-845** (Gaijin fixed the gun's stats so it is the **M-845** now).

## 1.09.02 - 11-09-2024

### Vehicles:

- #### Additions:

    - Update "Dance of Dragons" additions (forgot to add these in 1.09.00 and 1.09.01):
        - **IJN Amagi**
        - **Puma/Puma VJTF** folder

- #### Changes:

    - Cleaned up the quotation marks in `WTHLM_units.csv` following the reformating of the files.
    - Update "Dance of Dragons" changes (forgot to change these in 1.09.00 and 1.09.01):
        - **IJN Amagi** renamed to **Amagi**. The long name has been changed to **Amagi-class (B-64), Amagi, project**.
        - **Puma/Puma VJTF** folder renamed to **SPz Puma S0 / 1**.
    - The **SU-76D**'s long name has been changed to **GAZ-74 | SU-76D**.
    - **PBM-5A "Mariner"** renamed to **PBM-5A**. The long name has been changed to **PBM-5A Mariner**. I thought I had done this in a previous version, but apparently I forgot to.
    - The **M60A2**'s long name has been changed to **Tank, Combat, Full Tracked: 152mm Gun-Launcher, M60A2**.
    - The **PT-556**'s mid distance name has been changed to **PT-556**.
    - The manufacturer **Landsverk** has been renamed to **Aktiebolaget Landsverk**.

### Weaponry:

- #### Additions:

    - The following bombs have recieved their mass and type tags:
        - **GBU-31(V)1/B**

- #### Changes:

    - Cleaned up the quotation marks in `WTHLM_units_weaponry.csv` following the reformating of the files.
    - **GBU-31 JDAM** (USAF variant) renamed to **GBU-31(V)1/B**. The long name has been changed to **Bomb, Guided, GBU-31(V)1/B JDAM**.
    - **GBU-31 JDAM** (USN variant) renamed to **GBU-31(V)2/B**. The long name has been changed to **Bomb, Guided, GBU-31(V)2/B JDAM**.

### Modifications:

- #### Changes:

    - Cleaned up the quotation marks in `WTHLM_units_modifications.csv` following the reformating of the files.
    - **Mk83/GBU-31** modification renamed to **Mk 83 Mod 0 / GBU-31(V)1/B**.
    - **Mk84/GBU-31** modification renamed to **Mk 84 Mod 0 / GBU-31(V)1/B**.
    - **Mk82/GBU-38** modification renamed to **Mk 82 Mod 0 / GBU-38**.

### Loading screens:

- #### Additions:

    - Update "Dance of Dragons" additions (forgot to add these in 1.09.00 and 1.09.01):
        - **Izmail**
        - **CTWV RCV**
        - **Dance of dragons** (this one doesn't actually seem to be ingame for some reason, it's the **J10A** loading screen)
        
- #### Changes:

    - Update "Dance of Dragons" changes (forgot to change these in 1.09.00 and 1.09.01):
        - **CTWV RCV** renamed to **RCV and SPz Puma S1**
        - **Dance of dragons** renamed to **Dance of Dragons**.

## 1.09.01 - 10-09-2024

### Weaponry:

- Fixed the issue with missing quotes making the mod's weapon text weird and broken.

- #### Additions:

    - Update "Dance of Dragons" additions (forgot to add these in 1.09.00):
        - **GBU-31**

### Modifications:

- #### Additions:

    - Update "Dance of Dragons" additions (forgot to add these in 1.09.00):
        - **Mk83/GBU-31**

- #### Changes:

    - Update "Dance of Dragons" changes (forgot to change these in 1.09.00):
        - **Mk82/LS-6** renamed to **Mk83/LS-6**.

## 1.09.00 - 10-09-2024

### General:

- #### Changes:

    - The mod's format has changed. Each file now only has the English entry, making the mod's files much more readable and reducing its file size. This was also done because it is an English mod. The exception to this is `userlang.csv` because that file is meant for all of your custom edits and so all the language headers have been kept in it, as well as the missing Vietnamese header being added to it (this was, in fact, a last minute decision I made the night before this update's release).
    - A full review of the game's texts has been conducted. All game texts have been moved over to use gender-neutral language. This means that, unless a specific historical figure is being referenced, all gendered language will be changed to use the they/them/their/theirs/themself pronoun set. Other pieces of text that do not contain gendered pronouns but could reasonably be interpreted as gendered language will be reworked to be gender-neutral. If you have a problem with gender-neutral/inclusive language, please delete this mod from your computer and kindly piss off because you are not welcome here.

### Vehicles:

- #### Additions:
    - Update "Dance of Dragons" vehicle additions:
        - **A-10C**
        - **F-111F**
        - **AV-8B (NA)**
        - **T1E1 (90)**
        - **USS Tennessee**
        - **FFA P-16** (Germany / Switzerland)
        - **Puma VJTF**
        - **SMS Derfflinger**
        - **Su-24M**
        - **ZSU-23-4M2**
        - **Izmail**
        - **F-111C** (UK / Australia)
        - **Stormer AD**
        - **HMAS Fremantle** (UK / Australia)
        - **HMS Barham**
        - **CTWV RCV**
        - **PT-802**
        - **JF-17** (China / Pakistan)
        - **J-10A**
        - **Antelope** (China / Taiwan)
        - **Al-Khalid 1** (China / Pakistan)
        - **Tornado IDS** (Italy)
        - **MAS 441**
        - **Sea Fury FB 51** (France / Netherlands)
        - **Sea Hawk Mk.50** (France / Netherlands)
        - **CV 9035NL** (France / Netherlands)
        - **Mogador**
        - **VLT-1**
        - **MTB-96**
        - **L9059**
        - **VTB-8**
        - **VTB-9**
        - **VTB-19**
        - **VTB-11**
        - **VTB-13**
        - **VTB-14**
        - **Arras**
        - **La Combattante**
        - **La Surprise**
        - **KV-1 m1942** (Sweden / Finland)
        - **F-16C Barak II**
        - **Tiran 6**
    - **Flug- und Fahrzeugwerke Altenrhein** added as the manufacturer for the **P-16 Mk III**.
    - **China North Industries Corporation / Heavy Industries Taxila** added as the manufacturers for the **Al-Khalid 1**.

- #### Changes:

    - Update "Dance of Dragons" changes:
        - **T1E1 (90)** renamed to **T1E1 (T7)**. The long name has been changed to **Tank, Heavy, T1E1 (Gun, 90mm, T7)**.
        - The **ZSU-23-4M2**'s long name has been changed to **2A6M2 | ZSU-23-4M2 Šilka-M2**.
        - **CV 9035NL** renamed to **CV9035NL**.
        - **Su-24M** renamed to **Su-24M2**. The long name has been changed to **izd. T-6M2 | Su-24M2**.
        - **JF-17** renamed to **JF-17A Block 1**. The long name has been changed to **JF-17A Block 1 Garaj**.
        - **J-10A** renamed to **J10A**. The long name has been changed to **J10A "Měng Lóng"**.
        - The **F-111F**'s long name has been changed to **F-111F "Aardvark"**.
        - The **F-111C**'s long name has been changed to **F-111C "Aardvark"**.
        - **FFA P-16** renamed to **P-16 Mk III**. The long name has been changed to **Flug- und Fahrzeugwerke Altenrhein | P-16 Mk III**.
        - **Stormer AD** renamed to **F.V.4333 (AD)**. The long name has been changed to **F.V.4333 | Combat Vehicle, Carrier, Full Tracked, Air Defense**.
        - **RCV (P)** renamed to **RCV**. The long name has been changed to **teisatsu sentō gata**.
        - **F-16C Barak II** Renamed to **F-16C-40L-CF**. The long name has been changed to **F-16C-40L-CF Barak II**.
        - **Tornado IDS** (Italy) renamed to **A-200**.
        - **AV-8B (NA)** renamed to **AV-8B NA**. The long name has been changed to **AV-8B Harrier II Night Attack**.
        - **KV-1 m1942** (even by Gaijin standards that name is *bad*) renamed to **44 Psv KW 1 A**. The long name has been changed to **44-tonnin panssarivaunu KW 1 A | Ps. 271 "Klimi"**.
        - **USS Tennessee** renamed to **USS Tennessee (BB-43)**.
        - **HMS Barham** renamed to **HMS Barham (04)**.
        - **VLT-1** renamed to **VLT 1**. The long name has been changed to **Vedette Lance Torpille 1**.
        - **MTB-96** renamed to **MTB 96**.
        - **L9059** renamed to **L 9059**.
        - **Puma VJTF** renamed to **SPz Puma S1**. The long name has been changed to **Schützenpanzer Puma S1**.
        - **VTB-8** renamed to **VTB 8**. The long name has been changed to **Vedette Torpilleur VTB 8**.
        - **VTB-9** renamed to **VTB 9**. The long name has been changed to **Vedette Torpilleur VTB 9**.
        - **VTB-19** renamed to **VTB 19**. The long name has been changed to **Vedette Torpilleur VTB 19**.
        - **VTB-11** renamed to **VTB 11**. The long name has been changed to **Vedette Torpilleur VTB 11**.
        - **VTB-13** renamed to **VTB 13**. The long name has been changed to **Vedette Torpilleur VTB 13**.
        - **VTB-14** renamed to **VTB 14**. The long name has been changed to **Vedette Torpilleur VTB 14**.
        - **Mogador** renamed to **Mogador (X 61)**.
        - **La Combattante** (the motor gun boat, not the destroyer) renamed to **La Combattante (P 730)**.
        - **Antelope** renamed to **Jiélíng FFX**. The long name has been changed to **Jiélíng fángkōng fēidàn xìtǒng**. There is one thing to note: "xìtong" should actually be spelled as "xìtǒng", but the "ǒ" character literally is not rendered in the game for some reason, it appears as a space, so I have to spell it as "xìtong".
        - The **A-10C**'s long has been name changed to **A-10C Thunderbolt II "Warthog"**.
        - **La Surprise** renamed to **La Surprise (F 08)**. Gaijin called it the **La Surprise (F10)**, but everything I can find indicates that F 10 was the **Croix de Lorraine**, while F 08 was the **La Surprise**.
        - **Arras** renamed to **Arras (AS)**.
        - **Sea Fury FB 51** renamed to **Sea Fury Mk. 51**.
        - **Sea Hawk Mk.50** renamed to **Sea Hawk Mk. 50**.
        - **HMAS Fremantle** renamed to **HMAS Fremantle (FCPB 203)**.
    - **Su-22M3** (Hungary) renamed to **Szu-22M3**.
    - **2S1** (Hungary) renamed to **2SZ1**. The long name has been changed to **2SZ1 "Gvozgyika"**.
    - **ZSU-23-4** (Hungary) renamed to **ZSZU-23-4**. The long name has been changed to **2A6 | ZSZU-23-4 Silka**.
    - **ZSU-57-2** (Hungary) renamed to **ZSZU-57-2**. The long name has been changed to **ZSZU-57-2**.
    - **T-34-85 / 85 (1960)** folder renamed to **T-34-85 / 85 (1960s)**.
    - **Khempdyenov T.B. MK-I (UTK-1)** renamed to **Khyempdyenov T.B. MK-I (UTK-1)**. The mid distance name has been renamed to **Khyempdyenov T.B. MK-I**.
    - **Kharrikeyna F.B. MK-IIb (ŠVAK)** renamed to **Kharrikyejna F.B. MK-IIb (ŠVAK)**.
    - The **A-20G-25-DO**'s (USSR) long name changed to **A-20G-25-DO Khyevok**.
    - The **B-25J-30-NC**'s (USSR) long name changed to **B-25J-30-NC Mitčyell**.
    - The **P-39K-1-BE**'s (USSR) long name changed to **P-39K-1-BE Aèrokobra**.
    - The **P-51C-11-NT**'s (Japan and China) long name has been changed to **P-51C-11-NT Mustang "Evalina"**.
    - The **Ratel ZT3 Mk. 3** has had an accidental space removed from the beginning of its short name.
    - **SPz Puma** renamed to **SPz Puma S0**.
    - **MCV (prototype №3)** renamed to **MCV (prototype No. 3)**. The long name has been changed to **kidō sentō sha (prototype No. 3)**.
    - The **16 MCV**'s long name has been changed to **16 shiki kidō sentō sha**.
    - **16 MCV (15th RDR)** renamed to **16 MCV (15th STR)**. The long name has been changed to **16 shiki kidō sentō sha (15th Sokuō Tenkai Rentai)**.
    - The **87 RCV**'s long name has been changed to **87 shiki teisatsu kanshisha "Burakkuai"**.
    - The **RCV (prototype No. 1)**'s long name has been changed to **teisatsu kanshisha (prototype No. 1)**.
    - The **74 TK (G)**'s long name has been changed to **74 shiki sensha kai G gata "Nana-yon"**.
    - The **74 TK (F)**'s long name has been changed to **74 shiki sensha F gata "Nana-yon"**.
    - The **74 TK (C)**'s long name has been changed to **74 shiki sensha C gata "Nana-yon"**.
    - The **74 TK (E)**'s long name has been changed to **74 shiki sensha E gata "Nana-yon"**.
    - The **61 TK (B)**'s long name has been changed to **61 shiki sensha B gata**.
    - The **M47**'s (Japan) long name has been changed to **M47 sensha**.
    - The **75 HSP**'s long name has been changed to **75 shiki ji hashi 155 mm ryūdanhō**.
    - The **75 MSSR**'s long name has been changed to **75 shiki ji hashi 130 mm tarensō rokettodan hasshaki**.
    - The **99 HSP**'s long name has been changed to **99 shiki ji hashi 155 mm ryūdanhō "Rongunōzu"**.
    - The **89 FV**'s long name has been changed to **89 shiki sōkō sentō sha "Raito Taigā"**.
    - The **87 AW**'s long name has been changed to **87 shiki ji hashi kōsha kikanhō "Sukaishūtā"**.
    - The **60 SP (C)**'s long name has been changed to **60 shiki ji hashi 106 mm mu handōhō C gata "Mametan"**.
    - The **60 APC (ATM-1)**'s long name has been changed to **60 shiki sōkō sha (ATM-1)**
    - **90 TK (B) (Fuji School)** renamed to **90 TK (B) (FKD)**. The long name has been changed to **90 shiki sensha B gata "Kyū-maru" (Fuji Kyōdō Dan, Kikō Kyōdō Rentai, 3rd Sensha Chūtai)**.
    - The **90 TK (B)**'s long name has been changed to **90 shiki sensha B gata "Kyū-maru"**.
    - The **90 TK**'s long name has been changed to **90 shiki sensha "Kyū-maru"**.
    - The **10 TK**'s long name has been changed to **10 shiki sensha "Hitomaru"**.
    - **New TK (prototype No. 3) (2006)** renamed to **shin TK (prototype No. 3) (2006)**. The long name has been changed to **shin sensha (prototype No. 3) (2006)**.
    - **New TK (prototype No. 3) (2009)** renamed to **shin TK (prototype No. 3) (2009)**. The long name has been changed to **shin sensha (prototype No. 3) (2009)**. The folder has been adjusted accordingly.
    - **3½t Truck (Type 81)** renamed to **3½ t torakku (81 shiki)**. The long name has been changed to **3½ t torakku "Ōgata" (81 shiki tankyorichi taikū yūdōdan Tan-SAM ranchā "Shōtoarō")**.
    - **TK No. 106** renamed to **TK-412**. The long name has been changed to **Torpyednyye katyera Tip G-5, syeriâ XI, TK-412**.
    - Abbreviations for Japanese and Chinese ground vehicles have been reworked. The long names have remained the same, but vehicles like the **shisei 12 senchi ji hashihō** have become **shisei 12 senchi JH** in their short names. This does not apply to vehicles like the **87 RCV** because Japan has designated them in the format of **87 RCV** for their abbreviated names. Right now the only vehicle in the Chinese tree to follow this abbreviation format is the new Taiwanese **Antelope** which has been renamed to the **Jiélíng FFX** in this mod, with "FFX" being short for "fángkōng fēidàn xìtǒng". The list of changes are as follows:
        - **shisei 12 senchi ji hashihō** short name changed to **shisei 12 senchi JH**.
        - **naga 12 sanchi ji hashihō** short name changed to **naga 12 sanchi JH**.
        - **tan 12 sanchi ji hashihō** short name changed to **tan 12 sanchi JH**.
    - The **Ho-Ri (prototype)**'s long name has been changed to **5 shiki Ho-Ri (prototype)**.
    - The **Ho-Ri**'s long name has been changed to **5 shiki Ho-Ri**.
    - **A-10A (1979)** long name changed to **A-10A Thunderbolt II "Warthog" (1979)**.
    - **A-10A (1983)** long name changed to **A-10A Thunderbolt II "Warthog" (1983)**.
    - The Chinese **SU-76M** has had its long name changed to **SU-76M obr. 1943 g.**. The space before the "g" was added on the Soviet one but I forgot to do it for the Chinese one.
    - The **60 SPRG / APC (ATM-1)** has been renamed to **60 SP / APC (ATM-1)**
    - **AMX 30 DCA** renamed to **AMX 30 S DCA**
    - The **KS 5**'s long name has been changed to **kleines Schnellboot Typ KS, KS 5**.
    - **Fairmile H LCS(L)257** renamed to **LCS(L)(2) 257**.
    - **F-4F Peace Rhine** renamed to **F-4F-63-MC (Peace Rhine)**. The long name has been changed to **McDonnell Douglas | McDonnell Douglas Model 98NQ | (GY)F-4F | F-4F-63-MC Phantom II (Peace Rhine (stage 2))**.
    - **Valentine-IX** (USSR) renamed to **Valyentajn-IX**.
    - **Matilda-II (F-96)** (USSR) renamed to **Matil'da-III (F-96)**.
    - The **Matilda, Mk. IV (Hedgehog)**'s long name has been changed to **Tank, Infantry, Mk. II, A.12, Matilda, Mk. IV (Projector, Hedgehog, No. 1, Mk. 1)**.
    - The **HMS Marlborough (79)**'s long name has been changed to **Iron Duke-class, HMS Marlborough, 1927 (79)**.
    - **Parižskaâ kommuna** renamed to **Parižskaâ Kommuna**.
    - The **IT-1**'s long name has been changed to **Ob"yekt 150 | IT-1 "Yaguar"**.
    - **F-4S-MC** renamed to **F-4S-33-MC** to fit with US conversion naming schemes for new letter variants where the block number is retained from the variant it was converted from.
    - **Lancaster Mk. VII** renamed to **Lancaster Mk. VII WU**. The long name has been changed to **Lancaster Mk. VII Western Union**.

### Weaponry:

- #### Additions:

    - Update "Dance of Dragons" additions:
        - **PL-5EII**
        - **SD-10(A)**
        - **PL-12** (one text entry was already added for it a while ago but there was a missing text entry)
        - **KAB-1500L**
        - **A.S. 500 lb Mk.IV bomb**
        - **ASELPOD targeting pod**
        - **Pave Tack targeting pod**
        - **Drop tank (600 gal.)**
        - **Drop tank (2000 liters.)**
        - **Drop tank (800 liters.)**
        - **Drop tank (1100 liters.)**
        - **90 mm T7 cannon**
        - **Large caliber countermeasures belt**
        - **Trialen 106**
        - **100-2 bomb**
        - **250-1 bomb**
        - **250-2 bomb**
        - **500-2 bomb**
        - **1500-2 bomb**
        - **3000-2 bomb**
        - **250-1 incendiary bomb**
        - **250-2 incendiary bomb**
        - **Flz Lwf 63**
        - **AAM TC-1L**
        - **GSh-23M**
        - **AGM-65E**
        - **AGM-65E2**
        - **AGM-65F**
        - **GAU-12U** (new text entry, another one already existed)
        - **FIM-92 Stinger** (the launcher for the **Stormer AD**)
        - **OE 105-60**
        - **G7 torpedo**
        - **Darne M1922**
        - **14-inch/52 pattern 1913 cannon**
        - **14-inch AP patt.1911**
        - **14-inch HE patt.1913**
        - **63 mm/38  pattern 1916 cannon**
        - **63 mm HE-TF**
        - **381 mm Mk.Ia APC**
        - **1926V torpedo**
        - **87,6 mm Ordnance QF 25pdr gun**
        - **87,6 mm Mk.ID HE**
        - **87,6 mm Shot It APC**
        - **XM884**
        - **Mk.52**
        - **BRM1**
        - **Hotchkiss pattern 1914**
        - **75 mm/35 mod. 1897**
        - **138.6 mm/50 model 1934**
        - **138,6 mm OEA Mle 1932 HE**
        - **SS.11 missile launcher**
        - **LS-6 250**
        - **LS-6 500**
        - **SNEB type 23** (another one, there already was one ingame)
        - **Breda mod.37**
    - The following missiles have recieved their type tags:
        - **PL5EII**
        - **SD-10A**
        - **PL12** (for the missing text entry)
        - **Flz.Lwf. LL 63**
        - **Flz.Lwf. LB 82**
        - **TC-1L**
        - **AGM-65E**
        - **AGM-65E-2**
        - **AGM-65F**
        - **AGM-65L**
        - **SAM-1C**
    - The following bombs have recieved their weight and type tags added:
        - **KAB-1500L**
        - **LS6** (the 250 kg and 500 kg ones)
    - The following guns have had their caliber and type tags added:
        - **T7**
        - **GŠ-23M**
    - The following launchers have recieved their type tags:
        - **Launcher, Standard Vehicle Mounted** (the new one for the **Stormer AD**)
        - **81 shiki tankyorichi taikū yūdōdan Tan-SAM ranchā "Shōtoarō"**
    - Added missing short name text for the **SAM-1C**
    - The **Projector, Hedgehog, No. 1, Mk. 1** has recieved its caliber and type tags.

- #### Changes:

    - Type tag added to the **Mk 82 Mod 1 (BSU-49/B). It was missing before by accident.
    - Update "Dance of Dragons" changes:
        - **PL-5EII air-to-air missiles** renamed to **PL5EII**.
        - **SD-10(A) air-to-air missiles** renamed to **SD10A**.
        - **Drop tank (600 gal.)** renamed to **Drop tank (600 gal)**. I could not find an actual name for it, this is just a consistency change to match the rest of the mod.
        - **Drop tank (2000 liters.)** renamed to **Drop tank (2000 L)**. I could not find an actual name for it, this is just a consistency change to match the rest of the mod.
        - **Drop tank (800 liters.)** renamed to **Drop tank (800 L)**. I could not find an actual name for it, this is just a consistency change to match the rest of the mod.
        - **Drop tank (1100 liters.)** renamed to **Drop tank (1100 L)**. I could not find an actual name for it, this is just a consistency change to match the rest of the mod.
        - **90 mm T7 cannon** renamed to **Gun, 90mm, T7**.
        - **Large caliber countermeasures belt** renamed to **50 mm countermeasures**. I have to do a full review of CMs later because split CMs made everything weird.
        - **Flz Lwf 63 air-to-air missiles** renamed to **Flz.Lwf. LL 63**.
        - **Flz.Lwf. LB 82 air-to-air missiles** renamed to **Flz.Lwf. LB 82**.
        - **AAM TC-1L** renamed to **TC-1L Tián Jiàn I**.
        - **23 mm GSh-6-23M cannon** renamed to **9-A-768 | GŠ-6-23M**
        - **AGM-65E air-to-ground missiles** renamed to **Guided Missile, Air to Surface, AGM-65E**.
        - **AGM-65E-2 air-to-ground missiles** renamed to **Guided Missile, Air to Surface, AGM-65E-2**.
        - **AGM-65F air-to-ground missiles** renamed to **Guided Missile, Air to Surface, AGM-65F**.
        - **AGM-65L air-to-ground missiles** renamed to **Guided Missile, Air to Surface, AGM-65L**.
        - **25 mm GAU-12U cannon** renamed to **Cannon, 25mm, GAU-12/U Equalizer** (for the next text entry).
        - **FIM-92 Stinger** renamed to **Launcher, Standard Vehicle Mounted**. This is not the actual missile, this is the launcher for the **Stormer AD**.
        - **LS-6 250** renamed to **LS6**.
        - **LS-6 500** renamed to **LS6** (this and the 250 kg one have different mass tags).
    - **7.7 mm Type 92 machinegun** renamed to **7.7 mm Type 92 machine gun**. This is not an actual rename, it is just a spelling correction.
    - **7.7 mm Type 89 machinegun** renamed to **7.7 mm Type 89 machine gun**. This is not an actual rename, it is just a spelling correction.
    - **Type 81 Tan-SAM Launcher** renamed to **81 shiki tankyorichi taikū yūdōdan Tan-SAM ranchā "Shōtoarō"**.
    - **BMB-GPS** type tag renamed to **BMB-GNSS**.
    - The **76 mm** caliber tag has been changed to **76.2 mm**. Pretty much all of these guns are 76.2 mm in caliber because that is 3 inches converted to metric. If any of them are not 76.2 mm, please inform me.
    - **Hedgehog** renamed to **Projector, Hedgehog, No. 1, Mk. 1**.
    - **DKY-1** renamed to **DKY1**. This is not a full rename, just a consistency change.

### Modifications:

- #### Additions:

    - Update "Dance of Dragons" additions:
        - **AN-M66**
        - **KAB-1500L**
        - **GBU-38 JDAM**
        - **ASELPOD**
        - **Pave Tack**
        - **LAU-51**
        - **Matra Type 1000**
        - **Gun pod SPPU-6**
        - **Type 100-2**
        - **FAB-1500**
        - **PL-5EII**
        - **SD-10**
        - **AGM-65E**
        - **AGM-65F**
        - **Flz Lwf 63**
        - **RVV-AE** (the **J11A (MLU)**'s modification that they finally added to it)
        - **87,6 mm APC**
        - **381 mm Mk.Ia APC**
        - **Fire Snake 90A**
        - **Su-24M2**
        - **Mk82/GBU-38**
        - **Mk82/LS-6 250**
        - **Mk84/GBU-31**

- #### Changes:

    - Update "Dance of Dragons" changes:
        - **AN-M66** renamed to **AN/M66**.
        - **GBU-38 JDAM** renamed to **GBU-38**.
        - **PL-5EII** renamed to **PL5EII**.
        - **SD-10** renamed to **SD-10A**.
        - **Flz Lwf 63** renamed to **Flz.Lwf. LL 63**.
        - **RVV-AE** (the new one for the **J11A (MLU)**) renamed to **RVV-AYe**.
    - **AN-M34** renamed to **AN/M34**.
    - **Exhaust smomescreen** renamed to **Exhaust smokescreen**. "Smomescreen" was a typo.

### Engines:

- #### Additions:

    - Update "Dance of Dragons" additions:
        - **Mitsubishi 10ZF 22WT**
        - **8VA 34WTK**
        - **Sapphire ASSa.7**
        - **RD-93**
        - **TF30-P-103**
        - **TF30-P-100**
        - **F402-RR-406**
        - **M-100A**
        - **AL-31FN**
    - **Mitsubishi Automotive Industry Company** added as the manufacturer for the following engines (annoyingly, I did have to do it in the same weird way as with the **AVDS-1790-5A**, but the result is the same):
        - **10ZF 22WT**
        - **8VA 34WTK**

- #### Changes:

    - Update "Dance of Dragons" changes:

        - **Mitsubishi 10ZF 22WT** renamed to **10ZF 22WT**.

### Maps:

- #### Changes:

    - *Three Gorges** renamed back to the original name of **Mysterious Valley**. I have decided against changing map names (e.g. in one dev built of 1.09.00, **Eastern Europe** was renamed to **Ukrainian Town** because it is in Ukraine) beyond redoing their formatting. You can always change this if you want in the `WTHLM_userlang.csv` file.

### Sensors:

A new sensors file has been added. This file contains game sensors and radars. Radar names will be reworked over time. Not all radar names will be reworked in this update (the Soviet weapon rework drained me too much for another rework). More of the names would've been updated in this patch because originally this was meant to be 1.08.70 and was supposed to come out before Dance of Dragons, but I felt burnt out and didn't work much on it, and then Dance of Dragons happened and I got preoccupied with that.

- #### Additions:

    - Update "Dance of Dragons" additions:
        - **1RL33**
        - **AN/APG-63**
        - **AN/APG-63 PSP**
        - **L082**
        - **SC-2**
    - The following radars have recieved their type tags:
        - **Mk 3 Mod 2**
        - **Mk 8 Mod 3**
        - **Mk 12**
        - **Mk 19 Mod 59**
        - **Mk 25**
        - **AN/SPS-4**
        - **AN/SPS-6**
        - **AN/SPS-8A**
        - **AN/SPS-10**
        - **AN/SPS-12**
        - **FC**
        - **AN/APG-63**
        - **AN/APG-63 (Programmable Signal Processor)**
        - **AN/APG-66**
        - **AN/APG-66(V)1**
        - **AN/APG-66(V)3**

- #### Changes:

    - Update "Dance of Dragons" changes:
        - **1RL33** (the new one added in Dance of Dragons, not the other **1RL33**) renamed to **1RL33RT**.
        - **AN/APG-63 PSP** renamed to **AN/APG-63 (Programmable Signal Processor)**.
        - **L082** renamed to **L-082**.
    - **Mk.3** renamed to **Fire Control Radar, Mk 3 Mod 2**.
    - **Mk.8** renamed to **Fire Control Radar, Mk 8 Mod 3**.
    - **Mk.12** renamed to **Fire Control Radar, Mk 12 Mod 1**.
    - **Mk.19** renamed to **Mk 19 Mod 59**. I have absolutely no clue what the **Mk 19** is used on ingame and I cannot find its full name. If you know, please tell me.
    - **Mk.25** renamed to **Fire Control Radar, Mk 25 Mod 2**.
    - **AN-SPS-4** renamed to **Surface Search Radar, AN/SPS-4**.
    - **AN-SPS-6** renamed to **Air Search Radar, AN/SPS-6**.
    - **AN-SPS-8A** renamed to **Air Search Radar, AN/SPS-8A**.
    - **AN-SPS-10** renamed to **Surface Search Radar, AN/SPS-10**.
    - **AN-SPS-12** renamed to **Air Search Radar, AN/SPS-12**.

### Materials:

- #### Additions:

    - Update "Dance of Dragons" material additions:
        - **RoofPRO composite armor**
        - **SidePRO composite armor**
    - Type tags have been added for the following armors:
        - **RoofPRO-P**
        - **SidePRO-KE/IED**

- #### Changes:

    - Update "Dance of Dragons" changes:
        - **RoofPRO composite armor** renamed to **RoofPRO-P**.
        - **sidePRO composite armor** renamed to **SidePRO-KE/IED**.
    - The **M19 Abrams Reactive Armor Tile**'s type tag has been corrected to **ERA**. Previously it was mistakenly written as **CMERAP**.

## 1.08.69 - 25-08-2024

### General:

- #### Changes:

    - The streak called "The last man standing!" has been renamed to "The Last One Standing!" in order to use gender-neutral language. A full review of the game's texts to bring them all over to gender-neutral language is planned for a later date (Russian stuff has been driving me far too insane for me to go on another large rework project).

### Vehicles:

- #### Additions:

    - **Stalingradskij Traktornyj Zavod im. F.È. Dzyeržinskogo** added as the manufacturer for the following vehicles:
        - **T-34 (Èkranirovannyj) (STZ)**
        - **T-34 (1941) (ZiS-4)**
    - **Zavod №112** added as the manufacturer for the **T-34 (Èkranirovannyj) (№112)**.
    - **Khar'kovskij Parovozostroityel'nyj Zavod, Zavod №183** added as the manufacturer for the following vehicles:
        - **T-34 (Jul, 1941) (1-â Gv.T.Br.)**
        - **T-34 (Dec, 1940)**
        - **T-34 (pilot)**
    - **Ural'skij Tankovyj Zavod, Zavod №183** added as the manufacturer for the following vehicles:
        - **T-34 (Sep, 1942) (ZiS-4M)**
        - **T-34 (May, 1941)**
        - **T-34 (Sep, 1942)**
        - **T-34-100 (LB-1)**
        - **T-34-85 (Mar, 1944)**
    - **Omskij Zavod im. Lyenina, Zavod №174** added as the manufacturer for the **T-34-85 (Èkranirovannyj) (36-â T.Br.)**.

- #### Changes:

    - Russian rework:
        - **Neustrashimy** renamed to **Nyeustrašimyj**.
        - **Stroyny** renamed to **Strojnyj**.
        - **Kharrikeyna F.B. MK-IIb (ShVAK)** renamed to **Kharrikeyna F.B. MK-IIb (ŠVAK)**.
        - **TKA No. 12/5 (ShVAK-20)** renamed to **TKA No. 12/5 (ŠVAK-20)**.
        - **GAZ-AAA (DShK)** renamed to **GAZ-AAA (DŠKT)**.
        - **T-60** renamed to **T-60 (1942)**. The long name has remaine the same. This is because we have the later production **T-60** with increased armor from 1942.
        - **T-34 (1942) / E STZ** folder renamed to **T-34 (Sep 1942) / (Èkranirovannyj)**.
        - **T-34 (1940) / (1941)** folder renamed to **T-34 (Dec 1940) / (May 1941)**.
        - **KV-1 (1940) / 2 (1939)** folder renamed to **KV-1 (Feb 1940) / 2 (Jan 1940)**
        - **KV-1 (1941) / 85** folder renamed to **KV-1 (Jul 1941) / 85**.
        - **SU-152 / 85 / ISU-152** folder renamed to **SU-152 (Mar 1943) / 85 / ISU-152**.
        - **2S1 / 3** folder renamed to **2S1 / 3M**.
        - **ZiS-12 / 43** folder renamed to **ZiS-12 (94-KM) / ZSU-37**
        - **ZSU-37-2** long name changed from **ZSU-37-2 Yenisei** to **ZSU-37-2 "Yenisyej"**.
        - **ASU-57** renamed to **ASU-57 (1954)** to distinguish it from the earlier model using the **Č-51** cannon. The long name has been changed to **Ob"yekt 572 | ASU-57 obr. 1954 g.**.
        - **2S38** long name changed from **2S38 "Derivatsiya-PVO** to **2S38 "Dyerivacziâ-PVO"**.
        - All the T-34s, KV-1s, and KV-2s have been reworked. Beyond making their long names more accurate, their dating system has been standardized. Their long names have the standard obr. dates, but they also have, in parentheses, the month and year they were made. This is because T-34, KV-1, and KV-2 variants saw several minor modifications within a single year and those need to be differentiated. In the short names, that month and date is included in paretheses instead of the obr. date. For variants such as the T-34s with the 57 mm ZiS-4 cannon, the long name includes the month and date of the base vehicle that is being modifided, followed by the modification, and then followed by the month and year of the modification. This is to make it clear what variant is being modified and when this modification happened. The short names include the date of the base variant because that is more useful to see in a short name. This is not a standardized system across the entire mod. It was needed specifically for the T-34s, KV-1s, and KV-2s. The list of changes is as follows (this drove me so insane that I never want to see the characters "T", "-", "3", and "4" in that order ever again) (all folders have been adjusted accordingly):
            - **T-34 (Sep 1942) (ZiS-4)** renamed to **T-34 (Sep, 1942) (ZiS-4M)**. The long name has been changed to **Ural'skij Tankovyj Zavod, Zavod №183 | Ob"yekt 34 | T-34 obr. 1942 g. (September, 1942) (ZiS-4M) (July, 1943)**.
            - **T-34 (May 1941) (ZiS-4)** renamed to **T-34 (May, 1941) (ZiS-4)**. The long name has been changed to **Stalingradskij Traktornyj Zavod im. F.È. Dzyeržinskogo | Ob"yekt 34 | T-34 obr. 1941 g. (May, 1941) (ZiS-4)**. I cannot find date of ZiS-4 modification. It is in late 1941, but I cannot find the date.
            - **T-34 (Èkranirovannyj) (Feb 1942)** renamed to **T-34 (Èkranirovannyj) (STZ)**. The long name has been changed to **Stalingradskij Traktornyj Zavod im. F.È. Dzyeržinskogo | Ob"yekt 34 | T-34 obr. 1941 g. (Èkranirovannyj) (February, 1942)**. This "Èkranirovannyj" model is from February of 1942, but it is a modification of a 1941 model T-34 manufactured by STZ.
            - **T-34 (Èkranirovannyj) (Feb 1943)** renamed to **T-34 (Èkranirovannyj) (№112)**. The long name has been changed to **Zavod №112 | Ob"yekt 34 | T-34 obr. 1941 g. (Èkranirovannyj) (February, 1943)**. This "Èkranirovannyj" model is from February of 1943, but it is a modification of a 1941 model T-34 manufactured by Zavod №112.
            - **T-34 (Jul 1941) (1-â Gv.T.Br.)** renamed to **T-34 (Jul, 1941) (1-â Gv.T.Br.)**. The long name has been changed to **Khar'kovskij Parovozostroityel'nyj Zavod, Zavod №183 | Ob"yekt 34 | T-34 obr. 1941 g. (July, 1941) (1-â Gvardyejskaâ Tankovaâ Brigada)**.
            - **T-34 (May 1941)** renamed to **T-34 (May, 1941)**. The long name has been changed to **Ural'skij Tankovyj Zavod, Zavod №183 | Ob"yekt 34 | T-34 obr. 1941 g. (May, 1941)**.
            - **T-34 (Sep 1942)** renamed to **T-34 (Sep, 1942)**. The long name has been changed to **Ural'skij Tankovyj Zavod, Zavod №183 | Ob"yekt 34 | T-34 obr. 1942 g. (September, 1942)**.
            - **T-34 (Dec 1940)** renamed to **T-34 (Dec, 1940)**. The long name has been changed to **Khar'kovskij Parovozostroityel'nyj Zavod, Zavod №183 | Ob"yekt 34 | T-34 obr. 1940 g. (December, 1940)**.
            - The **T-34 (pilot)**'s long name has been changed to **Khar'kovskij Parovozostroityel'nyj Zavod, Zavod №183 | Ob"yekt 34 | T-34 (pilot model) (March, 1940)**.
            - The **T-34-100 (LB-1)**'s long name has been changed to **Ural'skij Tankovyj Zavod, Zavod №183 | Ob"yekt 35 | T-34-100 (LB-1)**.
            - **T-34-85 (Mar 1944)** renamed to **T-34-85 (Mar, 1944)**. The long name has been changed to **Ural'skij Tankovyj Zavod, Zavod №183 | Ob"yekt 35 | T-34-85 obr. 1944 g. (March, 1944)**.
            - The **T-34-85 (Èkranirovannyj) (36-â T.Br.)**'s long name has been changed to **Omskij Zavod im. Lyenina, Zavod №174 | Ob"yekt 35 | T-34-85 obr. 1944 g. (Èkranirovannyj) (September, 1944) (36-â Tankovaâ Brigada)**.
            - **T-34-85 (Sep 1944)** renamed to **T-34-85 (Sep, 1944)**. The long name has been changed to **Ural'skij Tankovyj Zavod, Zavod №183 | Ob"yekt 35 | T-34-85 obr. 1944 g. (September, 1944)**.
            - **KV-1 (Feb 1940)** renamed to **KV-1 (Feb, 1940)**. The long name has been changed to **KV-1 obr. 1940 g. (February, 1940)**.
            - **KV-1 (Jul 1941)** renamed to **KV-1 (Jul, 1941)**. The long name has been changed to **KV-1 obr. 1941 g. (July, 1941)**.
            - **KV-2 (Jan 1940)** renamed to **KV-2 (Jan, 1940)**. The long name has been changed to **KV-2 obr. 1940 g. (January, 1940)**.
            - **KV-2 (Late 1940)** renamed to **KV-2 (late 1940)**. The long name has been changed to **KV-2 obr. 1940 g. (late 1940)**.
            - The **KV-1 (Èkranirovannyj)**'s long name has been changed to **KV-1 obr. 1941 g. (Èkranirovannyj)**.
            - The **KV-2 (ZiS-6)**'s long name has been changed to **KV-2 obr. 1941 g. (ZiS-6) (May, 1941)**.
        - **SU-152 (Mar 1943)** renamed to **SU-152 (Mar, 1943)**. The long name has been changed to **Ob"yekt 236 | SU-152 (March, 1943)**.
        - **2S1** long name changed to **2S1 "Gvozdika"**.
        - **2S3M** long name changed to **2S3M "Akacziâ-M"**.
        - **KV-220 (Jan 1940)** renamed to **KV-220**.
        - The **ISU-152**'s (USSR and China) long name has been changed to **Ob"yekt 241 | 52-GPS-545 | ISU-152 obr. 1945 g.**. Apparently the **ISU-152** has a GAU index.
        - The **T-90M**'s long name has been changed to **Ob"yekt 188M | T-90M obr. 2017 g. "Proryv-3"**.
        - The **IS-7**'s long name has been changed to **Ob"yekt 260 sb.2 | IS-7 obr. 1948 g.**.
    - **F-14A-GR** (Iran) renamed to **F14**. This is based off 3 different posters that call it the **F14**, at least 2 of which are from different events, and the *supposedly* official IRIAF website which calls it the **F14** in the title of articles, but the **F-14** in the text of the articles. If y'all have better sources, please send them.
    - **Ki 44-II Hei** renamed to **Ki 44-II hei**. This had been done in the short name but I forgot to do it in the long name.
    - **F-15C-39-MC** (USA and Israel) renamed to **F-15C-40-MC**.

### Weaponry:

- #### Additions:

- The following weapons have recieved their caliber and type tags:
    - **VÂ-23**
    - **GŠ-23L**
    - **GŠ-2-30K**
    - **GŠ-2-30**
    - **GŠ-6-30**
    - **GŠ-301**
    - **ŠKAS**
    - **ŠVAK-20**
    - **DŠKT**
    - **TNŠ**
    - **2A7 | AÂ-23**
    - **2A14 | AÂ-23**
    - **Č-51M**
    - **ZiS-S-53**
    - **D-70**
    - **D-5T**
    - **D-56TS**
    - **D-56T**
    - **KT-28**
    - **F-32**
    - **F-34**
    - **L-10**
    - **L-11**
    - **ZiS-3**
    - **ZiS-5**
    - **F-96**
    - **F-30**
    - **DK**
    - **KPVT**
    - **SGMT**
    - **DT**
    - **Pulyemët Maksima obr. 1910/30 gg.**
    - **20-K**
    - **Š-37**
    - **ZiS-2**
    - **BM-57**
    - **UB**
    - **UBK**
    - **UBT**
    - **UBS**
    - **S-34**
    - **D-10S**
    - **D-10T**
    - **LB-1**
    - **NS-23**
    - **NS-23K**
    - **NS-37**
    - **NS-45**
    - **NR-23**
    - **N-37D**
    - **N-37**
    - **B-20**
    - **B-20S**
    - **B-20M**
    - **B-20E**
    - **NR-30**
    - **M-62T2S**
    - **A-19S**
    - **D-25S**
    - **D-25T**
    - **D-25TS**
    - **D-30T**
    - **D-22**
    - **D-49**
    - **B-13**
    - **M-10T**
    - **ML-20S**
    - **D-10T2S**
    - **D-50**
    - **2A31**
    - **PKT**
    - **PKTM**
    - **PKMB**
    - **D-81**
    - **D-81K**
    - **2A46M-5**
    - **2A46M**
    - **2A46M-5-01**
    - **D-81-3**
    - **2A46M-4**
    - **2A46MS**
    - **U-5TS**
    - **2A48-1**
    - **500PA**
    - **2A75**
    - **2A75-1**
    - **2A70**
    - **2A72**
    - **2A38M**
    - **2A46M**
    - **D-126**
    - **2A28**
    - **NSVT**
    - **Kord-T**
    - **Kord-MT**
    - **3-K**
    - **ZiK-37**
    - **ZiK-25**
    - **obr. 1902/30 gg.**
    - **M-64**
    - **M-69**
    - **M-65**
    - **S-70**
    - **A-12.7**
    - **ÂkB-12.7**
    - **GŠG-7.62**

- #### Changes:

    - **R-3R** type tag changed to **AAM-SARH**. Previously, it was erroneously listed as **AAM-IR**.
    - Russian weapon rework (all modifications have been adjusted accordingly):
        - Note: I am sure there are GAU and GRAU index numbers I am missing here. Please report them if you have them.
        - **23 mm VÂ-23 cannon** renamed to **VÂ-23**.
        - **23 mm GSh-23L cannon** renamed to **9-A-472-01 | GŠ-23L**
        - **23 mm GSh-30-2K cannon** renamed to **9-A-623K | GŠ-2-30K**.
        - **23 mm GSh-30-2 cannon** renamed to **9-A-623 | GŠ-2-30**.
        - **30 mm GSh-6-30 cannon** renamed to **9-A-621 | GŠ-6-30A**.
        - **30 mm GSh-30-1 cannon** renamed to **9-A-4071K | GŠ-301**.
        - **7.62 mm ShKAS machine gun** renamed to **56-P-426 | ŠKAS**.
        - **7.62 mm ShKAS machine gun** (the rear turret one) renamed to **56-P-426T | ŠKAS**.
        - **20 mm ShVAK cannon** renamed to **56-P-113 | ŠVAK-20**.
        - **20 mm ShVAK cannon** (the turret one) renamed to **56-P-113T | ŠVAK-20**.
        - **12.7 mm DShK machine gun** renamed to **56-P-542T | DŠKT**.
        - **R-73E** renamed to **R-73È**.
        - **R-27ET** renamed to **R-27ÈT**.
        - **R-27ET1** renamed to **R-27ÈT1**.
        - **R-27ER** renamed to **R-27ÈR**.
        - **R-27ER1** renamed to **R-27ÈR1**.
        - **20 mm TNSh cannon** renamed to **TNŠ**.
        - **23 mm AZP-23 cannon** renamed to **2A7 | AÂ-23**.
        - **23 mm ZU-23 cannon** renamed to **2A14 | AÂ-23**
        - **57 mm Ch-51M cannon**  renamed to **52-PS-273M | Č-51M**.
        - **85 mm ZIS-S-53 cannon** renamed to **52-PT-365 | ZiS-S-53 obr. 1944 g.**.
        - **85 mm/54.6 ZIS-C-53 cannon** renamed to **52-PT-365 | ZiS-S-53 obr. 1944 g.**.
        - **85 mm D-70 cannon** renamed to **52-PS-372 | 2A15 | D-70**.
        - **85 mm D-5T cannon** renamed to **52-PT-365A | D-5T**.
        - **85 mm D-5S cannon** renamed to **52-PS-365 | D-5S obr. 1943 g.**.
        - **57 mm S-68 cannon** renamed to **52-PS-282 | S-68**.
        - **76 mm D-56TS cannon** renamed to **52-PT-347S | 2A16 | D-56TS**.
        - **76 mm D-56T cannon** renamed to **52-PT-347 | D-56T**.
        - **76 mm KT-28 cannon** renamed to **52-PT-353 | KT-28 obr. 1927/32 gg.**.
        - **76 mm F-32 cannon** renamed to **52-PT-354A1 | F-32 obr. 1939 g.**.
        - **76 mm F-34 cannon** renamed to **52-PT-354B | F-34 obr. 1940 g.**.
        - **76 mm L-10 cannon** renamed to **52-PT-354 | L-10 obr. 1938 g.**.
        - **76 mm L-11 cannon** renamed to **52-PT-354A | L-11 obr. 1938/39 gg.**.
        - **76 mm ZIS-3 cannon** renamed to **52-P-354U | ZiS-3 obr. 1942 g.**
        - **76 mm ZIS-5 cannon** renamed to **52-PT-354V | ZiS-5 obr. 1941 g.**.
        - **76 mm F-96 cannon** renamed to **F-96**. I cannot find its GAU index. If you know, please submit a report about it.
        - **85 mm F-30 cannon** renamed to **F-30**. I cannot find its GAU index. If you know, please submit a report about it.
        - **12.7 mm DK machine gun** renamed to **56-P-541 | DK obr. 1930 g.**.
        - **DŠKT** renamed to **DŠKT obr. 1938 g.**.
        - **14.5 mm KPVT machine gun** renamed to **56-P-562T | KPVT**.
        - **7.62 mm SGMT machine gun** renamed to **56-P-428MT | SGMT**.
        - **7.62 mm DT machine gun** renamed to **56-P-322 | DT**.
        - **7.62 mm Maxim`s machine gun** renamed to **56-P-421 | Pulyemët Maksima obr. 1910/30 gg.**.
        - **45 mm 20-K cannon** renamed to **52-PT-243A | 20-K obr. 1932/38 gg.**.
        - **37 mm Sh-37 cannon** renamed to **Š-37**. I cannot find its GAU index. If you know, please submit a report about it.
        - **37 mm SH-37 cannon** renamed to **Š-37**. I cannot find its GAU index. If you know, please submit a report about it.
        - **57 mm ZIS-2 cannon** renamed to **52-P-271 | F-31 | ZiS-2 obr. 1941 g.**.
        - **57 mm AU-220 cannon** renamed to **BM-57**. The **AU-220** is the turret, not the gun.
        - **57 mm 2A90 cannon** renamed to **2A90**.
        - **2A73** renamed to **2A73 | LP-83 "Zarajsk"**.
        - **57 mm ZIS-4 cannon** renamed to **52-PT-271 | ZiS-4**.
        - **57 mm ZIS-4M cannon** renamed to **52-PT-271 | ZiS-4M**.
        - **ZiS-6** renamed to **F-42 | ZiS-6**.
        - **12.7 mm Berezin UB machine gun** renamed to **UB**
        - **12.7 mm Berezin UBK machine gun** renamed to **UBK**
        - **12.7 mm Berezin UBK machine gun** (the turret one) renamed to **UBT**
        - **12.7 mm Berezin UB machine gun** (the turret one) renamed to **UBT**
        - **12.7 mm Berezin UB machine gun** (the one that's called UBS in the files but UB in its text entry for some reason) renamed to **UBS**
        - **100 mm S-34 cannon** renamed to **S-34**.
        - **100 mm D-10S cannon** renamed to **52-PS-412 | D-10S**.
        - **100 mm D-10T cannon** renamed to **52-PT-412 | D-10T**.
        - **100 mm LB-1 cannon** renamed to **LB-1**.
        - **23 mm NS-23 cannon** renamed to **NS-23**
        - **23 mm NS-23K cannon** renamed to **NS-23K**
        - **37 mm NS-37 cannon** renamed to **11P-37 | NS-37**.
        - **45 mm NS-45 cannon** renamed to **111-P-45 | NS-45**.
        - **23 mm NR-23 cannon** renamed to **NR-23**.
        - **37 mm N-37D cannon** renamed to **N-37D**.
        - **37 mm N-37 cannon** renamed to **N-37**.
        - **20 mm B-20 cannon** renamed to **B-20**.
        - **20 mm B-20S cannon** renamed to **B-20S**.
        - **20 mm B-20M cannon** renamed to **B-20M**.
        - **20 mm B-20E cannon** renamed to **B-20E**.
        - **30 mm NR-30 cannon** renamed to **NR-30**.
        - **30 mm NR-30(e) cannon** renamed to **NR-30**.
        - **122 mm M-62-T2S cannon** renamed to **52-PT-472 | 2A17 | M-62T2S**.
        - **122 mm M-30 howitzer** renamed to **52-GS-463 | M-30S**.
        - **122 mm A-19 cannon** renamed to **52-PS-471 | A-19S**.
        - **122 mm D-25S cannon** renamed to **52-PS-471S | D-25S**.
        - **122 mm D-25T cannon** renamed to **52-PT-471 | D-25T obr. 1943 g.**.
        - **122 mm D-25-44T cannon** renamed to **52-PT-471 | D-25T obr. 1943 g.**.
        - **122 mm D-25TS cannon** renamed to **52-PT-471S | D-25TS**.
        - **122 mm D-30T cannon** renamed to **D-30T**. I cannot find its GRAU index. If you know, please submit a report about it.
        - **152 mm 2A33 cannon** renamed to **2A33 | D-22**.
        - **122 mm D-49 howitzer** renamed to **52-PS-471D | D-49**.
        - **130 mm B-13 cannon** renamed to **130-mm/50 B-13 obr. 1936 g.**.
        - **130 mm B-13 mounting** renamed to **130-mm/50 B-13 obr. 1936 g.**
        - **152 mm M-10T howitzer** renamed to **52-GT-463 | M-10T obr. 1938/40 gg.**.
        - **152 mm ML-20S cannon** renamed to **52-PS-544S | ML-20S**.
        - **100 mm D-10T2S cannon** renamed to **52-PT-412D | D-10T2S**.
        - **100 mm D-50 cannon** renamed to **D-50**. I cannot find its GAU index. If you know, please submit a report about it.
        - **122 mm 2A31 cannon** renamed to **2A31**.
        - **7.62 mm PKT machine gun** renamed to **6P7 | PKT**.
        - **7.62 mm PKTM machine gun** renamed to **6P7K | PKTM**.
        - **7.62 mm PKMB machine gun** renamed to **6P10M | PKMB**.
        - **125 mm 2A26 cannon** renamed to **2A26 | D-81**.
        - **125 mm 2A46M-1 cannon** (the one used by the **T-64BV** and **T-80B (AGAVA)**) renamed to **2A46-2 | D-81K**.
        - **125 mm 2A46M-5 cannon** (the **T-90A**'s gun) renamed to **2A46M-5**.
        - **125 mm 2A46M cannon** renamed to **2A46M**.
        - **125 mm 2A46M-5 cannon** (the one used by the **T-72B3M (2016)** and **T-90M**) renamed to **2A46M-5-01**.
        - **125 mm 2A46M-1 cannon** renamed to **2A46M-1 | D-81-3 Rapira-3**.
        - **125 mm 2A46M-4 cannon** renamed to **2A46M-4**.
        - **125 mm 2A46M-1 cannon** (the **T-80BVM**'s gun) renamed to **2A46M-4**.
        - **125 mm 2A46MS cannon** renamed to **2A46MS**.
        - **115 mm U-5TS cannon** renamed to **2A20 | U-5TS Molot**.
        - **100 mm 2А48 cannon** renamed to **2A48-1**.
        - **37 mm 2А11 cannon** renamed to **2A11 | 500PA**.
        - **125 mm 2A75 cannon** renamed to **2A75**.
        - **125 mm 2A75 cannon** (the **2S25M**'s gun) renamed to **2A75-1**.
        - **100 mm 2A70 cannon** renamed to **2A70**.
        - **30 mm 2A72 cannon** renamed to **2A72**.
        - **30 mm 2A42 automatic cannon** renamed to **2A42**.
        - **30 mm 2A38 automatic cannon** renamed to **2A38M**.
        - **30 mm 2A38M automatic cannon** renamed to **2A38M**.
        - **30 mm 2A38M1 automatic cannon** renamed to **2A38M**.
        - **125 mm 2A46M cannon** renamed to **2A46M**.
        - **125 mm D-126 gun-launcher** renamed to **D-126**.
        - **BUR** HE shell renamed to **Bur**.
        - **73 mm 2A28 cannon** renamed to **2A28 Grom**.
        - **12.7 mm NSVT machine gun** renamed to **6P17 | NSVT**.
        - **12.7 mm 6P49 machine gun** renamed to **6P49 | Kort-T**.
        - **12.7 mm 6P49MT machine gun** renamed to **6P49 | Kort-MT**.
        - **76 mm 3-K cannon** renamed to **52-P-361 | ZP-3 obr. 1931 g. | 3-K**.
        - **37 mm 61-K cannon** renamed to **52-P-167 | AZP-39 obr. 1939 g. | 3-K | ZiK-37**.
        - **25 mm 72-K cannon** renamed to **52-P-132 | 72-K | ZiK-25 obr. 1940 g.**.
        - **76 mm 1902/30 cannon** renamed to **obr. 1902/30 gg.**.
        - **152 mm М-64 cannon** renamed to **M-64**. I cannot find its GAU index. If you know, please submit a report about it.
        - **152 mm М-69 cannon** renamed to **M-69**. I cannot find its GAU index. If you know, please submit a report about it.
        - **130 mm M-65 cannon** renamed to **M-65**. I cannot find its GAU or GRAU index. If you know, please submit a report about it.
        - **130 mm C-70 cannon** renamed to **S-70**. I cannot find its GAU or GRAU index. If you know, please submit a report about it.
        - **7.62 mm RP-46 machine gun** renamed to **56-R-326 | RP obr. 1946 g.**.
        - **7.62 mm DA machine gun** renamed to **56-P-323 | DA**.
        - **12.7 mm TKB-481 machine gun** renamed to **9-A-016P | A-12.7**.
        - **12.7 mm A-12.7 machine gun** renamed to **9-A-016P | A-12.7**.
        - **12.7 mm YaK-B machine gun** renamed to **ÂkB-12.7**.
        - **7.62 mm GShG-7.62 machine gun** renamed to **9-A-622 | GŠG-7.62**.
    - **PL-8** renamed to **PL8**. This had already been done in 1 of the short name entries, but I forgot to change the other.
    - **M7** cannon caliber tag changed from 76 mm to 76.2 mm.

### Modifications:

- #### Changes:

    - **1V528-1 + 1G46 / TShU-1 + 1-11** modification renamed to **1V528-1 + 1G46 / TŠU-1 + 1-11**.
    - **OTShU-1-7** electro-optical active protection system renamed to **OTŠU-1-7**.
    - **AIM-9P-1** modification renamed to **AIM-9P-3** to match the weapon rename in 1.08.68.

### Engines:

- #### Changes:

    - Russian transliteration changes:
        - **ASh-62** engine renamed to **AŠ-62**. This was supposed to have been done in 1.08.68 and was listed in the changelog for it, but it somehow did not get changed.
        - **ASh-73TK** engine renamed to **AŠ-73TK**.
        - **ASH-73** engine renamed to **AŠ-73**.
        - **ASH-82V** engine renamed to **AŠ-82V**.

### Nations:

- #### Changes:

    - The transliterated long form of the **USSR**'s name has been changed to match the new transliteration standard. It has been changed from **Soyuz Sovyetskikh Sotsialisticheskikh Respublik** to **Soûz Sovyetskikh Soczialističyeskikh Ryespublik**.

## 1.08.68 - 17-08-2024

A new transliteration standard has been introduced for Russian. This standard is a modified version of GOST 7.79-2000 A (ISO 9). Not all Russian vehicles, engines, and weapons have been updated in this patch. Doing so would be a monumental task to take on soon before a new game update comes out, so Russian vehicles will be switched over to this new system over time.

### Vehicles:

- #### Changes:

    - The **S.M.79 B (1936)** (Italy and Germany) has had the Romanian roundel added to it.
    - "-BH" removed from the mid distance name of the **XA-38** for formatting consistency.
    - **M10 GMC** (USA, China, and France) long name changed from **3-inch Gun Motor Carriage M10** to **Carriage, Motor, 3-inch Gun, M10**.
    - **M18 GMC** (USA and China) long name changed from **M18 Gun Motor Carriage** to **Carriage, Motor, 76mm Gun, M18**.
    - **M18 GMC (805th TD.Bat.)** long name changed from **M18 Gun Motor Carriage (805th Tank Destroyer Battalion) "Black Cat"** to **Carriage, Motor, 76mm Gun, M18 (805th Tank Destroyer Battalion) "Black Cat"**.
    - **M18 GMC (M3)** long name changed from **90 mm Gun Motor Carriage, M18 "Super Hellcat"** to **Carriage, Motor, 90mm Gun, M18 "Super Hellcat"**.
    - **M8 HMC** (USA and China) long name changed from **75 mm Howitzer Motor Carriage M8** to **Carriage, Motor, 75mm Howitzer, M8 "Scott"**.
    - **M8A1 GMC** long name changed from **75 mm Gun Motor Carriage M8A1** to **Carriage, Motor, 75mm Gun, M8A1 "Scott"**.
    - **M8 LAC** (USA and China) long name changed from **Light Armored Car M8** to **Car, Armored, Light, M8**.
    - **M3 GMC** long name changed from **75 mm Gun Motor Carriage M3** to **Carriage, Motor, 75mm Gun, M3**. The distance name has been changed from **75 mm M3** to **M3 GMC**.
    - **M22** long name changed from **Light Tank M22 Locust** to **Tank, Light, M22 Locust**.
    - **M24** (China) long name changed from **Light Tank M24 Chaffee** to **Tank, Light, M24 Chaffee**. This change had been made to the American **M24** long ago but I had forgotten to change the Chinese one.
    - **M36 GMC** (USA and China) long name changed from **90 mm Gun Motor Carriage M36** to **Carriage, Motor, 90mm Gun, M36 "Jackson"**.
    - **M36B2** (USA, Japan, and France) long name changed from **90 mm Gun Motor Carriage M36B2** to **Carriage, Motor, 90mm Gun, M36B2 "Jackson"**. The short name has been changed to **M36B2 GMC**. The Japanese one will definitely be changed again later when I do a rework of the non-WWII Japanese ground tree.
    - The roundel for the Iranian **F-14A** has been changed to the emblem seen on Iran's flag (I didn't realize this emblem was in the game which is why it hadn't been changed initially). The name has also been changed from **F-14A** to **F-14A-GR**.
    - **M103** long name changed from **120 mm Gun Tank M103** to **Tank, Combat, Full Tracked: 120mm Gun, M103**.
    - **T32** long name changed from **Heavy Tank T32** to **Tank, Heavy, T32**.
    - **T32E1** long name changed from **Heavy Tank T32E1** to **Tank, Heavy, T32E1**.
    - **M47** long name changed from **90 mm Gun Tank M47 Patton II** to **Tank, Combat, Full Tracked: 90mm Gun, M47 Patton II**.
    - Russian transliteration changes (all folders have been adjusted accordingly):
        - **Il-28Sh** renamed to **Il-28Š**.
        - **Scherbakov** renamed to **Ŝyerbakov**.
        - **Mi-8AMTSh** renamed to **Mi-8AMTŠ**.
        - **Sh-Tandem** renamed to **Š-Tandyem**.
        - **I-153 (ASh-62)** renamed to **I-153 (AŠ-62)**.
        - **Zhukovsky's I-153 (ASh-62)** renamed to **Žukovskij's I-153 (AŠ-62)**. The long name has been changed to **Syergyej Âkovlyevič Žukovskij's I-153 (AŠ-62)**.
        - **MiG-15bis (ISh)** renamed to **MiG-15bis (IŠ)**.
        - **ZSU-23-4 Shilka** renamed to **ZSU-23-4 Šilka**. The long name has stayed the same.
        - **ZSU-23-4M4 Shilka-M4** renamed to **ZSU-23-4M4 Šilka-M4**. The short name has stayed the same.
        - **Ob"yekt 49 | 9P149M "Shturm-S"** renamed to **Ob"yekt 49 | 9P149M "Šturm-S"**.
        - **Il-8 (AM-42) (VYa-23)** renamed to **Il-8 (AM-42) (VÂ-23)**.
        - **T-80UE-1** renamed to **T-80UYe-1**.
        - **Pe-3-1** renamed to **Pye-3-1**.
        - **Pe-3-2** renamed to **Pye-3-2**.
        - **Pe-3bis** renamed to **Pye-3bis**.
        - **Pe-2-31** renamed to **Pye-2-31**. The long name has changed to **Pye-2 syeriâ 31 Pyeška**.
        - **Pe-2-1** renamed to **Pye-2-1**. The long name has changed to **Pye-2 syeriâ 1 Pyeška**.
        - **Pe-2-83** renamed to **Pye-2-83**. The long name has changed to **Pye-2 syeriâ 83 Pyeška**.
        - **Pe-2-205** renamed to **Pye-2-205**. The long name has changed to **Pye-2 syeriâ 205 Pyeška**.
        - **Pe-2-110** renamed to **Pye-2-110**. The long name has changed to **Pye-2 syeriâ 110 Pyeška**.
        - **Pe-2-359** renamed to **Pye-2-359**. The long name has changed to **Pye-2 syeriâ 359 Pyeška**.
        - **Pe-8** renamed to **Pye-8**.
        - **Besposhchadny** renamed to **Byespoŝadnyj**. The long name has changed from **Pr. 7 Besposhchadny, 1942** to **Pr. 7, Byespoŝadnyj, 1942**.
        - **Frunze** renamed to **Frunzye**.
        - **Letuchiy** renamed to **Lyetučij**.
        - **Opytny** renamed to **Opytnyj**.
        - **Ognevoy** renamed to **Ognyevoj**.
        - **Kerch' (1917)** renamed to **Kyerč' (1917)**.
        - **Ryany** renamed to **R'ânyj**.
        - **Moskva** renamed to **Moskvá**
        - **Soobrazitelny** renamed to **Soobrazityel'nyj**.
        - **Bezuprechny** renamed to **Byezupryečnyj**. The distance name has been changed from **Pr. 30bis** to **Byezupryečnyj**.
        - **Tashkent** renamed to **Taškyent**.
        - **Smelyi** renamd to **Smyelyj**.
        - **Krasny Kavkaz** renamed to **Krasnyj Kavkaz**.
        - **Krasny Krym** renamed to **Krasnyj Krym**.
        - **Spokoinyy** renamed to **Spokojnyj**.
        - **Leningrad** renamed to **Lyeningrád**.
        - **Blagorodnyy** renamed to **Blagorodnyj**.
        - **Voroshilov** renamed to **Vorošilov**.
        - **Maxim Gorky** renamed to **Maksim Gor'kij**.
        - **Kerch' (1950)** renamed to **Kyerč' (1950)**.
        - **Chapayev** renamed to **Čapayev**.
        - **Bravy** renamed to **Bravyj**.
        - **Zheleznyakov** renamed to **Žyelyeznâkov**.
        - **Sverdlov** renamed to **Svyerdlov**.
        - **Poltava** long name changed to **Syevastopol'-class, Poltava, 1914**.
        - **Imperatritsa Mariya** renamed to **Impyeratricza Mariâ**.
        - **Marat** lomg name changed to **Syevastopol'-class, Marat, 1941**.
        - **Parizhskaya kommuna** renamed to **Parižskaâ kommuna**. The long name has been changed to **Syevastopol'-class, Parižskaâ kommuna, 1941**.
        - **Kronshtadt** renamed to **Kronštadt**.
        - **Novorossiysk** renamed to **Novorossijsk**.
        - **Su-25 (558-y ARZ)** renamed to **Su-25 (558-j ARZ)**. The long name has been changed to **558-j Aviaczionnyj Ryemontnyj Zavod | Su-25**.
        - All instances of the word "seriya" in aircraft names have been changed to "syeriâ".
        - All Yak aircraft have had their prefix changed from "Yak" to "Âk".
        - **Be-6** renamed to **Bye-6**.
        - **Eremin's Yak-3** renamed to **Yerëmin's Âk-3**. The long name has been changed to **Boris Nikolayevič Yerëmin's Âk-3**.
        - **Krasnolutsky's I-15bis** renamed to **Krasnoluczkij's I-15bis**. The long name has been changed to **Mitrofan Pyetrovič Krasnoluczkij's I-15bis**.
        - **Dolgushin's La-7** renamed to **Dolgušin's La-7**. The long name has been changed to **Syergyej Fëdorovič Dolgušin's La-7**.
        - All instances of the word "Izdeliye" (as well as the **Su-7BMK** which had it spelled as "Izdelite" because I made a typo) have been changed to **izd.**.
        - **Pokryshkin's P-39N-0-BE** renamed to **Pokrýškin's P-39N-0-BE**. The long name has been changed to **Alyeksándr Ivánovič Pokrýškin's P-39N-0-BE Aèrokobra**.
        - **Il-2M (1944) (567-y Sh.A.P.)** renamed to **Il-2M (1944) (567-j Š.A.P.)**. The long name has been changed to **Il-2M (1944) (567-j Šturmovoj Aviaczionnyj Polk)**.
        - **Golovachev's Yak-9M** renamed to **Galavačoŭ's Âk-9M**. The long name has been changed to **Pavyel Âkaŭlyevìč Galavačoŭ's Âk-9M**.
        - **U-2LSh** renamed to **U-2LŠ**. The long name has been changed to **U-2LŠ "Kukuruznik"**.
        - The long name of the **U-2M** has been changed to **U-2M "Kukuruznik"**. The short name has stayed the same.
        - **T-34 (Ekran.) (Feb 1943)** renamed to **T-34 (Èkranirovannyj) (Feb 1943)**.
        - **KV-1 (Ekran.)** renamed to **KV-1 (Èkranirovannyj)**.
        - **T-26-1 (Ekran.)** renamed to **T-26-1 (Èkranirovannyj)**.
        - **T-28 (Ekran.)** renamed to **T-28 (Èkranirovannyj)**.
        - **T-34-85 (Ekran.) (36-ya T.Br.)** renamed to **T-34-85 (Èkranirovannyj) (36-â T.Br.)**. The long name has been changed to **Ob"yekt 35 | T-34-85 (Èkranirovannyj) (36-â Tankovaâ Brigada)**.
        - **T-34 (Ekran.) (Feb 1942)** renamed to **T-34 (Èkranirovannyj) (Feb 1942)**.
        - **SU-76M (5-y Gv.Kav.Korp)** renamed to **SU-76M (5-j Gv.Kav.Korp)**. The long name has been changed to **SU-76M obr. 1943 g. (5-j Gvardyejskij Kavalyerijskij Korpus)**.
        - **T-26-1 (1-ya Gv.T.Br.)** renamed to **T-26-1 (1-â Gv.T.Br.)**. The long name has been changed to **T-26-1 | T-26 obr. 1940 g. (1-â Gvardyejskaâ Tankovaâ Brigada)**.
        - **T-34 (Jul 1941) (1-ya Gv.T.Br.)** renamed to **T-34 (Jul 1941) (1-â Gv.T.Br.)**. The long name has been changed to **Ob"yekt 34 | T-34 (July 1941) (1-â Gvardyejskaâ Tankovaâ Brigada)**.
        - **IS-2 (2-y) (No. 321)** renamed to **IS-2 (2-j) (No. 321)**.
        - **IS-2 (2-y) (48-y Ot.Gv.T.T.P.)** renamed to **IS-2 (2-j) (48-j Ot.Gv.T.T.P.)**. The long name has been changed to **Ob"yekt 240 | IS-2 obr. 1944 g. (2-j obr.) (48-j Otdyel'nyj Gvardyejskij Tâžyelyj Tankovyj Polk)**.
        - **IS-2 (2-y)** (USSR and China) renamed to **IS-2 (2-j)**.
        - **IS-2 (1-y)** (USSR and China) renamed to **IS-2 (1-j)**.
        - **IS-2 (1-y) (3rd T.Div.)** renamed to **IS-2 (1-j) (3rd T.Div.)**.

### Weaponry:

- #### Changes:

    - **AIM-9P-1** renamed to **AIM-9P-3**.
    - **Fakour-90** renamed to **AIM-23B Fakour-90**. The AIM-23B came after the AIM-23C and is also a different missile (kind of, but not fully). It's confusing.
    - Russian transliteration changes:
        - **23 mm VYa-23 cannon** renamed to **23 mm VÂ-23 cannon**. This weapon has not recieved type and caliber tags because this isn't a proper rename of the weapon, just a change to match thr transliteration changes.
        - **RVV-AE** renamed to **RVV-AYe**.
        - **53-USh-354T (53-Sh-354T)** shell renamed to **53-UŠ-354T (53-Š-354T)**.

### Modifications:

- #### Additions:

    - Added the **Yasser**.
    - Added the **Fakour-90**.
    - Added the **Sedjil**.

- #### Changes:

    - Renamed the **Sedjil** modification to the **AIM-23C** to match the missile's name.
    - Renamed the **Fakour-90** modification to the **AIM-23B** to match the missile's new name.
    - The **[caliber] mm ammunition belts** modification has been renamed to **[caliber] %s mm ammo belts**.
    - The **[caliber] mm turret ammunition belts** modification has been renamed to **[caliber] mm ammo belts (turret)**.

### Engines:

- #### Changes:

    - Russian transliteration changes:
        - **ASh-62** engine renamed to **AŠ-62**.

### Materials:

- #### Additions:

    - Type tags have been added for materials/armors and ERAs. For ERAs, the tag is just **ERA** and for composite armor, the tag is **CMP**. For alloys, the tag is **AL-** followed by the chemical symbol of the primary element in the alloy (e.g. the titanium alloy **BT-6** gets the tag **AL-Ti** and the aluminum alloy **AA 7039** gets the tag **AL-Al**).
    - The following armors and materials have had their type tags added:

        - **AA 7039**
        - **AA 7020**
        - **AA 5083**
        - **AA 7017**
        - **ABT-101**
        - **ABT-102**
        - **BT-6**
        - **M19 Abrams Reactive Armor Tile**
        - **M32 Abrams Reactive Armor Tile 2**
        - **ROMOR-A**
        - **Baltan**
        - **AZUR**
        - **Kontakt-5**
        - **Kontakt-1**
        - **FY-1**
        - **FY-1D1**
        - **FY-2**
        - **FY-4**
        - **FY-5**
        - **DYNA**

- #### Changes:

    - **Aluminium alloy 7039** renamed to **AA 7039**.
    - **Aluminium alloy 7020** renamed to **AA 7020**.
    - **Aluminium alloy 5083** renamed to **AA 5083**.
    - **Aluminium alloy AA7017** renamed to **AA 7017**.
    - **Alloy ABT-101** renamed to **ABT-101**.
    - **Alloy ABT-102** renamed to **ABT-102**.
    - **Alloy BT-6** renamed to **BT-6**.
    - **ARAT ERA** renamed to **M19 Abrams Reactive Armor Tile**.
    - **ARAT 2 ERA** renamed to **M32 Abrams Reactive Armor Tile 2**.
    - **"ROMOR-A" ERA** renamed to **ROMOR-A**.
    - **"Blazer" ERA** renamed to **Baltan**.
    - **AZUR ERA** renamed to **AZUR**.
    - **"CONTACT-5" INTEGRATED ERA** renamed to **Kontakt-5**.
    - **"CONTACT-1" ERA** renamed to **Kontakt-1**.
    - **FY-1D1 ERA** renamed to **FY-1D1**.
    - **FY-2 ERA** renamed to **FY-2**.
    - **FY-4 ERA** renamed to **FY-4**.
    - **FY-5 ERA** renamed to **FY-5**.
    - **"DYNAS" ERA** renamed to **DYNA**.
    - **ERA** (the ERA on the turret of the **ZTZ59D1**) renamed to **FY-2**.
    - **ERA** (the ERA on the hull of the **ZTZ59D1**) renamed to **FY-1**.

### Nations:

- #### Additions:

    - Added **Iran**.

- #### Changes:

    - **Iran** renamed to **Islamic Republic of Iran / Jomhuri-ye Eslâmi-ye Irân**.

## 1.08.67 - 07-08-2024

### Vehicles:

- #### Additions:

    - Added the **F-14A IRIAF**.

- #### Changes:

    - Egyptian roundel removed from the **TK-20 (A-215)**.
    - **Sholef V1** long name changed from **Soltam Systems | Sholef V1** to **Soltam Systems | Soltam Sholef V1** because Sholef V1 was the name Soltam gave it.
    - **A7M2** long name changed to **Reppū kanjō sentōki 11 gata | A7M2**.
    - Chinese **Ki 44-II Hei** long name changed to **2 shiki sentōki 2 gata hei | Ki 44-II hei "Shōki"**. The short name has been changed to **Ki 44-II hei**. I forgot to do this in 1.08.66.
    - **M-51 Degem C** renamed to **M-51 Degem G**.
    - **Sho't Cal C** renamed to **Sho't Cal G**.
    - **Magach 6C** renamed to **Magach 6G**. The folder has adjusted accordingly.
    - **Magach 7C** renamed to **Magach 7G**. The folder has adjusted accordingly.
    - Japanese ground tree rework (folders have been adjusted accordingly) (thanks to Wiggly_Armed_Man for helping understand how some of the naming systems work):
        - **Chi-To** long name changed to **4 shiki chū sensha Chi-To**.
        - **Chi-To (prototype No. 2)** long name changed to **4 shiki chū sensha Chi-To (prototype No. 2)**.
        - **Chi-Nu** long name changed to **3 shiki chū sensha Chi-Nu**.
        - **Chi-Nu II** long name changed to **3 shiki chū sensha Chi-Nu (5 shiki II gata)**. The short name has been changed to **Chi-Nu (5 shiki II gata)**.
        - **Chi-Ri II** long name changed to **5 shiki chū sensha Chi-Ri**. The short name has changed to **Chi-Ri**.
        - **Ka-Mi** long name changed to **toku 2 shiki naikatei Ka-Mi**.
        - **Ka-Chi** long name changed to **toku 3 shiki naikatei Ka-Chi**.
        - **Chi-Ha** (Japan and China) long name changed to **97 shiki chū sensha Chi-Ha**.
        - **Chi-Ha Kai** (Japan, China, and Twitch drop) long name changed to **97 shiki chū sensha Chi-Ha Kai**.
        - **Ho-I** long name changed to **2 shiki hō sensha Ho-I**.
        - **Ho-Ni III** long name changed to **3 shiki hō sensha Ho-Ni III**.
        - **Ho-Ni I** long name changed to **1 shiki 7.5 senchi han ji hashihō Ho-Ni I**.
        - **Chi-He** long name changed to **1 shiki chū sensha Chi-He**.
        - **Chi-He (5th Sensha Rentai)** long name changed to **1 shiki chū sensha Chi-He (5th Sensha Rentai)**.
        - **Ke-Ni** long name changed to **98 shiki kei sensha Ke-Ni**.
        - **Ha-Gō (early)** (Japan and China (the Chinese one isn't ingame but is in the files)) long name changed to **95 shiki kei sensha Ha-Gō (late) (94 shiki)**. The short name has been changed to **Ha-Gō (late) (94 shiki)**. This was done because Gaijin made a mutant where they modeled the late model **Ha-Gō**, but gave it the Type 94 gun of the early model instead of the Type 98. The Chinese one has also had a roundel added to it.
        - **Ha-Gō (commander)** long name changed to **95 shiki kei sensha Ha-Gō (commander) (94 shiki)**. The short name has been changed to **Ha-Gō (commander) (94 shiki)**. This was done because Gaijin made a mutant where they modeled the late model **Ha-Gō**, but gave it the Type 94 gun of the early model instead of the Type 98.
        - **I-Gō Kō (late)** long name changed to **89 shiki chū sensha I-Gō kō (late)**. The short name has changed to **I-Gō kō (late)**.
        - **Ho-Ro** long name changed to **4 shiki 15 senchi ji hashihō Ho-Ro**.
        - **Experimental 12cm SPG** long name changed to **shisei 12 senchi ji hashihō**. The short name has been changed to **shisei 12 senchi ji hashihō** (I don't like it but I don't exactly have a better short name).
        - **Long 12cm SPG** long name changed to **naga 12 sanchi ji hashihō**. The short name has been changed to **naga 12 sanchi ji hashihō**.
        - **Short 12cm SPG** lone name changed to **tan 12 sanchi ji hashihō**. The short name has been changed to **tan 12 sanchi ji hashihō**.
        - **Ro-Gō** long name changed to **95 shiki jū sensha Ro-Gō**.
        - **Na-To** long name changed to **shisei 7.5 senchi tai sensha ji hashihō Na-To**.
        - **Ta-Se** long name changed to **shisei taikū sensha Ta-Se**.
        - **So-Ki** long name changed to **shisei taikū sensha So-Ki**.
        - **Type 94 (Type 98)** long name changed to **94 shiki 6 rin jidō kasha (98 shiki 20 miri kōsha kikanju)**. The short name has been changed to **94 shiki (98 shiki)**.
    - **F-14A IRIAF** renamed to **F-14A** with a roundel in front of it.

### Weaponry:

- #### Additions:

    - Added:
        - **Yasser**
        - **Sedjil**
        - **Fakour-90**
    - The following guns have had their caliber and type tags added:
        - **shisei 5 shiki 7.5 senchi sensha hō (naga) I gata**
        - **shisei 5 shiki 7.5 senchi sensha hō (naga) II gata**
        - **3 shiki 7.5 senchi sensha hō II gata**
        - **94 shiki 37 miri sensha hō**
        - **12 shiki 12 senchi sokusha kanōhō**
        - **98 shiki 20 miri kōsha kikanju**
    - The following missiles have recieved their type tags:
        - **Yasser**
        - **Sedjil**
        - **Fakour-90**

- #### Changes:

    - **75 mm Type II Model I cannon** renamed to **shisei 5 shiki 7.5 senchi sensha hō (naga) I gata** (I don't know why Japan used Roman numerals here and nowhere else, but I also don't care).
    - **75 mm Type II Model II cannon** renamed to **shisei 5 shiki 7.5 senchi sensha hō (naga) II gata**.
    - **75 mm Type 3 cannon** renamed to **3 shiki 7.5 senchi sensha hō II gata**.
    - **37 mm Type 94 cannon** (the Ha-Gō's one, not the naval cannon) renamed to **94 shiki 37 miri sensha hō**.
    - **Model 839P** renamed to **M839**.
    - **120 mm Schneider-Canet 1898 cannon** renamed to **12 shiki 12 senchi sokusha kanōhō**.
    - **20 mm Typo 98 cannon** renamed to **98 shiki 20 miri kōsha kikanju**.
    - **Sedjil** renamed to **AIM-23C Sedjil**. The short name has been changed to **AIM-23C**.

### Engines:

- #### Additions:

    - **Continental Motors Company** added as the manufacturer for the **Sholef V1**'s **AVDS-1790-5A** engine. I had to do this in an mildly irritating way because this is the only engine in the game that does have a model name but not a manufacturer, but it'll work the same regardless.

### Nations:

- #### Changes:

    - The color tags for the slash in between a nation's 2 names have been removed. This means that, when hovering over a vehicle's flag in the hanger to see the operator nation and research nation, the slash will now just be white, not gray. I would have liked it to stay gray, but the service record filter showed the color tags instead of the color, so I removed it.

### Maps:

- #### Changes:

    - **[Operation] Mysterious Valley. Spaceport** renamed to **[Operation] Three Gorges — Spaceport**.
    - **[Operation] Mysterious Valley (air spawns)** renamed to **[Operation] Three Gorges (air spawns)**.
    - **[Operation] Kamchatka. East** renamed to **[Operation] East Kamchatka**.
    - **[Air Battle] Hürtgen. Second Battle** renamed to **[Air Battle] Second Battle of Hürtgen**.
    - **[Alternate History] Krymsk. Summer 1945** renamed to **[Alternate History] Krymsk — Summer, 1945**.
    - **[Alternate History] Berlin. Summer 1945** renamed to **[Alternate History] Berlin — Summer, 1945**.
    - **[Operation] Ladoga. Winter 1941** renamed to **[Operation] Ladoga — Winter, 1941**.
    - **[Operation] Smolensk. 1941** renamed to **[Operation] Smolensk — 1941**.
    - **[Operation] Smolensk. 1943** renamed to **[Operation] Smolensk — 1943**.
    - **[Air Battle] France 1944** renamed to **[Air Battle] France — 1944**.
    - **[Air Battle] Moscow 1941** renamed to **[Air Battle] Moscow — 1941**.
    - **[Operation] Mozdok. Winter 1943** renamed to **[Operation] Mozdok — Winter, 1943**.
    - **[Operation] Moscow. Serpukhov** renamed to **Serpukhov**.
    - **[Operation] Moscow. 42nd kilometer** renamed to **[Operation] Moscow — 42nd kilometer**.
    - **[Operation] Moscow. Naro-Fominsk** renamed to **Naro-Formisnk**.

## 1.08.66 - 30-07-2024

### General:

- #### Changes:

    - The mod format has changed. You now just add the new files, which are all named `WTHLM_[something].csv`, and the only file you need to replace is `localization.blk`, which will get the game to read all of those files. I did absolutely just yoink this system from IFN1's lang mod because the second I found out you could do this, I was like, "Holy shit this makes my life so much easier! I don't need to stuff all my extra stuff into `_common_languages.csv` and I can keep the original files in the game while getting the game to read my new ones."
        - The new file `WTHLM_userlang.csv` can be used to add your own edits. It is last in the load order so any changes you make in it will override all the other files. This allows you to add any of your own edits to any text ingame.

### Vehicles:

- #### Additions:

    - Added **21 kaigun kōkūshō** as the manufacturer for the **J2M4 Kai**.
    - Added **Soltam Systems** as the manufacturer for the **Sholef V1**.

- #### Changes:

    - All Japanese vessels have had "IJN" removed from their names. These names are commonly written with "IJN", but no historical documentation supports this nomenclature.
    - All Italian vessels have had "RN" removed from their names. No historical documentation supports this nomenclature and it's not even commonly written. Gaijin just made this one up.
    - The **JAS 39 A** has been changed to the **JAS 39 A (Cobra)** due to having the Cobra HMDS.
    - The **JAS 39 C** has been changed to the **JAS 39 C (Cobra)** due to having the Cobra HMDS.
    - The South African **Gripen C** has been changed to the **Gripen C (Cobra)** due to having the Cobra HMDS.
    - **B-17E (early)** long name changed to **B-17E Flying Fortress (Sperry No. 645705-D)**.
    - **B-17E (late)** long name changed to **B-17E Flying Fortress (Sperry No. 645849-J)**.
    - Japanese air rework (all folders have been adjusted accordingly) (I thank Wiggly_Armed_Man so much for helping with this, I would have died without him helping me on this and answering my questions, especially on whatever the hell that shi kō/otsu/hatsu/whatever system is):
        - "kō", "otsu", "hei", and "tei" are no longer capitalized. "kai" is no longer capitalized, but only when it is not part of a vehicle's proper name (e.g. the **Ki 45 Kai** is now the **Ki 45 kai**, but the **Kikka Kai** stays as is (well, the **Kikka Kai** was also changed but in a different way)).
        - The **F-86F-30 / 40** folder has recieved its missing roundel.
        - **Ki 32** long name changed to **98 shiki kei bakugekiki | Ki 32**.
        - **E7K2** long name changed to **94 shiki suijō teisatsuki 2 gata | E7K2** (the **E7K2** is the Japanese ship-launched floatplane).
        - **Ki 48-II Otsu** long name changed to **99 shiki sōhatsu kei bakugekiki 2 gata otsu | Ki 48-II otsu**.
        - **B5N2** long name changed to **97 shiki kanjō kōgekiki 12 gata | B5N2**.
        - **Ki 43-I** long name changed to **1 shiki sentōki 1 gata hei | Ki 43-I hei "Hayabusa"**. The short name has been changed to **Ki 43-I hei**.
        - **Ki 43-II** (USA and Japan) long name changed to **1 shiki sentōki 2 gata kō | Ki 43-II kō "Hayabusa"**. The short name has been changed to **Ki 43-II kō**.
        - **Ki 43-III Otsu** long name changed to **1 shiki sentōki 3 gata otsu | Ki 43-III otsu "Hayabusa"**.
        - **Ki 43-III Kō** long name changed to **1 shiki sentōki 3 gata kō | Ki 43-III kō "Hayabusa"** (this is the **Ki 43-III kō** in the Chinese tree).
        - **Ki 49-I** long name changed to **100 shiki jū bakugekiki 1 gata | Ki 49-I "Donryu"**.
        - **Ki 49-II Kō** long name changed to **100 shiki jū bakugekiki 2 gata kō | Ki 49-II kō "Donryu"**.
        - **Ki 49-II Otsu** long name changed to **100 shiki jū bakugekiki 2 gata otsu | Ki 49-II Otsu "Donryu"**.
        - **Ki 49-II Otsu (late)** long name changed to **100 shiki jū bakugekiki 2 gata otsu | Ki 49-II otsu "Donryu" (late)**.
        - **Ki 67-I Kō** long name changed to **4 shiki jū bakugekiki 1 gata kō | Ki 67-I kō "Hiryū"**.
        - **Ki 67-I Otsu** long name changed to **4 shiki jū bakugekiki 1 gata otsu | Ki 67-I otsu "Hiryū"**.
        - **R2Y2-J** long name changed to **shisei Keiun Kai rikujō kōgekiki 11 gata | R2Y2-G**. The short name has changed to **R2Y2-G (11 gata)**.
        - **R2Y2-Ja** long name changed to **shisei Keiun Kai rikujō kōgekiki 22 gata | R2Y2-G**. The short name has changed to **R2Y2-G (22 gata)**.
        - **R2Y2-Jb** long name changed to **shisei Keiun Kai rikujō kōgekiki 32 gata | R2Y2-G**. The short name has changed to **R2Y2-G (32 gata)**. The short version of this story is that none of the R2Y2s were real. The 11 gata was basically a napkin drawing, and the 22 gata and 32 gata are entirely fictional, so none of them ever had any form of official name beyond "Keiun Kai" for the general R2Y2 program. However, going by the how the 1943 Japanese designation scheme works, this is most likely what it would have gotten called during its prototype phase (calling it anything resembling a production phase would be even more ridiculous than this already is).
        - **Kikka Kai** renamed to **shisei Kikka Kai rikujō sentōki 21 gata kō | M7N1-J kō**. It's a long story (but you're getting used to that by now). Basically, the version of the **Kikka** we have ingame is a planned fighter variant with **Ne-20 kai** engines and 2 **Type 5** cannons. The **Kikka** also falls under the post-1943 naval aviation designation scheme, meaning that for the model, the first digit represents an engine change and the second digit represents an airframe change. Armament changes are denoted with "kō", "otsu", "hei", and "tei". The ingame **Kikka** was buffed years ago so its engines have the performance of the **Ne-20 kai**, even though they weren't renamed (the **Ne-20** has been renamed to the **Ne-20 kai** in this update though), and it has the **Type 5** cannon. So it is this planned fighter version. The names **M7N** and **M8N** are the options for what the **Kikka**'s shortform name could have been. J9N and J9Y are both incorrect. What the name was has been lost, but these are the options. One of them was the **Kikka**, and the other was the Fujihana, but we aren't sure which was which. However, the **Kikka** was likely ordered earlier and was definitely built earlier because multiple **Kikka** airframes were in varying stages of construction, including 1 full prototype, while the Fujihana never left the drawing board. These naval shortform designations (e.g. **B6N**, **G8N**, **J5N**, etc.) were usually assigned upon the vehicle being built. Given that the **Kikka** was built and the Fujihana never left the drawing board, the name **M7N** would likely have been the name for the Kikka, rather than the later **M8N**.
        - **J8M1** removed from the long name of the **Ki 200**. I know I literally just added this last patch, but the **J8M1** and the **Ki 200** had slightly different dimensions and guns. Couldn't get concrete stuff on the ingame one's dimensions, but the guns are that of the **Ki 200**. The long name of the **Ki 200** has been changed to **shisei Shūsui | Ki 200**.
        - **B7A2 Ryusei** renamed to **shisei Ryūsei kanjō kōgekiki | B7A1**.
        - **B7A2 (Homare 23) Ryusei** renamed to **shisei Ryūsei Kai kanjō kōgekiki | B7A2**. It's a long story but basically, what is translated as **B7A2** in English is actually the **B7A1**, and the **B7A2 (Homare 23)**, of which only 1 was built, is actually the **B7A2**, with only 1 **B7A2** prototype ever being built.
        - **A6M2b** (the American one) long name changed to **0 shiki kanjō sentōki 21 gata | A6M2 "Rei-Sen" "Akutan Zero"**. The short name has been changed the **A6M2 (21 gata)**.
        - **A6M2b** long name changed to **0 shiki kanjō sentōki 21 gata | A6M2 "Rei-Sen"**. The short name has been changed the **A6M2 (21 gata)**.
        - **A6M2b** (the Chinese one) long name changed to **0 shiki kanjō sentōki 21 gata | A6M2 "Rei-Sen"**. The short name has been changed the **A6M2 (21 gata)**.
        - **A6M2-N** long name changed to **2 shiki suijō sentōki | A6M2-N**.
        - **A6M3** long name changed to **0 shiki kanjō sentōki 32 gata | A6M3 "Rei-Sen"**. The short name has been changed to **A6M3 (32 gata)**.
        - **A6M5** long name changed to **0 shiki kanjō sentōki 52 gata | A6M5 "Rei-Sen"**.
        - **A6M5** (the Chinese one) long name changed to **0 shiki kanjō sentōki 52 gata | A6M5 "Rei-Sen"**.
        - **A6M3a** long name changed to **0 shiki kanjō sentōki 22 gata | A6M3 "Rei-Sen"**. The short name has been changed to **A6M3 (22 gata)**.
        - **A6M3b** long name changed to **0 shiki kanjō sentōki 22 gata kō | A6M3 kō "Rei-Sen"**. The short name has been changed to **A6M3 kō**.
        - **A6M5a** long name changed to **0 shiki kanjō sentōki 52 gata kō | A6M5 kō "Rei-Sen"**. The short name has been changed to **A6M5 kō**.
        - **A6M5c** long name changed to **0 shiki kanjō sentōki 52 gata hei | A6M5 hei "Rei-Sen"**. The short name has been changed to **A6M5 hei**.
        - **A6M6** long name changed to **0 shiki kanjō sentōki 53 gata | A6M6 "Rei-Sen"**. The short name has been changed to **A6M6**.
        - **A6M5b** long name changed to **0 shiki kanjō sentōki 52 gata otsu | A6M5 otsu "Rei-Sen"**. The short name has been changed to **A6M5 otsu**.
        - **A6M2a** long name changed to **0 shiki kanjō sentōki 11 gata | A6M2 "Rei-Sen"**. The short name has been changed to **A6M2 (11 gata)**.
        - **B6N1** long name changed to **Tenzan kanjō kōgekiki 11 gata | B6N1**.
        - **B6N2** long name changed to **Tenzan kanjō kōgekiki 12 gata | B6N2**.
        - **B6N2 Kō** long name changed to **Tenzan kanjō kōgekiki 12 gata kō | B6N2 kō**.
        - **A5M4** long name changed to **96 shiki 4 gō kanjō sentōki 4 gata | A5M4**.
        - **Hagiri's A5M4** long name changed to **Matsuo Hagiri's 96 shiki 4 gō kanjō sentōki 4 gata | A5M4**.
        - **N1K1-Ja** long name changed to **Shiden rikujō sentōki 11 gata | N1K1-J**. The short name has been changed to **N1K1-J**.
        - **N1K2-J** long name changed to **Shiden Kai rikujō sentōki 12 gata | N1K2-J**.
        - **N1K2-Ja** long name changed to **Shiden Kai rikujō sentōki 12 gata kō | N1K2-J kō**. The short name has been changed to **N1K2-J kō**.
        - **N1K1** long name changed to **Kyōfū suijō sentōki | N1K1**.
        - **F1M2** long name changed to **0 shiki kansokuki | F1M2**.
        - **E8N2** (the ship-launchged floatplane) long name changed to **95 shiki suijō teisatsuki 2 gata | E8N2**.
        - **E13A1** (the ship-launchged floatplane) long name changed to **0 shiki suijō teisatsuki 11 gata | E13A1**.
        - **D4Y1** long name changed to **Suisei kanjō bakugekiki 11 gata | D4Y1**.
        - **D4Y2** long name changed to **Suisei kanjō bakugekiki 12 gata | D4Y2**.
        - **D4Y3a** long name changed to **Suisei kanjō bakugekiki 33 gata kō | D4Y3 kō**. The short name has been changed to **D4Y3 kō**.
        - **Ki 10-I** long name changed to **95 shiki sentōki 1 gata | Ki 10-I**.
        - **Ki 10-II** long name changed to **95 shiki sentōki 2 gata | Ki 10-II**.
        - **Ki 10-I (No. 1 Sentai)** long name changed to **95 shiki sentōki 1 gata | Ki 10-I (Hikō No. 1 Sentai)**.
        - **Ki 10-II (No. 77 Sentai)** long name changed to **95 shiki sentōki 2 gata | Ki 10-II (Hikō No. 77 Sentai)**.
        - **J7W1** long name changed to **18 shi otsu rikujō sentōki | shisei Shinden | J7W1**.
        - **A7M1 (NK9H)** long name changed to **17 shi kō kanjō sentōki | shisei Reppū | A7M1**. The short name has been changed to **A7M1**.
        - **A7M2** long name changed to **Reppū kanjō sentōki 11 gata**.
        - **Ki 27 Otsu** (Japan and China) long name changed to **97 shiki sentōki otsu | Ki 27 otsu**.
        - **Ki 27 Otsu (No. 4 Sentai)** (Japan and China) long name changed to **97 shiki sentōki otsu | Ki 27 otsu (Hikō No. 4 Sentai)**.
        - **Ki 44-I** long name changed to **2 shiki sentōki 1 gata | Ki 44-I "Shōki"**.
        - **Ki 44-I (Hikō No. 47 Chūtai)** long name changed to **2 shiki sentōki 1 gata | Ki 44-I "Shōki" (Dokuritsu Hikō No. 47 Chūtai)**. The short name has changed to **Ki 44-I (No. 47 Chūtai)**.
        - **Ki 44-II Otsu** (Japan and China) long name changed to **2 shiki sentōki 2 gata otsu | Ki 44-II otsu "Shōki"**.
        - **Ki 44-II Hei** (Japan and China) long name changed to **2 shiki sentōki 2 gata hei | Ki 44-II hei "Shōki"**.
        - **Ki 61-I Tei** long name changed to **3 shiki sentōki 1 gata tei | Ki 61-I tei "Hien"**.
        - **Ki 61-I Otsu** (Japan and China) long name changed to **3 shiki sentōki 1 gata otsu | Ki 61-I otsu "Hien"**.
        - **Ki 61-I Kō** long name changed to **3 shiki sentōki 1 gata kō | Ki 61-I kō "Hien"**.
        - **Ki 61-I Hei** long name changed to **3 shiki sentōki 1 gata hei | Ki 61-I hei "Hien"**.
        - **Tada's Ki 61-I Hei** long name changed to **Tada Takeichi's 3 shiki sentōki 1 gata hei | Ki 61-I hei "Hien"**.
        - **Ki 61-I Kai Ko** long name changed to **3 shiki sentōki 1 gata kai kō | Ki 61-I kai kō "Hien"**.
        - **Ki 61-Ib** (the American one) long name changed to **3 shiki sentōki 1 gata otsu | Ki 61-I otsu "Hien"**. The short name has been changed to **Ki 61-I otsu**.
        - **Ki 100-I** long name changed to **5 shiki sentōki 1 gata kō | Ki 100-I kō**. The short name has been changed to **Ki 100-I kō**.
        - **Ki 100-II** long name changed to **5 shiki sentōki 2 gata | Ki 100-II**.
        - **Ki-84-I Kō** (Japan and China) long name changed to **4 shiki sentōki 1 gata kō | Ki 84-I kō "Hayate"**.
        - **Ki-84-I Otsu** (Japan and China) long name changed to **4 shiki sentōki 1 gata otsu | Ki 84-I otsu "Hayate"**.
        - **Ki-84-I Hei** (Japan and China) long name changed to **4 shiki sentōki 1 gata hei | Ki 84-I hei "Hayate"**.
        - **Ki 45 Kai Kō** renamed to **2 shiki fukuza sentōki kō | Ki 45 kai kō "Toryu"**.
        - **Ki 45 Kai Kō (Tei)** renamed to **2 shiki fukuza sentōki kō | Ki 45 kai kō "Toryu" (tei equipment)**.
        - **Ki 45 Otsu** renamed to **2 shiki fukuza sentōki otsu | Ki 45 kai otsu "Toryu"**. The short name has been changed to **Ki 45 kai otsu**.
        - **Ki 45 Hei** renamed to **2 shiki fukuza sentōki hei | Ki 45 kai hei "Toryu"**. The short name has been changed to **Ki 45 kai hei**.
        - **Ki 45 Hei/Tei** (Japan and China, but the Japanese one is unused) renamed to **2 shiki fukuza sentōki hei | Ki 45 kai hei "Toryu" (tei equipment)**. The short name has been changed to **Ki 45 kai hei (tei)**.
        - **Ki 45 Tei** renamed to **2 shiki fukuza sentōki tei | Ki 45 kai tei "Toryu"**. The short name has been changed to **Ki 45 kai tei**.
        - **D3A1** long name changed to **99 shiki kanjō bakugekiki 11 gata | D3A1**.
        - **J1N1** long name changed to **13 shi hatsu rikujō sentōki | J1N1**.
        - **J2M3** long name changed to **Raiden rikujō sentōki 21 gata | J2M3**.
        - **J2M4 Kai** long name changed to **21 kaigun kōkūshō | Raiden rikujō sentōki 32 gata | J2M4**. The short name has been changed to **J2M4 (21 kaigun kōkūshō)**.
        - **J2M2** long name changed to **Raiden rikujō sentōki 11 gata | J2M2**.
        - **J2M5** long name changed to **Raiden rikujō sentōki 33 gata | J2M5**.
        - **J2M5 (Type 5)** long name changed to **Raiden 33 gata kō rikujō sentōki | J2M5 kō**. The short name has been changed to **J2M5 kō**.
        - **J5N1** long name changed to **18 shi otsu rikujō sentōki | shisei Tenrai | J5N1**.
        - **P1Y1** long name changed to **Ginga rikujō bakugekiki 11 gata | P1Y1**.
        - **Ki 21-Ia** long name changed to **97 shiki jū bakugekiki 1 gata kō | Ki 21-I kō**. The short name has been changed to **Ki 21-I kō**.
        - **Ki 21-I Hei** long name changed to **97 shiki jū bakugekiki 1 gata hei | Ki 21-I hei**.
        - **H6K4** long name changed to **97 shiki hikōtei 22 gata | H6K4**.
        - **H8K2** long name changed to **2 shiki hikōtei 12 gata | H8K2**.
        - **H8K3** long name changed to **2 shiki hikōtei 22 gata | H8K3**.
        - **G4M1** long name changed to **1 shiki rikujō kōgekiki 11 gata | G4M1**.
        - **G5N1** long name changed to **13 shi rikujō kōgekiki | shisei Shinzan | G5N1**.
        - **G5N2** long name changed to **shisei Shinzan | G5N2**.
        - **G8N1** long name changed to **shisei Renzan | G8N1**.
        - **G8N2** long name changed to **shisei Renzan Kai | G8N2**.
        - **P-51C-11-NT** long name changd to **P-51C-11-NT "Evalina"**.
        - **B-17E (early)** (the Japanese one) long name changed to **B-17E Flying Fortress (Sperry No. 645705-D)**.
        - **A7He1** long name changed to **Heinkel 112 gata rikujō sentōki | A7He1**.
        - **J6K1** long name changed to **18 shi kō rikujō sentōki | shisei Jinpū | J6K1**.
    - `units.csv` reorganization has been done for rank 2 of the German ground tree (because I'm working by vehicle families and where they start, that is literally 4 vehicles, but whatever).
    - **I-153 (M-62)** renamed to **I-153 (ASh-62)**.
    - **Zhukovsky's I-153 (M-62)** renamed to **Zhukovsky's I-153 (ASh-62)**.
    - **Spitfire Mk. IXc** mid distance name changed to **Spitfire Mk. IX**. The Spitfires are all awaiting a review, but this is just to keep consistency until then.
    - **Type 4 Chi-To (prototype №2)** renamed to **Type 4 Chi-To (prototype No. 2)** The folder has been adjusted accordingly.
    - **Stefano Turr** long name changed from **Mototorpediniera, Stefano Turr** to **Motoscafo Armato Silurante, Stefano Turr**. There is literally a peer-reviewed paper on this that is one of the first search results for "Stefano Turr" on Google, so it baffles me how Gaijin messed this one up.
    - **MS-472** renamed to **MS 472**.
    - **MV-611** renamed to **MV 611**.
    - **MS-473** renamed to **MS 473**.
    - **MC-490** renamed to **MC 490**.
    - **MS-15** renamed to **MS 15**.
    - **MS-53** renamed to **MS 53**.
    - **MS-74** renamed to **MS 74**.
    - **S.M.79 I (1936) / VIII (1939)** folder renamed to **S.M.79 I / VIII**. The vehicles in it have remained the same.
    - **UH-1C** long name changed to **UH-1C Iroquois**.
    - **UH-1C (XM30)** long name changed to **UH-1C Iroquois (XM30)**.
    - **Type K-3 №1** renamed to **Type K-3 No. 1**.
    - **Type K-7 №4** renamed to **Type K-7 No. 4**.
    - **Type K-8 №13** renamed to **No. 14 (1942)**. The long name has changed to **No. 13-class (K-8), No. 14 (1942)**. All of the Japanese naval stuff will be reworked more in the future, but I cannot bring myself to read any more Kanji right now, so this is just a consistency change.
    - **Dark Aggressor (FPB 1102) «TD»** renamed to **Dark Aggressor (FPB1102)**.
    - **Dark Aggressor (P1102)** renamed to **Dark Aggressor (FPB1102)**.
    - **Dark Adventurer (P1101)** renamed to **Dark Adventurer (FPB1101)**. A full British naval rework will happen later.
    - **Baku** (the AI aircraft carrier) long name changed from **Baku, project 11434** to **Proyekt 11434, Baku**.
    - **Bravy** long name changed from **Pr.56-K, Bravy, 1967** to **Pr. 56-K, Bravy, 1967**. A full Soviet naval tree rework will happen later.
    - German captured **P-47D-RE** renamed to **P-47D-27-RE**.
    - **TKA №12/5 (ShVAK-20)** renamed to **TKA No. 12/5 (ShVAK-20)**.
    - **Su-25 (558-y ARZ)** long name changed from **Su-25 (558-y ARZ modification)** to **558-y ARZ | Su-25**, with 558-y ARZ now being a manufacturer.
    - **LeFlaSys Ozelot** long name changed from **Leichtes Flugabwehrsystem mit Waffenträger Ozelot** to **leichtes Flugabwehrsystem mit Waffenträger Ozelot**. The short name has changed to **leFlaSys Ozelot**.
    - **Wiesel 1 A4 MK20** renamed to **Wiesel 1 A4 MK**. The mid distance name has been changed from **Wiesel 1 A4 MK20** to **Wiesel 1 A4**.

### Weaponry:

- #### Changes:

    - **76 mm HE OF-62** renamed to **OF-62**.
    - **76 mm HE ZS-62** renamed to **ZS-62**.

### Modifications:

- #### Changes:

    - The "APU" pylon names have been removed from the modification names of Soviet and Russian missiles and the modifications have been renamed. This has happened to the following modifications:
        - **APU-60 (R-60)** → **R-60**
        - **APU-60-2 (R-60)** → **R-60 x4**
        - **APU-60-2 (R-60M)** → **R-60M**
        - **APU-60-2 (R-60MK)** → **R-60MK**
        - **APU-3S (R-3S)** → **R-3S**
        - **APU-3S (R-3R)** → **R-3R**
        - **APU-23 (R-23R / T)** → **R-23R / T**
        - **APU-23M (R-23R)** → **R-23R**
        - **APU-23M (R-23T)** → **R-23T**
        - **APU-23M (R-24R)** → **R-24R**
        - **APU-23M (R-24T)** → **R-24T**
        - **APU-23M (R-24R / T)** → **R-24R / T**
        - **APU-13MTE (R-13M1)** → **R-13M1**
        - **APU-470 (R-27R / T)** → **R-27R / T**
        - **APU-470 (R-27R)** → **R-27R**
        - **APU-470 (R-27T)** → **R-27T**
        - **APU-470 (R-27T / ET)** → **R-27T / ET**
        - **APU-470 (R-27R / ER)** → **R-27R / ER**
        - **APU-470 (R-27R1 / ER1)** → **R-27R1 / ER1**
        - **APU-470 (R-27T1 / ET1)** → **R-27T1 / ET1**
        - **APU-470 (R-27ER)** → **R-27ER**
        - **APU-470 (R-27ET)** → **R-27ET**
        - **APU-470 (R-27ER1)** → **R-27ER1**
        - **APU-470 (R-27ET1)** → **R-27ET1**
        - **APU-470 (R-27R1)** → **R-27R1**
        - **APU-470 (R-27T1)** → **R-27T1**
        - **APU-73-1D (R-73)** → **R-73**
        - **APU-73-1D (R-73E)** → **R-73E**
        - **AKU-170 (R-77)** → **R-77**
    - **Gun maintainance** modification renamed to **Gun calibration**
    - **Add-on Armor** modification renamed to **Additional armor**.
    - The **Offensive [caliber] mm** and **Turret [caliber] mm** modification have been renamed to **[caliber] mm ammunition belts**.
    - The **New [caliber] mm cannons/MGs/MGs (turret)/cannons (turret)** modifications have been renamed to **[caliber] mm cannons/MG/turret MG/turret cannons maintainance**.
    - The **M7N1-J kō**'s **Otsu mod.** modification has been renamed to **Type 5 x2** because it just gives you an extra **Type 5** cannon, bringing the total to 2. **M7N1-J kō** is already a very shakey name (not that we have a better one), but it at least fits with what it would have been called to the best of our knowledge/guesstimation. The name "otsu" for any piece of this thing is even more fake though.

### Engines:

- #### Additions:

    - Adding missing text for the **Sholef V1**'s **AVDS-1790-5A** engine.

- #### Changes:

    - The **Ne-20** engine has been renamed to the **Ne-20 kai** because it has the performance of that variant.
    - **M-62** engine renamed to **ASh-62**.
    - **Pegasus Mk. III-M3** renamed to **Pegasus Mk. IIIM3**.

## 1.08.65 - 24-07-2024

### General:

- #### Changes:

    - All loading screens with vehicle names in their name have been adjusted to use the vehicles' proper names and to ensure consistent formatting across all of them. I know this seems like a small change, but the game has 177 loading screens and I went insane doing this.

### Vehicles:

- #### Additions:

    - Updated for the Skilled Marksman Battle Pass season and the Flight of the Albatross event.
    - **Sikorsky Aircraft Corperation / Elbit Systems / Israeli Air Force** added as the manufacturer for the **AH-60**.
    - **Vultee Aircraft** added as the manufacturer for the **A-35B**. **Vultee V-88** has been added as the manufacturer's designation.

- #### Changes:

    - Long name of the **Ki 200** changed from **Ki 200 Shusui** to **J8M1 | Ki 200 Shūsui**
    - **AH-60** renamed to **Yanshuf Hamush**. Its long long story, but the short version is that the Sikorsky Armed Black Hawk Demonstrator, while similar, is not the same vehicle. The Yanshuf Hamush was developed from the ABH Demonstrator by a combination of teams from the Sikorsky Aircraft Corperation, Elbit Systems, and the Israeli Air Force. I nor anyone I know has been able to find an actual name for it so **Yanshuf Hamush**, its nickname, is the best we have. If you can find an actual name, please report it.
    - **AH-1G** long name changed from **AH-1G Tzefa** to **AH-1G Tzefa Alef**.
    - **AH-1Q** long name changed from **AH-1Q Tzefa** to **AH-1Q Tzefa Bet**.
    - **AH-1S (FMC)** long name changed from **AH-1S Tzefa (Fully Modernized Cobra)** to **AH-1S Tzefa Dalet (Fully Modernized Cobra)**.
    - **MD 500/Orev** long name changed from **MD 500/Orev Defender "Lahatut"** to **MD 500/Orev Lahatut**
    - **Peten** (USA and Israel) short name changed to **AH-64A**. The long name has been changed from **McDonnell Douglas Helicopter Systems | Peten** to **McDonnell Douglas Helicopter Systems | AH-64A Peten**.
    - **Peten (PV264)** short name changed to **AH-64A (PV264)**. The long name has been changed from **McDonnell Douglas Helicopter Systems | Peten (PV264)** to **McDonnell Douglas Helicopter Systems | AH-64A Peten (PV264)**.
    - **Saraph** short name changed to **AH-64D-I**. The long name has been changed from **Boeing Rotorcraft Systems | Saraph** to **Boeing Rotorcraft Systems | AH-64D-I Saraph**.
    - **MD 500/Orev** long name changed from **MD 500/Orev Defender "Lahatut"** to **MD 500/Orev Lahatut**.
    - **Rooivalk Mk1F** renamed to **Rooivalk Mk. 1F**.
    - "Alcione" added to the long name of the **Z.1007bis III** and **Z.1007bis V**.
    - **Alcione** (the ship, not the **Z.1007bis**) renamed to **Alcione (F 544)**. The long name has been changed from **Albatross-class, Alcione F544** to **Albatross-class, Alcione (F 544)**.
    - The short name of the **Sholef** has been changed to the **Sholef V1**.
    - **PBM-5A "Mariner"** renamed to **PBM-5A Mariner**. The short name has been changed to the **PBM-5A**.
    - The **PBM-3** has been moved in the files to match the reorganization of the US air tree. I had forgotten to do this earlier. This has no affect ingame, but does make `units.csv` more organized.
    - "Cobra" added to the long names of the **AH-1F** and **AH-1G**.
    - **Schützenpanzer lang Typ 12-3 mit 105mm Leichtgeschütz M40A1** renamed to **Schützenpanzer lang Typ 12-3 mit 106mm Leichtgeschütz M 40 A1**. The short name has been changed to **SPz 12-3 (LGs M 40 A1).
    - Roundel removed from the **VBCI 2 (MCT-30)**.
    - **M247** given the name "Sergeant York" in its long name.
    - "Cicogna" added to the long names of the **BR.20 BR** and **BR.20M M1**.
    - **Challenger 1** folder changed from **Challenger Mk. 2 / 3** to **Challenger 1, Mk. 2 / 3** to match the names of the vehicles in it.
    - "Moderna" removed from the short name of the **T-72M2 Moderna**.
    - **A-35B** changed to **A-35B-VU**.
    - **TK №106** renamned to **TK No. 106**.

### Weaponry:

- #### Additions:

    - Added the **M401** shell.
    - Added the **M401 (PF)** shell.
    - Added the **Soltam M839** howitzer used by the **Sholef V1**.
    - Added the **305 mm Mk.4 depth charge**.

- #### Changes:

    - Corrected updated file name for the **BGM-71A-3**. Both file name entries are now in `units_weaponry.csv` because I'm not sure if the other one is still being used.
    - The **155 mm Soltam M839 cannon** has been renamed to the **Model 839P**.
    - The caliber and type tag has been added to the **Model 839P** howitzer.
    - Renamed the **305 mm Mk.4 depth charge** to the **305 mm Mk. 4 depth charge**. It'll get a proper rename later but right now it's just to fit with the rest of the mod's formatting.
    - the **HWZ** tag has been changed to **CNN-HWZ**.
    - **Rb 05 A** renamed to **Rb 05A**.

### Modifications:

- #### Additions:

    - Added missing text for the **T-90S**' **Dozer Blade** modification.

- #### Changes:

    - "Hexachloroethane" changed to not be capitalized in the description of the naval **Exhaust smokescrean** modification.
    - Tank modifications rework (all descriptions have been accordingly reworked):
        - **Parts improvement** renamed to **Repair equipment**.
        - **Improved FSE** renamed to **Fire extinguishers**.
        - **Tracks** renamed to **Track maintenance**.
        - **Tires** renamed to **Tire maintainance**.
        - **Suspension** renamed to **Suspension maintainance**.
        - **Filters** renamed to **Filter maintainance**.
        - **Brake System** renamed to **Brake maintainance**.
        - **Transmission** renamed to **Transmission maintainance**.
        - **Engine** renamed to **Engine maintainance**.
        - **Crew Replenishment** renamed to **Crew replenishment**.
        - **Horizontal Drive** renamed to **Horizontal traverse lubrication**.
        - **Adjustment of Fire** renamed to **Gun maintainance**.
        - **Elevation Mechanism** renamed to **Vertical traverse lubrication**.
        - **Rangefinder**: only description reworked
        - **Laser rangefinder**: only description reworked
        - **Laser warning system**: only description reworked
        - **LWS / LR** renamed to **LRF / LWS**.
        - **LWS / LR** renamed to **1V528-1 + 1G46 / TShU-1 + 1-11** (this is specifically the **T-90A**'s laser rangefinder and laser warning recievers).
        - **Artillery Support** renamed to **Artillery support**.
        - **Smoke grenade** renamed to **Smoke grenades**.
        - **TVD** renamed to **Thermal imager**.
        - **NVD** renamed to **Image intensifier**.
        - **ESS** renamed to **Exhaust smokescreen**.
        - **Dozer Blade** renamed to **Entrenching bade**.

## 1.08.64 - 20-07-2024

### Vehicles:

- #### Changes:

    - "Kai" removed from the distance name of the **Ki-108 Kai** to match other vehicles.
    - **Artilleriefährprahm Typ D1, AF 99** changed to **Artilleriefährprahm Typ D 1 | AF 99**.
    - **Artilleriefährprahm Typ D3, AF 128** changed to **Artilleriefährprahm Typ D 3 | AF 128**.
    - **A-4E (AFC 418)** (USA and Israel) changed to **A-4E (AFC 418-II)**. The folder containing the Israeli **A-4E (AFC 418-II)** has been adjusted accordingly.
    - The "AFC" modification has been moved to after the vehicle's name in the long name for the **A-4E (AFC 418-II)** (USA and Israel) and the **A-4E (AFC 482)**.
    - "otsu" changed to "Otsu" in the long name of the **Ki 43-III Otsu**.
    - **Ki-84** changed to **Ki 84-I**.
    - **Ki 10-II (№77 Sentai)** changed to **Ki 10-II (No. 77 Sentai)**.
    - "-I" added to the closer of the 2 distance names for the **Ki 10-I** and **Ki 10-I (No. 1 Sentai)** to match the format of other vehicles.
    - "-II" added to the closer of the 2 distance names for the **Ki 10-II** and **Ki 10-II (No. 77 Sentai)** to match the format of other vehicles.
    - "-II" added to the closer of the 2 distance names for the **Ki 100-II** to match the format of other vehicles.
    - "Otsu" added to the closer of the 2 distance names for the **Ki 102 Otsu** and **Ki 102 Otsu** to match the format of other vehicles.
    - Every Japanese "Ki-" plane (including ones captured by other countries) has been changed from "Ki-" to "Ki " because Japanese writing does not use the "-" character and that appears to be to be a postwar addition in English. This means that, for example, the **Ki-44-I** becomes the **Ki 44-I**. This change has happened to the following vehicles and all folders associated with them:
        - **Ki 43-II** (USA)
        - **Ki 61-Ib** (USA)
        - **Ki 43-III Otsu**
        - **Ki 43-II**
        - **Ki 61-I Hei**
        - **Tada's Ki 61-I Hei**
        - **Ki 61-I Kō**
        - **Ki 61-I Otsu**
        - **Ki 84-I**
        - **Ki 200**
        - **Ki 49-I**
        - **Ki 49-II Kō**
        - **Ki 49-II Otsu**
        - **Ki 49-II Otsu (late)**
        - **Ki 67-I Otsu**
        - **Ki 67-I Kō**
        - **Ki 10-II (No. 77 Sentai)**
        - **Ki 10-I**
        - **Ki 10-I (No. 1 Sentai)**
        - **Ki 10-II**
        - **Ki 45 Kai Kō**
        - **Ki 45 Kai Kō (Tei)**
        - **Ki 45 Otsu**
        - **Ki 45 Hei**
        - **Ki 45 Kai Hei (Tei)**
        - **Ki 45 (Tei)**
        - **Ki 48-II Otsu**
        - **Ki 32**
        - **Ki 96**
        - **Ki 102 Otsu**
        - **Ki 84-I Kō**
        - **Ki 84-I Kō** (China)
        - **Ki 84-I Otsu**
        - **Ki 84-I Hei**
        - **Ki 27 Otsu**
        - **Ki 27 Otsu (No. 4 Sentai)**
        - **Ki 43-I**
        - **Ki 21-Ia**
        - **Ki 44-I**
        - **Ki 44-I (Hikō No. 47 Chūtai)**
        - **Ki 61-I Tei**
        - **Ki 44-II Otsu**
        - **Ki 44-II Hei**
        - **Ki 44-II Hei** (China)
        - **Ki 27 Otsu** (China)
        - **Ki 43-III Kō**
        - **Ki 45 Kai Hei (Tei)** (China)
        - **Ki 61-I Otsu** (China)
        - **Ki 83**
        - **Ki 61-II Kai Kō**
        - **Ki 100-I**
        - **Ki 87**
        - **Ki 94-II**
        - **Ki 21-I Hei**
        - **Ki 100-II**
        - **Ki 109**
        - **Ki 108 Kai**
    - **IS-4M** corrected to have **Ob"yekt 701-6** in its long name. This was done to the tutorial **IS-4M**, but I forgot to do it to the standard tech tree one.
    - **T-2(K)** renamed to **T-2 (late)**
    - **T-2(K) (conversion)** renamed to **T-2 (late) (ADTW)**. It's an annoying story and I don't want to talk about it.

## 1.08.63 - 17-07-2024

### Vehicles:

- #### Changes:

    - **Albatross F543** renamed to **Albatross (F 543)**.
    - **HMS Valhalla** year changed from 1924 to 1922.
    - **Saetta P-494** renamed to **Saetta (P 494)**.
    - **Freccia P-493** renamed to **Freccia (P 493)**.
    - Short name for the **Sparviero** boat has been changed to **Sparviero (P 420)**. The long name has stayed the same.

## 1.08.62 - 17-07-2024

### Vehicles:

- #### Changes:

    - Belgian **F-16A-15OCU-CF** renamed to **F-16A-15-CF**.
    - **Messerschmitt-Bölkow-Blohm BO 105 CB-3, Helikopter 9A** renamed to **Messerschmitt-Bölkow-Blohm | Helikopter 9A**.
    - **BO 105 CB-2 | försökspansarvärnshelikopter med pansarvärnrobotsystemet HeliTOW** renamed to **Messerschmitt-Bölkow-Blohm / Försökscentralen | Helikopter 9A (HeliTOW)**. The short name has been changed to **hkp 9A (HeliTOW)** and its roundel has been removed. This vehicle is a mutant but this is the closest I could get.
    - **Sud-Aviation SE 3130 Alouette II, Helikopter 2** renamed to **Sud-Aviation | Helikopter 2**.
    - The "Fully Modernized Cobra" text has been moved to after the word "Tzefa" in the long name of the Israeli **AH-1S (FMC)**.
    - **Agusta 204B, Helikopter 3C** renamed to **Agusta | Agusta 204B | Helikopter 3C**.
    - The following vehicles have had their manufacturers added:
        - **hkp 3C**
        - **hkp 9A**
        - **hkp 9A (HeliTOW)**
        - **SE 313 B**
        - **SA 316 B**
        - **AH-64A** (Sweden)
    - "A.H. Mk. 1" has been removed from the furthest distance name of the **Lynx A.H. Mk. 1** to match standard formatting for this mod.
    - "A.H. Mk. 1" has been removed from the furthest distance name of the **Scout A.H. Mk. 1** to match standard formatting for this mod.
    - The Argentinian **SK105-A2** has gotten a new roundel.

### Weapons:

- #### Additions:

    - Added missing short text for the **HOT** missile.
    - Added missing text for the **HOT-K3S**.
    - Added missing text for the **UH Tiger**'s and all of the French **Tigre**s' **AIM-92A**.
    - Added missing text for the **Swingfire**'s launcher.
    - Added missing text for the **L37A2** machine gun.
    - Added missing split countermeasure text (this whole split countermeasures thing is a text nightmare lol).
    - Added missing text for the **60 APC (ATM-1)**'s launcher.
    - Added missing text for the **JSW L/52** cannon.
    - Added missing text for the **Type 56** cannon.
    - Added missing text for the **GIAT М693/mod F2** autocannon.
    - Added missing text for the **MIT 12.7 CRC F1** machine gun.
    - Added missing text for the **kan m/41** cannon.
    - Added missing short text for the **BGM-71A3**.
    - Added missing text for the **BTM1** shell.
    - Added text for the new **RVV-AE**. The modification has been added too.
    - The following bombs have had weight and type tags added:
        - **BAFG-230**
        - **BFA-230/2**
        - **BAFG-460**
        - **BFA-460/2**
        - **BAFG-920**
        - **BINC-300**
        - **BAFG-230 (Lizard 2)**
        - **RVV-AE**
    - Added the new default weapon texts for the following missiles:
        - **RVV-AE**
        - **AIM-54A**
        - **AIM-54C**
        - **AIM-7M**
        - **AIM-120B**
        - **R-27R**
        - **R-77**
        - **Skyflash**
        - **AIM-9L**
        - **V4**
        - **AIM-7F**
        - **PL8**
        - **R-27R1**
        - **Matra Super 530D**
        - **MICA-EM**
        - **Rb 71**
        - **Rb 99**
        - **AIM-9M-4**
        - **Python 3**
        - **Derby**

- #### Changes:

    - **BGM-71A3** renamed to **BGM-71A-3**.
    - **DTB-1** renamed to **DTB1**.
    - **230 kg BAFG-230 bomb** renamed to **Bombas Aéreas de Fins Gerais 230**.
    - **230 kg BAF-230/2 ballute-type retarted bomb** renamed to **Bomba com Freio Aerodinâmico 230/2**.
    - **460 kg BAFG-460 bomb** renamed to **Bombas Aéreas de Fins Gerais 460**.
    - **460 kg BAF-460/2 ballute-type retarted bomb** renamed to **Bomba com Freio Aerodinâmico 460/2**.
    - **920 kg BAFG-460 bomb** renamed to **Bombas Aéreas de Fins Gerais 920**.
    - **BINC-300 incendiary bomb** renamed to **Bombas Incendiárias 300**.
    - **BA-FG-230-Lizard-2 guided bomb** renamed to **Bombas Aéreas de Fins Gerais 230 (Lizard 2)**

## 1.08.61 - 07-07-2024

### Vehicles:

- #### Changes:

    - **MiG-23ML** changed from **Izdeliye 23-12** to **Izdeliye 23-12A**. This was supposed to be done in 1.08.60, but there was a typo and I only wrote "12" instead of "12A".

## 1.08.60 - 06-07-2024

Note: I wanted to push this update in a later and more complete state, but I'm about to disappear for 2 weeks so I have to push it now.

### General:

- #### Changes:

    - The format for all countries ingame has been reworked to now display the full English name of the country and, when possible, the name of that country in its native language transliterated to Latin characters. These 2 names are seperated by a slash. The names in the bar in the hangar where you select what country you are playing have remained unchanged, except for **Great Britain** which has been renamed to the **UK** in its short name.
    - The **War Tinder's Lang Mod** text has been changed to **War Tinder's Historical Localization Mod**.

### Vehicles:

- #### Changes:

    - **MiG-23ML** changed from **Izdeliye 23-16** to **Izdeliye 23-12A**.
    - The **Stormer HVM** has been renamed to the **F.V.4333 (HVM)** because **Stormer** is the name of the missile system, not the vehicle.

### Weaponry

- #### Changes:

    - **High explosive obstracle reduction shell** changed to **High explosive obstacle reduction shell**.

### Modifcations:

- #### Changes:

    - Renamed **BLU-1** modification to **BLU-1/B**.
    - **GBU-8/15** modification renamed to **GBU-8/B / 15(V)1/B**.
    - **GBU-38 JDAM** modification renamed to **GBU-38**.
    - **GBU-12** modification renamed to **GBU-12/B**.
    - **GBU-16** modification renamed to **GBU-16/B**.
    - **GBU-24** modification renamed to **GBU-24/B**.
    - **GBU-10** modification renamed to **GBU-10/B**.
    - **GBU-10 / 24** modification renamed to **GBU-10/B / 24/B**.
    - **AGM-123 Skipper** renamed to **AGM-123A**.
    - **Mk. 77 Mod 4** renamed to **Mk 77 Mod 4**.
    - **Mk78** renamed to **Mk 78 Mod 0**.
    - **Mk77 mod 4** renamed to **Mk 77 Mod 4**.
    - **Mk79** renamed to **Mk 79 Mod 1**.

## 1.08.59 - 01-07-2024

### General:

- #### Changes:

    - Changed the color of the "War Tinder's Lang Mod [version]" text to match the color of the text right above it listing how many players are online.

### Vehicles:

- #### Additions:

    - Added **Cadillac Motor Car Division** as the manufacturer for the **M551** and **M551 (M32A1)**.

- #### Changes:

    - The **Torpedo-Schnellboot, Libelle-Klasse, Projekt 131.400** has been renamed to **kleines Torpedoschnellboot Projekt 131 "Libelle" | Nr. 401**. The short name has been adjusted to **Nr. 401** accordingly.
    - Missing **KPz** added to the short name of the **Leopard 2 A7 HU**.
    - The **M4** from the War Thunder Mobile promotion has been changed over to use the **Tank, Medium** nomenclature. This was missed in 1.08.56 when the rest of the M4s were switched over to use this nomenclature.
    - **leichter Kampfpanzer M 41** changed to **leichter Kampfpanzer M 41 G**. The short name was already **M 41 G**, but the "G" was missing in the long name.
    - The long name of the **Project 89.2UR, Bernau (343)** has been changed to **Projekt 89.2 UR, Bernau (343), 1985**. This will probably be changed back at a later date when I do a review of naval formatting as a whole, but for now, it has been changed to fit with the format of all other vessels in the game.
    - The long name of the **Flakträger Krischan der Große (1943)** has been changed to **Flakträger Krischan der Große, 1943**. This will probably be changed back at a later date when I do a review of naval formatting as a whole, but for now, it has been changed to fit with the format of all other vessels in the game.
    - **Panzerjäger I / Sd.Kfz. 251/10** folder renamed to **Pz.Jgr. I / m.S.P.W. D (7,5cm K.)** to match the short names of the vehicles.
    - Seperator removed from the long name of the **Vextra 105** because GIAT Industries named it the **Vextra 105** while the French Army never had a name for it because it never adopted it.
    - **Flugabwehrraketenradwagen 1 A2 Roland auf Lkw 15t mil gl Kat 1A1** renamed to **Flugabwehrraketenradwagen 1 A2 Roland auf Lkw 15t mil gl Kat 1 A1**.
    - The **Super AMX 30** has been corrected to use the **Engin principal de combat** nomenclature. The other **AMX 30**s had it, but the **Super AMX 30** was missing it.

### Weaponry:

- #### Additions:

    - Missing text entires have been added for the following weapons and explosives:
        - **HE-OR** shell type.
        - **SAPHEI-T** round type
        - **Pl-3** HEAT rocket.
        - **Oerlikon Typ 3Z 8Dla** rocket launcher
        - **MILAN** ATGM used on the **Marder 1 A1 (-)** and the **Marder 1 A3**
        - **T140E3 cannon**
        - **M8C machine gun**
        - **6P49MT machine gun**
        - **82 mm M-8 rocket** (there was already text for this in the game but a second text entry for it was missing)
        - **9M113** (there was already text for this in the game but a second text entry for it was missing)
        - **D-126 gun-launcher**
        - **3M7**
        - **50 mm countermeasures** (this is specifically for MAWS because there are like 50 gaijillion text entires for this)
        - **YaK-B machine gun** (a second text entry for this)
        - **PKT machine gun**
        - **TKB-481 machine gun**
        - **FAB-100sv** (the default version of the weapon)
        - **BGM-71** (the **Belgleitpanzer 57** uses a different text entry which was missing)
        - **FIM-92E** (some short name was missing)
        - **HN6** (some short name was missing)
        - **Octol/TNT**
        - **Anti-Tank Guided Missile** (the text for the file `atgm_ke_tank` was missing)
        - **MIM-72A** (text entires already existed for it but one was missing)
        - **Napalm**
        - **7.62 mm FN 60.30 machine gun**
        - **30 mm MK103/38 cannon** (the Zerstörer 45's guns)
    - The **Guided Missile, Air to Air** nomenclature has been added to certain **AIM-9E**, **AIM-9L**, and **AIM-9M-4** text entires that were previously missing it.
    - The following weapons and launchers have had their caliber and weapon type tags added:
        - **FN MAG 60-40**
        - **M37E1**
        - **M134**
        - **M85**
        - **AN/M2** (the cannon, not the machine gun)
        - **LW25**
        - **M139**
        - **M242**
        - **M195**
        - **M197** (both the standard and the one that Gaijin calls the TM197B)
        - **ADEN**
        - **ADEN Mk. 4**
        - **ADEN 25**
        - **LR30**
        - **M4** (the 37 mm one)
        - **M9**
        - **M10**
        - **GAU-4/A**
        - **GAU-13/A**
        - **GAU-19/A**
        - **GAU-12/U**
        - **GAU-8/A**
        - **Mk 11 Mod 0**
        - **Mk 11 Mod 5**
        - **Mk 12 Mod 0**
        - **Mk 12 Mod 3**
        - **M1** (the 40 mm automatic one, not the 6 billion other cannons named **M1**)
        - **M266**
        - **M1** (the 57 mm one, I told you there like 6 billion of them)
        - **M1897A4**
        - **M32** (the gun)
        - **M2** (the 75 mm cannon)
        - **M6**
        - **M3** (the 75 mm one)
        - **T15E1** (the 75 mm cannon on the **XA-38**, not the 90 mm cannon on the **T26E4-1**)
        - **M5**
        - **T13E1**
        - **M3** (the 90 mm one)
        - **M3A1**
        - **M36**
        - **Cannone da 90/50 M3A1**
        - **M41**
        - **PzK M 41**
        - **M54**
        - **T15E1** (the 90 mm one on the **T26E4-1**)
        - **T15E2**
        - **T54**
        - **T208E9**
        - **M4** (the 105 mm howitzer)
        - **T5E1**
        - **T5E2**
        - **T140E2**
        - **T140E3**
        - **XM35**
        - **IMI MG251**
        - **T53**
        - **M81**
        - **M162**
        - **XM150E5**
        - **T7**
        - **M2** (the 155 mm howitzer)
        - **BGM-71** (certain text entires of it were missing it)
        - **BGM-71C**
        - **BGM-71D-5**
        - **Launcher, Tubular, Guided Missile, M220A1**
        - **Launcher, Tubular, Guided Missile, M220A2, Dual Launcher**
        - **Guided Missile System, Aerial-Intercept, M54A2**
        - **FIM-92X** (I'm not really sure why I'm changing an April Fools Day event missile over a year after the event ended)
        - **MGM-166A LOSAT Launch System**
        - **Roland SAM**
        - **Grenade, Launcher, 40mm, M129**
        - **Grenade, Launcher, 40mm, M75**
        - **HVAR**
        - **M8**
        - **Grenade, Launcher, Smoke, M82**
        - **Schnellnebelkerze 39**
        - **11.75-inch AR**
        - **5-inch AR**
        - **Sani-Flush**
        - **AN/M30A1**
        - **AN/M57**
        - **Mk 81 Mod 0**
        - **Mk 81 Mod 1**
        - **AN/M64A1**
        - **Mk 82 Mod 0**
        - **Mk 82 Mod 1 (BSU-49/B)**
        - **Mk 82 Mod 1**
        - **M32** (the bomb)
        - **M117**
        - **JM117**
        - **AN/M65A1**
        - **AN/M65A1 (M129)**
        - **Mk 9 Mod 0**
        - **AN/Mk 33 Mod 0**
        - **Mk 83 Mod 1**
        - **Mk 83 Mod 0**
        - **Mk 13 Mod 0**
        - **AN/Mk 1**
        - **AN/M66A1**
        - **Mk 84 Mod 0**
        - **Mk 84 Mod 1 (BSU-50/B)**
        - **AN/M34** (type tag only because I couldn't find the weight due to it being unused ingame)
        - **M63** (type tag only because I couldn't find the weight due to it being unused ingame)
        - **M118**
        - **AN/M56**
        - **Mk 13 Mod 7**
        - **Mk 13 Mod 3**
        - **Mk 79 Mod 1**
        - **BLU-27/B (finned)**
        - **BLU-1/B**
        - **BLU-10/B** (type tag only because I couldn't find the weight due to it being unused ingame)
        - **BLU-23/B** (type tag only because I couldn't find the weight due to it being unused ingame)
        - **M116A2**
        - **Mk 77 Mod 2**
        - **Mk 77 Mod 4**
        - **Mk 77 Mod 0**
        - **Mk 78 Mod 2**
        - **AS.34**
        - **BK 27**.

- #### Changes:

    - US gun rework (the short names for all of them have been adjusted accordingly):
        - **7.62 mm M37 machine gun** renamed to **Machine Gun, 7.62mm, M37E1**.
        - **7.62 mm M134 Minigun machine gun** renamed to **Machine Gun, 7.62mm, M134**.
        - **12.7 mm M85 machine gun** renamed to **Machine Gun, Caliber .50, M85**.
        - **20 mm AN/M2 cannon** renamed to **Gun, 20mm, Automatic, AN/M2**. This is not the same as the 12.7 mm machine gun that is also named the **AN/M2**. That machine gun was fixed ages ago.
        - **25 mm LW25 cannon** renamed to **Gun, Automatic, 25mm, LW25**.
        - **20 mm M139 cannon** renamed to **Gun, Automatic, 20mm, M139**.
        - **25 mm M242 cannon** renamed to **Gun, Automatic, 25mm, M242**.
        - **20 mm M195 cannon** renamed to **Cannon, 20mm, M195**.
        - **20 mm M197 cannon** renamed to **Cannon, 20mm, M197**.
        - **20 mm TM197B cannon** renamed to **Cannon, 20mm, M197** (**TM197B** is the turret system; **M197** is the gun).
        - **30 mm LR30 cannon** renamed to **LR30**.
        - **37 mm M4 cannon** renamed to **Gun, 37mm, M4**.
        - **37 mm M9 cannon** renamed to **Gun, 37mm, M9**.
        - **105 mm M68 cannon** renamed to **Gun, 105mm, M68** (this is for the M60A1 AOS and the Italian premium M60A1). This was already done for the M68 cannon, but for some unfathomable reason, the M60A1 AOS and the Italian premium M60A1 use a different text entry for the same gun.
        - **37 mm M10 cannon** renamed to **Gun, 37mm, Automatic, M10**.
        - **20 mm GAU-4 cannon** renamed to **Cannon, 20mm, GAU-4/A**.
        - **30 mm GAU-13/A cannon** renamed to **Cannon, 30mm, GAU-13/A**.
        - **12.7 mm GAU-19 machine gun** renamed to **Gun, Automatic, 12.7mm, GAU-19/A**.
        - **25 mm GAU-12/U cannon** renamed to **Cannon, 25mm, GAU-12/U Equalizer**.
        - **25 mm GAU-12U cannon** renamed to **Cannon, 25mm, GAU-12/U Equalizer** (this is the same gun but for the LAV-AD).
        - **20 mm GAU-8/A cannon** renamed to **Cannon, 30mm, GAU-8/A Avenger**.
        - **20 mm Browning-Colt Mk12 Mod 0 cannon** renamed to **Cannon, 20mm, Mk 12 Mod 0**.
        - **20 mm Browning-Colt Mk12 Mod 3 cannon** renamed to **Cannon, 20mm, Mk 12 Mod 3**.
        - **20 mm Mk. 11 cannon** renamed to **Cannon, 20mm, Mk 11 Mod 0**.
        - **20 mm Mk. 11 mod 5 cannon** renamed to **Cannon, 20mm, Mk 11 Mod 5**.
        - **40 mm Dual Automatic Gun M2** renamed to **Gun, 40mm, Automatic, M1**. **M1** is the gun, **M2** is the carriage.
        - **40 mm M266 automatic cannon** renamed to **Gun, Automatic, 40mm, M266**.
        - **57 mm M1 cannon** renamed to **Gun, 57mm, M1**.
        - **75 mm M1897A4 cannon** renamed to **Gun, 75mm, M1897A4**.
        - **75 mm M32 cannon** renamed to **Gun, 75mm, M32**.
        - **75 mm M2 cannon** renamed to **Gun, 75mm, M2**.
        - **75 mm M6 cannon** renamed to **Gun, 75mm, M6**.
        - **75 mm M3 cannon** renamed to **Gun, 75mm, M3**.
        - **75 mm M10 cannon** renamed to **Gun, 75mm, T15E1**. It was put into service as the **M10** but when mounted on the **XA-38** it was still the **T15E1**.
        - **75 mm T13E1 cannon** renamed to **Gun, 75mm, M5**.
        - **75 mm T13E1 cannon** renamed to **Gun, 75mm, T13E1** (there are 2 guns that Gaijin calls the **T13E1**: the actual **T13E1** (this one) and the **M5** which Gaijin has called the T13E1 even though the file name and the real name are both **M5**).
        - **75 mm XM274 cannon** renamed to **Gun, 75mm, XM274**.
        - **90 mm M3 cannon** renamed to **Gun, 90mm, M3**.
        - **90 mm M3A1 cannon** renamed to **Gun, 90mm, M3A1**.
        - **90 mm M36 cannon** renamed to **Gun, 90mm, M36**.
        - **90 mm M41 cannon** renamed to **Gun, 90mm, M41**.
        - **90 mm M54 cannon** renamed to **Gun, 90mm, M54**.
        - **90 mm T15E1 cannon** renamed to **Gun, 90mm, T15E1**.
        - **90 mm T15E2 cannon** renamed to **Gun, 90mm, T15E2**.
        - **90 mm T54 cannon** renamed to **Gun, 90mm, T54**.
        - **90 mm T208E9 cannon** renamed to **Gun, 90mm, T208E9**.
        - **105 mm M4 howitzer** renamed to **Howitzer, 105mm, M4**.
        - **105 mm T5E1 cannon** renamed to **Gun, 105mm, T5E1**.
        - **105 mm T5E2 cannon** renamed to **Gun, 105mm, T5E2**.
        - **105 mm T140E2 cannon** renamed to **Gun, 105mm, T140E2**.
        - **105 mm T140E3 cannon** renamed to **Gun, 105mm, T140E3**.
        - **105 mm XM35 cannon** renamed to **Gun, 105mm, XM35**.
        - **120 mm M58 cannon** renamed to **Gun, 120mm, M58**.
        - **120 mm T53 cannon** renamed to **Gun, 120mm, T53**.
        - **152 mm gun/launcher M81** renamed to **Gun-Launcher, 152mm, M81**.
        - **152 mm M162 gun/launcher** renamed to **Gun-Launcher, 152mm, M162**.
        - **152 mm XM150E5 gun/launcher** renamed to **Gun-Launcher, 152mm, XM150E5**.
        - **155 mm T7 cannon** renamed to **Gun, 155mm, T7**.
        - **75 mm M2 howitzer** renamed to **Howitzer, 75mm, M2**.
    - US missile and rocket rework (the short names for all of them have been adjusted accordingly):
        - **BGM-71 TOW** renamed to **Launcher, Tubular, Guided Missile, M220A1**. This is NOT the **BGM-71 TOW** missile. This is the **Wiesel 1 A2 TOW**'s launcher that Gaijin has called the **BGM-71 TOW** instead of the name of the launcher. The missile has stayed the same.
        - **BGM-71 TOW** renamed to **Launcher, Tubular, Guided Missile, M220A2, Dual Launcher**. This is NOT the **BGM-71 TOW** missile. This is the **M3A3 CFV**'s launcher that Gaijin has called the **BGM-71 TOW** instead of the name of the launcher. The missile has stayed the same.
        - **BGM-71 TOW** renamed to **Launcher, Tubular, Guided Missile, M220A2, Dual Launcher**. This is NOT the **BGM-71 TOW** missile. This is a launcher that Gaijin has called the **BGM-71 TOW** instead of the name of the launcher. The missile has stayed the same. I do not remember what vehicle this launcher is for.
        - **BGM-71B TOW** renamed to **Launcher, Tubular, Guided Missile, M220A1**. This is NOT the **BGM-71B TOW** missile. This is a launcher that Gaijin has called the **BGM-71B TOW** instead of the name of the launcher. The missile has stayed the same. I do not remember what vehicle this launcher is for.
        - **BGM-71 TOW** renamed to **Launcher, Tubular, Guided Missile, M220A1**. This is NOT the **BGM-71 TOW** missile. This is a launcher that Gaijin has called the **BGM-71 TOW** instead of the name of the launcher. The missile has stayed the same. I do not remember what vehicle this launcher is for.
        - **BGM-71C ITOW** renamed to **Launcher, Tubular, Guided Missile, M220A1**. This is NOT the **BGM-71C ITOW** missile. This is a launcher that Gaijin has called the **BGM-71C ITOW** instead of the name of the launcher. The missile has stayed the same. I do not remember what vehicle this launcher is for.
        - **FFAR Mighty Mouse rocket** renamed to **Rocket Motor, 2.75-inch FFAR Mk 4**.
        - **FFAR Mighty Mouse rocket M429** renamed to **Rocket Motor, 2.75-inch FFAR Mk 4, M429**.
        - **FFAR Mighty Mouse rocket M429** renamed to **Rocket Motor, 2.75-inch FFAR Mk 4, M439**.
        - **Zuni Mk32 Mod 0 ATAP rocket** renamed to **Rocket Motor, 5-inch FFAR Mk 32 Mod 0 ATAP**.
        - **Tiny Tim rocket** renamed to **Rocket Motor, 11.75-inch AR**.
        - **AR rocket** renamed to **Rocket Motor, 5-inch AR**
        - **HN-6** renamed to **HN6** to fit with other Chinese designations.
        - **FIM-92 Stinger** renamed to **FIM-92X Stinger** (this is the **FIM-92X** from the mobile infantry event and I'm not really sure why I changed this one).
        - **BGM-71D** renamed to **BGM-71D-5**. The modifications have been adjusted accordingly.
        - The following missiles have been changed to use the **Guided Missile, Surface Attack** nomenclature:
            - **BGM-71C**
            - **BGM-71D-5**
        - **40 mm M129 grenade launcher** renamed to **Grenade, Launcher, 40mm, M129**.
        - **40 mm M75 grenade launcher** renamed to **Grenade, Launcher, 40mm, M75**.
        - **HVAR rocket** renamed to **Rocket Motor, 5-inch HVAR**.
        - **M8 rocket** renamed to **Rocket, 4.5-inch, HE, M8**.
        - **Shilleglagh** has been removed from the name of the **MGM-51B** to match the short names of other missiles. The **MGM-51B** does not have a long name ingame but this is done to match the short name.
        - The following missiles have been changed to the use **Guided Missile, Air to Surface** nomenclature:
            - **AGM-65A**
            - **AGM-65B**
            - **AGM-65D**
            - **AGM-65G**
            - **AGM-65H**
    - US bomb, mine, and torpedo rework (the short names for all of them have been adjusted accordingly):
        - **100 lb AN-M30A1 bomb** renamed to **Bomb, 100lb, GP, AN/M30A1**.
        - **250 lb AN-M57 bomb** renamed to **Bomb, 250lb, GP, AN/M57**.
        - **250 lb LDGP Mk 81 bomb** renamed to **Bomb, 250lb, GP, Mk 81 Mod 0**.
        - **500 lb Mk 81 Snakeye high-drag tail fin retarded bomb** renamed to **Bomb, 250lb, GP, Mk 81 Mod 1 Snakeye**.
        - **300 lb H.E. M31 bomb** renamed to **Bomb, 300lb, Demolition, M31**.
        - **500 lb AN-M64A1 bomb** renamed to **Bomb, 500lb, GP, AN/M64A1**.
        - **500 lb LDGP Mk. 82 bomb** renamed to **Bomb, 500lb, GP, Mk 82 Mod 0**.
        - **500 lb Mk 82 AIR ballute-type retarded bomb** renamed to **Bomb, 500lb, GP, Mk 82 Mod 1 (BSU-49/B)**
        - **500 lb Mk 82 Snakeye high-drag tail fin retarded bomb** renamed to **Bomb, 500lb, GP, Mk 82 Mod 1 Snakeye**.
        - **600 lb H.E. M32 bomb** renamed to **Bomb, 600lb, GP, M32**.
        - **750 lb M117 cone 45 bomb** renamed to **Bomb, 750lb, GP, M117**.
        - **750 lb M117 cone 90 bomb** renamed to **Bomb, 750lb, GP, M117**.
        - **1000 lb AN-M65A1 bomb** renamed to **Bomb, 1000lb, GP, AN/M65A1**.
        - **1000 lb AN-M65A1 Fin M129 bomb** renamed to **Bomb, 1000lb, GP, AN/M65A1 (M129)**.
        - **1000 lb GP Mk9 bomb** renamed to **Bomb, 1000lb, GP, Mk 9 Mod 0**.
        - **1000 lb A.P. AN-MK 33 bomb** renamed to **Bomb, 1000lb, AP, AN/Mk 33 Mod 0**.
        - **1000 lb Mk 83 AIR ballute-type retarded bomb** renamed to **Bomb, 1000lb, GP, Mk 83 Mod 1 Snakeye**.
        - **1000 lb LDGP Mk. 83 bomb** renamed to **Bomb, 1000lb, GP, Mk 83 Mod 0**.
        - **1000 lbs Type A Mark I aircraft laid magnetic mine** renamed to **Mine, Mk 13 Mod 0, Magnetic Induction**.
        - **1600 lb AN-Mk. 1 armor-piercing bomb** renamed to **Bomb, 1600lb, AP, AN/Mk 1**.
        - **2000 lb AN-M66A2 bomb** renamed to **Bomb, 2000lb, GP, AN/M66A1**.
        - **2000 lb LDGP Mk. 84 bomb** renamed to **Bomb, 2000lb, GP, Mk 84 Mod 0**.
        - **2000 lb LDGP Mk. 84 Air bomb** renamed to **Bomb, 2000lb, GP, Mk 84 Mod 1 (BSU-50/B)**.
        - **2000 lb H.E. M34 bomb** renamed to **Bomb, 2000lb, GP, AN/M34**. This bomb doesn't get a weight tag due to me not being able to find its weight because I'm pretty sure nothing ingame actually uses this bomb.
        - **1400 lb A.P. M63 bomb** renamed to **Bomb, 1400lb, AP, M63**. This bomb doesn't get a weight tag due to me not being able to find its weight because I'm pretty sure nothing ingame actually uses this bomb.
        - **3000 lb M118 Demolition bomb** renamed to **Bomb, 3000lb, GP, M118**.
        - **4000 lb AN-M56 bomb** renamed to **Bomb, 4000lb, LC, AN/M56**
        - **Mk. 13-6 Case Torpedo (2216 lbs)** renamed to **Torpedo, 22.5-inch, Mk 13 Mod 7**.
        - **Mk. 13-6 Torpedo (2216 lbs)** renamed to **Torpedo, 22.5-inch, Mk 13 Mod 3**.
        - **1000 lb Mk. 79 Mod 1 incendiary bomb** renamed to **Bomb, 1000lb, Fire, Mk 79 Mod 1**.
        - **BLU-27/B incendiary bomb** renamed to **Bomb, 750lb, Fire, BLU-27/B (finned)**.
        - **BLU-1/B incendiary bomb** renamed to **Bomb, 750lb, Fire, BLU-1/B**.
        - **BLU-10/B incendiary bomb** renamed to **Bomb, 250lb, Fire, BLU-10/B**. This bomb doesn't get a weight tag due to me not being able to find its weight because I'm pretty sure nothing ingame actually uses this bomb.
        - **BLU-23/B incendiary bomb** renamed to **Bomb, 500lb, Fire, BLU-23/B**. This bomb doesn't get a weight tag due to me not being able to find its weight because I'm pretty sure nothing ingame actually uses this bomb.
        - **Mk. 77 mod 2 incendiary bomb** renamed to **Bomb, 500lb, Fire, Mk 77 Mod 2**.
        - **Mk. 77 mod 4 incendiary bomb** renamed to **Bomb, 500lb, Fire, Mk 77 Mod 4**.
        - **Mk. 78 incendiary bomb** renamed to **Bomb, 750lb, Fire, Mk 78 Mod 2**.
    - **Mk. 77 mod 0 incendiary bomb** renamed to **Bomb, 500lb, Fire, Mk 77 Mod 0**.
    - **M116A2 incendiary bomb** renamed to **Bomb, 750lb, Fire, M116A2**.
    - **750 lb JM117 cone 45 bomb** renamed to **Bomb, 750lb, GP, JM117**.
    - **66 mm smoke grenade launcher** renamed to **Grenade, Launcher, Smoke, M82** (this is the American 66 mm one because there are like a billion of them).
    - **90 mm M41 cannon** renamed to **PzK M 41** (this is the German **M41** cannon, not the American one which has renamed to the American designation)
    - Corrected the **FAB-250M-54**'s weight class from 500 kg to 250 kg. This is not its weight tag. It does not have that yet. This is the way Gaijin formats weights.
    - **Smoke grenade launcher** renanmed to **Schnellnebelkerze 39** (this is the German 91 mm smoke grenade).
    - **27 mm Mauser BK27** renamed to **BK 27**.

### Modifications:

- #### Changes:

    - The names and tooltips for the **Mk. II year 1942** and **Mk. II year 1943** modifications have been reworked to be **Hispano Mk. II (1942)** and **Hispano Mk. II (1943)** in order to be more understandable and to clarify in the name that both are modifications of the **Hispano Mk. II**.
    - The following modification names have been reworked to align with the US weapon review:
        - **Mk81** renamed to **Mk 81 Mod 0**.
        - **Mk82** renamed to **Mk 82 Mod 0**.
        - **Mk83** renamed to **Mk 83 Mod 0**.
        - **Mk84** renamed to **Mk 84 Mod 0**.
        - **AN-M57A1 BOX** renamed to **AN/M57**.
        - **AN-M64A1 BOX** renamed to **AN/M64A1**.
        - **M83** renamed to **Mk 83 Mod 0**.
        - **M83-2** renamed to **Mk 83 Mod 0 (x4)**.
        - **Mk. 13 Mod 0** renamed to **Mk 13 Mod 0**.
        - **M64** renamed to **AN/M64A1**.
        - **M82** renamed to **Mk 82 Mod 0**.
        - **M82-2** renamed to **Mk 82 Mod 0 (x4)**.
        - **Mk118** renamed to **M118**.
        - **AN-M56** renamed to **AN/M56**.
    - Descriptions have been reworked for the following modifications:
        - **LAU-3/A**
        - **JLAU-3/A**
        - **Mk 81 Mod 0**
        - **Mk 82 Mod 0**
        - **Mk 83 Mod 0**
        - **Mk 84 Mod 0**
        - **M117**
        - **AN/M57**
        - **AN/M64A1**
        - **Mk 83 Mod 0 (x4)**
        - **Mk 13 Mod 0**
        - **Mk 82 Mod 0 (x4)**
        - **M118**
        - **AN/M56**

## 1.08.58 - 25-06-2024

### Vehicles:

- #### Additions:

    - Added **SEPECAT** as manufacturer and **SEPECAT Jaguar A** as the manufacturer and manufacturer's name for the vehicle for the **Jaguar A** nuclear bombers, as well as to the standard **Jaguar A**, the **Jagaur E**, **Jaguar G.R. Mk. 1**, **Jaguar G.R. Mk. 1B**, and only as the manufacturer's name for the vehicle for the **Jaguar IS (DARIN II)**.
    - Added **SEPECAT / Hindustan Aeronautics Limited** as the manufacturer for the **Jaguar IS (DARIN II)**.
    - Added **Avions Marcel Dassault-Breguet Aviation / Dornier Flugzeugwerke** as the manufacturer for the **Alpha Jet A** and **Alpha Jet E**.
    - **4,7cm Pa.K. 36(t) (Sfl.) auf Fahrgestell Panzerkampfwagen I (II Serie)** added as alternate name in the long name for the **Panzerjäger I**.
    - Added **Douglas Aircraft Company** as the manufacturer and **Douglass DB-7** as the manufacturer's name for the vehicle for the following vehicles:
        - **Havoc Mk. I**
        - **Boston Mk. I**
        - **DB-7**

- #### Changes:

    - Reorganized all of rank 1 of the German ground tree. This does not affect anything ingame and is purely a change within `units.csv` for better organization.
    - Moved the location of the text entries for the tutorial version of the **M4A2 (76) W**. This does not affect anything ingame and is purely a change within `units.csv` for better organization.
    - Changed the **Flakpanzer I A**'s name to **Pz.Kpfw. I A (2cm Fla.K. 38)**. The long name has been adjusted accordingly.
    - Changed the **Flakpanzer 38**'s name to **Flak.Pz. 38** to match up with other German vehicles
    - Changed the folder name for the **Pz.Kpfw. I A (2cm Fla.K. 38)** and **Flak.Pz. 38** to reflect their new names.
    - Changed the folder name for the **Marder / StuG III** folder to **Marder III / StuG III A** to specify the variants.
    - Changed the **F-100D-65-NA**'s name to **F-100D-66-NA**.
    - Changed the **F-100A-15-NA**'s name to **F-100A-16-NA**.
    - Changed the **F-100F-6-NA**'s name to **F-100F-6-NA**.
    - Changed the **F-100D-35-NH**'s name to **F-100D-10-NA**.
    - **Panzeräger I** short name changed to **Pz.Jgr. I** to match the format of other German WWII ground vehicles.
    - Corrected the Chinese **PB4Y-2** to the **P4Y-2** to reflect the year that the ROC obtained it.
    - **F-47D-23 / 30** changed to **P-47D-23 / F-47D-30**.
    - The following vehicles have had their roundels removed due to their names not being the same as any other country's name for them or for them being entirely unique:
        - **Boomerang Mk. I**
        - **Boomerang Mk. II**
        - **Wirriway Mk. I**
        - **Hellcat F. Mk. II**
        - **Havoc Mk. I**
        - **Boston Mk. I**
        - **Avenger T.R. Mk. II**
        - **Catalina Mk. IIIa**
        - **Hudson Mk. V**
        - **Corsair F. Mk. II**
    - Changed the **Ki-44-I 34**'s name to **Ki-44-I (Hikō No. 47 Chūtai)**. The long name has been adjusted accordingly.
    - Minor French aircraft rework:
        - Corrected the French **PB4Y-2** to the **PB4Y-2S**.
        - **M.B.162**'s name changed to **M.B.162.01** to reflect its prototype status.
        - **Potez 630**'s name changed to **Potez 630.01** to reflect its prototype status.
        - **Potez 631**'s name changed to **Potez 631.01** to reflect its prototype status.
        - **Potez 633**'s name changed to **Potez 633.01** to reflect its prototype status.
        - **M.B.157**'s name changed to **M.B.157-C1**.
        - **M.B.152C1**'s name changed to **M.B.152-C1**.
        - **M.S.405C1**'s name changed to **M.S.405-C1**.
        - **M.S.406C1**'s name changed to **M.S.406-C1**.
        - **M.S.410**'s name changed to **M.S.410-C1**.
        - **VB.10C-1**'s name changed to **VB 10-C1**.
        - **VB.10-02**'s name changed to **VB 10-02**.
        - **V.G.33C-1**'s name changed to **VG 33-C1**.
        - **C.R.174C1**'s name changd to **CR.174-C1**.
        - **H-75A-1**'s name changed to **H75-C1 (1ère série)**.
        - **H-75A-4**'s name changed to **H75-C1 (4ème série)**.
        - The name of the **H-75A-1 / 4** folder has been changed to reflect the new names of the vehicles in it.
        - **Mirage 4000**'s short name changed to **Mirage 4000 (1986)**. This change already existed in the long name, but has now been applied to the short name.
    - **DB-7**'s name changed to **DB-7 B-3** to match its French designation because it is a French vehicle. It has also had an additional French roundel added to reflect it being a vehicle that, if in the French tree, would have a roundel attached, in addition to it being a French vehicle in the British tree. This means it now has 2 roundels.
    - **Merkava Mk. 3B** changed to **Merkava Mk. 3 Ramaqh**.
    - **Namer (RCWS-30)**'s long name changed to **Nagmash Merkava (RCWS-30)**. The short name has remained the same.

- #### Bug fixes:

    - Fixed a missing space before the slash in the **Pz.Kpfw. 38 (t) F / n.A.** folder.
    - Corrected the order of the variants listed in the **Pz.Kpfw. III E / B**. Previously the B and E were switched which does not reflect the order of the vehicles in the folder.

### Weaponry:

- #### Additions:

    - The following weapons have had their caliber and weapon type tags added:
        - **JM61-RFS**
        - **JM61-M**

- #### Changes:

    - The **PG 02**'s default gun has been changed from **20 mm rotary cannon JM61** to **20 mm Machine Gun, JM61-RFS**.
    - The **PG 02**'s lower fire rate gun that can be gotten through a modification has been changed from **20 mm rotary cannon JM61** to **20 mm Machine Gun, JM61-M**. The modification has been changed accordingly.

### Modifications:

- #### Changes:

    - The names and tooltips of all naval modifications, excluding specific weapon and ammunition types, have been reworked.

## 1.08.57 - 24-06-2024

### Vehicles:

- #### Changes:

    - Changed the **J11A**'s name to the **J11A (MLU)**.

### Weaponry:

- #### Changes:

    - The **LKk/42**'s long name has been changed to the **12,70 mm LentoKonekivääri m/42**. The short name has been adjusted to **12,70 LKk/42**.
    - The **FN-Browning M.36 No.3** used on the **FRm sarja I** and **FR-76 (1937)** has had its name changed to the **7,70 mm LentoKonekivääri m/36**. Its short name has beeen adjusted to **7,70 LKk/36**.
    - The following weapons have had their caliber and weapon type tags added:
        - **Hispano Mk. I**
        - **Hispano Mk. II**
        - **Hispano Mk. V**
        - **12,70 LKk/42**
        - **7,70 LKk/36**
        - **FN-Browning M.36 No.3**
        - **FN-Browning M.36 No.4**

## 1.08.56 - 22-06-2024

### Vehicles:

- #### Changes:

    - **F-47D-23 / 30** folder changed to **P / F-47**.
    - **M4A3E2** name changed to **M4A3E2 (75) W**.
    - The following vehicles have been changed to use the **Tank, Light** nomenclature in their long name:
        - **M5A1**
        - **M5A1 (Twitch Drop)**
        - **M5A1 (China)**
        - **M3A3 (China)**
        - **M3A3 (1st PTG)**
    - The following vehicles have been changed to use the **Tank, Medium** nomenclature in their long name:
        - **M4A1**
        - **M4**
        - **M4A2**
        - **M4A3 (105) HVSS**
        - **M4A1 (76) W**
        - **M4A2 (76) W**
        - **M4A2 (76) W (tutorial)**
        - **M4A3E8 (76) W HVSS**
        - **M4A3E2 (75) W**
        - **M4 (M3)**
        - **M4A3E2 (76) W**
        - **M4A3E2 (76) W (37th T.Bat.)**
        - **M4A2 (1944)**
            - Note: this vehicle is unused and will likely never be added
        - **M4A4 (China)**
        - **M4A4 (1st PTG)**
        - **M4A1 (75) W**
        - **M4A3E8 (76) W HVSS** (Japan)
    - The following vehicles have been changed to use the **Tank, Heavy** nomenclature in their long name:
        - **M6A1**
        - **M6A2E1-1**
        - **T1E1**
    - **2A6M4** added as alternate name in the long name of the **ZSU-23-4M4**.
    - **2A6** added as alternate name in the long name of the **ZSU-23-4**.
    - The French **Medium Tank M4A3 (105) HVSS Sherman** has been changed to **Char moyen M4A3 (105) HVSS Sherman**.
    - **Sherman M4A1 tourelle FL10** changed to **Char moyen M4A1 Sherman (tourelle FL 10)**.
    - The French **Assault Tank M4A3E2 Jumbo** has been changed to **Char d'assaut M4A3E2 (75) W**.
    - **Vultee Aircraft / Central Aircraft Manufacturing Company** added as the manufacturer for the **V-11-G** and **V-12-D**.
    - **V-11-G** and **V-12-D** changed in their long names to **Vultee V-11-G** and **Vultee V-12-D** respectively to reflect **V-11-G** and **V-12-D** being Vultee's names for the aircraft.
    - **"Type 58"** nickname for the **T-34-85 (1960s)** moved to after the vehicle name as a nickname for the whole vehicle, instead of inside the parentheses with "1960s" where it used to be.

### Weaponry:

- #### Additions:

    - The following bombs have been changed to use the **Bomb, Guided** nomenclature in their long name:
        - **GBU-12/B**
        - **GBU-16/B**
        - **GBU-10/B**
        - **GBU-24/B**
        - **GBU-15(V)1/B**
        - **GBU-15(V)2/B**
        - **GBU-8/B**
        - **GBU-38 JDAM**
    - **Guided Missile, Air to Surface** nomenclature added to the long name of the **AGM-123**.

- #### Changes:

    - The following bombs have had their weight tags corrected to match their ingame weight:
        - **KAB-500Kr**
        - **KAB-500Kr-E**
        - **KAB-500L-F-E**
        - **KAB-1500Kr**
        - **AGM-62A**
        - **AGM-62A ER**
    - The following bombs have had their weight tags switched over from pounds to kilograms to universalize the weight tag system:
        - **GBU-16/B**
        - **GBU-24/B**
        - **GBU-15(V)1/B**
        - **GBU-15(V)2/B**
        - **GBU-8/B**
        - **GBU-38 JDAM**
    - **AGM-123 Skipper** renamed to the **AGM-123A Skipper II**.
    - Weapon type tag of the **AGM-123A** changed from **BMB-LG-RKT** to **AGM-LG**.
    - **1000-фн Mk.13 №117**'s name changed to **1000 lb Mk. 13 No. 117**.
    - The **Drop tank «Hindenburg» (495 gal)** has been renamed to the **2250 Litre External Fuel Tank** as part of the project to give all fuel tanks their correct names. Fuel tank names are extremely hard to find so this is a very slow project.
    - **MIM146** corrected to **MIM-146A**. The launcher has been corrected too.
    - The weapon type tag of the **V4 Radar Darter** has been corrected. Previously there was a typo in the closing color tag which made the entire stat card of the missile orange instead of just the weapon type tag.
    - **QJC88A machine gun** renamed to **QJC88A 12.7mm Vehicle Anti-Aircraft Machine Gun**.
    - **Type 86 machine gun** renamed to **QJT86 7.62mm Vehicle Machine Gun**.
    - **SA45 cannon** renamed to **Canon de 90mm SA 45**.
    - **SA47 cannon** renamed to **Canon de 90mm SA 47**.
    - **SA 49 cannon** renamed to **Canon de 75mm SA 49**.
    - **SA 50 L/57 cannon** renamed to **Canon de 75mm SA 50 L/57**.
### Modifications:

- #### Changes:

    - **GBU-8** renamed to **GBU-8/B**.
