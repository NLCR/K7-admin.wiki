

















# Dokumenty

Stránka **📋 Dokumenty** je hlavní pracovní obrazovka K7 admin. Slouží k vyhledávání a filtrování dokumentů v indexu zvolené instance Kramerius 7 a k hromadným administrátorským operacím nad vybranými záznamy (licence, sbírky, úvodní stránka, kurátorské seznamy, reindexace, mazání).

Počet dokumentů v indexu (podle aktuálního filtru) je vidět přímo na záložce *Dokumenty* v horní navigaci.


> **Poznámka:** V hlavičce aplikace se volí **Instance** (knihovna), se kterou pracujete. Všechny údaje i akce na stránce se vztahují k této instanci. Bez přihlášení nebo bez administrátorských oprávnění běží aplikace v režimu **👁 Pouze čtení** – vyhledávání a kopírování funguje, akce měnící data jsou skryté.

---

## Režim zobrazení

Přepínač nad filtry určuje, jakou úroveň dokumentů tabulka zobrazuje:

| Režim | Co se zobrazí |
|---|---|
| **Hlavní díla** | Kořenové dokumenty – monografie, periodika, mapy, grafiky apod. (výchozí) |
| **Ročníky** | Ročníky periodik |
| **Čísla** | Jednotlivá čísla periodik |
| **Strany** | Jednotlivé strany |
| **Vše** | Všechny objekty bez ohledu na úroveň |

---

## Filtry

| Pole | Popis |
|---|---|
| **Název** | Vyhledání podle názvu dokumentu. |
| **Autor** | Vyhledání podle jména autora (např. `Verne`). |
| **UUID / PID** | Vyhledání konkrétního dokumentu podle identifikátoru (`uuid:…`). |
| **Rok od / Rok do** | Omezení roku vydání. |
| **Typ** | Model dokumentu: Monografie, Periodikum, Mapa, Grafika, Noty, Archiv, Rukopis, Zvukové záznamy, Sbírka. |
| **Licence** | Filtr podle licence: *(vše)*, *Bez licence*, `dnntt`, `dnnto`, `onsite`, `orphan`, `public`, `onsite-sheetmusic`, `nkp_public-contract`, `dnnt`. |
| **Rok úmrtí autora** | Hledá autory ve formátu *Příjmení, Jméno, RRRR-RRRR* podle roku úmrtí. Dotaz je pomalejší – doporučujeme kombinovat s dalšími filtry. |
| **Kurátorský seznam** | Zobrazí jen dokumenty zařazené do vybraného kurátorského seznamu. |
| **Na stránce** | Počet záznamů na stránku (10 – 1000). |

Tlačítkem **🔍 Hledat** se filtr použije, **✕ Vymazat** vrátí všechny filtry do výchozího stavu. Nad i pod tabulkou je stránkování s celkovým počtem stran a záznamů.

