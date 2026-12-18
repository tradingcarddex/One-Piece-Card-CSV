# One Piece Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every One Piece Card Game set (**86 sets**, **7,172 cards**).

**Browse the full [One Piece Card Database](https://onepiece.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every One Piece Card Game set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://onepiece.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/One-Piece-Card-CSV/main/sets/One-Piece-Romance-Dawn.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/One-Piece-Card-CSV/main/sets/One-Piece-Romance-Dawn.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/One-Piece-Card-CSV/main/sets/One-Piece-Romance-Dawn.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/One-Piece-Card-CSV/main/sets/One-Piece-Romance-Dawn.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [One Piece Card Database](https://onepiece.tradingcarddex.com/database) covers every One Piece Card Game set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [One Piece Card Database](https://onepiece.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# One Piece Card CSV Index

**Total: 86 sets (7,172 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [500 Years in the Future](https://onepiece.tradingcarddex.com/sets/500-years-in-the-future-card-list) | 158 | [`sets/One-Piece-500-Years-in-the-Future.csv`](sets/One-Piece-500-Years-in-the-Future.csv) |
| [500 Years in the Future Pre-Release Cards](https://onepiece.tradingcarddex.com/sets/500-years-in-the-future-pre-release-cards-card-list) | 76 | [`sets/One-Piece-500-Years-in-the-Future-Pre-Release-Cards.csv`](sets/One-Piece-500-Years-in-the-Future-Pre-Release-Cards.csv) |
| [A Fist of Divine Speed](https://onepiece.tradingcarddex.com/sets/a-fist-of-divine-speed-card-list) | 162 | [`sets/One-Piece-A-Fist-of-Divine-Speed.csv`](sets/One-Piece-A-Fist-of-Divine-Speed.csv) |
| [A Fist of Divine Speed Release Event Cards](https://onepiece.tradingcarddex.com/sets/a-fist-of-divine-speed-release-event-cards-card-list) | 76 | [`sets/One-Piece-A-Fist-of-Divine-Speed-Release-Event-Cards.csv`](sets/One-Piece-A-Fist-of-Divine-Speed-Release-Event-Cards.csv) |
| [Adventure on Kami's Island](https://onepiece.tradingcarddex.com/sets/adventure-on-kamis-island-card-list) | 191 | [`sets/One-Piece-Adventure-on-Kamis-Island.csv`](sets/One-Piece-Adventure-on-Kamis-Island.csv) |
| [Adventure on Kami's Island Release Event Cards](https://onepiece.tradingcarddex.com/sets/adventure-on-kamis-island-release-event-cards-card-list) | 90 | [`sets/One-Piece-Adventure-on-Kamis-Island-Release-Event-Cards.csv`](sets/One-Piece-Adventure-on-Kamis-Island-Release-Event-Cards.csv) |
| [Awakening of the New Era](https://onepiece.tradingcarddex.com/sets/awakening-of-the-new-era-card-list) | 161 | [`sets/One-Piece-Awakening-of-the-New-Era.csv`](sets/One-Piece-Awakening-of-the-New-Era.csv) |
| [Awakening of the New Era: 1st Anniversary Tournament Cards](https://onepiece.tradingcarddex.com/sets/awakening-of-the-new-era-1st-anniversary-tournament-cards-card-list) | 76 | [`sets/One-Piece-Awakening-of-the-New-Era-1st-Anniversary-Tournament-Cards.csv`](sets/One-Piece-Awakening-of-the-New-Era-1st-Anniversary-Tournament-Cards.csv) |
| [Carrying On His Will](https://onepiece.tradingcarddex.com/sets/carrying-on-his-will-card-list) | 175 | [`sets/One-Piece-Carrying-On-His-Will.csv`](sets/One-Piece-Carrying-On-His-Will.csv) |
| [Carrying On His Will: 3rd Anniversary Tournament Cards](https://onepiece.tradingcarddex.com/sets/carrying-on-his-will-3rd-anniversary-tournament-cards-card-list) | 78 | [`sets/One-Piece-Carrying-On-His-Will-3rd-Anniversary-Tournament-Cards.csv`](sets/One-Piece-Carrying-On-His-Will-3rd-Anniversary-Tournament-Cards.csv) |
| [Emperors in the New World](https://onepiece.tradingcarddex.com/sets/emperors-in-the-new-world-card-list) | 165 | [`sets/One-Piece-Emperors-in-the-New-World.csv`](sets/One-Piece-Emperors-in-the-New-World.csv) |
| [Emperors in the New World: 2nd Anniversary Tournament Cards](https://onepiece.tradingcarddex.com/sets/emperors-in-the-new-world-2nd-anniversary-tournament-cards-card-list) | 76 | [`sets/One-Piece-Emperors-in-the-New-World-2nd-Anniversary-Tournament-Cards.csv`](sets/One-Piece-Emperors-in-the-New-World-2nd-Anniversary-Tournament-Cards.csv) |
| [Extra Booster: Anime 25th Collection](https://onepiece.tradingcarddex.com/sets/extra-booster-anime-25th-collection-card-list) | 105 | [`sets/One-Piece-Extra-Booster-Anime-25th-Collection.csv`](sets/One-Piece-Extra-Booster-Anime-25th-Collection.csv) |
| [Extra Booster: Memorial Collection](https://onepiece.tradingcarddex.com/sets/extra-booster-memorial-collection-card-list) | 80 | [`sets/One-Piece-Extra-Booster-Memorial-Collection.csv`](sets/One-Piece-Extra-Booster-Memorial-Collection.csv) |
| [Extra Booster: One Piece Heroines Edition](https://onepiece.tradingcarddex.com/sets/extra-booster-one-piece-heroines-edition-card-list) | 94 | [`sets/One-Piece-Extra-Booster-One-Piece-Heroines-Edition.csv`](sets/One-Piece-Extra-Booster-One-Piece-Heroines-Edition.csv) |
| [Extra Booster: One Piece Heroines Edition Vol. 2](https://onepiece.tradingcarddex.com/sets/extra-booster-one-piece-heroines-edition-vol-2-card-list) | 73 | [`sets/One-Piece-Extra-Booster-One-Piece-Heroines-Edition-Vol-2.csv`](sets/One-Piece-Extra-Booster-One-Piece-Heroines-Edition-Vol-2.csv) |
| [Kingdoms of Intrigue](https://onepiece.tradingcarddex.com/sets/kingdoms-of-intrigue-card-list) | 162 | [`sets/One-Piece-Kingdoms-of-Intrigue.csv`](sets/One-Piece-Kingdoms-of-Intrigue.csv) |
| [Kingdoms of Intrigue Pre-Release Cards](https://onepiece.tradingcarddex.com/sets/kingdoms-of-intrigue-pre-release-cards-card-list) | 76 | [`sets/One-Piece-Kingdoms-of-Intrigue-Pre-Release-Cards.csv`](sets/One-Piece-Kingdoms-of-Intrigue-Pre-Release-Cards.csv) |
| [Learn Together Deck Set](https://onepiece.tradingcarddex.com/sets/learn-together-deck-set-card-list) | 49 | [`sets/One-Piece-Learn-Together-Deck-Set.csv`](sets/One-Piece-Learn-Together-Deck-Set.csv) |
| [Legacy of the Master](https://onepiece.tradingcarddex.com/sets/legacy-of-the-master-card-list) | 161 | [`sets/One-Piece-Legacy-of-the-Master.csv`](sets/One-Piece-Legacy-of-the-Master.csv) |
| [Legacy of the Master Release Event Cards](https://onepiece.tradingcarddex.com/sets/legacy-of-the-master-release-event-cards-card-list) | 76 | [`sets/One-Piece-Legacy-of-the-Master-Release-Event-Cards.csv`](sets/One-Piece-Legacy-of-the-Master-Release-Event-Cards.csv) |
| [One Piece Collection Sets](https://onepiece.tradingcarddex.com/sets/one-piece-collection-sets-card-list) | 10 | [`sets/One-Piece-One-Piece-Collection-Sets.csv`](sets/One-Piece-One-Piece-Collection-Sets.csv) |
| [One Piece Demo Deck Cards](https://onepiece.tradingcarddex.com/sets/one-piece-demo-deck-cards-card-list) | 23 | [`sets/One-Piece-One-Piece-Demo-Deck-Cards.csv`](sets/One-Piece-One-Piece-Demo-Deck-Cards.csv) |
| [One Piece Promotion Cards](https://onepiece.tradingcarddex.com/sets/one-piece-promotion-cards-card-list) | 1078 | [`sets/One-Piece-One-Piece-Promotion-Cards.csv`](sets/One-Piece-One-Piece-Promotion-Cards.csv) |
| [OP18: The Dominance of God](https://onepiece.tradingcarddex.com/sets/op18-the-dominance-of-god-card-list) | 159 | [`sets/One-Piece-OP18-The-Dominance-of-God.csv`](sets/One-Piece-OP18-The-Dominance-of-God.csv) |
| [Paramount War](https://onepiece.tradingcarddex.com/sets/paramount-war-card-list) | 160 | [`sets/One-Piece-Paramount-War.csv`](sets/One-Piece-Paramount-War.csv) |
| [Paramount War Pre-Release Cards](https://onepiece.tradingcarddex.com/sets/paramount-war-pre-release-cards-card-list) | 76 | [`sets/One-Piece-Paramount-War-Pre-Release-Cards.csv`](sets/One-Piece-Paramount-War-Pre-Release-Cards.csv) |
| [Pillars of Strength](https://onepiece.tradingcarddex.com/sets/pillars-of-strength-card-list) | 156 | [`sets/One-Piece-Pillars-of-Strength.csv`](sets/One-Piece-Pillars-of-Strength.csv) |
| [Pillars of Strength Pre-Release Cards](https://onepiece.tradingcarddex.com/sets/pillars-of-strength-pre-release-cards-card-list) | 78 | [`sets/One-Piece-Pillars-of-Strength-Pre-Release-Cards.csv`](sets/One-Piece-Pillars-of-Strength-Pre-Release-Cards.csv) |
| [Premium Booster -The Best-](https://onepiece.tradingcarddex.com/sets/premium-booster--the-best--card-list) | 355 | [`sets/One-Piece-Premium-Booster-The-Best.csv`](sets/One-Piece-Premium-Booster-The-Best.csv) |
| [Premium Booster -The Best- Vol. 2](https://onepiece.tradingcarddex.com/sets/premium-booster--the-best--vol-2-card-list) | 406 | [`sets/One-Piece-Premium-Booster-The-Best-Vol-2.csv`](sets/One-Piece-Premium-Booster-The-Best-Vol-2.csv) |
| [Revision Pack Cards](https://onepiece.tradingcarddex.com/sets/revision-pack-cards-card-list) | 36 | [`sets/One-Piece-Revision-Pack-Cards.csv`](sets/One-Piece-Revision-Pack-Cards.csv) |
| [Romance Dawn](https://onepiece.tradingcarddex.com/sets/romance-dawn-card-list) | 160 | [`sets/One-Piece-Romance-Dawn.csv`](sets/One-Piece-Romance-Dawn.csv) |
| [Royal Blood](https://onepiece.tradingcarddex.com/sets/royal-blood-card-list) | 153 | [`sets/One-Piece-Royal-Blood.csv`](sets/One-Piece-Royal-Blood.csv) |
| [Royal Blood Release Event Cards](https://onepiece.tradingcarddex.com/sets/royal-blood-release-event-cards-card-list) | 76 | [`sets/One-Piece-Royal-Blood-Release-Event-Cards.csv`](sets/One-Piece-Royal-Blood-Release-Event-Cards.csv) |
| [Set Sail Deck Set](https://onepiece.tradingcarddex.com/sets/set-sail-deck-set-card-list) | 30 | [`sets/One-Piece-Set-Sail-Deck-Set.csv`](sets/One-Piece-Set-Sail-Deck-Set.csv) |
| [Starter Deck 11: Uta](https://onepiece.tradingcarddex.com/sets/starter-deck-11-uta-card-list) | 8 | [`sets/One-Piece-Starter-Deck-11-Uta.csv`](sets/One-Piece-Starter-Deck-11-Uta.csv) |
| [Starter Deck 12: Zoro and Sanji](https://onepiece.tradingcarddex.com/sets/starter-deck-12-zoro-and-sanji-card-list) | 20 | [`sets/One-Piece-Starter-Deck-12-Zoro-and-Sanji.csv`](sets/One-Piece-Starter-Deck-12-Zoro-and-Sanji.csv) |
| [Starter Deck 14: 3D2Y](https://onepiece.tradingcarddex.com/sets/starter-deck-14-3d2y-card-list) | 20 | [`sets/One-Piece-Starter-Deck-14-3D2Y.csv`](sets/One-Piece-Starter-Deck-14-3D2Y.csv) |
| [Starter Deck 15: RED Edward.Newgate](https://onepiece.tradingcarddex.com/sets/starter-deck-15-red-edwardnewgate-card-list) | 17 | [`sets/One-Piece-Starter-Deck-15-RED-Edward-Newgate.csv`](sets/One-Piece-Starter-Deck-15-RED-Edward-Newgate.csv) |
| [Starter Deck 16: GREEN Uta](https://onepiece.tradingcarddex.com/sets/starter-deck-16-green-uta-card-list) | 18 | [`sets/One-Piece-Starter-Deck-16-GREEN-Uta.csv`](sets/One-Piece-Starter-Deck-16-GREEN-Uta.csv) |
| [Starter Deck 17: BLUE Donquixote Doflamingo](https://onepiece.tradingcarddex.com/sets/starter-deck-17-blue-donquixote-doflamingo-card-list) | 13 | [`sets/One-Piece-Starter-Deck-17-BLUE-Donquixote-Doflamingo.csv`](sets/One-Piece-Starter-Deck-17-BLUE-Donquixote-Doflamingo.csv) |
| [Starter Deck 18: PURPLE Monkey.D.Luffy](https://onepiece.tradingcarddex.com/sets/starter-deck-18-purple-monkeydluffy-card-list) | 18 | [`sets/One-Piece-Starter-Deck-18-PURPLE-Monkey-D-Luffy.csv`](sets/One-Piece-Starter-Deck-18-PURPLE-Monkey-D-Luffy.csv) |
| [Starter Deck 19: BLACK Smoker](https://onepiece.tradingcarddex.com/sets/starter-deck-19-black-smoker-card-list) | 17 | [`sets/One-Piece-Starter-Deck-19-BLACK-Smoker.csv`](sets/One-Piece-Starter-Deck-19-BLACK-Smoker.csv) |
| [Starter Deck 1: Straw Hat Crew](https://onepiece.tradingcarddex.com/sets/starter-deck-1-straw-hat-crew-card-list) | 21 | [`sets/One-Piece-Starter-Deck-1-Straw-Hat-Crew.csv`](sets/One-Piece-Starter-Deck-1-Straw-Hat-Crew.csv) |
| [Starter Deck 20: YELLOW Charlotte Katakuri](https://onepiece.tradingcarddex.com/sets/starter-deck-20-yellow-charlotte-katakuri-card-list) | 14 | [`sets/One-Piece-Starter-Deck-20-YELLOW-Charlotte-Katakuri.csv`](sets/One-Piece-Starter-Deck-20-YELLOW-Charlotte-Katakuri.csv) |
| [Starter Deck 22: Ace & Newgate](https://onepiece.tradingcarddex.com/sets/starter-deck-22-ace--newgate-card-list) | 33 | [`sets/One-Piece-Starter-Deck-22-Ace-and-Newgate.csv`](sets/One-Piece-Starter-Deck-22-Ace-and-Newgate.csv) |
| [Starter Deck 23: RED Shanks](https://onepiece.tradingcarddex.com/sets/starter-deck-23-red-shanks-card-list) | 17 | [`sets/One-Piece-Starter-Deck-23-RED-Shanks.csv`](sets/One-Piece-Starter-Deck-23-RED-Shanks.csv) |
| [Starter Deck 24: GREEN Jewelry Bonney](https://onepiece.tradingcarddex.com/sets/starter-deck-24-green-jewelry-bonney-card-list) | 17 | [`sets/One-Piece-Starter-Deck-24-GREEN-Jewelry-Bonney.csv`](sets/One-Piece-Starter-Deck-24-GREEN-Jewelry-Bonney.csv) |
| [Starter Deck 25: BLUE Buggy](https://onepiece.tradingcarddex.com/sets/starter-deck-25-blue-buggy-card-list) | 17 | [`sets/One-Piece-Starter-Deck-25-BLUE-Buggy.csv`](sets/One-Piece-Starter-Deck-25-BLUE-Buggy.csv) |
| [Starter Deck 26: PURPLE/BLACK Monkey.D.Luffy](https://onepiece.tradingcarddex.com/sets/starter-deck-26-purpleblack-monkeydluffy-card-list) | 17 | [`sets/One-Piece-Starter-Deck-26-PURPLE-BLACK-Monkey-D-Luffy.csv`](sets/One-Piece-Starter-Deck-26-PURPLE-BLACK-Monkey-D-Luffy.csv) |
| [Starter Deck 27: BLACK Marshall.D.Teach](https://onepiece.tradingcarddex.com/sets/starter-deck-27-black-marshalldteach-card-list) | 17 | [`sets/One-Piece-Starter-Deck-27-BLACK-Marshall-D-Teach.csv`](sets/One-Piece-Starter-Deck-27-BLACK-Marshall-D-Teach.csv) |
| [Starter Deck 28: GREEN/YELLOW Yamato](https://onepiece.tradingcarddex.com/sets/starter-deck-28-greenyellow-yamato-card-list) | 17 | [`sets/One-Piece-Starter-Deck-28-GREEN-YELLOW-Yamato.csv`](sets/One-Piece-Starter-Deck-28-GREEN-YELLOW-Yamato.csv) |
| [Starter Deck 29: Egghead](https://onepiece.tradingcarddex.com/sets/starter-deck-29-egghead-card-list) | 31 | [`sets/One-Piece-Starter-Deck-29-Egghead.csv`](sets/One-Piece-Starter-Deck-29-Egghead.csv) |
| [Starter Deck 2: Worst Generation](https://onepiece.tradingcarddex.com/sets/starter-deck-2-worst-generation-card-list) | 19 | [`sets/One-Piece-Starter-Deck-2-Worst-Generation.csv`](sets/One-Piece-Starter-Deck-2-Worst-Generation.csv) |
| [Starter Deck 31: RED Monkey.D.Luffy](https://onepiece.tradingcarddex.com/sets/starter-deck-31-red-monkey-d-luffy-card-list) | 10 | [`sets/One-Piece-Starter-Deck-31-RED-Monkey-D-Luffy.csv`](sets/One-Piece-Starter-Deck-31-RED-Monkey-D-Luffy.csv) |
| [Starter Deck 32: GREEN Roronoa Zoro](https://onepiece.tradingcarddex.com/sets/starter-deck-32-green-roronoa-zoro-card-list) | 9 | [`sets/One-Piece-Starter-Deck-32-GREEN-Roronoa-Zoro.csv`](sets/One-Piece-Starter-Deck-32-GREEN-Roronoa-Zoro.csv) |
| [Starter Deck 33: BLUE Kuzan](https://onepiece.tradingcarddex.com/sets/starter-deck-33-blue-kuzan-card-list) | 9 | [`sets/One-Piece-Starter-Deck-33-BLUE-Kuzan.csv`](sets/One-Piece-Starter-Deck-33-BLUE-Kuzan.csv) |
| [Starter Deck 34: PURPLE Charlotte Katakuri](https://onepiece.tradingcarddex.com/sets/starter-deck-34-purple-charlotte-katakuri-card-list) | 10 | [`sets/One-Piece-Starter-Deck-34-PURPLE-Charlotte-Katakuri.csv`](sets/One-Piece-Starter-Deck-34-PURPLE-Charlotte-Katakuri.csv) |
| [Starter Deck 35: RED/BLACK Sabo](https://onepiece.tradingcarddex.com/sets/starter-deck-35-red-black-sabo-card-list) | 9 | [`sets/One-Piece-Starter-Deck-35-RED-BLACK-Sabo.csv`](sets/One-Piece-Starter-Deck-35-RED-BLACK-Sabo.csv) |
| [Starter Deck 36: YELLOW Eustass"Captain"Kid](https://onepiece.tradingcarddex.com/sets/starter-deck-36-yellow-eustasscaptainkid-card-list) | 11 | [`sets/One-Piece-Starter-Deck-36-YELLOW-Eustass-Captain-Kid.csv`](sets/One-Piece-Starter-Deck-36-YELLOW-Eustass-Captain-Kid.csv) |
| [Starter Deck 37: The Desert Princess and the Pirates](https://onepiece.tradingcarddex.com/sets/starter-deck-37-the-desert-princess-and-the-pirates-card-list) | 17 | [`sets/One-Piece-Starter-Deck-37-The-Desert-Princess-and-the-Pirates.csv`](sets/One-Piece-Starter-Deck-37-The-Desert-Princess-and-the-Pirates.csv) |
| [Starter Deck 38: Baroque Works](https://onepiece.tradingcarddex.com/sets/starter-deck-38-baroque-works-card-list) | 17 | [`sets/One-Piece-Starter-Deck-38-Baroque-Works.csv`](sets/One-Piece-Starter-Deck-38-Baroque-Works.csv) |
| [Starter Deck 3: The Seven Warlords of The Sea](https://onepiece.tradingcarddex.com/sets/starter-deck-3-the-seven-warlords-of-the-sea-card-list) | 4 | [`sets/One-Piece-Starter-Deck-3-The-Seven-Warlords-of-The-Sea.csv`](sets/One-Piece-Starter-Deck-3-The-Seven-Warlords-of-The-Sea.csv) |
| [Starter Deck 4: Animal Kingdom Pirates](https://onepiece.tradingcarddex.com/sets/starter-deck-4-animal-kingdom-pirates-card-list) | 20 | [`sets/One-Piece-Starter-Deck-4-Animal-Kingdom-Pirates.csv`](sets/One-Piece-Starter-Deck-4-Animal-Kingdom-Pirates.csv) |
| [Starter Deck 5: Film Edition](https://onepiece.tradingcarddex.com/sets/starter-deck-5-film-edition-card-list) | 20 | [`sets/One-Piece-Starter-Deck-5-Film-Edition.csv`](sets/One-Piece-Starter-Deck-5-Film-Edition.csv) |
| [Starter Deck 6: Absolute Justice](https://onepiece.tradingcarddex.com/sets/starter-deck-6-absolute-justice-card-list) | 20 | [`sets/One-Piece-Starter-Deck-6-Absolute-Justice.csv`](sets/One-Piece-Starter-Deck-6-Absolute-Justice.csv) |
| [Starter Deck 7: Big Mom Pirates](https://onepiece.tradingcarddex.com/sets/starter-deck-7-big-mom-pirates-card-list) | 20 | [`sets/One-Piece-Starter-Deck-7-Big-Mom-Pirates.csv`](sets/One-Piece-Starter-Deck-7-Big-Mom-Pirates.csv) |
| [Starter Deck 8: Monkey.D.Luffy](https://onepiece.tradingcarddex.com/sets/starter-deck-8-monkeydluffy-card-list) | 18 | [`sets/One-Piece-Starter-Deck-8-Monkey-D-Luffy.csv`](sets/One-Piece-Starter-Deck-8-Monkey-D-Luffy.csv) |
| [Starter Deck 9: Yamato](https://onepiece.tradingcarddex.com/sets/starter-deck-9-yamato-card-list) | 18 | [`sets/One-Piece-Starter-Deck-9-Yamato.csv`](sets/One-Piece-Starter-Deck-9-Yamato.csv) |
| [Starter Deck EX: Gear 5](https://onepiece.tradingcarddex.com/sets/starter-deck-ex-gear-5-card-list) | 36 | [`sets/One-Piece-Starter-Deck-EX-Gear-5.csv`](sets/One-Piece-Starter-Deck-EX-Gear-5.csv) |
| [Starter Deck EX: Luffy & Ace](https://onepiece.tradingcarddex.com/sets/starter-deck-ex-luffy-and-ace-card-list) | 34 | [`sets/One-Piece-Starter-Deck-EX-Luffy-and-Ace.csv`](sets/One-Piece-Starter-Deck-EX-Luffy-and-Ace.csv) |
| [Super Pre-Release Starter Deck 1: Straw Hat Crew](https://onepiece.tradingcarddex.com/sets/super-pre-release-starter-deck-1-straw-hat-crew-card-list) | 21 | [`sets/One-Piece-Super-Pre-Release-Starter-Deck-1-Straw-Hat-Crew.csv`](sets/One-Piece-Super-Pre-Release-Starter-Deck-1-Straw-Hat-Crew.csv) |
| [Super Pre-Release Starter Deck 2: Worst Generation](https://onepiece.tradingcarddex.com/sets/super-pre-release-starter-deck-2-worst-generation-card-list) | 19 | [`sets/One-Piece-Super-Pre-Release-Starter-Deck-2-Worst-Generation.csv`](sets/One-Piece-Super-Pre-Release-Starter-Deck-2-Worst-Generation.csv) |
| [Super Pre-Release Starter Deck 3: The Seven Warlords of the Sea](https://onepiece.tradingcarddex.com/sets/super-pre-release-starter-deck-3-the-seven-warlords-of-the-sea-card-list) | 19 | [`sets/One-Piece-Super-Pre-Release-Starter-Deck-3-The-Seven-Warlords-of-the-Sea.csv`](sets/One-Piece-Super-Pre-Release-Starter-Deck-3-The-Seven-Warlords-of-the-Sea.csv) |
| [Super Pre-Release Starter Deck 4: Animal Kingdom Pirates](https://onepiece.tradingcarddex.com/sets/super-pre-release-starter-deck-4-animal-kingdom-pirates-card-list) | 19 | [`sets/One-Piece-Super-Pre-Release-Starter-Deck-4-Animal-Kingdom-Pirates.csv`](sets/One-Piece-Super-Pre-Release-Starter-Deck-4-Animal-Kingdom-Pirates.csv) |
| [The Azure Sea's Seven](https://onepiece.tradingcarddex.com/sets/the-azure-seas-seven-card-list) | 205 | [`sets/One-Piece-The-Azure-Seas-Seven.csv`](sets/One-Piece-The-Azure-Seas-Seven.csv) |
| [The Azure Sea's Seven Release Event Cards](https://onepiece.tradingcarddex.com/sets/the-azure-seas-seven-release-event-cards-card-list) | 89 | [`sets/One-Piece-The-Azure-Seas-Seven-Release-Event-Cards.csv`](sets/One-Piece-The-Azure-Seas-Seven-Release-Event-Cards.csv) |
| [The Time of Battle](https://onepiece.tradingcarddex.com/sets/the-time-of-battle-card-list) | 155 | [`sets/One-Piece-The-Time-of-Battle.csv`](sets/One-Piece-The-Time-of-Battle.csv) |
| [The World's Strongest Warriors](https://onepiece.tradingcarddex.com/sets/the-worlds-strongest-warriors-card-list) | 169 | [`sets/One-Piece-The-Worlds-Strongest-Warriors.csv`](sets/One-Piece-The-Worlds-Strongest-Warriors.csv) |
| [Two Legends](https://onepiece.tradingcarddex.com/sets/two-legends-card-list) | 158 | [`sets/One-Piece-Two-Legends.csv`](sets/One-Piece-Two-Legends.csv) |
| [Two Legends Pre-Release Cards](https://onepiece.tradingcarddex.com/sets/two-legends-pre-release-cards-card-list) | 76 | [`sets/One-Piece-Two-Legends-Pre-Release-Cards.csv`](sets/One-Piece-Two-Legends-Pre-Release-Cards.csv) |
| [Ultra Deck: The Three Brothers](https://onepiece.tradingcarddex.com/sets/ultra-deck-the-three-brothers-card-list) | 38 | [`sets/One-Piece-Ultra-Deck-The-Three-Brothers.csv`](sets/One-Piece-Ultra-Deck-The-Three-Brothers.csv) |
| [Ultra Deck: The Three Captains](https://onepiece.tradingcarddex.com/sets/ultra-deck-the-three-captains-card-list) | 21 | [`sets/One-Piece-Ultra-Deck-The-Three-Captains.csv`](sets/One-Piece-Ultra-Deck-The-Three-Captains.csv) |
| [Wings of the Captain](https://onepiece.tradingcarddex.com/sets/wings-of-the-captain-card-list) | 158 | [`sets/One-Piece-Wings-of-the-Captain.csv`](sets/One-Piece-Wings-of-the-Captain.csv) |
| [Wings of the Captain Pre-Release Cards](https://onepiece.tradingcarddex.com/sets/wings-of-the-captain-pre-release-cards-card-list) | 76 | [`sets/One-Piece-Wings-of-the-Captain-Pre-Release-Cards.csv`](sets/One-Piece-Wings-of-the-Captain-Pre-Release-Cards.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
