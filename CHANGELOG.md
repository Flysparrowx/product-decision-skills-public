# Changelog / История изменений

## v0.2.1 — 2026-12-29

- **RU:** добавлен режим передачи контекста компании: разрешённые источники, журнал доказательств, текущие статусы, сопоставимость метрик и следующий шаг по решению. Добавлен синтетический сценарий проверки.
- **EN:** adds bounded company-archive intake, evidence reconciliation, matched-cohort checks and a decision handoff. Includes a synthetic evaluation case; no model run is claimed. No company data is included.

- **RU:** добавлен практикум для начинающего CPO на сквозном примере контент-завода: продукт, CJM, релиз AI, затраты по релизам, ритм разработки и выбор критериев для приоритизации.
- **EN:** adds a first-time CPO starter playbook with a worked creator-operations journey, AI release gates, arithmetic for cost allocation, and a prioritization chooser. Adds a synthetic starter evaluation case.

## v0.2.0 — 2026-12-27

### Русский

**Обновлён CPO Product Strategist: от стратегии продукта к устройству бизнеса и производственной системы.**

- **Организационный дизайн:** новый справочник из 110 тематических карточек в восьми главах; Адизес (PAEI, CAPI, жизненный цикл), функциональная, матричная и выделенная структуры, полномочия, общие службы, ограничения управляемости и делегирование. Стадии и роли — гипотезы для проверки, не диагнозы людей или компаний.
- **Контент-заводы, UGC и MCN:** механизмы США и Китая, сети авторов, производство, AI-инструменты, контроль качества, управление очередью, приёмка, права и масштабирование. Кейсы и их переносимость разделены.
- **Экономика операционной системы:** мощность в часах, обоснование найма продюсера или руководителя, стоимость принятого результата, CPV, медианы, атрибуция, органический vs платный результат и стимулы. Вместо универсальных нормативов — расчёт, ограничения и проверка данных конкретного бизнеса.
- **Доказательная стратегия:** семь направлений исследования бизнес-модели (покупки и отказы, альтернативы, кейсы, продление, передача доставки, партнёры, портфель). Добавлен датированный сборник открытых кейсов, формулы для регулярной маржи, загрузки поддержки и окупаемости переиспользуемых модулей.
- **Маршрутизация:** CPO загружает только главы, относящиеся к вопросу; сохраняет независимую работу и необязательные связи с BI и Microgroup. BI и Microgroup в этой версии не менялись: в доступных текущих материалах не обнаружено новых переносимых функциональных изменений относительно публичного v0.1.0.
- **Проверки:** добавлены три синтетических сценария для будущих поведенческих проверок. Проверки структуры, ссылок, сборки и локальных инструментов описаны в примечании ниже; новый прогон поведенческих LLM-eval не заявляется.

### English

**CPO Product Strategist now covers business and production-system design in greater depth.**

- A Russian-language, source-linked organization and creator-operations reference: 110 topic cards in eight chapters covering Adizes, decision rights, organization design, US/China UGC/MCN models, production, AI, measurement and staffing economics.
- A seven-lane strategy evidence research method and dated public mechanism casebook: buying and non-buying episodes, substitutes, recurrence, delivery transfer, partners and portfolio economics.
- Reproducible decision formulas and evidence boundaries for capacity, recurring contribution, support workload, and reusable-module investment; no invented universal staffing ratios or forecasts.
- Relevant-reference routing and public standalone/companion contracts are preserved. No portable functional update to the BI or Microgroup skill was identified, so both remain unchanged.
- Three new synthetic behavioral evaluation cases are included, but not a claim of fresh model-evaluation results.

**Проверка сборки / Build verification:** ZIP opened and passed its CRC and embedded SHA-256 checks; skill names, YAML and eval references passed static checks; the local BI renderer generated an SVG and the Microgroup validator accepted the synthetic research ledger. No fresh behavior/host activation test or independent source-by-source re-audit was performed.

The new research is a dated synthesis of public sources and proposed applications, not a validation of every cited claim or a guarantee of business outcomes. Recheck sources for consequential or current decisions. This update excludes internal project data, private delivery records, internal manifests and execution logs.

## v0.1.0 — 2026-10

Initial public collection: CPO Product Strategist, Data Visualization & BI, Microgroup Context Intelligence, local tools and synthetic examples. The [original release](https://github.com/Flysparrowx/product-decision-skills-public/releases/tag/v0.1.0) is retained unchanged.
