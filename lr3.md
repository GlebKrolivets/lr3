# Міністерство освіти і науки України
## Національнийй технічний університет "Харківський політехнічний інститут" Кафедра Автоматики та управління в технічних системах
## *Лабораторна робота з дисципліни: "Прикладне програмування на Python"*


Виконав: 
студент групи ІКМ-722а 
**Кролівець Г.О.**

**Перевірив:**  
**д.т.н. Караман Д.Г.**



**Харків – 2025**


### Мета роботи: Робота з файлами користувацьких даних. Вивчення методів та конструкцій по роботі з файлами у мові Python. Виконання індивідуального завдання, яке потребує завантаження початкових даних з файлу та збереження результатів роботи у файл. Ознайомитись із засобами роботи з файлами у Python (текстовими, CSV, INI/TOML, JSON), навчитися організовувати зчитування даних, їх аналітичну обробку та збереження результатів.
---

# Блок схема файлу stats_utils.py

![блок схема](images/stats_utils.png)

# Блок схема файлу main.py
![блок схема](images/main.png)

### Функція `get_average` Повертає середнє значення списку. Якщо список порожній — повертає `None`.

```
def get_average(values) -> Optional[float]:
    return round(statistics.mean(values), 2) if values else None
```

---

### Функція `get_min` Повертає мінімальне значення списку або `None`, якщо список порожній.

```
def get_min(values) -> Optional[float]:
    return min(values) if values else None
```

---

### Функція `get_max` Повертає максимальне значення списку або `None`, якщо список порожній.

```
def get_max(values) -> Optional[float]:
    return max(values) if values else None
```

---

### Функція `get_median` Обчислює та повертає медіану. Якщо список порожній — повертає `None`.

```
def get_median(values) -> Optional[float]:
    return round(statistics.median(values), 2) if values else None
```

---

### Функція `detect_jumps` Виявляє різкі перепади між сусідніми значеннями, більші за поріг.Повертає список часових міток, де стався перепад.

```
def detect_jumps(values: List[float], timestamps: List[str], threshold: float) -> List[str]:
    jumps = []
    for i in range(1, len(values)):
        if abs(values[i] - values[i - 1]) > threshold:
            jumps.append(timestamps[i])
    return jumps
```

---

### Функція `print_table` Виводить таблицю значень параметра за часовими мітками.

```
def print_table(parameter_name, data_dict):
    print(f"\nПоказники для параметра: {parameter_name}")
    print("+----------------------+-------------+")
    print(f"| {'Timestamp':<20} | {parameter_name:<11} |")
    print("+----------------------+-------------+")
    for timestamp, value in data_dict.items():
        print(f"| {timestamp:<20} | {value:<11} |")
    print("+----------------------+-------------+")
```

---

### Функція `print_stats` Виводить статистичні характеристики параметра у вигляді таблиці.

```
def print_stats(parameter_name: str, stats: Dict[str, Any]) -> None:
    print(f"\nСтатистика для параметра: {parameter_name}")
    print("+----------------------+--------------------------------+")
    print(f"| {'Характеристика':<20} | {'Значення':<30} |")
    print("+----------------------+--------------------------------+")
    
    for key, value in stats.items():
        if isinstance(value, list):
            val_str = ", ".join(value) if value else "Немає"
        else:
            val_str = str(value)
            
        print(f"| {key:<20} | {val_str:<30} |")
        
    print("+----------------------+--------------------------------+")
```

---
* Імпорт модулів
* Стандартні пороги
* Функція `get_cli_args`
* Функція `load_csv_data`
* Функція `load_configuration`
* Функція `determine_source_file`
* Функція `resolve_limits`
* Основна функція `main`
* Запуск скрипта

---

# Імпорт

```
import csv
import json
import configparser
import sys
import argparse
import stats_utils as su
import tomllib
```

---

# Базові обмеження

```
STANDARD_LIMITS = {
    "temperature": 7,
    "humidity": 20,
    "pressure": 5000
}
```

---

# Функція: обробка аргументів командного рядка
## Налаштовує парсер аргументів командного рядка.
## Отримує назву файлу (позиційний аргумент) та опції порогів.

```
def parse_arguments():
    parser = argparse.ArgumentParser(description="Утиліта для аналізу показників сенсорів.")
    parser.add_argument("filepath", nargs="?", help="Шлях до вхідного CSV файлу")
    parser.add_argument("-t", "--temp_limit", type=float, help="Ліміт стрибка температури")
    parser.add_argument("-H", "--hum_limit", type=float, help="Ліміт стрибка вологості")
    parser.add_argument("-p", "--press_limit", type=float, help="Ліміт стрибка тиску")
    
    return parser.parse_args()
```

---

# Функція: завантаження CSV

## Зчитує дані з CSV і повертає словник з показниками.

