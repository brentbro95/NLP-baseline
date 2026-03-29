# NLP / Text Processing Template

Минимальная заготовка для задач по работе с текстами:
- считывание и быстрая проверка данных
- предобработка текста
- визуализация
- обучение лёгких baseline-моделей
- анализ ошибок
- экспорт ноутбука в HTML

## Структура
```bash
.
├── requirements.txt
├── README.md
└── notebooks/
    └── 01_nlp_text_pipeline.ipynb
```

## Установка

### Windows (cmd)
```bash
python -m venv .venv
.venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
python -m ipykernel install --user --name nlp-template --display-name "Python (nlp-template)"
```

### Linux / macOS
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python -m ipykernel install --user --name nlp-template --display-name "Python (nlp-template)"
```

## Запуск
```bash
jupyter lab
```

или

```bash
jupyter notebook
```

## Экспорт ipynb в HTML
```bash
jupyter nbconvert --to html notebooks/01_nlp_text_pipeline.ipynb
```

С сохранением в отдельную папку:
```bash
jupyter nbconvert --to html notebooks/01_nlp_text_pipeline.ipynb --output-dir exports
```

## Что внутри ноутбука
1. Считывание данных
2. Базовая проверка датафрейма
3. Очистка текста
4. Визуализация
5. Обучение baseline-моделей
6. Метрики
7. Анализ ошибок

Основная логика завязана на датафрейм `df`, поэтому код легко переносить в другие проекты.

## Ожидаемый формат
Желательно иметь колонки:
- `text`
- `target`

Если названия другие, их можно изменить в блоке настроек внутри ноутбука.
