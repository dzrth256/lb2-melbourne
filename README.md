<p align="center">
  <img src="assets/header.png" alt="Лабораторна робота №2" width="100%"/>
</p>

<p align="center">
  <img src="assets/python.svg" alt="Python"/>
  <img src="assets/pandas.svg" alt="Pandas"/>
  <img src="assets/jupyter.svg" alt="Jupyter"/>
</p>

<p align="center">
  <b>
    <a href="report.ipynb">Звіт з роботи</a>
    &nbsp;·&nbsp;
    <a href="https://www.kaggle.com/datasets/dansbecker/melbourne-housing-snapshot">Датасет</a>
  </b>
</p>

<br>


## **Про роботу**

Прогнозуємо ціну житла за даними [Melbourne Housing Snapshot](https://www.kaggle.com/datasets/dansbecker/melbourne-housing-snapshot) - 13 580 продажів у Мельбурні за 2016-2017 роки. Якість моделей оцінюємо за MAE (в австралійських доларах AUD).

Починаємо з Decision Tree і Random Forest на п'яти ознаках, далі додаємо нові ознаки, переходимо на логарифм ціни, додаємо повернуті координати й налаштовуємо параметри. Окремо розбираємо помилки на дорогих будинках і додаємо модель, яка прогнозує поправку до основного прогнозу.

<br>

## **Результати**

  <table>
    <tr><td width="68%" valign="top">

  | Модель | MAE validation | MAE test |
  | :--- | ---: | ---: |
  | Медіанний прогноз | 440 360 | 439 240 |
  | Decision Tree без налаштувань | 245 865 | 248 109 |
  | Random Forest без налаштувань | 173 566 | 181 115 |
  | + нові ознаки, логарифм, поворот, налаштування | 144 071 | 154 337 |
  | + ознаки адреси, дати й додаткові кути | 140 787 | 154 088 |
  | + модель поправки для дорогих будинків | 135 210 | 149 546 |

   </td><td width="32%" valign="top">

  На test фінальна модель помиляється на 17% менше, ніж початковий ліс. Найбільші помилки залишаються на дорогих будинках: найдорожча чверть об'єктів дає майже половину сумарної помилки.

  </td></tr>
  </table>

<br>

## **Структура репозиторію**

```text
lb2-melbourne/
├── assets/
├── data/
│   └── melb_data.csv
├── report.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

<br>

## **Запуск**

```bash
python -m pip install -r requirements.txt
python -m notebook report.ipynb
```
