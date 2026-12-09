# Rättskälla docs

Mintlify-sajt för Rättskälla MCP och skill library. Sidorna är MDX med YAML-frontmatter; inställningarna står i `docs.json`. Push till `main` publicerar.

## Genererade sidor

`mcp-verktyg/referens/` och `skills/referens/`, och navigeringen för dem i `docs.json`, skrivs av `scripts/export_mintlify_docs.py` i repot `legal-rag`:

    python scripts/export_mintlify_docs.py ~/rattskalla-docs

Redigera dem inte för hand. Ändra koden eller skill-biblioteket och kör skriptet igen.

## Stil

- Svensk löptext, engelska verktygs- och parameternamn i `kod`.
- Korta meningar. Förklara juridiska termer. Inget marknadsföringsspråk.
- Påstå inget om täckning, kvalitet eller granskning som inte står i `legal-rag`.
- Skill-sidornas ägare, ursprung och granskning kommer ur `catalog.json`. Skriv aldrig för hand att en skill är granskad.
- MCP-sidor bär rutan "Inte öppen för alla än" så länge MCP:n inte är öppen. Skill-sidor bär "Alpha – inte juridiskt granskad".
- Forskningsstöd, inte juridisk rådgivning.
