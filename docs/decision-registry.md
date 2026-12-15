# Реестр решений по практикам

Реестр сохраняет охват источников, не делая каждый пункт обязательным к чтению. Источник означает подтверждённое основание переноса, а не автоматическое применение всех частных проектных значений.

| Правило | Публичный источник или нейтральная метка | Решение | Файл |
|---|---|---|---|
| Маленькая задача проходит короткий контракт и проверку; сложная — через архитектора, спецификацию и Milestones | `SDD workflow A/B` — приватный чат недоступен; структура текущего README | общее правило | `starter/workflows/` |
| База, scope, критерии и автономный итоговый отчёт; эскалация по конфликту/риску | MyMusicVideo `task-bootstrap`, `sdd-implementation` (4e39bea); AgentResearchLab AGENTS | общее правило | `starter/AGENTS.md`, workflows |
| Спецификация и вехи MyAndroidDAW — пример, не универсальные требования к проектам | MyAndroidDAW `docs/PRD.md`, CI и QA-материалы (локальные проектные артефакты) | пример проекта | `starter/workflows/architect-led.md` |
| Гипотеза, baseline, независимый эталон, численный критерий и отрицательный контроль | MyMusicVideo `experiment-design`, `qa-acceptance` (4e39bea); MyAndroidDAW test strategy | общее правило | `starter/modules/technology-research.md`, `qa-acceptance.md` |
| Исполняемый RED → GREEN для рискованных требований; сохранить регрессии | MyMusicVideo `sdd-implementation` (4e39bea) | общее правило | `starter/modules/implementation.md` |
| Синтетика, рабочий сценарий, устройство, CI — разные уровни доказательств | MyAndroidDAW PRD/Test Strategy/CI/HIL; MyMusicVideo `qa-acceptance` | общее правило | `starter/modules/qa-acceptance.md` |
| SHA, ancestry, ветка, обязательные CI-шаги и артефакты; статусы не смешивать | MyMusicVideo `git-integration` (4e39bea); MyAndroidDAW CI | общее правило | `starter/modules/git-integration.md` |
| Независимый аудитор на конец вехи/релиза | MyAndroidDAW QA и принятые QA-отчёты | общее правило | `starter/workflows/architect-led.md`, `starter/modules/qa-acceptance.md` |
| UNKNOWN не является нулём; сохранять происхождение; не суммировать параллельное время | AgentResearchLab AGENTS; MyMusicVideo `agent-telemetry` (4e39bea) | общее правило | `starter/modules/telemetry.md` |
| Числовые пороги антицикла | Упомянуто в запросе; данных логов для калибровки нет | гипотеза | `starter/AGENTS.md`, workflows |
| Общий Resource Guard: профиль, preflight, одна тяжёлая операция; реализация проверяется отдельно | `docs/RESOURCE_GUARD.md`; candidate `feat/common-resource-guard` v1.0.0 | подключаемый модуль | `starter/modules/resource-guard.md` |
| Пороги RAM/CPU/swap, DSP и машинные лимиты | Профили и примеры отдельных проектов | пример проекта | `docs/RESOURCE_GUARD.md` |
| Любой конкретный стек или лимит MyAndroidDAW/MyMusicVideo как общий стандарт | Проектные PRD, AGENTS и CI | дубль / не переносим | Не включать в обязательный текст |
| Детали приватных чатов, сырые логи и непроверенные предложения | ChatGPT-ссылки без авторизованного доступа; содержимое не проверено | дубль / не переносим | Не публиковать |

## Источники, которые не удалось прочитать

Ссылки на два SDD workflow, MyAndroidDAW, разбор MyMusicVideo, Agent Research Lab и общий Resource Guard в ChatGPT открылись только как страница входа/заглушка. Их содержимое не использовалось как прочитанный источник. Вместо него использованы доступные публичные и локальные артефакты выше. Из-за этого старшинство отдельных решений внутри чатов проверить нельзя; явные локальные спецификации/Skills использованы только в подтверждаемой части.
