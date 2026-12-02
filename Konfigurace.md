# ⚙️ Konfigurace

Konfigurace webu pro čtenáře (klienta Krameria), licencí a oprávnění. **Vše se ukládá přímo do Krameria** zvolené instance – adresa instance je uvedena pod záložkami (*Instance: …*).

Konfigurace je rozdělená do šesti záložek:

- [🎛 Obecné](#-obecné)
- [🏠 Úvodní stránka](#-úvodní-stránka)
- [⚖ Licence](#-licence)
- [📄 Stránky a soubory](#-stránky-a-soubory)
- [📥 Import a záloha](#-import-a-záloha)
- [🔐 Oprávnění](#-oprávnění)

Vícejazyčná pole mají přepínač jazyků **CS / EN / SK / PL / DE**.

---

## 🎛 Obecné

![Konfigurace – Obecné](https://github.com/user-attachments/assets/6cf4c2fb-d268-4671-97e7-c488075eb821)

Nastavení je rozdělené do skupin (rychlá navigace vlevo):

| Skupina | Obsah |
|---|---|
| 🏛 **Knihovna** | Název knihovny, kód (sigla), kontaktní e-mail, logo (i pro tmavý režim), adresa administrace. |
| 📢 **Oznámení** | Proužek nahoře na webu pro všechny návštěvníky; pro skrytí text smažte. |
| 🔌 **Připojení ke službám** | Kramerius API, citace, PDF, georeference. |
| 🌐 **Jazyky** | Jazyky rozhraní. |
| 🧩 **Funkce** | Co klient čtenářům nabízí. |
| ⬇ **Export dokumentů** | Formáty v panelu Export. |
| 🖼 **Prohlížeč** | Režimy a tlačítka prohlížeče. |
| 🔎 **Vyhledávání** | Typy dokumentů a filtry. |
| 📄 **Stránky pro návštěvníky** | O projektu, podmínky užití… |
| 🦶 **Patička** | HTML patička webu. |
| 📈 **Analytika a mapy** | Google Analytics, Matomo, Google Maps. |
| 🤖 **AI služby** | Jazykový model a předčítání. |
| ⚙ **Ostatní** | Lišta pro souhlas s cookies, zámky. |
| { } **Pokročilé: celý JSON** | Přímá úprava JSON konfigurace pro klíče, které formulář nepokrývá. |

---

## 🏠 Úvodní stránka

- **Úvodní text** – *Nadpis* (velký nadpis nad vyhledávacím polem) a *Podnadpis*.
- **Sekce úvodní stránky** – sekce v pořadí, v jakém se zobrazí na webu (např. *Návrhy hledání*, *Výběr z nejčtenějších knih*, *Typy dokumentů*). U každé sekce lze přepnout viditelnost (👁), měnit pořadí (↑ ↓), sekci smazat a rozbalit její nastavení (▸).

![Konfigurace – sekce úvodní stránky](https://github.com/user-attachments/assets/071733f5-807d-4070-af36-c3f32b20b9ec)

> 💡 Dokumenty do úvodních seznamů nejpohodlněji přidáte na stránce [[Dokumenty|Dokumenty]]: označte je v tabulce a ve spodní liště klikněte na **⭐ Úvodní stránka** (viz [[postup|Dokumenty#přidání-dokumentu-na-úvodní-stránku]]).

---

## ⚖ Licence

Vlevo je seznam **licencí v klientovi** (pořadí = pořadí ve filtrech) se štítkem přístupu (*Volně (kdokoli)*, *Po přihlášení*, *Jen ve studovně (terminál)*) a případně informací *není v Krameriu*. Níže jsou licence, které v Krameriu existují, ale nemají nastavení (klient je zobrazí jen s technickým názvem); lze založit i **＋ Novou licenci v Krameriu**.

Po kliknutí na licenci se vpravo zobrazí její nastavení:

![Konfigurace – Licence](https://github.com/user-attachments/assets/4b5100b9-dacf-44e6-96c7-036821e9cb1a)

- **Licence v Krameriu** – popis a priorita licence (priorita určuje, která licence rozhoduje, když má dokument licencí víc),
- **Kdo má k dokumentům přístup** – pravidla v Krameriu, platí okamžitě; rychlá volba *Všichni*, *Přihlášení*, *Z IP adres (studovna)* nebo *Vlastní pravidlo…*. Pravidla se sčítají – čtenáři stačí splnit kterékoli z nich,
- **Název pro čtenáře** a **Přístup** (štítek v klientovi),
- **Co smí čtenář s dokumentem dělat** – PDF, tisk, obrázek v plném rozlišení, text (OCR) a AI funkce…; *Výchozí* = podle výchozích akcí pro všechny licence. Má-li dokument víc licencí, platí ta nejprůchodnější.

---

## 📄 Stránky a soubory

HTML stránky a obrázky uložené v Krameriovi (např. *O projektu*, *Copyright*, *FAQ*, *GDPR* v jednotlivých jazycích). U každého souboru je vidět, kolikrát je v konfiguraci použitý.

![Konfigurace – Stránky a soubory](https://github.com/user-attachments/assets/9d30cf7b-5394-4723-bffe-40e125f5b194)

- **＋ Nová stránka**, **⬆ Nahrát soubory**, filtr podle názvu,
- u souboru: **✏️ Upravit**, **🔗** odkaz, **👁** náhled, **🗑** smazání.

Odkazy na soubory se do konfigurace vkládají pomocí tlačítek u jednotlivých polí.

---

## 📥 Import a záloha

![Konfigurace – Import a záloha](https://github.com/user-attachments/assets/1827df4c-feed-4a41-94a9-a08de8dedf06)

- **Import z lokální konfigurace klienta** – vyberte složku s konfigurací knihovny (např. `public/local-config/nkp` obsahující `config-main.json`, `config-licenses.json`, `config-homepage.json` a složky `html`, `img`) nebo jednotlivé soubory. Nic se neuloží, dokud import nepotvrdíte.
- **Záloha a obnova** – **⬇ Stáhnout zálohu** uloží všechny tři konfigurace (obecná, licence, úvodní stránka) do jednoho JSON souboru; **⬆ Obnovit ze zálohy…** je nahraje zpět. HTML stránky a obrázky zůstávají v Krameriovi.

---

## 🔐 Oprávnění

Pravidla určují, **kdo** smí **jakou akci** a **za jakých podmínek**. Pravidla pro stejnou akci se sčítají; části jednoho pravidla (role, licence, IP adresy…) musí platit současně. **Změny platí v Krameriu okamžitě.** Přístup ke konkrétní licenci se nejpohodlněji nastavuje na záložce *Licence*.

![Konfigurace – Oprávnění](https://github.com/user-attachments/assets/c58eb350-c62f-4b25-b7ea-3299a7be9b25)

- Zobrazení **Podle rolí** nebo **Podle akcí**.
- **Oprávnění pro objekt** – zadáním UUID a **Zobrazit** se zobrazí pravidla pro konkrétní objekt; `uuid:1` = celý repozitář.
- U každé role (např. *Všichni návštěvníci* – `common_users`, `authenticated_users`, `kramerius_admin`) jsou akce seskupené do oblastí (*Čtení a stahování dokumentů*, *Správa obsahu*…). Zapnutím přepínače roli akci povolíte bez dalších podmínek; podmíněná pravidla (licence, IP adresy…) jsou uvedená pod akcí a lze je upravit (✏️) nebo smazat (🗑).
- Role, které čtenářům přiděluje přihlašovací systém, se přidávají dole v části **Role**.

> Pro přihlášení do administrace je potřeba právo **Admin čtení** (`a_admin_read`), viz [[Home|Home]].
