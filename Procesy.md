# 📜 Procesy

Přehled spuštěných a proběhlých procesů v Krameriovi (indexace, změny licencí, import, generování PDF apod.). Sem se promítnou i procesy spuštěné z administrace – např. nastavení licence nebo reindexace ze stránky [[Dokumenty|Dokumenty]].

![Procesy](https://github.com/user-attachments/assets/3acf924d-649d-4ba8-959a-fa44775c03c4)

## Ovládání

- **↺ Obnovit** – načte aktuální stav.
- **▶ Auto-refresh (10s)** – automatické obnovování seznamu každých 10 sekund.

## Filtry

| Filtr | Popis |
|---|---|
| **Stav** | Přepínací tlačítka s počty: *Vše*, *⏳ Naplánováno*, *✅ Dokončeno*, *❌ Selhalo*, *🛑 Zastaveno*. |
| **Období** | *Kdykoli*, *Dnes*, *Včera*, *7 dní*, *30 dní*, *Vlastní…* (rozsah **Od – do**). |
| **Spustil** | Zobrazí jen procesy vybraného uživatele. Stejný filtr nastavíte kliknutím na jméno uživatele v tabulce. |
| **Hledat na stránce** | Fulltextové hledání v načtené stránce (název, typ, UUID, uživatel…). |

**✕ Zrušit filtry** vrátí vše do výchozího stavu. Stránkování umí přejít na konkrétní stranu a nastavit 20–500 záznamů na stránku.

## Tabulka

| Sloupec | Popis |
|---|---|
| **Stav** | Stav procesu (naplánováno, běží, dokončeno, selhalo, zastaveno). |
| **Název procesu** | Popis procesu (např. *Main process for the profile add_license*). |
| **Spuštěn / Dokončen** | Čas spuštění a dokončení. |
| **Spustil** | Uživatel nebo servisní účet, který proces spustil. |
| **Akce** | **⏹** zastavit proces, **📋** zobrazit log procesu. |
