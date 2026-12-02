# NeoConnect — готовые сборки

Здесь лежат только готовые версии программы NeoConnect для Windows и подписанный файл обновлений. Исходного кода здесь нет.

## Как скачать
1. Откройте раздел **Releases** справа (или вкладку «Releases» вверху).
2. В последней версии скачайте архив `NeoConnect_<версия>.zip`.
3. Распакуйте в простую папку без русских букв в пути, например `C:\NeoConnect`.
4. Правый щелчок по `NeoConnect.exe` → «Запуск от имени администратора».

Если Windows покажет синее окно «Система Windows защитила ваш компьютер» — нажмите «Подробнее» → «Выполнить в любом случае». Программа не подписана платным сертификатом.

## Обновления
Начиная с версии 0.6.3 программа обновляется сама: кнопка «Обновить» в окне программы. Скачивать архив заново не нужно. Если новая версия не понравилась — кнопка «Вернуть прошлую версию».

Программа берёт обновления отсюда:
`https://github.com/HeJIeIIoStb/NeoConnect-releases/releases/latest/download/neoconnect-update.json`

## Безопасность
- Каждое обновление описано файлом `neoconnect-update.json`, подписанным ключом автора (ECDSA P-256). Программа ставит только файл, у которого совпали подпись, размер и контрольная сумма SHA-256. Подменённый или старый файл программа отвергнет, даже если он лежит здесь.
- Открытый ключ проверки — [`keys/update-signing.pub`](keys/update-signing.pub).
  Отпечаток (SHA-256 от байтов ключа): `c2cdef0ca7bc630899e6ba5f7c1430cbee49cdcded7e94b67ff09702efae7aed`
- Проверить архив руками (PowerShell):
  ```powershell
  Get-FileHash .\NeoConnect_0.6.3.zip -Algorithm SHA256
  ```
  Число должно совпасть с файлом `SHA256SUMS.txt` в той же версии.

## Что входит в программу
Сторонние компоненты и их лицензии — [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt).

## Сообщить об ошибке
Через того, кто дал вам программу. В самой программе есть кнопка «Отчёт для автора»: отчёт заперт, прочитать его может только автор, личных данных в нём нет.

---

# NeoConnect — release builds (English)

This repository holds only built releases of NeoConnect for Windows and the signed update manifest; no source code.
Download the latest `NeoConnect_<version>.zip` from **Releases**. From 0.6.3 the app updates itself; it installs only files whose ECDSA P-256 signature, size and SHA-256 match. Public key: `keys/update-signing.pub`, fingerprint `c2cdef0ca7bc630899e6ba5f7c1430cbee49cdcded7e94b67ff09702efae7aed`.
