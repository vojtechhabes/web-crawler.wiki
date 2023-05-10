# Před spuštěním potřebujete

- Nainstalované [Node.js](https://nodejs.org)
- [PostgreSQL v14](https://www.postgresql.org) databázi
- Nainstalované rozšíření [pgvector](https://github.com/pgvector/pgvector) na PostgreSQL databázi
- Nainstalovaný [Git](https://git-scm.com)
- Libovolný editor kódu

# Začátek spouštění

Naklonujte tento repozitář:

```bash
  git clone https://github.com/vojhab/web-crawler.git
```

Otevřete příkazový řádek v adresáři s naklonovaným repozitářem nainstalujte všechny potřebné balíčky:

```bash
  npm install
```

## .env soubor

Vytvořte .env soubor, vložte do něj tyto parametry a doplňte hodnoty dle svých potřeb:

```
USER_AGENT=
CRAWLED_TABLE=
QUEUE_TABLE=
DB_USER=
DB_HOST=
DB_NAME=
DB_PASSWORD=
DB_PORT=
```

## Konfigurace PostgreSQL

V PostgreSQL databázi vytvořte tabulku se stejným názvem, jaký je v .env souboru u CRAWLED_TABLE, která bude sloužit pro ukládání imformací o nalezených webech:

```sql
CREATE TABLE name (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
    url TEXT NOT NULL,
    title TEXT,
    description TEXT,
    keywords TEXT,
    content TEXT,
    links TEXT[],
    embeddings vector(512)
);
```

Dále vytvořte tabulku se stejným názvem, jaký je v .env souboru u QUEUE_TABLE, která bude sloužit pro ukládání odkazů, které ještě nebyly procházeny:

```sql
CREATE TABLE name (
  id SERIAL PRIMARY KEY,
  timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
  url TEXT NOT NULL
);
```

Vložte do tabulky QUEUE_TABLE url adresu (nebo více), na které má web crawler začít:

```sql
INSERT INTO name (url) VALUES ('https://www.example.com');
```

## Spuštění programu
```
npm run start
```