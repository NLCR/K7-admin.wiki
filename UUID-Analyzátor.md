# 🔍 UUID Analyzátor

Nástroj pro rychlou kontrolu konkrétních dokumentů podle jejich identifikátorů. Hodí se, když máte seznam UUID (např. z e-mailu, tabulky nebo hlášení chyby) a potřebujete zjistit, v jakém stavu dokumenty jsou, a případně s nimi hromadně něco udělat.

![UUID Analyzátor](https://github.com/user-attachments/assets/4e97b3d4-8aa3-402d-b8a3-95797e0ede75)

## Postup

1. Do pole vložte jedno nebo více UUID – každé na samostatný řádek nebo oddělené čárkou (předpona `uuid:` je volitelná).
2. Klikněte na **🔍 Analyzovat**.
3. Vpravo se pro každé UUID zobrazí karta se stavem dokumentu.

## Výsledky

Každá karta obsahuje:

- **UUID** a **název** dokumentu,
- štítky **licence**, **modelu** (např. `monograph`) a **roku vydání**,
- autora, datum **vytvoření v indexu** a **dostupnost** (`public` / `private`),
- akce pro jednotlivý dokument: **🔍 Detail**, **↺ Reindexovat**, **🗑 Smazat**, **↗ Kramerius** (otevře dokument v Krameriovi), **📋 UUID** (zkopíruje identifikátor).

## Hromadné akce

Pod polem pro zadání je panel pro hromadné akce nad zaškrtnutými výsledky (zaškrtávátko nahoře vybere / zruší všechny, např. *3 / 3 vybráno*):

| Sekce | Akce |
|---|---|
| **Indexace** | ↺ Reindexovat, 🗑 Smazat (⚠️ nevratné) |
| **Licence** | výběr licence a **✓ Nastavit** / **✕ Odebrat** |
| **Sbírka** | výběr sbírky a **➕ Přidat** |
| **Kurátorský** | výběr kurátorského seznamu a **➕ Přidat** |

Akce fungují stejně jako hromadné akce na stránce [[Dokumenty|Dokumenty]].
