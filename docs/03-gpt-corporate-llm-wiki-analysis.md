# LLM Wiki — корпоративный разбор (GPT)

Источник: переписка с GPT по теме корпоративной LLM Wiki.

## 1. Суть идеи

LLM Wiki — подход к живой корпоративной KB, где LLM постоянно создаёт, обновляет и связывает знания в виде структурированной wiki.

**Классический RAG**: загрузили документы → AI нашёл фрагменты → ответ → забыто.
**LLM Wiki**: загрузили источник → AI изучил → выделил ключевые знания → обновил wiki → связал с другими темами → отметил противоречия.

Главная ценность: знания накапливаются, а не пересобираются с нуля.

## 2. Корпоративная боль

Знания разбросаны по: Slack/Telegram/Teams, Confluence, Google Docs, Jira, email, встречам, PDF, презентациям, личным заметкам, AI-чатам.

Проблемы: не структурирована, устаревает, теряется в переписках, дублируется, противоречит себе, зависит от людей, не переиспользуется.

LLM Wiki = corporate memory layer между сырыми источниками и сотрудниками.

## 3. Бизнес-эффекты
- Быстрый onboarding
- Не теряются решения после встреч
- Сохраняется логика проектов
- Отслеживаются противоречия
- Автоматическое обновление документации
- Снижение зависимости от ключевых людей
- Ускорение аналитики и delivery

## 4. RAG vs LLM Wiki

| RAG | LLM Wiki |
|-----|----------|
| Поиск кусков заново | Накопление знаний |
| Каждый ответ с нуля | Связи уже построены |
| Противоречия не фиксируются | Противоречия отмечены |
| Выводы теряются | Выводы сохранены |

## 5. Архитектура

### Слой 1. Raw Sources
Документы, статьи, письма, meeting transcripts, Slack/Telegram threads, customer calls, PDF, презентации, таблицы, изображения, спецификации.
Source of truth, не изменяется AI.

### Слой 2. Wiki
Markdown страницы:
- summary, entity, concept, project, comparison pages
- decision logs, contradiction notes, synthesis docs
- onboarding, FAQ, glossaries, roadmaps, architecture notes

### Слой 3. Schema / Agent Instructions
Файлы AGENTS.md / CLAUDE.md / CODEX.md / WIKI_SCHEMA.md.
Правила: обработка источников, оформление страниц, проверка противоречий, ведение index/log, цитирование, права на изменения.

## 6. Процессы

### Ingest
1. Чтение источника
2. Выделение ключевых идей
3. Summary
4. Обновление связанных страниц
5. Создание новых entity/concept pages
6. Добавление ссылок
7. Фиксация противоречий
8. Update index.md
9. Запись в log.md

Один источник → 10–15 обновлённых страниц.

### Query
Вопросы: "Что решили по Payment Gateway?", "Какие риски проекта?", "Что должен знать новый PM?"
AI читает не сырые документы, а wiki: index → relevant pages → linked concepts → decision logs → source references.
Хороший ответ можно сохранить как новую страницу.

### Lint
Поиск: устаревших утверждений, противоречий, orphan pages, отсутствующих ссылок, дублей, слабых источников, missing concepts, gaps.

## 7. Управляющие файлы

### index.md
Навигационная карта: список страниц, описания, категории, даты, source count, связанные темы. Стартовая точка для AI.

### log.md
Хронологический журнал: ingests, обновления, запросы, lint, противоречия, решения.
Формат: `## [2026-04-29] ingest | AI-First Roadmap Notes`

## 8. Применения для бизнеса
- Onboarding новых сотрудников
- Снижение зависимости от ключевых людей
- Ускорение delivery (что решено, почему, blockers)
- Качество управленческих решений (статус, противоречия, риски)
- Фундамент для AI-first трансформации (agents, copilots)

## 9. Конкретные wiki

### Project Knowledge Base
overview, goals, stakeholders, architecture, requirements, decisions, risks, changelog, open questions, meeting summaries, Jira/Confluence links

### AI-First Transformation Wiki
strategy, roadmap, tools, workflows, experiments, results, team roles, lessons, prompts, agent rules, automation patterns

### Technical Knowledge Base
architecture decisions, codebase analysis, components, integration logic, API docs, deployment, security, known issues

### Business / Operations Wiki
процессы, SOP, роли, KPI, отчёты, vendor analysis, decision history, policies

