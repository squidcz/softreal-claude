# Softreal – plugin pro Claude

Připojí Clauda k MCP serveru Softrealu (`https://mcp.softreal.cz/`). Claude pak může
číst nabídky nemovitostí, poptávky, klienty, reakce z realitních portálů, kalendář a úkoly,
ke kterým má přihlášený uživatel přístup.

Ve výchozím stavu konektor jen čte. Data může měnit, jen když to umí verze Softrealu
kanceláře a uživatel to při připojení výslovně povolí (volba „Povolit asistentovi i změny“).
I pak mění jen to, co smí uživatel měnit ve webovém rozhraní Softrealu, a jen na jeho pokyn.

## Instalace (Claude Code)

Z marketplace v tomto repozitáři (GitHub `squidcz/softreal-claude`):

```
/plugin marketplace add squidcz/softreal-claude
/plugin install softreal@softreal
```

Lokálně pro vývoj:

```
claude --plugin-dir .
```

Po instalaci spusť `/mcp`, vyber server `softreal` a přihlas se do Softrealu (OAuth).

## Příklady dotazů

- Najdi moje nabídky v Softrealu.
- Shrň moje poptávky v Softrealu.
- Najdi klienta v Softrealu.

## Odkazy

- Web: https://www.softreal.cz/
- Podpora: https://www.softreal.cz/kontakt
- Ochrana soukromí: https://mcp.softreal.cz/privacy#soukromi
- Podmínky: https://mcp.softreal.cz/privacy#podminky
