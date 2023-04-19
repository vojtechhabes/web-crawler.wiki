# Soubory

Projekt se skládá ze tří hlavních souborů: **crawler.js**, **app.js** a **.env**.

- **crawler.js** obsahuje funkce pro sbírání dat z webových stránek a práci s databází. Obsahuje tedy funkce pro získávání dat z URL, ukládání těchto dat do databáze a další funkce pro práci s databází.

- **app.js** obsahuje hlavní běhovou smyčku programu.

- **.env** soubor obsahuje konfigurační proměnné, jako jsou informace o připojení k databázi, tabulky používané v databázi a informace o User-Agent hlavičce pro HTTP požadavky.

# Základní princip

Základní princip fungování tohoto projektu spočívá v tom, že program sbírá data z webových stránek a ukládá je do databáze. Program běží ve smyčce, kde postupně zpracovává jednotlivé stránky a přidává nové odkazy do fronty pro další zpracování.

# Běhová smyčka
Běhová smyčka programu provádí následující činnosti:

1. Připojení k databázi pomocí pg modulu a proměnných z .env souboru.
2. Získání nejstaršího záznamu z tabulky QUEUE_TABLE.
3. Pokud je záznam null (fronta je prázdná), smyčka se ukončí a program skončí.
4. Pokud je záznam nalezen, zavolá funkci crawl() z crawler.js.
5. Funkce crawl() získá informace o webové stránce pomocí funkce getDataAboutWebsite(), uloží data do databáze pomocí funkce writeCrawledWebsite(), a přidá odkazy na další stránky do fronty pro další zpracování pomocí funkce addLinksToQueue().
6. Poté, co je stránka zpracována, smaže se záznam z tabulky QUEUE_TABLE.
7. Před dalším zpracováním se provede pauza na jednu sekundu pomocí setTimeout() funkce.
