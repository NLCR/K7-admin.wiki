# 🗂️ Sbírky

Správa sbírek v Krameriovi – vytváření, úpravy, mazání a správa dokumentů ve sbírkách. **Sbírky vidí i čtenáři** na webu digitální knihovny.

![Správa sbírek](https://github.com/user-attachments/assets/086e7e5c-6f14-46ac-b3f2-f49bb3f9a17f)

## Seznam sbírek

Tabulka zobrazuje všechny sbírky instance:

| Sloupec | Popis |
|---|---|
| **Název sbírky** | Název (řaditelný). |
| **PID / UUID** | Identifikátor sbírky. |
| **Vytvořeno** | Datum vytvoření. |
| **Licence** | Licence přiřazená sbírce. |
| **Akce** | **🔍** detail, **✏️** editace, **🗑** smazání sbírky. |

## Nová sbírka / editace

Tlačítko **➕ Nová sbírka** (nebo ✏️ u existující sbírky) otevře formulář:

- **Název (CZE)** – povinný, **Název (ENG)**,
- **Popis (CZE)**, **Popis (ENG)**,
- **Náhled sbírky** – *📚 Vybrat ze zařazených dokumentů* nebo *⬆ Nahrát obrázek*,
- **Standalone** – *Ne (interní)* nebo *Ano (veřejná sbírka)*.

Uložení potvrďte tlačítkem **✓ Uložit**. Změny se v Krameriovi mohou projevit s malým zpožděním.

## Detail sbírky

Ikona **🔍** otevře detail sbírky s údaji (PID, licence, datum vytvoření, počet položek) a se seznamem dokumentů ve sbírce.

![Detail sbírky](https://github.com/user-attachments/assets/624ea0d7-934c-44fc-9b38-0bb8b51cc93a)

- **➕ Přidat dokument do sbírky** – zadejte UUID dokumentů (jedno na box, vložený seznam se rozdělí automaticky) a klikněte na **➕ Přidat do sbírky**.
- **☑ Přidat N vybraných z tabulky** – přidá dokumenty zaškrtnuté na stránce [[Dokumenty|Dokumenty]].
- **✕** u dokumentu v seznamu jej ze sbírky odebere.

Dokumenty lze do sbírky přidávat také hromadně ze stránky [[Dokumenty|Dokumenty]] (tlačítko **🗂 Sbírka** ve spodní liště) nebo z [[UUID Analyzátor|UUID Analyzátor]].