### Customer / Market Intelligence Wiki
customer calls, competitor analysis, market research, product insights, objections, pricing, feature requests

## 10. Инструменты

### Базовый
Obsidian + markdown + Git + Claude Code/Codex/Cursor + AGENTS.md + index.md + log.md

### Продвинутый
+ MCP server, local search, hybrid BM25+vector, graph DB, citations validator, source hashing, automated lint, scheduled consolidation, ingestion из Slack/Gmail/Notion/Confluence, Obsidian graph view, GitHub versioning

## 11. Важные идеи из реализаций

### Privacy-first
P2P + end-to-end encryption должны быть с дня 1, не поздним дополнением

### Human consent before memory
AI не должен сохранять всё подряд. Deliberate extraction:
- AI предлагает
- Пользователь approve/reject
- Только после approve → wiki

### Quality gate before storage
Не всё → в KB. Фильтр: релевантность, надёжность, домен, дубли, шум.

### Citation grounding
Каждое утверждение → источник. claim → source → exact paragraph/timestamp/page. Validator проверяет существование ссылки.

### Multi-agent coordination
Риски: дубли, расхождение правил, потеря open questions.
Решение: единый coordination layer, shared instructions, canonical schema, revision tracking, consensus workflow.

### Sleep Consolidation
Агент периодически "переспит" базу: пересмотр старых, поиск противоречий, объединение дублей, усиление связей, архивация устаревшего.

## 12. Риски

### Silent corruption
AI тихо меняет смысл. Митигация: source citations, validators, human review, draft/final status, git history, audit trail.

### Knowledge pollution
Мусорная wiki. Митигация: quality gate, editorial policy, domain scope, review.

### Over-engineering
Слишком сложно слишком рано. Старт: raw → markdown wiki → AGENTS.md → index.md → log.md.

### Security
Права доступа, secrets management, encryption, локальное хранение, audit log, separation, кто читает/пишет.

## 13. MVP структура

```
/company-wiki
  /raw
    /meetings
    /docs
    /transcripts
    /research
  /wiki
    /projects
    /concepts
    /decisions
    /people
    /processes
    /risks
    /glossary
  AGENTS.md
  index.md
  log.md
```

### Workflow
1. Источник → 2. AI summary → 3. AI обновляет страницы → 4. AI ссылки → 5. Update index → 6. Log → 7. Human review → 8. Approve → main

### Минимальные правила
- AI не меняет raw
- Каждое утверждение → источник
- Все изменения через git
- Дубли объединяются
- Противоречия фиксируются
- Статус: draft / reviewed / canonical / outdated
- Каждый ingest → log

## 14. Корпоративный pitch

> LLM Wiki = AI-first управление корпоративными знаниями. AI постепенно создаёт живую wiki: структурирует, связывает темы, фиксирует решения, отмечает противоречия, поддерживает актуальность. Снижает потери знаний, ускоряет onboarding, улучшает delivery, уменьшает зависимость от людей, создаёт фундамент для AI-агентов.

---

# ЧАСТЬ 2 — Практический корпоративный дизайн (ответ GPT)

## A. Визуальная структура для сотрудника

Не "чатик с AI", а закрытая корп. knowledge-платформа с AI-слоем.

```
Company Knowledge Hub
├── Projects (Website Factory, AI-First, Payment Gateway, GCS)
├── Departments (Product, Design, FE, BE, QA, DevOps, Management)
├── Decisions (Architecture, Product, Business, AI)
├── Processes (SDLC, Delivery, QA, Release, Incident)
├── Glossary (FinTech, AI, Technical, Internal)
├── Reports (Weekly, Project Status, Risks, Briefs)
└── AI Assistant (Ask by Project / Department / Accessible / Generate report)
```

UI кандидаты:
- **Wiki.js / Docmost / Outline / XWiki** — интерфейс для людей
- Obsidian-like graph view для связей
- AI chat panel
- Project dashboards
- Decision log
- Timeline изменений
- Source links к оригиналам

## B. RBAC: главное правило

**Нельзя** одну общую AI-базу, где AI знает всё и отвечает всем.

```
User → Role → Workspace/Project → Allowed Sources → Allowed Wiki Pages → Allowed AI Answers
```

