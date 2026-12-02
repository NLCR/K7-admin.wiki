# 🌐 IP adresy

Sledování aktivity podle IP adres a správa zákazů (banů) pro adresy, které nadměrně zatěžují digitální knihovnu (např. roboti a hromadné stahování).

> 🔒 **Citlivá data.** Stránka zobrazuje IP adresy návštěvníků a jména správců. Na snímku jsou IP adresy, důvody zákazu i jména nahrazené zástupnými hodnotami.

![IP adresy](https://github.com/user-attachments/assets/1ad131b3-1bcf-4f34-9f0a-9cfee23595b4)

## Aktivita podle IP adres

Přístupy zaznamenané statistikami Krameria. Každý den se vyhodnocuje samostatně (denní limit, časové pásmo Europe/Prague).

1. Zadejte období **Od / Do** a práh **Alespoň přístupů za den**.
2. Klikněte na **Načíst IP přehled** – zobrazí se IP adresy, které v některém dni práh překročily.
3. Z přehledu lze adresu zakázat – **zákaz se uloží až po potvrzení.**

Tlačítko **Přidat ruční zákaz** umožní zakázat konkrétní adresu bez načítání přehledu.

## Zabanované IP adresy

Seznam aktivních zákazů se sloupci **IP adresa**, **Důvod**, **Platí do** (datum nebo *Trvale*), **Uložil** a **Stav**.

- **Zobrazit i vypršené a odvolané** – zobrazí i neaktivní zákazy,
- **↻ Obnovit** – načte seznam znovu,
- **🔍** u IP adresy – zjistí lokaci adresy,
- **Zrušit zákaz** – odvolá zákaz u dané adresy,
- **Stáhnout pravidla Apache / nginx** – stáhne aktuální zákazy jako konfiguraci pro webový server.

## Napojení webového serveru

Zákazy samotné přístup neblokují – vynucuje je webový server (Apache / nginx), který si přebírá **pouze aktivní zákazy** dané knihovny. Připojení se nastavuje podle README a skriptu `scripts/sync-ip-bans.py` (volba `--server apache` nebo `--server nginx`). Adresa exportu pro synchronizaci je uvedená přímo na stránce v administraci.
