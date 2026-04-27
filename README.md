# 🚀 CoreSend Terminal Pro v4.1 | Dual-Node Edition

![Python Version](https://img.shields.io/badge/python-3.11%2B-blueviolet)
![License](https://img.shields.io/badge/license-MIT-green)
![UI](https://img.shields.io/badge/UI-CustomTkinter-blue)
![Status](https://img.shields.io/badge/System-Online-brightgreen)

**CoreSend** — это профессиональный графический терминал на Python, предназначенный для проведения высоконагруженных стресс-тестов и анализа отказоустойчивости аккаунтов. Программа имитирует работу распределенной сети, направляя массированные потоки данных через защищенные узлы на конкретные идентификаторы (UID).

---

## 💎 Основные возможности (Core Features)

* **⚡ Account Termination Testing (ATT):** Специализированный алгоритм для симуляции массовых жалоб и проверки реакции систем модерации мессенджера на входящий поток данных.
* **📡 Dual-Node Routing:** Выбор между глобальными узлами обработки:
    * `bio404.ru` — Глобальный балансировщик.
    * `usa.bio404.ru` — Выделенный узел (Северная Америка).
* **🧬 Realistic Session Generation:** Автоматическое создание пула из 200+ уникальных сессий с реалистичными почтовыми доменами (`gmail.com`, `mail.ru`, `yandex.ru`) для обхода базовых анти-флуд фильтров.
* **🔍 Target Validation:** Встроенная система верификации цели перед запуском основного протокола.
* **💜 Neon Purple UI:** Современный адаптивный интерфейс с динамическим индикатором сетевой активности.

---

## 🛠 Технический стек

* **Язык:** Python 3.11+
* **Графика:** CustomTkinter (High-DPI support)
* **Многопоточность:** Threading (для стабильной работы UI под нагрузкой)
* **Генерация:** Faker Engine 2.0

---

## 🚀 Быстрый старт (Quick Start)

### 1. Установка зависимостей
```bash
pip install customtkinter faker
