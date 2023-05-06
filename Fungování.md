# Soubory

Projekt se skládá ze tří hlavních souborů: **crawler.js**, **app.js** a **.env**.

- **crawler.js** - Obsahuje funkce pro sbírání dat z webových stránek a práci s databází. Obsahuje tedy funkce pro získávání dat z URL, ukládání těchto dat do databáze a další funkce pro práci s databází.

- **app.js** - Obsahuje hlavní běhovou smyčku programu.

- **huggingface.js** - Obsahuje funkce využívající Hugging Face Inference API pro bezplatný přístup k AI modelům.

- **.env** - Soubor obsahuje konfigurační proměnné, jako jsou informace o připojení k databázi, tabulky používané v databázi a informace o User-Agent hlavičce pro HTTP požadavky.

# Základní princip

Program využívá pokročilé technologie, jako je generování vnoření slov, pro procházení a analýzu webových stránek, což umožňuje efektivní sběr dat z velkého množství různých zdrojů. Kromě toho umožňuje program také ukládání dat do PostgreSQL databáze, což je jedna z nejvýkonnějších a nejpoužívanějších databázových řešení na trhu.

Při běhu programu je vykonávána řada různých úloh, které umožňují efektivní sběr a zpracování dat. Program pracuje ve smyčce, kde z fronty postupně zpracovává jednotlivé stránky a přidává tam nové odkazy pro další zpracování. Tento postup umožňuje programu efektivně procházet většinu stránek na internetu.

# Běhová smyčka
Běhová smyčka programu provádí následující činnosti:

1. Připojení k databázi pomocí pg modulu a proměnných z .env souboru.
2. Získání nejstaršího záznamu z tabulky QUEUE_TABLE.
3. Pokud záznam není nalezen (fronta je prázdná), smyčka se ukončí a program skončí.
4. Pokud je záznam nalezen, zavolá se funkce crawl().
5. Funkce crawl() získá informace a vnoření slov o webové stránce pomocí funkce getDataAboutWebsite(), data pak uloží do databáze pomocí funkce writeCrawledWebsite(), a přidá odkazy na další stránky do fronty pro další zpracování pomocí funkce addLinksToQueue().
6. Poté, co je stránka zpracována, smaže se záznam z tabulky QUEUE_TABLE.
7. Před dalším zpracováním se provede pauza na jednu sekundu pomocí setTimeout() funkce.

## Zjednodušené vysvětlení smyčky

![web-crawler-functioning](https://raw.githubusercontent.com/vojhab/web-crawler/main/web-crawler-functioning.gif)
