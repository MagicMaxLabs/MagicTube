# Установка и проверка MagicTube

## Готовая сборка 0.2.0-b359

Один APK подходит для Android и Android TV начиная с Android 8.0. В комплекте библиотеки для `arm64-v8a`, `armeabi-v7a` и `x86_64`. Для установки на ТВ перенеси файл с компьютера или телефона и открой его через файловый менеджер.

Скачай APK и файл `SHA256SUMS` из раздела **Assets** одного и того же [выпуска](https://github.com/MagicMaxLabs/MagicTube/releases). Сверь имя файла и SHA-256. Команды выполняются в каталоге со скачанными файлами. В примерах указано имя APK для b359.

### Windows PowerShell

```powershell
Get-FileHash -Algorithm SHA256 .\MagicTube-0.2.0-b359-public.apk
```

### Linux

Проверка обоих файлов из одного выпуска

```sh
sha256sum --check SHA256SUMS
```

### macOS

```sh
shasum -a 256 MagicTube-0.2.0-b359-public.apk
```

Если сумма отличается, останови установку и заново получи файл из официального канала. Сравнение имеет смысл, когда ты доверяешь источнику контрольной суммы.

На запрос Android разреши установку конкретному приложению, из которого открываешь APK. После установки это разрешение можно отозвать. При конфликте подписей сохрани установленное приложение и проверь происхождение обновления. Удаление приложения может привести к потере локальных данных.

## Сборка из исходников

Планируем открыть собственный код MagicTube под [MIT](LICENSE). В текущей поставке есть документация и сведения о готовой версии. Для самостоятельной сборки потребуются исходники Android-клиента, совместимая версия MagicCore Transport v1 и инструкция по настройке. Их опубликуем отдельно. Официальный ключ подписи останется у разработчика.

## English

Download the APK and `SHA256SUMS` from **Assets** in the same [release](https://github.com/MagicMaxLabs/MagicTube/releases). Use the command for your platform above to verify the APK. If the hash differs, stop and obtain the official file again. If Android reports a signature conflict, keep the installed app and check the origin of the update before proceeding. Uninstalling may remove local data.

Source builds are planned for a later release. The current documentation package does not contain the source or signing keys.