### Роли
- **CEO/Founder**: всё, management reports, финансы, риски, стратегия
- **PM/PMO**: свои проекты, delivery, requirements, meetings, blockers. Не: HR, salary, private mgmt
- **Developer**: tech specs, architecture, tickets, codebase, API. Не: коммерческие переговоры, HR, exec strategy
- **Designer**: brand, design decisions, UX research, project specs. Не: backend creds, finance, legal
- **New employee**: onboarding, public docs, approved overview, glossary. Не: drafts, confidential, raw transcripts

## C. Permission-aware AI Gateway

Перед ответом AI проверяет:
1. Кто пользователь
2. Роль
3. Доступные проекты
4. Разрешённые источники
5. Разрешённые страницы
6. Можно ли raw source
7. Можно ли цитату
8. Только summary
9. Sensitive tags
10. Разрешён или ограничен

Пример ответа: "У меня есть информация, но часть источников ограничена вашим уровнем. Могу показать только approved summary."

## D. 5 уровней классификации
- **L1 Public Internal**: процессы, glossary, onboarding, policies
- **L2 Team Restricted**: docs команды, дизайн-система, team notes
- **L3 Project Restricted**: ТЗ, meetings, Jira, архитектура
- **L4 Management Confidential**: стратегия, performance, finance, sensitive roadmap
- **L5 Highly Sensitive**: credentials, legal, security incidents, salary, PII, доступы

L5 — не использовать без явного разрешения.

## E. Self-hosted архитектура

```
[Sources: Slack/Telegram/Gmail/Drive/Confluence/Jira/GitHub/Meetings]
  ↓
[Ingestion: Connectors/API/Pollers/Webhooks/Manual]
  ↓
[Raw Storage: Immutable + Encrypted]
  ↓
[Processing: Parsing → Classification → PII detection → Access tagging → Summarization]
  ↓
[Wiki: Markdown + Git + Wiki.js/Docmost/Obsidian-vault]
  ↓
[Index: Keyword + Vector + Graph]
  ↓
[AI Gateway: Permission-aware RAG/LLM Wiki assistant]
  ↓
[UI: Knowledge Portal + AI Chat + Dashboards + Reports]
```

## F. Стеки

### MVP (простой)
Wiki.js / Docmost + Git + Markdown + Claude Code/Codex + PostgreSQL + базовые роли

Плюсы: быстро, понятный UI, MD, Git history, self-hosted
Минусы: AI-RBAC проектировать отдельно, ingestion дописывать

### AI-ready
Wiki.js / Docmost + Onyx / Dify / AnythingLLM / custom RAG + PostgreSQL + Qdrant/Weaviate + MinIO/S3 + Ollama/vLLM/OpenAI gateway + Keycloak + Docker/K8s

- **Onyx**: open-source enterprise search/RAG, self-hosting, connectors (Slack, Confluence, Jira, Drive, SharePoint, Salesforce, GitHub, Notion, Zendesk), наследование permissions
- **AnythingLLM Docker**: single/multi-user, local LLMs, RAG, Agents
- **Dify**: external KB через API

## G. Шифрование
- **In transit**: HTTPS/TLS везде
- **At rest**: БД, файловое, raw, backups, vector DB, sensitive logs (disk encryption, encrypted S3, encrypted PostgreSQL volume, encrypted backups)
- **Field-level**: emails, phones, names, salaries, legal, credentials, PII (отдельное шифрование или не индексировать)
- **Secrets management**: Vault / Doppler / SOPS / k8s secrets

## H. AI не должен видеть secrets
Не индексировать: passwords, API keys, private keys, seed phrases, prod credentials, DB dumps, payment secrets, медицинские/финансовые персональные данные.

Filter: `Source → Parser → Sensitive Data Detector → Redaction → Approved Knowledge`

Если AI видит secret — архитектурная ошибка.

## I. Сбор информации (4 типа источников)

### Документы
Drive, Confluence, Notion, Dropbox, PDF, Word, Excel, PPT.
API connectors / scheduled sync / manual upload / folder watcher / export to MD.
`Document → MD → Metadata → Classification → Summary → Wiki update`

### Project management
Jira, Linear, Trello, GitHub Issues.
Собирать: epics, tasks, statuses, comments, assignees, blockers, sprint summaries, release notes.
В wiki: status, decisions, blockers, timeline, risks, dependencies.

### Communication
Slack, Teams, Telegram, email.
**Selective extraction** обязательна:
```
Thread/meeting/email → AI proposes extractable → Human approves → Only approved → wiki
```

