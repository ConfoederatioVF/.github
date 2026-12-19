# Stadestér

Last updated: **16 December 2026**

Individual Stadestér datasets are listed by version, i.e. Stadestér 1.0, 1.1, 2.0.

1.0 represents the release version of Stadestér. The first number of each database version qualitative expansions in the types of data presented (i.e. new variables), whilst changes in the second number represent any quantiative changes or expansions of existing fields. A third digit is reserved for any changes made that is not directly related to the data presented where applicable, i.e. 1.0.1.

Populations are generally modelled from 3000BC to 2025AD at yearly resolution; area/density/RNI are only modelled from 1800AD onwards. Consider using [Velkscala](https://datavault.confoederatio.org/s/44Pfgt7ya8wE77b) for urban area/density prior to 1800AD if you require it; you can find such information within its `population_density/` and `landuse/` folders in raster form.

## Associated Datasets.

For socioeconomic researchers, the following open datasets may also prove valuable:

1. Stadestér (Cities, part of Velkscala) | [Datavault (All versions)](https://datavault.confoederatio.org/s/QcXSrmcA7qYSmR6)
2. Velkscala (Demographics) | [Datavault (1.0)](https://datavault.confoederatio.org/s/44Pfgt7ya8wE77b) | [Viscount (Internal Demographic Research)](https://datavault.confoederatio.org/s/KQGzFH3xmYpcAXC)
3. Eoscala (Economics) | [Datavault (1.5)](https://datavault.confoederatio.org/s/2Kytdej7ABpw4rr) 
4. Atlas (Polities) | [Datavault (1.0)](https://datavault.confoederatio.org/s/rPntqXwCxzXg4Bk)

## Stadestér 1.0

Contains 41.214 settlements (3000BC-2025AD). See <https://doi.org/10.5281/zenodo.17180328> for more information on Stadestér 1.0 usage.

## Stadestér 1.1

Contains 81.021 settlements (3700BC-2025AD), with JSON data structures for base/extended files. Satellite data refers to the use of [GHS-POP](https://human-settlement.emergency.copernicus.eu/ghs_pop.php)/[GHS-UCDB](https://doi.org/10.1038/s41597-023-02691-1) modelling.

<details>
<summary>`stadester_1.1_base.json` - Contains base Stadestér cities without satellite data.</summary>
  
`<city_name>-<country_name>`: Object

- `.name`: string
- `.other_names`: string\[\]
- `.population`: Object
  - `<year>`: number
- `.coords`: number\[lat, lng\]
- `.country`: string
- `.key`: string
- `.original_names`: string\[\]
- `.type`: string - The original source this city came from.

</details>
<details>
<summary>`stadester_1.1_extended.json` - Contains Stadestér cities plus satellite data.</summary>
  
`stadester/ghsl-<city_name>-<country_name>`: Object

- `.name`: string
- `.population`: Object
  - `<year>`: number
- `.coords`: number\[lat, lng\]
- `.country`: string
- `.key`: string
- `.original_names`: string\[\]
- `.type`: string - The original source this city came from.
- Extra fields:
- `.area`: Object
  - `<year>`: number
- `.centre_density`: Object - Estimated density at city centre.
  - `<year>`: number
- `.density`: Object
  - `<year>`: number
- `.radial_buffers`: Object
  - `<year>`: number\[\] - In 5-arcmin gridcells, estimated dropoffs in ihb/gridcell, based off radial distance.
- `.rni`: Object - Rate of Natural Increase.
  - `<year>`: number
- `.region`: string - The Eoscala region the city belongs to.
- `.pixel_coords`: number\[\] - X, Y coords on a Cartesian plane, assuming 4320×2160 WGS84 Equirectangular.
- `.source`: string - IDs delimited by semicolon.
- `.colour`: number\[\] - The R, G, B colour for the given region.

</details>
### City Metadata.

Rich metadata can also be included for individual cities. Note that the use of `<state_id>` implies the `.state_id` field from [Atlas 1.0 (De Facto)](https://datavault.confoederatio.org/s/rPntqXwCxzXg4Bk). City metadata is contained in `city_metadata.json` starting from Stadestér 1.1 forwards.

Metadata is meant to function as an injected layer, with Stadestér Objects being mapped onto `city_metadata.json` spatially, i.e. via nearest distance. It is formatted as an Object\[\] in JSON terms.

- `.name`: string
- `.coords`: number\[lng, lat\]
- `.historical_names`: Object\[\]:
  - `[n]`: Object:
    - `.date`: string - Formatted as `yyyy.mm.dd`, negative years represent BC.
    - `.name`: string - The historical name of the city at this date.
- `.capital`: Object
  - `<yyyy.mm.dd>`: number|null - Where the value is the same as `<state_id>` from Atlas 0.6b Detailed. If the value is null, the city stops being a capital at that date.

### Extended Fields.

Angel, Clark, and Eoscala all use different regions. Note that `.region` is the same as Eoscala regions. These regions are defined as follows for statistical and modelling purposes:

`.angel_region`: east_asia, eu_and_japan, latin_america, lrdc, mena, sub_saharan_africa

`.clark_region`: anglo_settler, eu_and_east_asia, global_south, socialist_world

`.region`: central_asia, eastasia, eastern_europe_and_russia, europe, indian_subcontinent, latin_america, maghreb_egypt, middle_east, northern_america, oceania, southeast_asia, sub_saharan_africa.

### State-centred Metadata (Capital Cities):

Data structured around individual `<state_id>` values are available in the `/capital_cities/` folder and are structured as follows.

`acapital_states.json`: Object\[n\]:

- `.state_id`: number
- `.name`: string
- `.reason`: string - The reason why the polity is listed as an acapital state.

`chunk_<#>.txt`: 

```
# Format:
#   STATE: [ID] Name (start_date -> stop_date) [fill: #HEX]
#   STATUS: CAPITAL | ACAPITAL
#   TIMELINE: (for CAPITAL)
#     <y.m.d> start_date -> <y.m.d> stop_date: City Name [city_key]
#   REASON: (for ACAPITAL) Reason for acapital status
```

Example of individual entry:

```
STATE: [7573] Vijayanagara Empire (1336.1.1 -> 1647.1.1) [fill: #4E825E]
STATUS: CAPITAL
TIMELINE:
  1336.1.1 -> 1565.1.26: Hampi
  1565.1.26 -> 1592.1.1: Penukonda
  1592.1.1 -> 1646.1.1: Chandragiri
---
```

Because historical names are already encoded in `city_metadata.json` via nearest-coordinate name timelines, capital city chunks utilise consistent Stadestér keys, which reflect the names such cities had at their peak population.

### Source Maps.

To prevent duplication, Stadestér relies on the source map contained in `stadester_sources.json`, which lists maps numeric `.source` IDs to citations.

# Stadestér 2.0

See [Operation VISCOUNT](https://datavault.confoederatio.org/s/imczHJFK6H2Pp4N) for more information on in-progress research.

![Demographic macro-regions in VISCOUNT.](.attachments.114470/image.png)

**Stadestér 2.0** is split up into 14 different macro-regional models for assessing both population substratas as well as settlement gazetteers. It was assembled via the recursive scrape of every archaeological registry, gazetteer, HGIS dataset, and paper on population studies publicly accessible to the internet.

Automated literature reviews were scheduled per region, each focusing on an initial spatiotemporal kernel and any population changes within it. A mirror settlement gazetteer was also constructed for each kernel and continuously enriched. These literature reviews can be viewed as part of CRD’s internal journal, [*Intellte*](https://intellte.confoederatio.org/).

In addition, Stadestér 2.0 operates on a continuous integration/continuous deployment (CI/CD) model to Dataview, allowing for the rapid release of new settlement population estimates as the field progresses, making it qualitatively different to prior versions. Settlement numbers typically fluctuate between 1-2M+ depending on cutoff.

The JSON scheme is equivalent to that of `stadester_1.1_extended.json`.

## Macro-Regions:

The following lists the Table of Contents for all VISCOUNT macro-regions.

<details>
<summary>1\. CENTAUR/CENTAUR-II: (Northern America)</summary>
 1. Pre-Columbian Northern Cascadia and Alaska
 2. Pre-Columbian Northern Canada
 3. Pre-Columbian Prairies
 4. Pre-Columbian Hudson Bay
 5. Pre-Columbian Saint Lawrence
 6. Pre-Columbian Maritimes
 7. United States Separated by Hydrological Unit, per Kelly et al.:
     1. Upper Colorado
     2. Extreme Northern Plains
     3. Northern Plains
     4. Arizona
     5. Great Basin
     6. Upper Mississippi
     7. Rio Grande
     8. Cumberland
     9. Southeast
    10. Lower Mississippi
    11. Southern Plains
    12. Ohio River
    13. New England
    14. Central Plains
    15. Mid-Atlantic
    16. Great Lakes
    17. California
    18. Northwest
 8. Pre-Annexation Hawai'i and American Polynesia
 9. Colonial America until the Seven Years' War
10. Colonial America until 1783
11. Colonial Canada until the Seven Years' War
12. Colonial Canada until Canadian Confederation
13. Canada after Confederation
14. United States after Independence

</details>
<details>
<summary>2\. POLARIS: Eastern Europe and Russia</summary>
 1. Migration Period
 2. Tsardom of Russia
 3. Early Imperial Russia
 4. Late Imperial Russia
 5. Russian Civil War
 6. Soviet Union (Lenin to Stalin)
 7. Soviet Union (post-Stalin)
 8. Post-Soviet Space
 9. COVID-19 and the Russian Invasion of Ukraine
10. Chernigov and Novgorod-Seversk
11. Galicia & Volhynia
12. Kiev & Pereyaslavl
13. Polotsk, Turov, & Belarusian Rus’
14. Crimea
15. Wild Fields & Budjak
16. Russian Core Principalities
17. Chechnya & Ingushetia
18. Circassia and Ciscaucasia
19. Dagestan
20. Lower Volga
21. Pontic Steppe
22. Western Siberia
23. Eastern & Pacific Siberia

</details>
<details>
<summary>3\. PRETA: Brazil, Bolivia, Guyanas, Paraguay, and the Amazon Basin</summary>
 1. Pre-Columbian Eastern Amazon Basin
 2. Pre-Columbian Western Amazon Basin
 3. Pre-Columbian North-Eastern Brazil, Non-Amazon
 4. Pre-Columbian Southern Brazil, Non-Amazon
 5. Pre-Columbian Guyana (Guyana, Suriname, and French Guiana)
 6. Colonial Brazil
 7. Colonial Guyana (Guyana, Suriname, and French Guiana)
 8. Colonial Paraguay
 9. Colonial Spanish Amazon (Parts of Colombia, Peru, and Bolivia)
10. Brazil after Independence
11. Bolivia after Independence
12. Paraguay after Independence
13. Guyana, Suriname, and French Guiana post-1815

</details>
<details>
<summary>4\. JADE: China and Mongolia</summary>
 1. Steppe Prehistory and Nomadic Empires
 2. Mongol Empire and Qing Mongolia
 3. Pre-Qin to Northern/Southern Dynasties
 4. Sui Tang and Five Dynasties
 5. Liao, Song, Jin, and Yuan
 6. Ming Dynasty
 7. Qing Dynasty
 8. Republican and Transitional Era
 9. Mongolia after 1912
10. China since 1949

</details>
<details>
<summary>5\. INDUS: South Asia</summary>
 1. Indus Valley Civilisation
 2. Vedic Period
 3. Greco-Roman Settlements and Trading Posts in Early Modern India
 4. Mahajanapadas
 5. Nanda Empire
 6. Maurya Empire
 7. Gupta Empire and the Later Guptas
 8. Northern India until the Ghurid Empire
 9. Sultanate of Delhi and Successor States
10. Mughal Empire, Vijayanagara, and the Maratha Empire
11. Colonial Settlements and Trading Posts in Early Modern India
12. Tamil Nadu and Kerala up to the Tamilakam
13. Tamil Nadu and Kerala until the Mughal Empire
14. Tamil Nadu and Kerala between the Mughal Empire and the British Raj
15. Sri Lanka and the Maldives until British Rule
16. Pakistan until British Rule
17. Nepal until British Rule
18. British Rule in India from Plassey to the Indian Rebellion of 1857
19. British Rule in India from the Indian Rebellion to Partition
20. India after Independence
21. Bangladesh after Independence
22. Nepal and Ceylon after Independence
23. Indo-Pakistani Conflicts and the Bangladesh Liberation War
24. Sri Lankan Civil War

</details>
<details>
<summary>6\. CASTLE: Korea and Japan</summary>
 1. Prehistoric and Food-Gathering Korea and Japan (Including Jomon Japan and Pre-Agricultural Ainu)
 2. Yayoi and Kofun Japan up to the Emergence of the Japanese State (c. 250 BC-AD 650)
 3. Gojoseon, Chinese Commanderies, and the Three Kingdoms of Korea (up to AD 668)
 4. Unified Silla and Goryeo Korea (668-1392, Including the Mongol Conquest)
 5. Nara, Heian, and Feudal Japan up to Tokugawa Isolation (650-1603)
 6. Joseon Korea up to Japanese Annexation (1392-1910, Including 16th-17th Century Japanese and Manchu Invasions)
 7. Tokugawa (Edo) Japan, the Ryukyu Kingdom, and Ezo/Hokkaido (1603-1868)
 8. Meiji Restoration and Imperial Japan until 1945 (1868-1945, Including Hokkaido Colonisation and Second World War Losses)
 9. Korea under Japanese Occupation (1905-1945)
10. Korean Division and the Korean War (1945-1953)
11. Japan after 1945 (Census)
12. South Korea after 1953 (Census)
13. North Korea after 1953

</details>
<details>
<summary>7\. MANDALA: Southeast Asia excluding West Papua</summary>
 1. Prehistoric Mainland and Insular South-East Asia (Proto-Melanesian, Indigenous Forager, and Austronesian/Malay Dispersals)
 2. Early Mainland Kingdoms: Pyu, Mon, and Pagan Burma (to the 13th Century)
 3. Early Mainland Kingdoms: Funan, Chenla, Champa, and the Khmer Empire (to the Decline of Angkor)
 4. Early Vietnam and Dai Viet up to French Intervention (Including Chinese Rule and Southward Expansion to 1862)
 5. Early Tai Principalities, Sukhothai, and Ayutthaya Thailand (Including Laotian Principalities to 1769)
 6. Maritime Hindu-Buddhist Empires: Srivijaya, Majapahit, and Early Java and Sumatra (to c. 1500)
 7. Pre-Colonial Sultanates of the Malay Archipelago and Pre-Spanish Philippines (Malacca, Aceh, Mataram, Brunei, Tidor/Ternate, Sulu, and Mindanao)
 8. Konbaung Dynasty and British Colonial Burma (1752-1948)
 9. Rattanakosin Siam (Thailand) from 1769 to 1945
10. French Indo-China (Vietnam, Cambodia, and Laos, 1862-1954)
11. Dutch East Indies (Indonesia Less West New Guinea, VOC Era to 1949)
12. British Malaya, Singapore, North Borneo, Sarawak, and Brunei (to 1957/1963/1984)
13. Spanish and American Philippines (1565-1946)
14. Portuguese Timor (to 1975)
15. Burma (Myanmar) after Independence (1948-present)
16. Thailand after 1945 (Census)
17. Vietnam, Laos, and Cambodia during the Indochina and Vietnam Wars (1945-1975)
18. Vietnam, Laos, and Cambodia after 1975
19. Indonesia (Less West New Guinea) after Independence (Census)
20. Malaysia, Singapore, and Brunei after Independence (Census)
21. The Philippines after Independence (Census)
22. East Timor (Timor-Leste) post-1975

</details>
<details>
<summary>8\. SARAY: Central Asia/Turkestan, including Afghanistan</summary>
1. Prehistoric Central Asian Steppe and Oases (Neolithic Oasis Farmers and Early Steppe Groups to c. 1000 BC)
2. Scythian/Saka Pastoralists and Classical Oasis States (Sogdiana, Bactria, and Khwarazm, c. 1000 BC-AD 500)
3. Turkic Migrations and Islamisation of Turan and Transoxiana (AD 500-1219)
4. Mongol Conquest and Timurid Central Asia (1219-1500)
5. Uzbek Khanates (Bukhara, Khiva, and Kokand) and Kazakh Steppe Hordes until the Russian Conquest (1500-late 19th Century)
6. Russian Conquest, Imperial Turkestan, and the Steppe Governorates (late 19th Century-1917, Including the Bukhara and Khiva Protectorates)
7. Russian Civil War, Basmachi Revolt, and Early Soviet Central Asia (1917-1945)
8. Post-War Soviet Central Asian Republics (Kazakh, Uzbek, Kyrgyz, Turkmen, and Tajik SSRs, 1945-1991) (Census)
9. Post-Soviet Central Asia (Kazakhstan, Uzbekistan, Turkmenistan, Kyrgyzstan, and Tajikistan after 1991) (Census)

</details>
<details>
<summary>9\. HANDBOOK: MENA, Cyprus, and Transcaucasia</summary>
 1. Prehistoric and Neolithic Near East, Nile Valley, Iran, Afghanistan, and North Africa
 2. Ancient Mesopotamia (Sumer, Akkad, Babylonia, and Assyria to 539 BC)
 3. Pharaonic Egypt (Old, Middle, and New Kingdoms to the Persian Conquest)
 4. Ancient Anatolia, the Levant, and Arabia (Hittites, Phoenicians, Ancient Israel and Judea, Arameans, and South Arabian Kingdoms)
 5. Ancient Iran, Afghanistan, and Transcaucasia (Elam, Medes, Achaemenid Persian Empire, Urartu, and Early Caucasia)
 6. Hellenistic, Roman, and Parthian-Sassanid Near East and North Africa (Including Ptolemaic and Roman Egypt, Carthage and Roman Maghreb and Libya, Seleucid and Roman Levant and Anatolia, Mesopotamia, Sassanid Iran, Kushan Afghanistan, and Classical Caucasia)
 7. Early Islamic Caliphate (Rashidun, Umayyad, and Abbasid Periods, AD 632-1000)
 8. Medieval Near East, Iran, and Caucasia (Seljuk, Crusader Levant, Georgian Kingdom, Khwarazmian, and Mongol and Timurid Eras, 1000-1500)
 9. Medieval North Africa (Fatimid, Almoravid, Almohad, Mamluk Egypt, and Hilalian, Marinid, and Hafsid Maghreb, 1000-1517)
10. The Ottoman Empire in Anatolia, the Levant, Iraq, Arabia, Cyprus, and North Africa (1300-1918)
11. Safavid, Afsharid, and Qajar Iran (1501-1925)
12. Durrani and Barakzai Afghanistan until 1919
13. Russian Conquest and Imperial Rule in Transcaucasia (1801-1917)
14. French, Spanish, and Italian Colonial Rule in North Africa (Algeria, Tunisia, Morocco, Western Sahara, and Libya, 1830-1962/1975)
15. Khedivate and British-Occupied Egypt (1799-1952)
16. British and French Mandates in the Levant, Iraq, and Cyprus (1918-1948/1960)
17. Arabian Peninsula in the Early 20th Century and State Formation (Saudi Arabia, Yemen, Oman, and the Gulf States to 1971)
18. Republic of Turkey after 1923 (Census)
19. Iran after 1925 (Including the post-1956 Census)
20. Afghanistan after 1919
21. Transcaucasia (Georgia, Armenia, and Azerbaijan) in the Soviet and post-Soviet Eras (Census)
22. Syria, Lebanon, Jordan, Israel, and Palestine after 1946/1948 (Including the Arab-Israeli Conflicts and Palestinian Displacement)
23. Iraq after 1932 (Including the post-1947 Census)
24. Egypt after 1952 (Census)
25. The Maghreb and Libya after Independence (Morocco, Algeria, Tunisia, Libya, and Western Sahara) (Census)
26. Cyprus after Independence (1960-present)
27. Arabian Peninsula after 1971 (Saudi Arabia, Yemen, Oman, Kuwait, Bahrain, Qatar, and the UAE)

</details>
<details>
<summary>10\. MAGNETIC: Western and Central Europe, including Macaronesia</summary>
 1. Prehistoric Palaeolithic and Mesolithic Europe (up to the Neolithic Transition)
 2. Neolithic and Bronze Age Europe (Balkans, Mediterranean, Central, Western, and Northern Europe, c. 6000-1000 BC)
 3. Classical Greece and the Aegean World (c. 1000-146 BC)
 4. Iron Age and Roman Europe (Republican and Imperial Italy, Iberia, Gaul, Britain, the Low Countries, Alpine and Danubian Provinces, and the Balkans to AD 400)
 5. Free Germany, Scandinavia, and the Baltic-Slavic North-East (to AD 500)
 6. Late Antiquity, the Migration Period (Völkerwanderung), and Early Medieval Europe (AD 250-800)
 7. Medieval Western and Central Europe (Carolingian, Feudal France, Anglo-Saxon and Norman/Plantagenet British Isles, Holy Roman Empire, Low Countries, and Northern and Central Italy, 800-1347)
 8. Medieval Iberia (Al-Andalus and the Christian Reconquista, 711-1492)
 9. Medieval Scandinavia and North Atlantic Colonisation (Denmark, Sweden, Norway, Finland, the Faroes, Iceland, and Norse/Inuit Greenland, 800-1500)
10. Medieval East-Central Europe, the Baltic, and the Balkans (Poland, Bohemia and Slovakia, Hungary, Romania, the Baltic Lands, and the Byzantine and Slavic Balkans, 800-1347)
11. The Black Death and the Late Medieval Crisis across Europe (1347-1500, Including the Ottoman Advance in the Balkans)
12. Early Modern Western and Northern Europe (British Isles, France, Low Countries, Scandinavia, Iceland, the Faroes, and Greenland, 1500-1750)
13. Early Modern Central Europe (German States, Switzerland, Austria, Bohemia-Moravia, Hungary, and Poland-Lithuania, 1500-1750, Including the Thirty Years' War)
14. Early Modern Southern Europe and Atlantic Islands (Spain, Portugal, Italy, Malta, the Azores, Madeira, and the Canaries, 1500-1750)
15. Ottoman Balkans and South-Eastern Europe (Yugoslavia, Albania, Greece, Bulgaria, Romania, and Turkey-in-Europe, 1350-1830)
16. Industrialisation and the Demographic Revolution in Western and Northern Europe (British Isles, France, Low Countries, Germany, Switzerland, and Scandinavia, 1750-1914)
17. Early Modern and Nineteenth-Century Southern and East-Central Europe (Iberia, Italy, the Austro-Hungarian Empire, Partitioned Poland, the Baltic Provinces, and the Independent Balkan States, 1750-1914)
18. First World War, Inter-War Europe, and the Second World War (1914-1945, Including the Spanish Civil War, the Holocaust, and Post-War Population Transfers)
19. Western and Northern Europe after 1945 (United Kingdom, Ireland, France, Belgium, Luxembourg, Netherlands, West and East Germany and Reunified Germany, Switzerland, Austria, and Scandinavia) (Census)
20. Southern Europe and European Islands after 1945 (Spain, Portugal, Italy, Malta, Greece, Iceland, the Faroes, Greenland, the Azores, Madeira, and the Canaries) (Census)
21. East-Central Europe, the Balkans, and the Baltic States after 1945 (Poland, Czechoslovakia/Czechia/Slovakia, Hungary, Romania, Yugoslavia and Successor States, Bulgaria, Albania, Estonia, Latvia, and Lithuania) (Census)

</details>
<details>
<summary>11\. QUIPU: Andean South America and the Southern Cone</summary>
 1. Pre-Columbian Northern Andes and Caribbean Coast (Colombia and Venezuela to AD 1500)
 2. Pre-Columbian Central Andes (Ecuador, Peru, and Highland Bolivia up to the Inca Empire)
 3. The Inca Empire (Tawantinsuyu, c. 1438-1532)
 4. Pre-Columbian Southern Cone (Chile, the Pampas, Patagonia, Tierra del Fuego, and Uruguay to AD 1500)
 5. Spanish Conquest and Demographic Collapse in the Andes and Tierra Firme (1525-1650)
 6. Viceroyalty of Peru and Upper Peru/Charcas (Peru and Andean Bolivia, 1542-1825)
 7. Viceroyalty of New Granada (Colombia, Venezuela, and Ecuador, 1538-1830)
 8. Captaincy General of Chile, Viceroyalty of the Río de la Plata, and the Banda Oriental (Chile, Argentina, and Uruguay, 1536-1830)
 9. Colombia after Independence (1819/1830-present) (Census)
10. Venezuela after Independence (1830-present) (Census)
11. Ecuador after Independence (1830-present) (Census)
12. Peru after Independence (1821-present) (Census)
13. Andean Bolivia after Independence (Coordinated with PRETA) (Census)
14. Chile after Independence (1818-present) (Census)
15. Argentina after Independence (1810-present) (Census)
16. Uruguay after Independence (1830-present) (Census)
17. The Falklands and South Atlantic Islands

</details>
<details>
<summary>12\. JAGUAR: Mesoamerica and the Caribbean</summary>
 1. Pre-Columbian Mesoamerica: Olmecs, Teotihuacán, Zapotecs, and Toltecs (Mexico to c. AD 1200)
 2. Pre-Columbian Classic and Post-Classic Maya (Southern Mexico, Guatemala, Belize, Western Honduras, and El Salvador)
 3. The Aztec Empire and Late Post-Classic Mexico (to 1519)
 4. Pre-Columbian Lower Central America (Honduras, Nicaragua, Costa Rica, and Panama to 1502)
 5. Pre-Columbian Caribbean Islands (Ciboney, Arawak/Taíno, and Kalinago to 1492)
 6. Spanish Conquest and Demographic Collapse in Mexico and Central America (1518-1650)
 7. Viceroyalty of New Spain (Colonial Mexico, 1535-1821)
 8. Captaincy General of Guatemala and Colonial Central America (Including British Honduras/Belize, 1524-1821)
 9. Spanish Conquest and Extinction of Indigenous Caribbean Populations (1492-1650)
10. Colonial Caribbean Plantation Era (British, French, Dutch, Danish, and Spanish Islands, 1650-1838/1898, Including the Haitian Revolution)
11. Mexico after Independence (1821-present, Including the Mexican Revolution and the post-1930 Census)
12. Central American Republics after Independence (Guatemala, El Salvador, Honduras, Nicaragua, Costa Rica, Panama, the Canal Zone, and Belize) (Census)
13. Greater Antilles in the Post-Emancipation and Modern Eras (Cuba, Haiti, the Dominican Republic, Jamaica, and Puerto Rico) (Census)
14. Lesser Antilles, the Bahamas, Trinidad and Tobago, and Bermuda in the Post-Emancipation and Modern Eras (Census)

</details>
<details>
<summary>13\. AUSTRAL: Austronesia excluding Madagascar, and Papua New Guinea</summary>
 1. Pre-1788 Aboriginal Australia and Tasmania
 2. Pre-Colonial New Guinea (Papua and West New Guinea) and the Bismarck Archipelago (to the Late 19th Century)
 3. Pre-Colonial Island Melanesia (the Solomons, the New Hebrides, New Caledonia, and Fiji) and Micronesia
 4. Pre-Colonial Polynesia (Tonga, Samoa, Tahiti and the Society Islands, the Marquesas, the Cook Islands, Easter Island, and the Outer Islands; Excluding Hawai'i)
 5. Pre-European New Zealand (Moa-Hunter and Classic Maori Periods, c. AD 750-1840)
 6. Colonial Australia from the First Fleet to Federation (1788-1901)
 7. Colonial New Zealand (1840-1907)
 8. Colonial New Guinea (British and Australian Papua, German New Guinea, and Dutch West New Guinea to 1962/1975)
 9. Colonial Island Melanesia (the British Solomons, the Anglo-French New Hebrides, French New Caledonia, and British Fiji, Including Indentured Labour)
10. Colonial Micronesia (Spanish, German, Japanese, and Trust Territory Administrations)
11. Colonial Polynesia (Tonga, Western Samoa, French Polynesia, the Cook Islands, Niue, Tokelau, and the Ellice Islands (Tuvalu); Excluding Hawai'i and American Polynesia)
12. Commonwealth of Australia after 1901 (Census)
13. New Zealand after 1907 (Census)
14. Papua New Guinea after Independence (1975-present) and West New Guinea (West Irian/Papua) under Indonesia (1962-present)
15. Fiji, the Solomon Islands, Vanuatu, New Caledonia, and Micronesia in the Modern Era (Census)
16. Polynesia (Excluding Hawai'i and American Polynesia) in the Modern Era (Samoa, Tonga, French Polynesia, the Cook Islands, Tuvalu, Niue, and Tokelau) (Census)

</details>
<details>
<summary>14\. NICETHI: Sub-Saharan Africa, the Sahel, and Western Indian Ocean</summary>
 1. Prehistoric Sub-Saharan Africa prior to Sedentism and Metallurgy
 2. Ancient and Medieval Sudan and Nubia (Kush/Meroe, Christian Nubia, and Islamisation to 1821)
 3. Ancient and Medieval Ethiopia and the Horn of Africa (Kingdom of Axum, Solomonic Abyssinia, Adal, and Somali and Oromo Migrations to the 1880s)
 4. Early West Africa and the Sahel States (Iron Age West Africa, Ghana, Mali, Songhai, Kanem-Bornu, and the Forest Kingdoms to 1500)
 5. The Bantu Expansion into Equatoria, the Congo Basin, East Africa, and South-Central and Southern Africa (c. 1000 BC-AD 1500)
 6. Early Modern West Africa, Equatoria, and Angola during the Atlantic Slave Trade (1500-1880)
 7. Early Modern Sahel and Sudan (1500-1898, Including Egyptian Sudan and the Mahdist State)
 8. Early Modern East Africa and Mozambique (the Swahili Coast, Interior Kingdoms, the Indian Ocean Slave Trade, and Portuguese Mozambique to the 1880s)
 9. Pre-Colonial Southern Africa and the Cape Frontier (Dutch Cape Colony, British Cape and Natal, the Boer Republics, and the Mfecane/Zulu Era to 1902)
10. Pre-Colonial and Early European Settlement of the Western Indian Ocean and Cape Verde Islands (Madagascar, the Comoros, Mauritius, Réunion, the Seychelles, Cape Verde, and São Tomé and Príncipe to the Late 19th Century)
11. Colonial West Africa and the Sahel (British, French, German, and Portuguese West Africa, plus Liberia, 1880s-1960/1975)
12. Colonial Equatoria, the Belgian Congo (Later Zaire), and Portuguese Angola (1880s-1960/1975)
13. Colonial Horn of Africa and Anglo-Egyptian Sudan (Eritrea, Ethiopia, Italian, British, and French Somaliland, and Sudan, 1880s-1960)
14. Colonial East Africa (Uganda, Kenya, Tanganyika/Zanzibar, and Ruanda-Urundi, 1880s-1963)
15. Colonial South-Central Africa and Mozambique (Northern Rhodesia, Southern Rhodesia, Nyasaland, and Portuguese Mozambique, 1890s-1964/1980)
16. Union and Republic of South Africa, Eswatini (Swaziland), Lesotho, Namibia, and Botswana (1902-present)
17. Colonial and Post-Colonial Western Indian Ocean Islands and Cape Verde / São Tomé and Príncipe (1890s-present) (Census)
18. Post-Colonial Sahel States (Mauritania, Mali, Niger, and Chad, 1960-present)
19. Post-Colonial West Africa (Nigeria and the Guinea-Region States, 1957-present)
20. Post-Colonial Equatoria, the Democratic Republic of the Congo (Zaire), and Angola (1960/1975-present)
21. Post-Colonial Sudan, South Sudan, Ethiopia, Eritrea, Somalia, and Djibouti (1956-present)
22. Post-Colonial East Africa (Uganda, Kenya, Tanzania, Rwanda, and Burundi, 1961-present)
23. Post-Colonial South-Central Africa and Mozambique (Zambia, Zimbabwe, Malawi, and Mozambique, 1964/1975/1980-present)

</details>
## Patch Notes:

For those who would like to apply consistent definitions of urban settlements, please see **Stadestér 1.1** instead. To support discrete human settlement layers, the following changes were made to Stadestér’s data structure:

1. Stadestér chunking was reworked so that the database is now split across multiple `.json` shards of roughly \~200MB in size, sorted by macroregion. This is backwards compatible, and so older Stadestér `.json` versions should continue to work with newer infrastructure.
2. GHSL and Base were merged into the same time-series to allow for continuous comparisons. The satellite discontinuity problem was similarly resolved via a logistic transition kernel.
3. Only discrete human settlements with more than 5.000 inhabitants are included as part of Stadestér Urban rasters.
4. Because of its newfound inclusion of archaeological sites and population estimates, the settlement series now extends back to 10000BC. Similarly, GHS-POP estimates have been reworked on a region-by-region basis between 2020-2025 (prior to this, we used urban population predictions from Melchiorri et al).