```
def read_csv(filename):
    data = {"temperature": {}, "humidity": {}, "pressure": {}}
    try:
        with open(filename, newline='', encoding='utf-8') as f:
            reader = csv.DictReader(f)
            for row in reader:
                timestamp = row["timestamp"]
                data["temperature"][timestamp] = float(row["temperature"])
                data["humidity"][timestamp] = float(row["humidity"])
                data["pressure"][timestamp] = float(row["pressure"])
        return data
    except FileNotFoundError:
        print(f"Помилка: Файл '{filename}' не знайдено.")
        return None
    except Exception as e:
        print(f"Помилка при зчитуванні файлу: {e}")
        return None
```

---

# Функція: завантаження TOML конфігурації
## Зчитує файл конфігурації TOML. Повертає словники для General налаштувань та статистики.

```
def read_config(filename):

    stats_settings = {}
    general_settings = {}

    try:
        with open(filename, "rb") as f:
            config_data = tomllib.load(f)

        for section, content in config_data.items():
            if section == "General":
                general_settings = content
            else:
                stats_settings[section] = content.get("stats", [])
                
        return general_settings, stats_settings

    except FileNotFoundError:
        print(f"Попередження: Конфігураційний файл '{filename}' не знайдено.")
        return {}, {}
    except tomllib.TOMLDecodeError:
        print(f"Помилка: Невірний формат файлу '{filename}'.")
        sys.exit(1)
```

---

# Функція: визначення джерела файлу

##   Вибирає файл даних за пріоритетом:
  1. Аргумент командного рядка
   2. Файл конфігурації
   3. Ручне введення

```
def get_filename(cli_filename, config_filename_option):
    """
    Визначає пріоритет: 1. CLI -> 2. Config -> 3. Input
    """
    if cli_filename:
        return cli_filename
    
    if config_filename_option:
        return config_filename_option

    filename = input("Введіть шлях до CSV файлу: ").strip()
    return filename.strip('"').strip("'")
```

---

# Функція: формування актуальних лімітів

```
def get_current_thresholds(args):
    """Оновлює пороги, якщо користувач задав їх через консоль."""
    thresholds = DEFAULT_THRESHOLDS.copy()
    
    if args.temp is not None:
        thresholds["temperature"] = args.temp
    if args.hum is not None:
        thresholds["humidity"] = args.hum
    if args.press is not None:
        thresholds["pressure"] = args.press
        
    return thresholds
```

---

# Основна функція програми

Організовує весь процес:
– парсинг аргументів
– читання конфігурації
– вибір файлу
– обробка даних
– виконання статистичних операцій
– виведення таблиць
– збереження JSON-звіту

```
def main():
    cli_args = get_cli_args()
    app_conf, rules_conf = load_configuration("config.toml")
    
    target_file = determine_source_file(cli_args.filepath, app_conf.get("filename"))
    print(f"Обробляється файл: {target_file}")

    active_limits = resolve_limits(cli_args)
    measurements = load_csv_data(target_file)
    if measurements is None:
        return
    
    final_report = {}

    for category, series in measurements.items():
        if not series:
            continue

        time_keys = list(series.keys())
        data_values = list(series.values())
        final_report[category] = {}

        su.show_data_table(category, series)

        if category in rules_conf:
            required_stats = rules_conf[category]
            
            for stat_type in required_stats:
                if stat_type == "average":
                    final_report[category]["average"] = su.calculate_average(data_values)
                elif stat_type == "min":
                    final_report[category]["min"] = su.find_minimum(data_values)
                elif stat_type == "max":
                    final_report[category]["max"] = su.find_maximum(data_values)
                elif stat_type == "median":
                    final_report[category]["median"] = su.calculate_median(data_values)
                elif stat_type == "jumps":
                    limit = active_limits.get(category, 0)
                    final_report[category]["jumps"] = su.find_anomalies(data_values, time_keys, limit)
            
            su.display_stats(category, final_report[category])

    try:
        with open("results.json", "w", encoding="utf-8") as out_file:
            json.dump(final_report, out_file, ensure_ascii=False, indent=4)
        print("\nЗвіт успішно збережено у 'results.json'")
    except Exception as ex:
        print(f"Не вдалося зберегти звіт: {ex}")
```

---

# Точка входу

```
if __name__ == "__main__":
    main()
```
## Вхідними даними є файл `data.csv`
```csv
timestamp,temperature,humidity,pressure
2025-11-04T08:00,17.9,52.4,100810
2025-11-04T09:00,18.6,50.2,100770
2025-11-04T10:00,20.1,47.9,100730
2025-11-04T11:00,21.8,44.3,100690
2025-11-04T12:00,23.2,41.8,100650
2025-11-04T13:00,24.4,39.6,100610
2025-11-04T14:00,23.9,42.0,100570
2025-11-04T15:00,22.7,46.1,100530
2025-11-04T16:00,21.3,50.7,100490
2025-11-04T17:00,19.8,54.9,100450
2025-11-04T18:00,18.5,59.3,100410
2025-11-04T19:00,17.3,62.8,100370
2025-11-04T20:00,16.2,65.4,100340
2025-11-04T21:00,15.5,67.1,100310
2025-11-04T22:00,15.0,68.3,100290
2025-11-04T23:00,14.7,69.0,100270
```

