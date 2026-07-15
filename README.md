# Система формирования документов с использованием локальных LLM

Прототип системы, позволяющей автоматически **создавать шаблон документа по образцу** и **генерировать новые документы по неструктурированному текстовому описанию** с использованием локальной большой языковой модели.

---

## Используемые технологии

<div align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
  <img src="https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white" alt="Markdown" />
  <img src="https://img.shields.io/badge/JSON_Schema-000000?style=for-the-badge&logo=json-schema&logoColor=white" alt="JSON Schema" />
  <br/>
  <img src="https://img.shields.io/badge/LM_Studio-512BD4?style=for-the-badge&logo=cpu&logoColor=white" alt="LM Studio" />
  <img src="https://img.shields.io/badge/Gemma_4-4285F4?style=for-the-badge&logo=google-gemini&logoColor=white" alt="Gemma 4" />
  <img src="https://img.shields.io/badge/PDF_Generation-FF6F61?style=for-the-badge&logo=adobe-acrobat-reader&logoColor=white" alt="PDF" />
  <img src="https://img.shields.io/badge/PyMuPDF-007ACC?style=for-the-badge&logo=read-the-docs&logoColor=white" alt="PyMuPDF" />
</div>

**Основные библиотеки**

- PyMuPDF4LLM
- PyMuPDF
- JSON Schema
- LM Studio (OpenAI API)
- Gemma 4

---

## Возможности

- преобразование PDF в Markdown;
- автоматическое выделение изменяемых полей документа;
- построение Markdown-шаблона;
- генерация JSON Schema;
- валидация structured output;
- заполнение документов в Markdown, HTML и PDF.

---

## Архитектура

### Пайплайн 1 — Формирование шаблона

```text
PDF / Markdown
      ▼
PyMuPDF4LLM
      ▼
Markdown
      ▼
Локальная LLM
      ▼
Template Bundle
```

**Результат**

```
templated_markdown.md
replacements.json
field_catalog.json
json_schema.json
```

---

### Пайплайн 2 — Генерация документа

```text
Template Bundle + описание документа
                ▼
          Локальная LLM
                ▼
      Structured Output (JSON)
                ▼
Markdown → HTML → PDF
```

**Результат**

```
filled_markdown.md
filled_document.html
filled_document.pdf
filled_fields_enriched.json
```

---

## Структура проекта

```
├── pipeline_1.ipynb        # Формирование шаблона
├── pipeline_2.ipynb        # Генерация документа
└── output/                 # Результаты работы
```

---

## Принцип работы

```text
Документ-пример
       │
       ▼
 Формирование шаблона
       │
       ▼
  Template Bundle
       │
       ▼
Описание нового документа
       │
       ▼
 Генерация документа
       │
       ▼
      PDF
```