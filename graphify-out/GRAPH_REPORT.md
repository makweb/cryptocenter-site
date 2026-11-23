# Graph Report - cryptocenter-site  (2026-11-20)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 55 nodes · 82 edges · 7 communities
- Extraction: 84% EXTRACTED · 15% INFERRED · 1% AMBIGUOUS · INFERRED: 12 edges (avg confidence: 0.87)
- Token cost: 38,819 input · 116 output

## Graph Freshness
- Built from commit: `a8af2612`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Макеты журнала и рыночные виджеты
- Карта рынка CoinGecko
- Правила агентов и графа
- Кабинет читателя и статья
- Перенос статики cryptocenter.finance
- Поиск по материалам
- Пульс рынка BERG Index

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
- `Кибер-макет «Поиск»` --semantically_similar_to--> `Макет «Поиск» (журнальный стиль)`  [INFERRED] [semantically similar]
  mockups-cyber/poisk.html → mockups/poisk.html
- `Кибер-макет статьи «Одно слово за раз»` --semantically_similar_to--> `Макет статьи «Одно слово за раз» (журнальный стиль)`  [INFERRED] [semantically similar]
  mockups-cyber/statya.html → mockups/statya.html
- `offline()` --implements--> `Принцип честности: нет связи с источником — виджет молчит`  [INFERRED]
  mockups-cyber/puls.html → mockups/ob-izdanii.html
- `Кибер-макет «Об издании»` --semantically_similar_to--> `Макет «Об издании» (журнальный стиль)`  [INFERRED] [semantically similar]
  mockups-cyber/ob-izdanii.html → mockups/ob-izdanii.html
- `Кибер-макет рубрики «Крипта»` --semantically_similar_to--> `Макет рубрики «Крипта» (журнальный стиль)`  [INFERRED] [semantically similar]
  mockups-cyber/rubrika.html → mockups/rubrika.html

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Поток отрисовки «Пульса рынка» из CoinGecko** — mockups_cyber_puls_loadmarket, mockups_cyber_puls_coingecko_api, mockups_cyber_puls_rendermap, mockups_cyber_puls_layoutmap, mockups_cyber_puls_renderticker, mockups_cyber_puls_renderglobals [EXTRACTED 0.95]
- **Перенос статики cryptocenter.finance на дроплет с паритетом прода** — decisions_base_commit_078dbbe, decisions_backend_url_change, decisions_nginx_image, decisions_old_subdomain_503, decisions_dns_cutover, decisions_parity_verification [EXTRACTED 0.95]
- **Честные виджеты живых данных: нет связи — нет цифр** — mockups_ob_izdanii_honesty_principle, mockups_rubrika_market_widget, mockups_cyber_rubrika_market_widget, mockups_cyber_puls_offline, mockups_cyber_puls_loadmarket, mockups_cyber_puls_loadberg [INFERRED 0.85]

## Communities (7 total, 0 thin omitted)

### Community 0 - "Макеты журнала и рыночные виджеты"
Cohesion: 0.31
Nodes (11): Кибер-макет «Об издании», Виджет «РЫНОК // LIVE», Кибер-макет рубрики «Крипта», Принцип честности: нет связи с источником — виджет молчит, Макет «Об издании» (журнальный стиль), Медиа-центр SYNERGYS (издатель «Журнала»), Макет «Поиск» (журнальный стиль), Виджет «Рынок сегодня» (индекс, годовая доходность, спарклайн) (+3 more)

### Community 1 - "Карта рынка CoinGecko"
Cohesion: 0.25
Nodes (10): chgSpan(), CoinGecko API (coins/markets, global), fmtPx(), fmtUsd(), layoutMap() — бинарная мозаика по капитализации, loadMarket(), offline(), renderGlobals() (+2 more)

### Community 2 - "Правила агентов и графа"
Cohesion: 0.29
Nodes (8): Ветки и право пуша, Обновление графа (graphify update / extract / cluster-only / hook), .graphifyignore — что не входит в граф, Граф знаний (graphify) — правила работы, Каноническая ветка makweb, AGENTS.md — правила для нейроагентов cryptocenter-site, Зонтик BergMindset/yldx-alpha (сабмодуль cryptocenter-site), CLAUDE.md — указатель на AGENTS.md

### Community 3 - "Кабинет читателя и статья"
Cohesion: 0.36
Nodes (7): Подписка на дайджест по темам, Кибер-макет «Мой терминал» (кабинет читателя), Кибер-макет «Подшивка» (архив по месяцам), Кибер-макет статьи «Одно слово за раз», paintBm() — закладка в localStorage, Сигналы читателей (комментарии с модерацией), Кибер-макет «Вход» (вход по ссылке на e-mail)

### Community 4 - "Перенос статики cryptocenter.finance"
Cohesion: 0.48
Nodes (7): Замена URL бэкенда в _nuxt/C6wsCKBM.js на api.cryptocenter.finance, База ветки — задеплоенный коммит 078dbbe, DNS cutover 15.10 на 178.62.221.69, Образ nginx:alpine с try_files и catchall 404.html (статус 200), old.cryptocenter.finance — Caddy respond 503, Проверка: md5 байт-в-байт со старым продом, Реестр решений: перенос статики cryptocenter.finance на дроплет

### Community 5 - "Поиск по материалам"
Cohesion: 0.29
Nodes (6): DOCS — индекс 6 материалов (кибер), Кибер-макет «Поиск», plural() (кибер), render() (кибер), DOCS — индекс 6 материалов, render()

### Community 6 - "Пульс рынка BERG Index"
Cohesion: 0.67
Nodes (3): BERG Index API Центра SYNERGYS (index-signal), loadBerg(), Кибер-макет «Пульс рынка» (живая карта рынка)

## Ambiguous Edges - Review These
- `Макет «Поиск» (журнальный стиль)` → `robots.txt (Disallow /search, Sitemap)`  [AMBIGUOUS]
  robots.txt · relation: conceptually_related_to

## Knowledge Gaps
- **9 isolated node(s):** `robots.txt (Disallow /search, Sitemap)`, `CoinGecko API (coins/markets, global)`, `Обновление графа (graphify update / extract / cluster-only / hook)`, `.graphifyignore — что не входит в граф`, `CLAUDE.md — указатель на AGENTS.md` (+4 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 12 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What is the exact relationship between `Макет «Поиск» (журнальный стиль)` and `robots.txt (Disallow /search, Sitemap)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **Why does `loadMarket()` connect `Карта рынка CoinGecko` to `Пульс рынка BERG Index`?**
  _High betweenness centrality (0.203) - this node is a cross-community bridge._
- **What connects `robots.txt (Disallow /search, Sitemap)`, `CoinGecko API (coins/markets, global)`, `Обновление графа (graphify update / extract / cluster-only / hook)` to the rest of the system?**
  _9 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Кибер-макет статьи «Одно слово за раз»` connect `Кабинет читателя и статья` to `Макеты журнала и рыночные виджеты`, `Поиск по материалам`?**
  _High betweenness centrality (0.184) - this node is a cross-community bridge._
- **Why does `Кибер-макет «Мой терминал» (кабинет читателя)` connect `Кабинет читателя и статья` to `Пульс рынка BERG Index`?**
  _High betweenness centrality (0.147) - this node is a cross-community bridge._