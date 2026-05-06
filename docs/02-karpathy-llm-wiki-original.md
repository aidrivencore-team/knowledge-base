# LLM Wiki — оригинальная концепция Karpathy

Источник: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

## Суть

LLM Wiki ≠ классический RAG.

- Классический RAG: загрузка документов → ретрив фрагментов → ответ → ничего не накапливается
- LLM Wiki: LLM **постепенно строит и поддерживает persistent wiki** — структурированную коллекцию связанных markdown файлов между сырыми источниками и пользователем

Ключевое отличие: wiki = постоянный накопительный артефакт. Cross-references уже есть. Противоречия уже отмечены. Синтез отражает всё прочитанное.

Пользователь не пишет wiki — пишет LLM. Пользователь курирует источники, исследует, задаёт вопросы. LLM делает всю рутину: суммирование, cross-referencing, файлинг.

Метафора: Obsidian = IDE, LLM = программист, wiki = codebase.

## Применение
- Personal: цели, здоровье, психология, заметки из подкастов
- Research: углубление в тему за недели/месяцы
- Reading a book: companion wiki с персонажами, темами, плотлайнами
- **Business/team**: внутренняя wiki, питается Slack, transcripts, project docs, customer calls. Возможно с human-in-the-loop review
- Competitive analysis, due diligence, trip planning, course notes

## Архитектура (3 слоя)

### Raw sources
- Курируемая коллекция исходников: статьи, papers, изображения, data files
- Иммутабельны — LLM читает, не модифицирует
- Source of truth

### The wiki
- Директория markdown файлов, сгенерированных LLM
- Summaries, entity pages, concept pages, comparisons, overview, synthesis
- LLM полностью владеет слоем: создаёт, обновляет, поддерживает cross-references
- Пользователь читает, LLM пишет

### The schema
- Документ типа CLAUDE.md / AGENTS.md
- Описывает: структуру wiki, конвенции, workflow для ingest/query/maintenance
- Превращает LLM из generic chatbot в дисциплинированного maintainer
- Co-evolves с пользователем

## Операции

### Ingest
- Drop источник в raw → команда LLM
- Flow: чтение → обсуждение takeaways → summary page → обновление index → обновление связанных entity/concept pages → запись в log
- Один источник может затронуть 10–15 страниц
- Можно по одному (с supervision) или batch
- Workflow документируется в schema

### Query
- Вопрос к wiki
- LLM ищет страницы → читает → синтезирует ответ с citations
- Форматы: MD страница, comparison table, slide deck (Marp), chart (matplotlib), canvas
- **Хорошие ответы возвращаются в wiki как новые страницы** — explorations компаундируются

### Lint
- Периодический health-check
- Поиск: противоречия, устаревшие утверждения, orphan pages, отсутствующие cross-references, gaps
- LLM предлагает новые вопросы и источники

## Index и Log

### index.md
- Content-oriented каталог всех страниц
- Каждая страница: ссылка + one-line summary + опц. метаданные (дата, source count)
- Организован по категориям (entities, concepts, sources)
- Обновляется на каждый ingest
- LLM читает первым перед query
- Работает на ~100 источников / сотни страниц без embedding-based RAG

### log.md
- Хронологический append-only журнал
- Ingests, queries, lint passes
- Префикс: `## [2026-04-02] ingest | Article Title`
- Парсится unix tools: `grep "^## \[" log.md | tail -5`

## Опциональные CLI tools
- При росте wiki — поисковик
- **qmd** — local search engine для MD файлов: hybrid BM25/vector + LLM re-ranking, on-device, CLI + MCP server
- Альтернативно — vibe-code свой простой скрипт

## Tips & tricks
- **Obsidian Web Clipper** — конвертация веб-статей в MD
- **Download images locally**: Settings → Files and links → Attachment folder path = `raw/assets/`. Hotkey "Download attachments for current file" (Ctrl+Shift+D). LLM читает текст отдельно, потом референс изображений отдельно
- **Graph view** — лучший способ увидеть форму wiki: hubs, orphans
- **Marp** — MD slide decks, плагин Obsidian
- **Dataview** — queries по YAML frontmatter
- Wiki = git repo MD файлов: history, branching, collaboration бесплатно

## Почему работает
- Узкое место в KB — не чтение/мышление, а bookkeeping (cross-references, consistency)
- Люди забрасывают wiki — maintenance burden > value
- LLM не устают, не забывают обновить ссылку, могут затронуть 15 файлов за проход
- Maintenance ≈ 0 → wiki поддерживается

Связь с Vannevar Bush Memex (1945) — приватный, активно курируемый knowledge store с associative trails. Часть, которую Bush не решил — кто делает maintenance. LLM делает.

## Документ преднамеренно абстрактен
- Описывает паттерн, не реализацию
- Точная структура, schema, форматы — зависят от домена
- Всё опционально и модульно
- Правильный путь — поделиться доком с LLM-агентом и инстанцировать вместе
