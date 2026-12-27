# Resoconto verifica fonti

Eseguito: 2026-12-27 11:48 UTC, avvio: schedule

## 1. TCGdex (catalogo e immagini)

- **inglese**: 221 set, 23919 carte, 22131 con immagine (93%)
- **italiano**: 194 set, 15874 carte, 14708 con immagine (93%)
- **giapponese**: 204 set, 13361 carte, 4010 con immagine (30%)
  - ultimi 15 set giapponesi: フュージョンアーツ (S8); 双璧のファイター (S5a); 連撃マスター (S5R); ロストアビス (S11); シャイニースターV (S4a); 一撃マスター (S5I); Pokémon GO (S10b); 爆炎ウォーカー (S2a); タイムゲイザー (S10D); バトルリージョン (S9a); 摩天パーフェクト (S7D); 白熱のアルカナ (S11a); 白銀のランス (S6H); スターバース (S9); VSTARユニバース (S12a)
  - set che sembrano Vending o espansioni a fogli: nessuno trovato per nome

- carta **swsh3-136** (Furret): campi = category, id, illustrator, image, localId, name, rarity, set, variants, variants_detailed, dexId, hp, types, evolveFrom, description, stage, attacks, weaknesses, retreat, regulationMark, legal, updated, pricing
  - `pricing` presente, sotto-campi: cardmarket, tcgplayer
  - `pricing.cardmarket`: {"updated": "2026-12-26T14:33:54.123Z", "unit": "EUR", "idProduct": 483559, "avg": 0.08, "low": 0.02, "trend": 0.11, "avg1": 0.06, "avg7": 0.09, "avg30": 0.09, "avg-holo": 0.3, "low-holo": 0.08, "trend-holo": 0.39, "avg1-holo": 0.24, "avg7-holo": 0.33, "avg30-holo": 0.31}
  - `pricing.tcgplayer`: {"unit": "USD", "updated": "2026-12-26T14:34:07.981Z", "normal": {"productId": 219333, "lowPrice": 0.03, "midPrice": 0.25, "highPrice": 19.56, "marketPrice": 0.24, "directLowPrice": null}, "reverse-holofoil": {"productId": 219333, "lowPrice": 0.17, "midPrice": 0.41, "highPrice": 19.56, "marketPrice": 0.41, "directLowPrice": 0.4}}
- carta **g1-RC32** (Sylveon EX): campi = category, id, illustrator, image, localId, name, rarity, set, variants, variants_detailed, dexId, cameoDexIds, hp, types, suffix, attacks, weaknesses, resistances, retreat, legal, updated, thirdParty, pricing
  - `pricing` presente, sotto-campi: cardmarket, tcgplayer
  - `pricing.cardmarket`: {"updated": "2026-12-26T14:33:54.257Z", "unit": "EUR", "idProduct": 288530, "avg": 43.56, "low": 15, "trend": 38.22, "avg1": 28.49, "avg7": 34.9, "avg30": 43.31, "avg-holo": null, "low-holo": null, "trend-holo": 7.07, "avg1-holo": 3.99, "avg7-holo": 7.23, "avg30-holo": 7.12}
  - `pricing.tcgplayer`: null

## 2. Cardmarket (file pubblici)

- **prezzi**: scaricato, 16.1 MB
  - campi principali: version, createdAt, priceGuides
  - createdAt: 2026-12-27T02:42:21+0100
  - version: 1
  - `priceGuides`: 81950 elementi
  - esempio di elemento: `{"idProduct": 271439, "idCategory": 52, "avg": 137.45, "low": 109.99, "trend": 186.13, "avg1": null, "avg7": null, "avg30": null, "avg-holo": null, "low-holo": null, "trend-holo": 3.93, "avg1-holo": null, "avg7-holo": null, "avg30-holo": null}`
- **prodotti singole**: scaricato, 14.0 MB
  - campi principali: version, createdAt, products
  - createdAt: 2026-12-27T09:40:54+0100
  - version: 1
  - `products`: 76636 elementi
  - esempio di elemento: `{"idProduct": 273532, "name": "Weedle [Multiply]", "idCategory": 51, "categoryName": "Pokémon Single", "idExpansion": 1585, "idMetacard": 340471, "dateAdded": "0000-00-00 00:00:00"}`
