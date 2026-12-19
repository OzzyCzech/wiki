---
title: Coding Agent Tools
description: Přehled prostředí pro AI coding agenty se zaměřením na Orca, T3 Code, Herdr, cmux a Rex.
created: 2026-04-06
updated: 2026-12-19
---

Prostředí pro práci s více AI coding agenty: paralelní úkoly, přehled o jejich stavu a kontrola změn. Některá přidělují úkolům samostatné Git worktrees, jiná se soustředí na terminály a vzdálené sessions. Worktree odděluje pracovní kopie kódu; samo o sobě není bezpečnostní sandbox.

## Orca

[Orca](https://orca.dev/) spojuje agenty, terminály, Git a prohlížeč do jednoho vývojového prostředí.

- **Paralelní práce:** každý úkol má vlastní Git worktree; stejný problém lze zadat více agentům a porovnat výsledky. Funguje s Claude Code, Codexem i dalšími CLI agenty a jejich stávajícími předplatnými.
- **Kontrola výstupu:** diffy s komentáři pro agenta, vestavěný prohlížeč a režim pro výběr UI prvku včetně HTML a stylů. CLI umožňuje agentům řídit prostředí, prohlížeč i desktopové aplikace a plánovat automatizace. Orca Bots přebírají úkoly ze Slacku, Linearu nebo GitHubu.
- **Dostupnost:** macOS, Windows a Linux; vzdálený běh přes SSH či vlastní server, mobilní doprovod pro iOS a Android. Zdarma, open source (MIT).

```bash
brew install --cask stablyai/orca/orca  # plný název; samotné orca je jiný cask
```

[Instalace](https://orca.dev/docs/install) · [dokumentace](https://orca.dev/docs)

## T3 Code

[T3 Code](https://github.com/pingdotgg/t3code) nabízí společné chatové rozhraní pro lokálně i vzdáleně běžící agenty.

- **Agenti:** Claude Code, Codex, Cursor, OpenCode, Grok Build a další včetně agentů přes ACP. Využívá již přihlášené agenty; v průběhu vlákna lze změnit model nebo předat úkol jinému agentovi.
- **Práce s kódem:** samostatný worktree pro vlákno, prohlížení diffů, commit, push a vytvoření pull requestu přímo z aplikace.
- **Dostupnost:** desktop pro macOS, Windows a Linux, web, iOS a Android se stejnými vlákny. Připojení přes lokální síť, Tailscale nebo T3 Connect. Open source (MIT).

```bash
npx t3@latest                # vyzkoušení bez instalace
brew install --cask t3-code  # macOS
```

Před spuštěním musí být alespoň jeden agent nainstalovaný a přihlášený.

## Herdr

[Herdr](https://herdr.dev/) je přizpůsobitelné prostředí pro terminálové agenty; rozložení, ovládání i funkce lze měnit pomocí agenta.

- **Běh na pozadí:** terminály vlastní server `herdr-core`, takže zavření aplikace práci nepřeruší. Po restartu serveru či stroje se obnoví panely a adresáře, ale agenti se automaticky znovu nespustí.
- **Koordinace:** stav pracuje / hotovo / čeká na vstup u agentů s protokolem OSC 7501. Přes CLI `hc` mohou agenti spouštět pomocníky, posílat jim zadání a přijímat výsledky.
- **Dostupnost:** macOS na Apple silicon, Windows a Linux, mobilní aplikace pro iOS a Android; vzdálené stroje přes SSH. Open source (Apache-2.0).

Původní [Herdr TUI](https://herdr.dev/tui) zůstává samostatným programem s vlastním serverem; sessions s desktopovou aplikací nesdílí.

## cmux

[cmux](https://cmux.com/) je nativní terminál pro macOS ve Swiftu a AppKitu, s vykreslováním přes libghostty.

- **Přehled:** vertikální taby zobrazují větev, adresář a porty; panely a notifikace upozorňují na agenty čekající na vstup. Spustí libovolného terminálového agenta.
- **Automatizace:** CLI a socket API pro panely, čtení terminálu i ovládání vestavěného prohlížeče. Podporuje zobrazení týmů agentů v samostatných panelech a vzdálené workspaces přes SSH.
- **Dostupnost:** macOS 14+; zdarma, open source (GPL-3.0-or-later, serverové služby pod BSL 1.1). Obnovuje rozložení a historii terminálů; iOS doprovod je v betě s předběžným přístupem přes cmux Pro, který chystá i cloudové stroje.

```bash
brew tap manaflow-ai/cmux
brew install --cask cmux
```

[README na GitHubu](https://github.com/manaflow-ai/cmux)

## Rex

[Rex](https://www.superlogical.com/rex/docs/installation) je terminálový multiplexer s odděleným serverem a klienty pro přístup k agentům z více zařízení.

- **Trvalé sessions:** zavření klienta nezastaví procesy na serveru. Po restartu serveru obnoví rozložení; pokračování konkrétního programu závisí na podpoře a pravidlech obnovy, například u Claude Code.
- **Ovládání agentem:** CLI `rex`, serverové API a Lua skripty umožňují otevírat taby, dělit panely, zadávat příkazy a číst výstupy. Integrace se nastavuje přes `rex skill setup`.
- **Dostupnost:** od 3. prosince 2026 otevřený všem bez waitlistu a účtu, zdarma. macOS klient (macOS 15+), iOS aplikace v App Store, servery pro Linux a FreeBSD; Windows klient je v alfě na pozvánku. Vzdálený přístup přes SSH či Tailscale.

[Integrace agentů](https://www.superlogical.com/rex/docs/automate/agent-skill) · [obnova sessions](https://www.superlogical.com/rex/docs/features/session-restore) · [vzdálený přístup](https://www.superlogical.com/rex/docs/linux/remote-access)

## Další nástroje

- **[Paseo](https://paseo.sh/)** — společné desktopové, webové a mobilní rozhraní pro coding agenty.
- **[Superset](https://superset.sh/)** — paralelní agenti v Git worktrees, vzdálené workspaces a automatizace.
- **[goose](https://goose-docs.ai/)** — lokální agent s CLI, desktopem a rozšířeními přes MCP.
- **[Graftty](https://github.com/btucker/graftty)** — macOS multiplexer se sessions podle Git worktree.
- **[Vertical Tabs](https://verticaltabs.com/)** — terminálové workspaces s vertikálními taby a Git GUI.
- **[Wortel](https://wortel.sh/)** — macOS terminál s worktrees a vestavěnými diffy.
- **[Nimbalyst](https://nimbalyst.com/)** — vizuální editace a kontrola výstupů agentů.
- **[MonoCode](https://www.usemono.dev/)** — desktopové GUI pro více CLI agentů.
- **[Harness](https://www.autonomous.ai/harness-app)** — správa agentů napříč lokálními a vzdálenými stroji.
- **[Agentation](https://www.agentation.com/)** — anotace UI prvků a předávání kontextu agentům.
- **[JetBrains Air](https://air.dev/)** — vývojové prostředí pro paralelní ACP agenty.
- **[Emdash](https://emdash.com/)** — paralelní úkoly v worktrees s kontrolou změn a náhledem aplikace.
- **[Conductor](https://www.conductor.build/)** — Mac aplikace pro agenty v oddělených pracovních prostorech.
