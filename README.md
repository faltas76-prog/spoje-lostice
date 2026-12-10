# Odjezdy Loštice

Mobilní aplikace (PWA) pro rychlé hledání spojů z Loštic a zpět. Každé klepnutí otevře IDOS s vyplněným spojením.
Obsahuje autobusy do okolních obcí a měst, vlaky Moravičany ⇄ Olomouc a rychlíky Zábřeh na Moravě ⇄ Praha.

## Nasazení na GitHub Pages

1. Na GitHubu vytvořte nový repozitář (třeba `lostice-odjezdy`).
2. Přes **Add file → Upload files** nahrajte všechny soubory z této složky přímo do kořene repozitáře:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `README.md`.
3. V repozitáři otevřete **Settings → Pages**. U **Source** zvolte **Deploy from a branch**, větev `main` a složku `/ (root)`, pak uložte.
4. Za minutu dvě se objeví adresa `https://VAŠE-JMÉNO.github.io/lostice-odjezdy/`.

## Instalace na telefon

- **Android (Chrome):** otevřete adresu, klepněte na **Nainstalovat** v dolní části stránky nebo v menu na **Přidat na plochu / Nainstalovat aplikaci**.
- **iPhone (Safari):** klepněte na **Sdílet** a pak na **Přidat na plochu**.

Aplikace se pak spouští z plochy na celou obrazovku a otevře se i bez připojení. Vyhledávání v IDOS samozřejmě internet potřebuje.

## Úpravy

- Seznam obcí je v `index.html` v proměnné `DESTS`. Když IDOS potřebuje upřesnění názvu, přidejte ho do `QUERY` (například Mohelnice je tam jako `Mohelnice,,aut.st.`).
- Po změně souborů zvyšte číslo verze v `sw.js` (`lostice-v1` na `lostice-v2`), aby se telefony aktualizovaly.
- Vzhled (Auto, Den, Noc, Cyber) se přepíná dole na stránce a pamatuje se. Barvy jednotlivých vzhledů jsou na začátku `<style>` v `index.html`.
- Když IDOS napíše „upřesněte výchozí nebo cílový bod spojení“, otevřete v aplikaci „Názvy zastávek pro IDOS“ a u dané obce zapište přesný název zastávky z nabídky IDOS. Uloží se v telefonu.