- **prodotti sigillati**: scaricato, 995 KB
  - campi principali: version, createdAt, products
  - createdAt: 2026-12-27T09:40:55+0100
  - version: 1
  - `products`: 5316 elementi
  - esempio di elemento: `{"idProduct": 271439, "name": "Phantom Forces Booster", "idCategory": 52, "categoryName": "Pokémon Booster", "idExpansion": 1521, "idMetacard": 0, "dateAdded": "2007-01-01 00:00:00"}`

## 3. pokemontcg.io (prezzi TCGplayer e Cardmarket)

- `tcgplayer`: aggiornato 2026/10/15, prezzi: {"normal": {"low": 0.02, "mid": 0.25, "high": 25.27, "market": 0.27, "directLow": null}, "reverseHolofoil": {"low": 0.17, "mid": 0.43, "high": 19.8, "market": 0.44, "directLow": 0.37}}
- `cardmarket`: aggiornato 2025/11/21, prezzi: {"averageSellPrice": 0.11, "lowPrice": 0.02, "trendPrice": 0.11, "germanProLow": 0.0, "suggestedPrice": 0.0, "reverseHoloSell": 0.27, "reverseHoloLow": 0.03, "reverseHoloTrend": 0.23, "lowPriceExPlus": 0.02, "avg1": 0.03, "avg7": 0.07, "avg30": 0.1, "reverseHoloAvg1": 0.25, "reverseHoloAvg7": 0.17, 

## 4. Cambi della Banca centrale europea

- JPY: currency='JPY' rate='173.21'/>
			<Cube 
- USD: currency='USD' rate='1.0695'/>
			<Cube 

## 5. Carte giapponesi: immagini e prodotti Cardmarket

- set con tutte le immagini: 31, set senza immagini: 90, set parziali: 3
  - con tutte: S10D, S10P, S10a, S11, S11a, S12, S9, S9a, SV1S, SV1V, SV1a, SV2D, SV2P, SV2a, SV3, SV3a, SV4K, SV4M, SV4a, SV5K, SV5a, SV6, SV6a, SV7, SV7a, SV8a, SV9, SV9a, SVK, SVLN, SVLS
  - senza: ADV1, BW8a, CP1, CP2, E1, E2, E3, E4, E5, M-P, M1L, M1S, M2, M2a, M3, M4, M5, M6, M6a, MBG, MC, MF, PCG1, PCG2, PCG3, PCG4, PCG5, PCG6, PCG7, PCG8, PCG9, PMCG1, PMCG2, PMCG3, PMCG4, PMCG5, PMCG6, S5I, S5R, S6H, S6K, S7D, S8, S8b, SM10, SM10a, SM10b, SM11, SM11a, SM11b, SM12, SM12a, SM1M, SM1S, SM1p, SM2K, SM2L, SM2p, SM3H, SM3N, SM3p, SM4A, SM4S, SM4p, SM5M, SM5S, SM5p, SM6, SM6a, SM6b, SM7, SM7a, SM7b, SM8, SM8a, SM8b, SM9, SM9a, SM9b, SV-P
  - parziali: S12a (254/258), SV10 (98/132), SV8 (106/138)
- carta giapponese **SV2a-210** (基本超エネルギー): immagine si, prodotto Cardmarket 719663, tendenza 12.83
- carta giapponese **SV4a-360** (コライドンex): immagine si, prodotto Cardmarket 747714, tendenza 4.78
- carta giapponese **M2a-250** (メガカイリューex): immagine no, prodotto Cardmarket 861493, tendenza 128.34
- carta giapponese **S12a-262** (アルセウスVSTAR): immagine si, prodotto Cardmarket 687824, tendenza 134.34
- carta giapponese **SM12a-226** (ファイヤー&サンダー&フリーザーGX): immagine no, prodotto Cardmarket 547221, tendenza 304.65

### Prodotti Cardmarket delle carte giapponesi

- SV2a-210 -> prodotto 719663: {"idProduct": 719663, "name": "Basic Psychic Energy", "idCategory": 51, "categoryName": "Pokémon Single", "idExpansion": 5328, "idMetacard": 439732, "dateAdded": "2023-06-20 17:25:01"}
- SV4a-360 -> prodotto 747714: {"idProduct": 747714, "name": "Koraidon ex [Dino Cry | Wild Impact]", "idCategory": 51, "categoryName": "Pokémon Single", "idExpansion": 5519, "idMetacard": 415183, "dateAdded": "2023-12-01 09:07:44"}
- M2a-250 -> prodotto 861493: {"idProduct": 861493, "name": "Mega Dragonite ex [Sky Transport | Ryuno Glide]", "idCategory": 51, "categoryName": "Pokémon Single", "idExpansion": 6380, "idMetacard": 456956, "dateAdded": "2025-11-27 19:13:23"}
- S12a-262 -> prodotto 687824: {"idProduct": 687824, "name": "Arceus VSTAR [Trinity Nova | Starbirth]", "idCategory": 51, "categoryName": "Pokémon Single", "idExpansion": 5198, "idMetacard": 401489, "dateAdded": "2022-12-02 00:51:01"}
- SM12a-226 -> prodotto 547221: {"idProduct": 547221, "name": "Moltres & Zapdos & Articuno GX [Trinity Burn | Sky Legends GX]", "idCategory": 51, "categoryName": "Pokémon Single", "idExpansion": 3776, "idMetacard": 274473, "dateAdded": "2021-03-04 10:16:10"}
- confronto: inglese sv03.5-199 (Charizard ex) -> prodotto 733794: {"idProduct": 733794, "name": "Charizard ex [Brave Wing | Explosive Vortex]", "idCategory": 51, "categoryName": "Pokémon Single", "idExpansion": 5402, "idMetacard": 421085, "dateAdded": "2023-09-22 05:57:24"}

## 6. TCGCSV (dati TCGplayer scaricabili)

- ultimo aggiornamento: 2026-12-26T20:05:26+0000
- categoria 3: Pokemon
- categoria 85: Pokemon Japan
  - set giapponesi su TCGplayer: 464, ultimi: Pokemon Card Fan Club; Pokemon Card Information Promotional cards; Unnumbered Promotional cards; Unnumbered World Championships; Vending Machine cards Series 1 (Blue); Vending Machine cards Series 2 (Red); Vending Machine cards Series 3 (Green); World Hobby Fair
  - prezzi del set 24200: 3 righe, esempio `{"productId": 617299, "lowPrice": 171.25, "midPrice": 234.85, "highPrice": 399.99, "marketPrice": 220.69, "directLowPrice": null, "subTypeName": "Normal"}`

## 7. Fonti di immagini per le carte giapponesi

- Bulbagarden Archives, ricerca "Vending": 212 risultati, es. File:Vending machine SV.png; File:Vending Machine Adventures.png; File:Vending Machine VI.png; File:DPPtHGSS Vending Machine.png; File:RB Vending Machine.png
- Bulbagarden Archives, ricerca "Expansion Sheet": 127 risultati, es. File:SetSymbolVending.png; File:4PrizeBattleVendingS3.jpg; File:PokémonMachineVendingS3.jpg; File:20DamagefromConfusionVendingS3.jpg; File:3DeckBattleVendingS3.jpg
- Bulbagarden Archives, ricerca "Mew ex 151": 7 risultati, es. File:Mewex205PokémonCard151.jpg; File:Mewex193PokémonCard151.jpg; File:TCG Uniqlo Mew Kids.jpg; File:Mewex151PokémonCard151.jpg; File:MewexPaldeanFates216.jpg
- Bulbapedia, ricerca "Vending series": Vending Machine cards (TCG); Master Ball (Gym Challenge 116); Max Revive (Gym Challenge 117); Moon Stone (Vending S1); Nidorina (Vending S3); Pokémon Trading Card Game
- database ufficiale giapponese: risposta 200, 10 KB; inizio: `{
    "result": 1,
    "errMsg": "",
    "thisPage": 1,
    "maxPage": 607,
    "hitCnt": 23664,
    "cardStart": 1,
    "cardEnd": 39,
    "searchCondition": [
        "レギュレーション：すべてのカード"
    ],
    "regulation": "all",
    "cardList": [
        {
  `
- Limitless, carta SV2a 201: risposta 200, immagini trovate: https://limitlesstcg.nyc3.cdn.digitaloceanspaces.com/tpc/SV2a/SV2a_201_R_JP_LG.png; https://limitlesstcg.nyc3.cdn.digitaloceanspaces.com/tpc/SV2a/SV2a_201_R_JP.png; https://s3.limitlesstcg.com/sets/jp/SV2a.png
- TCG Collector, espansioni giapponesi: risposta 200, 1.9 MB, citazioni di "Vending": 38

