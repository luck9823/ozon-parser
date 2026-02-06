# Ozon Smartphone Parser

Parser for collecting OS version distribution from top 100 smartphones on Ozon.ru.

## Description

This script parses the Ozon smartphone catalog sorted by user rating and extracts operating system versions from product characteristics.

## Technologies

- Python 3.10
- Selenium WebDriver
- Pandas
- WebDriver Manager

## Installation
```bash
pip install selenium pandas webdriver-manager
```

## Usage
```bash
python ozon_parser.py
```

## Output

The script creates `os_distribution.txt` with OS version distribution:
```
Android 14 — 11
Android 13 — 7
iOS 16 — 5
Android 15 — 2
...
```

## Notes

- Ozon has anti-bot protection, some product pages may not load correctly
- The script uses delays to avoid being blocked
- "Unknown" entries are products where OS info couldn't be extracted

## Author

Fayzulla
