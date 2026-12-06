# lab02 — Linux: права доступа и процессы

![macOS](https://img.shields.io/badge/macOS-ARM64-111111?logo=apple&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9-3776AB?logo=python&logoColor=white)
![Shell](https://img.shields.io/badge/shell-zsh-black)

Права файлов, ACL, SUID и процессы. Команды сняты на macOS: `setfacl`, `useradd` и `hostnamectl` здесь другие, это разобрано в отчёте.

## Состав

```text
lab02
├── exmpl_hello.py
├── pygamesteel.py
├── pygamesteel_fixed.py
├── test_privesc.sh
└── README.md
```

`pygamesteel.py` — исходник с тремя ошибками из задания. `pygamesteel_fixed.py` — исправленный вариант.

## Запуск

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pygame
python pygamesteel_fixed.py
```

## Обвязка

В корне: `LICENSE` (MIT, 2026, Крутов Алексей), `NOTICE`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`.

## Проверка

```bash
python3 -m py_compile pygamesteel_fixed.py
```
