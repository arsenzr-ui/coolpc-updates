# Cool PC Pro — обновления

Эта папка — содержимое публичного репозитория обновлений.
Приложение раз в сутки читает:

    https://raw.githubusercontent.com/arsenzr-ui/coolpc/main/update.json

и скачивает `CoolPC.hta` из той же папки. Перед установкой проверяются
RSA-подпись манифеста и SHA-256 файла, поэтому подменить обновление нельзя.

## Как выпустить новую версию
1. В `AI_Scripts\CoolPC.hta` увеличьте `APP_VERSION` (например, `7.1.1`).
2. Запустите `AI_Scripts\build_setup.ps1`: он соберёт установщик и `update.json`.
3. Скопируйте `CoolPC.hta`, `update.json` и `coolpc.ico` в этот репозиторий и сделайте push в `main`.

## Никогда не кладите сюда
`license_private_key.json`, `bot_token.txt`, `bot_data.json` — это секреты.
