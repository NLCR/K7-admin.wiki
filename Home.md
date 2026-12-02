# K7 admin

Webová administrace pro správu digitálních knihoven **Kramerius 7**. Umožňuje přepínat mezi instancemi jednotlivých knihoven, vyhledávat dokumenty v indexu a provádět nad nimi hromadné administrátorské operace (licence, sbírky, úvodní stránka, reindexace).

## Dokumentace

- [[Dokumenty|Dokumenty]] – vyhledávání, filtrování a hromadné operace nad dokumenty v indexu

## Přihlášení

Administrace se přihlašuje přes **Keycloak** vybrané knihovny. Po otevření aplikace se zobrazí seznam instancí – zvolte knihovnu a přihlaste se svým účtem. Některé instance jsou dostupné i bez přihlášení; bez přihlášení (nebo bez administrátorských oprávnění) běží aplikace v režimu **👁 Pouze čtení** a akce měnící data jsou skryté.

Pokud přihlášení nefunguje, je potřeba administraci povolit v Keycloaku dané knihovny – návod je dostupný přímo na přihlašovací obrazovce (odkaz *„Přihlášení nefunguje?“*).
