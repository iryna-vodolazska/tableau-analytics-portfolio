# Recurring Revenue & Customer Retention Analysis

**Tableau | Product Analytics | Revenue Analysis | Customer Retention**

[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/iryna.vodolazska/viz/RecurringRevenueCustomerRetentionAnalysis/FP_2)

## Dashboard Preview / Визуализация проекта

![Revenue and retention dashboard](revenue_dashboard.png)

## EN — Project Overview

### Business Objective

Analyze monthly revenue dynamics, paying customer activity and observed payment cessation to identify potential retention risks and opportunities for revenue growth.

### Data and Tools

- Payment and user data embedded in the packaged Tableau workbook.
- Tableau calculated fields, FIXED LOD expressions, distinct user counts, date calculations and interactive visualizations.
- Analysis of monthly payments in 2022.

### Metrics and Methodology

| Metric | Definition |
|---|---|
| Monthly Revenue | Total recorded monthly payment revenue |
| Revenue from New Paying Users | Revenue from users in their first payment month |
| Paid Users | Distinct paying users |
| ARPPU | Monthly revenue divided by distinct paying users |
| Observed Exits | Users whose last recorded payment falls in the month, excluding the final observation month |
| Observed Customer Churn (%) | Observed exits divided by paying users in the same month |
| Final-Month Revenue | Revenue from users in their last recorded payment month, excluding the final observation month |
| Average Payment Duration (months) | Average observed interval between first and last payments |
| Expansion / Contraction MRR | Monthly increases and decreases in recurring payment revenue from the source data |

Observed churn is not confirmed subscription churn. Payment duration is limited by the observation window. Segment-level attribution of expansion and contraction requires validation.

### Findings and Business Applications

- The dashboard shows growth in monthly payment revenue and paying users through much of the observation period.
- Comparing new revenue with final-month revenue helps identify periods requiring further retention analysis.
- ARPPU and paying user dynamics help distinguish changes in monetization from changes in customer activity.
- Further analysis could investigate retention by cohort and customer segment and validate payment cessation against subscription status.

---

## RU — Описание проекта

### Бизнес-задача

Проанализировать динамику ежемесячной выручки, активность платящих пользователей и наблюдаемое прекращение платежей для выявления рисков удержания и возможностей роста выручки.

### Данные и инструменты

- Данные о платежах и пользователях встроены в рабочую книгу Tableau.
- Расчётные поля, FIXED LOD, подсчёт уникальных пользователей, функции дат и интерактивные визуализации.
- Анализ ежемесячных платежей за 2022 год.

### Метрики и методология

| Метрика | Определение |
|---|---|
| Monthly Revenue | Общая выручка по платежам за месяц |
| Revenue from New Paying Users | Выручка пользователей в первом месяце оплаты |
| Paid Users | Уникальные платящие пользователи |
| ARPPU | Выручка за месяц / количество платящих пользователей |
| Observed Exits | Пользователи, последний зафиксированный платёж которых приходится на данный месяц, кроме последнего месяца наблюдения |
| Observed Customer Churn (%) | Доля таких пользователей среди платящих пользователей текущего месяца |
| Final-Month Revenue | Выручка пользователей за их последний месяц оплаты, кроме последнего месяца наблюдения |
| Average Payment Duration (months) | Средний наблюдаемый интервал между первым и последним платежами |
| Expansion / Contraction MRR | Помесячное увеличение и уменьшение регулярной выручки по исходным данным |

Наблюдаемый отток не равнозначен подтверждённому оттоку подписчиков. Продолжительность платежей ограничена периодом наблюдения. Распределение Expansion и Contraction по сегментам требует проверки.

### Выводы и рекомендации

- На протяжении значительной части периода наблюдается рост ежемесячной выручки и числа платящих пользователей.
- Сопоставление новой выручки и выручки последнего месяца оплаты помогает выделить периоды для дополнительного анализа удержания.
- Совместный анализ ARPPU и количества платящих пользователей помогает разделить изменения монетизации и клиентской активности.
- Для дальнейшего исследования рекомендуется когортный анализ и проверка прекращения платежей по статусам подписок.
---

*Educational portfolio project by Iryna Vodolazska.*
