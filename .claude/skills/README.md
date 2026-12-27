# Дизайн-скіли

Claude бере їх сам, коли працює над цим сайтом.

| Скіл | Для чого | Звідки |
|---|---|---|
| `site-design` | 5 референсів, «розбери, а не копіюй», дизайн-система, критик, автопілот | наш |
| `taste-skill` | напрям і смак для нових сторінок | [Leonxlnx/taste-skill-classics](https://github.com/Leonxlnx/taste-skill-classics) `5e08c93`, папка `taste-skill-v2-experimental`, MIT |
| `impeccable` | критик, аудит, фінальна поліровка | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) `6e77654`, версія 4.13.21, Apache 2.0 |

Зміни проти оригіналів: у `taste-skill` переписано лише шапку (назва, опис, прибрано заборону на самостійний запуск). `impeccable` і `.claude/agents` без змін. Автоматичні хуки Impeccable не ввімкнено, телеметрію вимкнено в `.impeccable/config.json`.

Перша команда Impeccable завантажує його рушій з GitHub Releases і звіряє контрольну суму з `impeccable/scripts/engine-checksums.txt`.
