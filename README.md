# Legat Workspace — Официальные дистрибутивы

Официальный публичный репозиторий бинарных установщиков **Legat Workspace v2.1.0** ([https://legatai.ru](https://legatai.ru)) — единого ИИ-воркспейса для работы с файлами, кодом, аналитикой, генерацией фото/видео (`Seedance`, `Veo`, `Wan`, `MiniMax`, `Flux`), локальной защитой **Legat Shield (152-ФЗ)** и технологией **Dynamic Workflow** по 32+ передовым LLM-моделям.

## Установка

### Windows 10 / 11 (x64)
1. Скачайте **`LegatSetup.exe`** со страницы [Releases](https://github.com/VasilyKolbenev/Legat-Releases/releases/latest).
2. Запустите установщик (права администратора не требуются).
3. Войдите в 1 клик через браузер на `https://legatai.ru/cabinet` или вставьте ключ `sk-legat-...`.

### macOS (Apple Silicon M1–M4 и Intel)
- **Рекомендуемый способ:** скачайте **`LegatSetup-macOS.pkg`** и откройте пакет (если Gatekeeper покажет предупреждение для неподписанной сборки: *Правый клик → Открыть*, либо *Системные настройки → Конфиденциальность и безопасность → Подтвердить вход*).
- **Альтернатива:** распакуйте **`LegatWorkspace-macOS.zip`** и дважды кликните `Install Legat Workspace.command`, либо запустите **`bootstrap-mac.sh`** через Terminal.

## Контроль целостности (SHA-256)

В каждом релизе публикуется файл `SHA256SUMS.txt`:

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt
```

```powershell
# Windows PowerShell
Get-FileHash .\LegatSetup.exe -Algorithm SHA256
```

## Поддержка и документация
- Портал и личный кабинет: [https://legatai.ru](https://legatai.ru)
- Лицензионный ключ и пополнение: [https://legatai.ru/cabinet](https://legatai.ru/cabinet)