![Režim zobrazení a filtry](https://github.com/user-attachments/assets/e61207f8-f775-4b0b-a9b8-584b17023fde)

---

## Tabulka záznamů

| Sloupec | Popis |
|---|---|
| ☐ | Zaškrtávací pole pro výběr záznamu (hlavička vybere celou stránku). |
| **Název** ↕ | Název dokumentu (řaditelný). |
| **Autor** ↕ | Autoři a další původci (řaditelný). |
| **UUID / PID** | Identifikátor dokumentu – **kliknutím se zkopíruje** do schránky. Odkaz **↗** otevře dokument v Krameriovi. |
| **Rok** ↕ | Rok vydání (řaditelný). |
| **Typ** | Ikona modelu dokumentu (najetím myši se zobrazí název, např. *Monografie*). |
| **Licence** | Licence přiřazené dokumentu (např. `onsite`, `dnnto`). |
| **Vytvořeno** ↕ | Datum vytvoření záznamu v indexu (řaditelný, výchozí řazení od nejnovějších). |
| **SDNNT** | Stav v Seznamu děl nedostupných na trhu. |
| **Stran** | Počet stran. |
| **Akce** | **🔍** detail záznamu, **↺** reindexace dokumentu. |

![Tabulka – název, autor a UUID](https://github.com/user-attachments/assets/305a5c03-24db-4495-b4fd-c22cf2b0297a)

![Tabulka – rok, typ, licence a akce](https://github.com/user-attachments/assets/b176fbb0-4f0e-4184-b71a-c91cd7940dc3)

Tlačítka **☑ Vše** a **☐ Zrušit** nad tabulkou vyberou / zruší výběr všech záznamů na stránce.

---

## Detail záznamu

Ikona **🔍** v řádku otevře okno s detailem dokumentu.

![Detail záznamu](https://github.com/user-attachments/assets/4ab7402e-418d-42a6-a329-81f671105b0b)

V detailu jsou:

- **Akce:** ↗ Otevřít v Krameriovi, ↺ Reindexovat, 🗑 Smazat, 📋 UUID (zkopíruje identifikátor),
- **Údaje:** titul, UUID/PID, autor, model/žánr, rok vydání, licence, DNNT, dostupnost (`public` / `private`), datum vytvoření v indexu,
- **Podřízené záznamy** – u vícedílných dokumentů (např. periodik) se zde zobrazí ročníky / čísla / strany.

---

## Výběr a hromadné akce

Po zaškrtnutí jednoho nebo více záznamů se ve spodní liště zobrazí počet vybraných (*Vybráno: N*) a zpřístupní se hromadné akce. Akce typu *Zařadit* otevírají malé okno, ve kterém se zvolí cílová hodnota a operace se potvrdí.

![Výběr záznamů a nastavení licence](https://github.com/user-attachments/assets/df36c009-1ff8-4a3c-951a-b4a92ddbe606)

![Akce Zařadit a Indexace](https://github.com/user-attachments/assets/e13f42ab-a4a6-40dd-bc26-b2152214424f)

### Kopírovat

| Tlačítko | Akce |
|---|---|
| **📋 UUID** | Zkopíruje UUID vybraných záznamů do schránky. |
| **📊 Data** | Zkopíruje data vybraných záznamů do schránky (pro vložení do tabulky). |
| **⬇ CSV** | Stáhne vybrané záznamy jako CSV soubor `k7-export-<časové razítko>.csv` (název, autoři, PID, rok, model, licence, datum vytvoření, DNNT, dostupnost). |

### Zařadit

| Tlačítko | Akce |
|---|---|
| **⚖ Licence** | Nastaví (**✓ Nastavit**) nebo odebere (**✕ Odebrat**) zvolenou licenci. Pro každý dokument se v Krameriovi spustí samostatný proces. Odkaz *⚙ Nastavení licencí* vede do konfigurace licencí. |
| **🗂 Sbírka** | Přidá dokumenty do vybrané sbírky v Krameriovi – **sbírku vidí i čtenáři**. Odkaz *⚙ Spravovat sbírky* otevře správu sbírek. |
| **⭐ Úvodní stránka** | Přidá díla do vybraného seznamu na úvodní stránce webu – **objeví se tam hned**. Odkaz *⚙ Upravit úvodní stránku* otevře nastavení úvodní stránky. |
| **📋 Kurátorský seznam** | Přidá dokumenty do interního pracovního seznamu v administraci – **čtenáři ho nevidí**. Odkaz *⚙ Spravovat seznamy* otevře správu kurátorských seznamů. |

#### Přidání dokumentu na úvodní stránku

1. Vyhledejte dokumenty a zaškrtněte je v tabulce.
2. Ve spodní liště klikněte na **⭐ Úvodní stránka**.
3. V okně *Přidat na úvodní stránku* vyberte seznam (např. *Výběr z nejčtenějších knih*). Volbou **＋ Nový úvodní seznam…** lze založit nový.
4. Klikněte na **➕ Přidat** – díla se na úvodní stránce webu objeví hned.

![Přidání dokumentů na úvodní stránku](https://github.com/user-attachments/assets/85f5a4cc-594d-4481-b1c3-9b51c9148487)

Pořadí a podobu sekcí úvodní stránky upravíte tlačítkem **⚙ Upravit úvodní stránku** (vede do [[Konfigurace|Konfigurace]] → Úvodní stránka).

### Indexace

| Tlačítko | Akce |
|---|---|
| **↺ Reindexovat** | Spustí reindexaci vybraných dokumentů. Po dokončení se zobrazí souhrn (počet úspěšných / chybných). |
| **🗑 Smazat** | Smaže vybrané dokumenty. ⚠️ **Akce je nevratná** – před potvrzením pečlivě zkontrolujte výběr. |

> Akce ze skupin *Zařadit* a *Indexace* jsou dostupné jen přihlášeným uživatelům s administrátorskými oprávněními. V režimu *Pouze čtení* jsou skryté.