### Meetings
Zoom, Meet, Teams, transcripts, audio.
Извлекать: decisions, action items, risks, open questions, changed requirements, blockers, responsible people, deadlines.

Формат:
```md
# Meeting Summary
## Context
## Key Decisions
## Action Items
## Risks
## Open Questions
## Impacted Projects
## Sources
```

## J. Ingestion pipeline

1. Source detected
2. Copied to raw storage
3. Metadata extracted
4. Access rights inherited/assigned
5. Sensitive data scan
6. Classified by domain/project/team
7. AI summary
8. Proposes wiki updates
9. Human review
10. Wiki updated
11. Index updated
12. Vector/keyword/graph index updated
13. Audit log

Принцип: `AI proposes → Human approves → System commits`

## K. Связь прав источников и wiki

**Derived knowledge inherits source permissions**

```
Source L4 → Wiki Page L4
Source Project A → Wiki Page Project A
```

Если страница из нескольких источников разного уровня — берётся **самый строгий**.

## L. Режимы AI Assistant
- **Ask Company Wiki**: общие вопросы, approved internal docs
- **Ask Project**: только выбранный проект
- **Ask My Team**: team-relevant
- **Management Briefing**: только leadership (weekly summary, risks, blockers, gaps)
- **Document Explainer**: explain / summarize / related decisions / sources / changes / action items

## M. Структура wiki-страницы

```md
# Page Title
Status: Draft / Reviewed / Canonical / Outdated
Access Level: Project Restricted
Owner: PMO / Product / Tech Lead
Last Updated: 2026-04-30
Source Count: 7

## Summary
## Key Facts
## Decisions
## Related Pages
## Contradictions / Open Questions
## Sources
## Change History
```

## N. Guardrails
- AI всегда показывает sources
- AI говорит, если данных недостаточно
- AI не придумывает доступы
- Не отвечает по источникам вне прав
- Не использует raw sensitive без permission
- Не повышает уровень доступа страницы
- Не удаляет source
- Не делает draft canonical без review

## O. Целевая архитектура
- **UI**: Docmost / Wiki.js
- **Storage**: PostgreSQL + encrypted file storage
- **Wiki**: Markdown + Git
- **Identity**: Keycloak / Google Workspace SSO / internal SSO
- **Search**: PostgreSQL FTS → позже Qdrant/Weaviate
- **AI Layer**: self-hosted gateway (Ollama/vLLM/LiteLLM), Claude/OpenAI только для non-sensitive
- **Agents**: Ingest, Wiki Maintainer, Lint, Report, Permission Guard
- **Integrations**: Jira, Confluence, Drive, GitHub, Slack/Telegram (selectively), transcripts

## P. Поэтапный roadmap

### Phase 1 — Controlled Wiki
Wiki.js/Docmost + Git MD + базовые роли + структура (Projects/Processes/Decisions/Glossary) + ручная загрузка + AI помогает писать через review

### Phase 2 — AI Maintainer
Ingest agent + index.md + log.md + auto summaries + citations + draft updates + human approval

### Phase 3 — Connectors
Jira, Confluence, Drive, GitHub, transcripts. Slack/Telegram/email — позже с approval workflow

### Phase 4 — Permission-aware AI Chat
Логин → AI знает role → поиск только по разрешённому → ответы с citations → sensitive excluded

### Phase 5 — Advanced Security
Encryption at rest + audit log + PII redaction + secrets detection + role-based source inheritance + private project spaces

## Q. Две зоны архитектуры

### Zone A — Human Knowledge Portal
Wiki pages, dashboards, project pages, decision logs, reports.

### Zone B — AI Knowledge Engine
Raw sources, parsers, classifiers, embeddings, graph, agents, permissions, audit logs.

Сотрудник видит понятный портал и умного ассистента, не техническую сложность.

## R. Финальная формула

```
Self-hosted Wiki
+ Permission-aware AI
+ Encrypted raw sources
+ Human-approved knowledge extraction
+ Git-based version history
+ Project/team access control
+ Source-grounded answers
+ Regular AI lint/consolidation
```

= AI-first corporate memory platform

## S. Принципы (TL;DR)

3 базовых:
1. **Self-hosted**
2. **Permission-aware**
3. **Source-grounded**

Правильный путь:
1. Структура wiki
2. Роли и доступы
3. Controlled ingest
4. AI-maintainer
5. Connectors
6. Permission-aware AI chat
7. Автоотчёты + advanced agents

Не наоборот.
