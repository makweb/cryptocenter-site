# Graph Report - cryptocenter-site  (2026-12-18)

## Corpus Check
- 7 files · ~10,959 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: (none) 3, .xml 3)

## Summary
- 55 nodes · 82 edges · 6 communities
- Extraction: 84% EXTRACTED · 15% INFERRED · 1% AMBIGUOUS · INFERRED: 12 edges (avg confidence: 0.87)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `1ba67fb7`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Макет «Об издании» (журнальный стиль)
- loadMarket
- Граф знаний (graphify) — правила работы
- Кибер-макет статьи «Одно слово за раз»
- Реестр решений: перенос статики cryptocenter.finance на дроплет
- Кибер-макет «Пульс рынка» (живая карта рынка)

## God Nodes (most connected - your core abstractions)
1. `Кибер-макет статьи «Одно слово за раз»` - 9 edges
2. `Реестр решений: перенос статики cryptocenter.finance на дроплет` - 8 edges
3. `Макет «Об издании» (журнальный стиль)` - 6 edges
4. `Макет «Поиск» (журнальный стиль)` - 6 edges
5. `loadMarket()` - 6 edges
6. `renderMap()` - 6 edges
7. `Кибер-макет «Мой терминал» (кабинет читателя)` - 6 edges
8. `Принцип честности: нет связи с источником — виджет молчит` - 5 edges
9. `Макет рубрики «Крипта» (журнальный стиль)` - 5 edges
10. `Макет статьи «Одно слово за раз» (журнальный стиль)` - 5 edges

## Surprising Connections (you probably didn't know these)
- `Кибер-макет рубрики «Крипта»` --semantically_similar_to--> `Макет рубрики «Крипта» (журнальный стиль)`  [INFERRED] [semantically similar]
  mockups-cyber/rubrika.html → mockups/rubrika.html
- `Кибер-макет «Поиск»` --semantically_similar_to--> `Макет «Поиск» (журнальный стиль)`  [INFERRED] [semantically similar]
  mockups-cyber/poisk.html → mockups/poisk.html
- `Кибер-макет статьи «Одно слово за раз»` --semantically_similar_to--> `Макет статьи «Одно слово за раз» (журнальный стиль)`  [INFERRED] [semantically similar]
  mockups-cyber/statya.html → mockups/statya.html
- `offline()` --implements--> `Принцип честности: нет связи с источником — виджет молчит`  [INFERRED]
  mockups-cyber/puls.html → mockups/ob-izdanii.html
- `Кибер-макет «Об издании»` --semantically_similar_to--> `Макет «Об издании» (журнальный стиль)`  [INFERRED] [semantically similar]
  mockups-cyber/ob-izdanii.html → mockups/ob-izdanii.html

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Поток отрисовки «Пульса рынка» из CoinGecko** — mockups_cyber_puls_loadmarket, mockups_cyber_puls_coingecko_api, mockups_cyber_puls_rendermap, mockups_cyber_puls_layoutmap, mockups_cyber_puls_renderticker, mockups_cyber_puls_renderglobals [EXTRACTED 0.95]
- **Перенос статики cryptocenter.finance на дроплет с паритетом прода** — decisions_base_commit_078dbbe, decisions_backend_url_change, decisions_nginx_image, decisions_old_subdomain_503, decisions_dns_cutover, decisions_parity_verification [EXTRACTED 0.95]
- **Честные виджеты живых данных: нет связи — нет цифр** — mockups_ob_izdanii_honesty_principle, mockups_rubrika_market_widget, mockups_cyber_rubrika_market_widget, mockups_cyber_puls_offline, mockups_cyber_puls_loadmarket, mockups_cyber_puls_loadberg [INFERRED 0.85]

## Communities (6 total, 0 thin omitted)