## Приклад роботи програми 
```
Використовується файл даних: data.csv

Показники для параметра: temperature
+----------------------+-------------+
| Timestamp            | temperature |
+----------------------+-------------+
| 2025-11-04T08:00     | 17.9        |
| 2025-11-04T09:00     | 18.6        |
| 2025-11-04T10:00     | 20.1        |
| 2025-11-04T11:00     | 21.8        |
| 2025-11-04T12:00     | 23.2        |
| 2025-11-04T13:00     | 24.4        |
| 2025-11-04T14:00     | 23.9        |
| 2025-11-04T15:00     | 22.7        |
| 2025-11-04T16:00     | 21.3        |
| 2025-11-04T17:00     | 19.8        |
| 2025-11-04T18:00     | 18.5        |
| 2025-11-04T19:00     | 17.3        |
| 2025-11-04T20:00     | 16.2        |
| 2025-11-04T21:00     | 15.5        |
| 2025-11-04T22:00     | 15.0        |
| 2025-11-04T23:00     | 14.7        |
+----------------------+-------------+

Статистика для параметра: temperature
+----------------------+--------------------------------+
| Характеристика       | Значення                       |
+----------------------+--------------------------------+
| min                  | 14.7                           |
| max                  | 24.4                           |
| jumps                | Немає                          |
+----------------------+--------------------------------+

Показники для параметра: humidity
+----------------------+-------------+
| Timestamp            | humidity    |
+----------------------+-------------+
| 2025-11-04T08:00     | 52.4        |
| 2025-11-04T09:00     | 50.2        |
| 2025-11-04T10:00     | 47.9        |
| 2025-11-04T11:00     | 44.3        |
| 2025-11-04T12:00     | 41.8        |
| 2025-11-04T13:00     | 39.6        |
| 2025-11-04T14:00     | 42.0        |
| 2025-11-04T15:00     | 46.1        |
| 2025-11-04T16:00     | 50.7        |
| 2025-11-04T17:00     | 54.9        |
| 2025-11-04T18:00     | 59.3        |
| 2025-11-04T19:00     | 62.8        |
| 2025-11-04T20:00     | 65.4        |
| 2025-11-04T21:00     | 67.1        |
| 2025-11-04T22:00     | 68.3        |
| 2025-11-04T23:00     | 69.0        |
+----------------------+-------------+

Статистика для параметра: humidity
+----------------------+--------------------------------+
| Характеристика       | Значення                       |
+----------------------+--------------------------------+
| average              | 53.86                          |
| median               | 51.55                          |
+----------------------+--------------------------------+

Показники для параметра: pressure
+----------------------+-------------+
| Timestamp            | pressure    |
+----------------------+-------------+
| 2025-11-04T08:00     | 100810.0    |
| 2025-11-04T09:00     | 100770.0    |
| 2025-11-04T10:00     | 100730.0    |
| 2025-11-04T11:00     | 100690.0    |
| 2025-11-04T12:00     | 100650.0    |
| 2025-11-04T13:00     | 100610.0    |
| 2025-11-04T14:00     | 100570.0    |
| 2025-11-04T15:00     | 100530.0    |
| 2025-11-04T16:00     | 100490.0    |
| 2025-11-04T17:00     | 100450.0    |
| 2025-11-04T18:00     | 100410.0    |
| 2025-11-04T19:00     | 100370.0    |
| 2025-11-04T20:00     | 100340.0    |
| 2025-11-04T21:00     | 100310.0    |
| 2025-11-04T22:00     | 100290.0    |
| 2025-11-04T23:00     | 100270.0    |
+----------------------+-------------+

Статистика для параметра: pressure
+----------------------+--------------------------------+
| Характеристика       | Значення                       |
+----------------------+--------------------------------+
| jumps                | Немає                          |
| max                  | 100810.0                       |
+----------------------+--------------------------------+

Результати збережено у файлі results.json
```

# Реалізовано запуск програми за допомогою файлу `run_main.bat`  З таким вмістом
```
python.exe main.py -t 5 -H 3 -p 5000
pause
```
### Приклад запуску за допомогою консолі
![консоль](images/console.jpg )
### Результат програми записується у файл `result.json`
```json
{
    "temperature": {
        "min": 14.7,
        "max": 24.4,
        "jumps": []
    },
    "humidity": {
        "average": 53.86,
        "median": 51.55
    },
    "pressure": {
        "jumps": [],
        "max": 100810.0
    }
}
```

### Висновок: Попрацювали з файлами користувацьких даних. Вивчели методи та конструкції по роботі з файлами у мові Python. Виконали індивідуального завдання, яке потребує завантаження початкових даних з файлу та збереження результатів роботи у файл. Ознайомились із засобами роботи з файлами у Python (текстовими, CSV, INI/TOML, JSON), навчитися організовувати зчитування даних, їх аналітичну обробку та збереження результатів.
### Github репозиторій:
[Посилання](https://github.com/)
