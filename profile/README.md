<div align="center">

<img src="https://motyga.com/site/logo.png" width="96" alt="Motyga logo" />

# 🪏 MotygaAI

**One tool. All of AI.**

[Website](https://motyga.com) · [Telegram](https://t.me/MotygaAIBot) · [Motyga Code](https://github.com/MotygaAI/motyga-code) · [Skills](https://github.com/MotygaAI/motyga-skills) · [Contribute](#how-to-contribute)

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Models](https://img.shields.io/badge/models-50%2B-6f42c1.svg)](https://motyga.com)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#how-to-contribute)

</div>

---

## What is Motyga?

**Motyga** ("Мотыга" — a garden hoe; the metaphor is *cultivating ideas*) is an **AI hub**: **one tool, one balance, for all of AI.**

Leading models live in one place — **GPT, Claude, Gemini** — alongside **image / video / voice generation**, ready-made **agents**, and a **coding agent**. The core idea: **you** choose the model *and* the provider per task and budget — without juggling separate tools, tabs, and subscriptions.

**You choose. Motyga routes.**

| Surface | What it does |
| --- | --- |
| **Web chat** | Swap models mid-conversation. 50+ models, one balance. |
| **Agents** | Ready-made specialists, runnable on any model. |
| **Telegram bot** | Motyga in your pocket — [@MotygaAIBot](https://t.me/MotygaAIBot). |
| **Motyga Code** | An AI coding agent inside your editor. |

> 🪏 *Бери мотыгу. Возделывай идеи.* — Take up the hoe. Cultivate your ideas.

The hosted Motyga platform — the web/API backend and shared core, the Telegram bot, the landing site, and a Telegram Mini App — is proprietary. The parts that live *with* you — your editor and your agent recipes — are open source under **Apache-2.0**. Those are the two repos below.

---

## How to contribute

MotygaAI runs **two public, Apache-2.0 repositories** open to outside contributors:

| Repo | What it is | Good first step | License |
| --- | --- | --- | --- |
| [**motyga-code**](https://github.com/MotygaAI/motyga-code) | AI coding agent for VS Code — plans, edits files, and runs commands with human-in-the-loop approval. Plan/Act modes; any model (Motyga or BYOK); extensible via MCP. | Find an Issue, then send a focused PR | Apache-2.0 |
| [**motyga-skills**](https://github.com/MotygaAI/motyga-skills) | Curated, model-agnostic **skills** — reusable agent recipes for Motyga agents and Motyga Code. One skill = one folder. | Ship a skill: `skill.yaml` + `SKILL.md` | Apache-2.0 |

> **🪏 New here? Start with [motyga-skills](https://github.com/MotygaAI/motyga-skills).**
> A skill is just `skills/<skill-id>/` with a `skill.yaml` manifest and a `SKILL.md` recipe (plus optional `examples/`). No build step, no toolchain — write the playbook, open a PR. Categories: `coding` · `research` · `content` · `data` · `creative` · `security`.

### Steps

1. **Fork** the repo and create a **branch** off `master`.
2. Make **small, focused commits** ([Conventional Commits](https://www.conventionalcommits.org/) appreciated: `feat:`, `fix:`, `docs:`). Keep each PR to one thing.
3. **For motyga-code:** open or find a GitHub **Issue** first for any feature, so we can align before you build — small fixes and typos can go straight to a PR. Run **lint, format, and tests** before you push.
4. **For motyga-skills:** scaffold one folder — `skills/<your-skill-id>/skill.yaml` + `SKILL.md` (+ optional `examples/`). **Your own content only** (no proprietary / copied / vendor prompts), **no secrets**, and add `attribution` in `skill.yaml` if you were inspired by someone.
5. **Open the PR** and fill in the repo's checklist. By opening a PR you agree to license your contribution under **Apache-2.0**.
6. **Be kind.** `motyga-code` ships a [Code of Conduct](https://github.com/MotygaAI/motyga-code/blob/master/CODE_OF_CONDUCT.md); the same spirit applies everywhere.

> 🔒 **Security issues are different:** never open a public issue. Email **[support@motyga.com](mailto:support@motyga.com)** or open a private [GitHub security advisory](https://github.com/MotygaAI/motyga-code/security/advisories/new).

**Per-repo guides:**
- motyga-code → [CONTRIBUTING.md](https://github.com/MotygaAI/motyga-code/blob/master/CONTRIBUTING.md) · [CODE_OF_CONDUCT.md](https://github.com/MotygaAI/motyga-code/blob/master/CODE_OF_CONDUCT.md) · [SECURITY.md](https://github.com/MotygaAI/motyga-code/blob/master/SECURITY.md) · [Issues](https://github.com/MotygaAI/motyga-code/issues)
- motyga-skills → [CONTRIBUTING.md](https://github.com/MotygaAI/motyga-skills/blob/master/CONTRIBUTING.md) · [Issues](https://github.com/MotygaAI/motyga-skills/issues)

### Anatomy of a skill

A skill is one folder — no build step, no toolchain. It runs on any capable model via Motyga (or your own / local model):

```
skills/
└─ your-skill-id/
   ├─ skill.yaml      # manifest: id, name, summary, category, license, permissions
   ├─ SKILL.md        # the instruction recipe — self-contained, least-privilege
   └─ examples/       # optional, sanitized
```

Rules of the road: **your own content only**, **no secrets anywhere**, credit anyone who inspired you via `attribution`, keep it **model-agnostic**, Apache-2.0. The [`CONTRIBUTING.md`](https://github.com/MotygaAI/motyga-skills/blob/master/CONTRIBUTING.md) has a copy-paste PR checklist. That's it — open the PR.

Questions, feedback, or partnership ideas? → **[info@motyga.com](mailto:info@motyga.com)**

---

## Русский

<div align="center">

**Один инструмент. Весь искусственный интеллект.**

[Сайт](https://motyga.com) · [Telegram](https://t.me/MotygaAIBot) · [Motyga Code](https://github.com/MotygaAI/motyga-code) · [Skills](https://github.com/MotygaAI/motyga-skills) · [Как помочь](#как-внести-вклад)

> 🪏 *Бери мотыгу. Возделывай идеи.*

</div>

### Что такое Motyga

**Motyga** («Мотыга» — садовый инструмент; метафора — *возделывать идеи*) — это **AI-хаб**: **один инструмент, один баланс, на весь ИИ.**

Ведущие модели в одном месте — **GPT, Claude, Gemini**, плюс генерация **изображений / видео / голоса**, готовые **агенты** и **кодинг-агент**. Главная идея: **вы** сами выбираете и модель, и провайдера под задачу и бюджет — без зоопарка вкладок и подписок.

Где пользоваться: **веб-чат** (модель можно менять прямо в диалоге), **агенты**, **Telegram-бот** [@MotygaAIBot](https://t.me/MotygaAIBot) и расширение-редактор **Motyga Code**. **50+ моделей.** → [motyga.com](https://motyga.com)

Хостинговая платформа Motyga — бэкенд web/API и общее ядро, Telegram-бот, лендинг и Telegram Mini App — проприетарна. А то, что работает рядом с вами — редактор и рецепты агентов — открыто под **Apache-2.0**. Это два репозитория ниже.

### Открытые репозитории

| Репозиторий | Что это | Первый шаг | Лицензия |
| --- | --- | --- | --- |
| [**motyga-code**](https://github.com/MotygaAI/motyga-code) | Расширение для VS Code: ИИ-агент, который планирует, правит файлы по всему проекту и запускает команды — с подтверждением человеком на каждое изменение файла и каждую команду. Режимы Plan/Act, любая модель (Motyga или свой ключ, BYOK), расширяется через MCP. | Создайте/найдите Issue, затем сфокусированный PR | Apache-2.0 |
| [**motyga-skills**](https://github.com/MotygaAI/motyga-skills) | Открытые **skills** — переиспользуемые, модель-независимые рецепты для агентов Motyga и Motyga Code. Один skill = одна папка. | **Добавьте skill** — одна папка: `skill.yaml` + `SKILL.md` | Apache-2.0 |

> **🪏 Проще всего начать — с [motyga-skills](https://github.com/MotygaAI/motyga-skills).**
> Skill — это просто `skills/<skill-id>/` с манифестом `skill.yaml` и рецептом `SKILL.md` (+ опционально `examples/`). Ни сборки, ни тулчейна. Категории: `coding` · `research` · `content` · `data` · `creative` · `security`.

### Как внести вклад

1. Сделайте **форк** и заведите **ветку** от `master`.
2. Делайте **небольшие сфокусированные коммиты** (приветствуются [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`). Один PR — одна задача.
3. **motyga-code:** для фич сначала откройте/найдите **Issue**, чтобы согласовать; мелкие фиксы и опечатки — сразу в PR. Перед пушем — **lint, format и тесты**.
4. **motyga-skills:** создайте одну папку — `skills/<skill-id>/skill.yaml` + `SKILL.md` (+ опционально `examples/`). **Только свой контент** (без проприетарных / скопированных / вендорских промптов), **никаких секретов**, укажите `attribution` в `skill.yaml`, если вдохновлялись чужим.
5. **Откройте PR** и пройдите чек-лист репозитория. Открывая PR, вы соглашаетесь лицензировать свой вклад под **Apache-2.0**.
6. **Будьте доброжелательны.** В `motyga-code` есть [Code of Conduct](https://github.com/MotygaAI/motyga-code/blob/master/CODE_OF_CONDUCT.md); тот же дух — везде.

> 🔒 **Уязвимости** — никогда не через публичный issue. Пишите на **[support@motyga.com](mailto:support@motyga.com)** или откройте приватный [security advisory на GitHub](https://github.com/MotygaAI/motyga-code/security/advisories/new).

**Гайды и трекеры по репозиториям:**
- motyga-code → [CONTRIBUTING.md](https://github.com/MotygaAI/motyga-code/blob/master/CONTRIBUTING.md) · [CODE_OF_CONDUCT.md](https://github.com/MotygaAI/motyga-code/blob/master/CODE_OF_CONDUCT.md) · [SECURITY.md](https://github.com/MotygaAI/motyga-code/blob/master/SECURITY.md) · [Issues](https://github.com/MotygaAI/motyga-code/issues)
- motyga-skills → [CONTRIBUTING.md](https://github.com/MotygaAI/motyga-skills/blob/master/CONTRIBUTING.md) · [Issues](https://github.com/MotygaAI/motyga-skills/issues)

Вопросы, обратная связь, партнёрство → **[info@motyga.com](mailto:info@motyga.com)**

---

<div align="center">

**Apache-2.0** · `motyga-code` is a fork of [Cline](https://github.com/cline/cline) (Apache-2.0); upstream attribution kept in [NOTICE](https://github.com/MotygaAI/motyga-code/blob/master/NOTICE).

Made with 🪏 by MotygaAI · [info@motyga.com](mailto:info@motyga.com)

</div>
