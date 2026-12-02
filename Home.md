# K7 admin

Webová administrace pro správu digitálních knihoven **Kramerius 7**. Umožňuje přepínat mezi instancemi jednotlivých knihoven, vyhledávat dokumenty v indexu a provádět nad nimi hromadné administrátorské operace (licence, sbírky, úvodní stránka, reindexace).

## Dokumentace

- [[Dokumenty|Dokumenty]] – vyhledávání, filtrování a hromadné operace nad dokumenty v indexu

## Přihlášení

Administrace se přihlašuje přes **Keycloak** vybrané knihovny. Po otevření aplikace se zobrazí seznam instancí – zvolte knihovnu a přihlaste se svým účtem. Některé instance jsou dostupné i bez přihlášení; bez přihlášení (nebo bez administrátorských oprávnění) běží aplikace v režimu **👁 Pouze čtení** a akce měnící data jsou skryté.

## Konfigurace Keycloaku knihovny

Aby se do administrace mohli přihlásit uživatelé dané knihovny, musí správce Keycloaku knihovny povolit adresu, na které K7 admin běží. Návod je dostupný i přímo v aplikaci – na přihlašovací obrazovce odkaz **❓ Přihlášení nefunguje?** Tam jsou adresy už doplněné podle toho, kde je administrace otevřená, a lze je zkopírovat tlačítkem *Kopírovat*.

V příkladech níže je `<URL administrace>` adresa, na které K7 admin běží (např. `https://admin.example.org/k7_v2`), a `<origin administrace>` totéž bez cesty (např. `https://admin.example.org`).

1. Otevřete administraci Keycloaku knihovny – `<adresa Keycloaku>/admin` – a přihlaste se jako správce realmu.
2. Vlevo nahoře vyberte realm **`kramerius`**.
3. V menu **Clients** otevřete klienta **`krameriusClient`**, záložka **Settings**, část **Access settings**.
4. Do **Valid redirect URIs** přidejte řádek:
   ```
   <URL administrace>/*
   ```
5. Do **Valid post logout redirect URIs** přidejte:
   ```
   <URL administrace>/*
   ```
6. Do **Web origins** přidejte:
   ```
   <origin administrace>
   ```
7. Klikněte na **Save**. Změna platí okamžitě, Kramerius není potřeba restartovat.

> **Pokud administrace běží přes HTTP** (ne HTTPS): v **Realm settings → General** musí být **Require SSL** nastaveno na `none` nebo `external requests` (pro adresy z vnitřní sítě). Bezpečnější je provozovat administraci na HTTPS.

> **Když se administrace přestěhuje** na jinou adresu, je potřeba hodnoty v Keycloaku doplnit znovu pro novou adresu.

### Kdo se může přihlásit

Uživatel z Keycloaku knihovny, který má v Krameriu roli s právem **Admin čtení** (`a_admin_read`). Úpravy dokumentů, licencí a oprávnění vyžadují další práva (např. **Editace práv**) – ta se nastavují v administraci v sekci **Konfigurace → Oprávnění**.
