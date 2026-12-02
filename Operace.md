# ⚙ Operace

Stránka pro přímé operace nad dokumenty podle UUID – bez nutnosti je nejdřív vyhledávat. Je rozdělená do čtyř karet.

![Operace](https://github.com/user-attachments/assets/716ed88c-f7bd-462a-ab2a-315929e9b715)

## Zadávání UUID

Ve všech kartách se UUID zadávají do pole **UUID dokumentů** – jedno UUID na box. Vložený seznam (po řádcích, mezerách, čárkách nebo podle `uuid:`) se automaticky rozdělí na jednotlivá UUID.

## ↺ Reindexace

Reindexuje jeden či více dokumentů nebo celý index.

- **↺ Reindexovat dokumenty** – spustí reindexaci zadaných dokumentů.
- **⚠ Reindexovat celý index** – spustí reindexaci celého indexu. Jde o velmi náročnou operaci; používejte jen výjimečně.

## 🗑 Odstranění

Trvalé odstranění jednoho či více dokumentů tlačítkem **🗑 Odstranit dokumenty**.

> ⚠️ **Akce je nevratná!** Před spuštěním pečlivě zkontrolujte zadaná UUID.

## 🏷 Správa licencí

Nastaví nebo odebere licenci jednomu či více dokumentům: zadejte UUID, vyberte **Licenci** a klikněte na **✓ Nastavit** nebo **✕ Odebrat**. Pro každý dokument se v Krameriovi spustí proces.

## 📊 Stav indexu

Rychlý přehled aktuálního stavu Solr indexu – po kliknutí na **📊 Načíst stav** se zobrazí celkový počet dokumentů (objektů) v indexu.

---

Spuštěné operace lze sledovat na stránce [[Procesy|Procesy]].
