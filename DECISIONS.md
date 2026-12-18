# Реестр решений · cryptocenter-site (cryptocenter.finance + www + old)

Перенос статики с App Platform старого аккаунта на дроплет 178.62.221.69. Выполнен 15.10.2026.
Это ФОРК makweb/cryptocenter-site: в исходный BergMindset/cryptocenter-site доступ только на
чтение (пуш запрещён), ветка makweb живёт здесь.

1. **База ветки — задеплоенный коммит `078dbbe`** (деплой 30.09), НЕ main: main ушёл вперёд
   (a1ba4dd 03.10, у него en/light по умолчанию против ru/dark на проде). Паритет с продом.
2. **Единственная правка контента**: в `_nuxt/C6wsCKBM.js` константа бэкенда
   `https://cryptocenter-backend-86wky.ondigitalocean.app` → `https://api.cryptocenter.finance`
   (старый URL умрёт вместе с заблокированным аккаунтом). Бэкенд перенесён отдельно —
   см. makweb/cryptocenter-backend@makweb.
3. **Образ**: `registry.digitalocean.com/yldx-alpha-berg-work/cryptocenter-site:latest` —
   nginx:alpine, `try_files $uri $uri/ /404.html` (catchall 404.html со статусом 200,
   как у App Platform: несуществующий путь на проде отдавал 200).
4. **old.cryptocenter.finance**: приложение `cryptocenter-archive` в режиме archive отдавало 503 —
   воспроизведено блоком Caddy `respond 503`, без контейнера. Источник архива
   (BergMindset/cryptocenter-archive) не разворачивался.
5. **DNS cutover 15.10**: апекс A 162.159.140.98/172.66.0.96 → один A 178.62.221.69;
   AAAA апекса удалены (у дроплета нет IPv6); CNAME www и old → A 178.62.221.69 (TTL 300).
   MX/TXT yandex-почты не тронуты.
6. **Проверено**: апекс/www/страницы /markets/, /services/, /feed.xml и catchall —
   md5 байт-в-байт со старым продом; www 200; old 503.

## 08.12.2026 (вечер) · Лёгкое обслуживание графа знаний: без extract

Решение владельца, единое для зонтика yldx-alpha и всех сабмодулей (механика из makweb/new_vending_infra).
`graphify extract` в этом репозитории больше не запускается ни в каком виде: на существующем графе он терял узлы
и затирал кэш извлечения. Документы попадают в граф структурно (заголовки, ссылки, упоминания кода) тем же
`graphify update .` без модели — нужен graphifyy 0.9.128+. Если правка документа после `update` не появилась в
графе — в графе остался semantic-слой этого файла: одноразовая конверсия (пересборка `update` + полный `label`,
без extract) по разделу «Лёгкий порядок (без extract)» в docs/knowledge-graphs.md зонтика. Имена сообществ —
`graphify label . --missing-only --backend=claude-cli`; курируемые имена — graphify-labels.json в корне +
`python ../scripts/apply-graphify-labels.py .` (скрипты лежат в зонтике, меняют только community_name, всегда
последним шагом). Граф зонтика конвертирован 08.12.2026; граф этого репозитория конвертирует тот, кто первым
правит в нём документы.


## 18.12.2026 · Командный Graphify в Codex

По решению владельца зонтик YLDX и все его сабмодули используют проектный навык `graphify-team` и сервер `graphify` по адресу https://graphify.yldx.ai/mcp. Настройки хранятся в `.codex/config.toml`, навык в `.agents/skills/graphify-team/SKILL.md`. Каждый участник задаёт личный `GRAPHIFY_MCP_TOKEN` в окружении. Значение не входит в Git.

Для опубликованного кода сначала проверяем `graph_status` по очищенному origin и точной ветке, затем `query_graph` и файлы. Сверяем SHA снимка с HEAD каждого репозитория. При несовпадении, незакоммиченных правках, detached HEAD или недоступности MCP явно отмечаем ограничение и используем локальные файлы и граф. Ветку не подменяем. Правила обновления локальных графов сохраняются.
