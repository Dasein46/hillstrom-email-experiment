# Hillstrom Email Marketing Experiment

Анализ рандомизированного эксперимента на 64 000 участниках.
Проверил, как две email-рассылки, Mens E-Mail и Womens E-Mail,
повлияли на конверсию в покупку по сравнению с группой без рассылки (No E-Mail).

## Результаты

| Прирост относительно No E-Mail | Mens E-Mail | Womens E-Mail |
|---|---:|---:|
| Конверсия в покупку | +0,681 п. п. | +0,311 п. п. |
| Средние траты на участника | +0,770 USD | +0,424 USD |
| Доля участников, посетивших сайт | +7,659 п. п. | +4,523 п. п. |

![Прирост конверсии относительно No E-Mail с 95%-ми доверительными интервалами](figures/conversion_lift.png)

Точки показывают разницу с контролем, отрезки — индивидуальные 95%-е доверительные интервалы Ньюкомба для каждого сравнения.

Обе рассылки статистически значимо повысили конверсию в покупку
после поправки Холма. Для оценки окупаемости нужны данные о марже
и затратах на рассылку.

[Открыть ноутбук с анализом](notebooks/02_experiment_analysis.ipynb)

## Как воспроизвести анализ

Проверено на Python 3.11. Из корня проекта в Git Bash выполните:

```bash
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
```

Данные опубликованы в рамках [MineThatData E-Mail Analytics Challenge](https://blog.minethatdata.com/2008/03/minethatdata-e-mail-analytics-and-data.html).
[Скачайте архив CSV](https://github.com/maks-sh/scikit-uplift-data/releases/download/hillstrom-v1/hillstorm_no_indices.csv.gz),
распакуйте его и сохраните CSV как `data/raw/hillstrom.csv`.

В VS Code выберите ядро `.venv` и выполните все ячейки в двух ноутбуках:

1. [`01_data_audit.ipynb`](notebooks/01_data_audit.ipynb) — проверка данных и распределения по группам.
2. [`02_experiment_analysis.ipynb`](notebooks/02_experiment_analysis.ipynb) — анализ метрик и построение графика.

Ноутбуки читают CSV по относительному пути `../data/raw/hillstrom.csv`,
поэтому рабочая папка ядра должна быть `notebooks/`.
