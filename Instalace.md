# Před instalací potřebujete

- Nainstalované **Node.js**
- **PostgreSQL** databázi
- Nainstalovaný **Git**
- Libovolný **editor kódu**

# Začátek instalace

Naklonujte tento repozitář:

```bash
  git clone https://github.com/vojhab/web-crawler.git
```

Otevřete terminál v adresáři s repozitářem nainstalujte všechny potřebné balíčky:

```bash
  npm install
```

Vytvořte .env soubor, vložte do něj tento kód a doplňte hodnoty dle svých potřeb:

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

V PostgreSQL databázi vytvořte tabulku se stejným názvem, jaký je v .env souboru u CRAWLED_TABLE, která bude sloužit pro ukládání imformací o nalezených webech:

```sql
CREATE TABLE name (
  id SERIAL PRIMARY KEY,
  timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
  url TEXT NOT NULL,
  title TEXT,
  description TEXT,
  keywords TEXT,
  headings TEXT[],
  links TEXT[],
  texts TEXT[]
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

Nakonec vložte do tabulky "queue" url adresu, na které má web crawler začít:

```sql
INSERT INTO queue (url) VALUES ('https://www.example.com');
```