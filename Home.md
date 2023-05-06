# Náplň projektu

Tento projekt využívá moderní technologie pro sběr a ukládání dat z webových stránek. Framework Node.js umožňuje rychlý a efektivní běh web crawleru. Navíc, díky PostgreSQL databázi, která je použita jako úložiště informací, jsou data snadno a rychle dostupná pro další použití.

# Budoucnost projektu

V budoucnosti je plánováno rozšíření projektu o další funkce a vylepšení. Jedním z těchto rozšíření by mohlo být přidání možnosti sběru různých typů mediálního obsahu, jako jsou obrázky a videa. To by umožnilo projektu sbírat a ukládat mnohem více informací. Dalším plánovaným vylepšením je optimalizace kódu pro efektivnější sběr dat, což by mohlo zlepšit rychlost.

Kromě toho se již pracuje na [vyhledávači Ding](https://github.com/vojhab/ding-search), který využívá shromážděná data z databáze. Tento vyhledávač umožní uživatelům snadno vyhledávat a procházet webové stránky, které jsou v databázi uloženy.

Časem je také zamýšleno přidat spoustu nových funkcí a změn. Mezi ně patří:

- [x] použít [pgvector](https://github.com/pgvector/pgvector) pro ukládání vnoření slov
- [ ] pokud není dostupný popis stránky, vytvořit ho pomocí [facebook/bart-large-cnn](https://huggingface.co/facebook/bart-large-cnn) (nebo podobného modelu)
- [ ] pokud nejsou dostupná klíčová slova stránky, extrahovat je pomocí [ml6team/keyphrase-extraction-distilbert-inspec](https://huggingface.co/ml6team/keyphrase-extraction-distilbert-inspec)
- [ ] použít [@huggingface/inference](https://www.npmjs.com/package/@huggingface/inference) pro přístup k [Inference API od Hugging Face](https://huggingface.co/inference-api) (nebo podobného modelu)