### Community 0 - "Макет «Об издании» (журнальный стиль)"
Cohesion: 0.27
Nodes (11): Кибер-макет «Об издании», Принцип честности: нет связи с источником — виджет молчит, Макет «Об издании» (журнальный стиль), Медиа-центр SYNERGYS (издатель «Журнала»), DOCS — индекс 6 материалов, Макет «Поиск» (журнальный стиль), render(), Виджет «Рынок сегодня» (индекс, годовая доходность, спарклайн) (+3 more)

### Community 1 - "loadMarket"
Cohesion: 0.25
Nodes (10): chgSpan(), CoinGecko API (coins/markets, global), fmtPx(), fmtUsd(), layoutMap() — бинарная мозаика по капитализации, loadMarket(), offline(), renderGlobals() (+2 more)

### Community 2 - "Граф знаний (graphify) — правила работы"
Cohesion: 0.67
Nodes (3): Обновление графа (graphify update / extract / cluster-only / hook), .graphifyignore — что не входит в граф, Граф знаний (graphify) — правила работы

### Community 3 - "Кибер-макет статьи «Одно слово за раз»"
Cohesion: 0.23
Nodes (11): Подписка на дайджест по темам, Кибер-макет «Мой терминал» (кабинет читателя), Кибер-макет «Подшивка» (архив по месяцам), DOCS — индекс 6 материалов (кибер), Кибер-макет «Поиск», plural() (кибер), render() (кибер), Кибер-макет статьи «Одно слово за раз» (+3 more)

### Community 4 - "Реестр решений: перенос статики cryptocenter.finance на дроплет"
Cohesion: 0.26
Nodes (12): Ветки и право пуша, Каноническая ветка makweb, AGENTS.md — правила для нейроагентов cryptocenter-site, Зонтик BergMindset/yldx-alpha (сабмодуль cryptocenter-site), CLAUDE.md — указатель на AGENTS.md, Замена URL бэкенда в _nuxt/C6wsCKBM.js на api.cryptocenter.finance, База ветки — задеплоенный коммит 078dbbe, DNS cutover 15.10 на 178.62.221.69 (+4 more)

### Community 6 - "Кибер-макет «Пульс рынка» (живая карта рынка)"
Cohesion: 0.40
Nodes (5): BERG Index API Центра SYNERGYS (index-signal), loadBerg(), Кибер-макет «Пульс рынка» (живая карта рынка), Виджет «РЫНОК // LIVE», Кибер-макет рубрики «Крипта»

## Ambiguous Edges - Review These
- `Макет «Поиск» (журнальный стиль)` → `robots.txt (Disallow /search, Sitemap)`  [AMBIGUOUS]
  robots.txt · relation: conceptually_related_to

## Knowledge Gaps
- **9 isolated node(s):** `robots.txt (Disallow /search, Sitemap)`, `CoinGecko API (coins/markets, global)`, `Обновление графа (graphify update / extract / cluster-only / hook)`, `.graphifyignore — что не входит в граф`, `CLAUDE.md — указатель на AGENTS.md` (+4 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 12 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `loadMarket()` connect `loadMarket` to `Кибер-макет «Пульс рынка» (живая карта рынка)`?**
  _High betweenness centrality (0.203) - this node is a cross-community bridge._
- **What connects `robots.txt (Disallow /search, Sitemap)`, `CoinGecko API (coins/markets, global)`, `Обновление графа (graphify update / extract / cluster-only / hook)` to the rest of the system?**
  _9 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Кибер-макет статьи «Одно слово за раз»` connect `Кибер-макет статьи «Одно слово за раз»` to `Макет «Об издании» (журнальный стиль)`, `Кибер-макет «Пульс рынка» (живая карта рынка)`?**
  _High betweenness centrality (0.184) - this node is a cross-community bridge._
- **Why does `Кибер-макет «Мой терминал» (кабинет читателя)` connect `Кибер-макет статьи «Одно слово за раз»` to `Кибер-макет «Пульс рынка» (живая карта рынка)`?**
  _High betweenness centrality (0.147) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `Макет «Поиск» (журнальный стиль)` and `robots.txt (Disallow /search, Sitemap)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._