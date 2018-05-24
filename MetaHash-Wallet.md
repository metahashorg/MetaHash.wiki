# MetaHash Wallet

**MetaGate** is MetaHash wallet. MetaGate is not just another cryptocurrency wallet and browser for decentralized applications. It is a gateway to the decentralized internet which exists in parallel with the usual internet but follows its own rules. It cannot be modified or blocked. 

The wallet supports "light mode" without downloading the entire **Blockchain**. Data comes from different sources of the decentralized network and is checked by the user. Private keys from all Blockchains used will be stored only by the user.

MetaGate is an open source program, so all developers can embed parts of its code into their applications and browsers.

Repository [metahashorg/wallet_c](https://github.com/metahashorg/wallet_c) contains Metahash wallet c++ source code. 

The Metahash c ++ wallet has functions:
```shell
Q_INVOKABLE void updateAndReloadApplication();
# Перезапускает кошелек с установкой обновлений

Q_INVOKABLE void qtOpenInBrowser(QString url);
# Открывает ссылку в браузере по умолчанию

Q_INVOKABLE void getWalletFolders();
# Функция вызывает javascript
walletFoldersJs(walletDefaultPath, walletCurrentPath, userName, errorNum, errorMessage)

Q_INVOKABLE void setPaths(QString newPatch, QString newUserName);
# Установить текущий walletPath. newUserName к путю не прописывается! Нужен только для справочной информации
# По окончанию работы функции вызывается javascript
setPathsJs(result("Ok", "Not ok"), errorNum, errorMessage)

Q_INVOKABLE QString openFolderDialog(QString beginPath, QString caption);
# Показывает пользователю диалоговое окно с возможностью выбора каталога.
beginPath # первоначальное расположение каталога
caption # название диалогового окна
# Возвращает путь к выбранному пользователем каталогу или пустую строку, если пользователь отказался от выбора каталога

Q_INVOKABLE bool migrateKeysToPath(QString newPath);
# Переносит ключи из предыдущего каталога пользователя (home/user/.metahash_wallets) в указанный каталог

Q_INVOKABLE void exitApplication();
# Останавливает приложение

Q_INVOKABLE QString backupKeys(QString caption);
# Бэкапит ключи в файл. Перед бэкапом пользователю показывается диалог с возможностью выбора пути
caption # заголовок диалога
# Возвращается описание ошибки или пустая строка в случае успеха

Q_INVOKABLE QString restoreKeys(QString caption);
# Восстанавливает ключи из файла. Перед восстановлением пользователю показывается диалог с возможностью выбора файла бэкапа
caption # заголовок диалога
# Возвращается описание ошибки или пустая строка в случае успеха

Q_INVOKABLE void getMachineUid();
# Возвращает в функцию machineUidJs(uid) уникальный id машины

Q_INVOKABLE void setUserName(const QString &userName);
# Устанавливает имя пользователя для кнопки user

Q_INVOKABLE void setHasNativeToolbarVariable()
# Устанавливает javascript переменную window.hasNativeToolbar в true

Q_INVOKABLE void setCommandLineText(const QString &text);
# Устанавливает текст в command line

Q_INVOKABLE void openWalletPathInStandartExplorer();
# Открыть каталог с ключами в стандартном explorer-е
```

For more information about the required dependencies and build this project, please, see the [repository](https://github.com/metahashorg/wallet_c).
