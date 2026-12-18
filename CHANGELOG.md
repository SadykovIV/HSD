# HSD 0.8.6 (298) и DriveDeck-HSD 0.7.8 (413)

**Внимание.** Есть сообщение о резком росте громкости до максимума при входящем звонке. Версия в этом сообщении не установлена. Для 0.8.6 громкость на штатной магнитоле не проверена. Не пытайтесь воспроизвести скачок. Если он возник, прекратите использование HSD, как только это можно сделать безопасно. Возможны паузы звука и задержки изображения. Проверки в автомобиле для этой пары не завершены.

[Скачать HSD 0.8.6 (298)](https://github.com/SadykovIV/HSD/releases/download/v0.8.6/HSD-0.8.6.apk) · [Скачать DriveDeck-HSD 0.7.8 (413)](https://github.com/SadykovIV/HSD/releases/download/v0.8.6/DriveDeck-HSD-0.7.8-code413.apk) · [English](#v086-en)

## Что изменилось после 0.8.5

- **DriveDeck.** Изменили возврат к двум окнам после закрытия полноэкранного приложения, выбор виджета и работу ползунка в настройках. В доке разнесли часы и индикатор микрофона.
- **Android Auto.** При медленной передаче видеокадра по USB HSD может отправлять музыку между его частями. Обновили обработку повторного подключения кабеля и запроса звукового фокуса. Для совместимых магнитол доступен отдельный канал подсказок.
- **Навигация.** Манёвры можно получать из уведомлений других навигаторов. Если маршрут не определяется, выберите приложение в разделе «Дополнительные навигаторы» и проверьте доступ к уведомлениям.
- **CarLife и CarPlay.** В CarLife изменили возврат к плееру после штатного радио. В CarPlay добавили повторное согласование режима экрана и доработали возобновление звука.
- **Настройка и журнал.** Мастер можно открыть заново через «Настройки → Обслуживание → Повторить настройку». Общий журнал HSD и DriveDeck показывает интервал поездки, даже если она закончилась на следующий день.

## Установка и известные ограничения

Android 11 и новее. Завершите соединение с автомобилем и сохраните настройки. Установите оба APK поверх обычного выпуска, сначала DriveDeck-HSD, затем HSD. HSD Test устанавливается отдельно. Если у вас локальная 0.8.6 (274), обновите HSD вручную. Для Android Auto требуется действительный сертификат, который принимает магнитола.

На стенде при работе карты с музыкой встречались паузы в CarLife и Android Auto. После блокировки телефона возможны задержка отклика или остановка видео, после перебоев USB — старые кадры. На Android 11–12L возможна потеря отклика после блокировки, на Android 12 экран иногда остаётся включённым при видео CarLife.

Если заметили проблему, сообщите коды обеих сборок, модели телефона и магнитолы, версию Android, способ подключения и время события. При наличии приложите обезличенный журнал HSD и DriveDeck. Не отправляйте ключи, сертификаты и личные данные.

<a id="v086-en"></a>

## HSD 0.8.6 (298) and DriveDeck-HSD 0.7.8 (413)

**Warning.** One user reported a sudden increase to maximum volume during an incoming call. The affected version is unknown. Head unit volume has not been verified for 0.8.6. Do not try to reproduce the volume spike. If it occurs, stop using HSD as soon as it is safe to do so. Audio interruptions and video delays are possible. Vehicle testing of this pair is incomplete.

[Download HSD 0.8.6 (298)](https://github.com/SadykovIV/HSD/releases/download/v0.8.6/HSD-0.8.6.apk) · [Download DriveDeck-HSD 0.7.8 (413)](https://github.com/SadykovIV/HSD/releases/download/v0.8.6/DriveDeck-HSD-0.7.8-code413.apk)

### Changes since 0.8.5

- **DriveDeck.** Updated the return to split screen, widget selection and settings sliders. The microphone indicator and clock now have separate space in the dock.
- **Android Auto.** Music packets can be sent between parts of a large USB video frame. Changes also cover cable reconnection, audio focus and a separate guidance channel for compatible head units.
- **Navigation.** HSD can read manoeuvres from other navigation apps through notification access. If a route is missing, select the app under additional navigators.
- **CarLife and CarPlay.** Updated player selection after returning from the factory radio in CarLife. CarPlay can retry display mode negotiation and resume audio after a pause.
- **Setup and logs.** Reopen the setup wizard from the maintenance section in Settings. Combined HSD and DriveDeck logs can span midnight.

### Installation and known limitations

Android 11 or later. Disconnect from the car and back up your settings. Update both apps over the regular release, starting with DriveDeck-HSD. HSD Test installs separately. If you have local build 0.8.6 (274), update HSD manually. Android Auto requires a valid certificate accepted by the head unit.

Bench tests showed intermittent audio gaps with maps and music in CarLife and Android Auto. Touch response or video may stall after the phone locks. Delayed video frames may appear after USB recovery. On Android 11–12L, touch may stop responding after lock. Android 12 can keep the phone display on during CarLife video.

If you encounter a problem, include both build numbers, phone and head unit models, Android version, connection type and event time. Attach a redacted HSD and DriveDeck log if available. Omit keys, certificates and personal data.

## SHA-256

```
f2ae8243532de535ba4ea27a1c33a1b43ef56e0a649e8897b8d82135209d0149  HSD-0.8.6.apk
c08ba37ad2575fdc0c1bdbfab8e925ee31555cbbb2784758fdff7470d4ddff55  DriveDeck-HSD-0.7.8-code413.apk
```

---

# HSD 0.8.5 (238) и DriveDeck-HSD 0.7.5 (392)

Для Android 11 и новее. Установите оба APK поверх предыдущего официального выпуска. Если у вас уже DriveDeck 392, достаточно обновить HSD. Для Android Auto нужен действительный сертификат AA, который принимает ваша магнитола.

[Скачать HSD 0.8.5](https://github.com/SadykovIV/HSD/releases/download/v0.8.5/HSD-0.8.5.apk) · [Скачать DriveDeck 0.7.5](https://github.com/SadykovIV/HSD/releases/download/v0.8.5/DriveDeck-HSD-0.7.5-code392.apk) · [English](#v085-en)

## Главное после 0.8.4

1. **Мобильный интернет при беспроводном подключении.** HSD может направить связь с магнитолой по Wi-Fi, а интернет для карт и музыки оставить на мобильной сети. Если раньше вы вручную выбирали сеть автомобиля в настройках Android, используйте пункт «Wi-Fi магнитолы через HSD» в настройках подключения, где он доступен. Если Android сам подключается к этой сети ещё до старта HSD, отключите для неё автоподключение.
2. **Следующая поездка и возврат из меню автомобиля.** Исправлены случаи, когда после отключения USB приходилось нажимать «Остановить» или заново запускать рабочий стол. Доработаны повторное открытие USB и восстановление DriveDeck на Android 17. В беспроводном CarPlay исправлена кнопка выхода в штатное меню. В Android Auto доработан возврат изображения после камеры и штатного меню.
3. **DriveDeck на главном экране.** Исправлены падения при выборе приложения свайпом от нижней полосы виджета и зависание при закрытии окна. Доработано переключение приложений между главным экраном, сплитом и полноэкранным режимом. Кнопкам выхода из полноэкранного приложения выделено место сбоку.
4. **Музыка, навигация и звонки.** Исправлено восстановление музыки в Android Auto после звонка, когда плеер уже играл, а колонки молчали. На проводном Jolion доработано смешивание музыки и голосовых подсказок. В CarPlay исправлена синхронизация звука при задержке кодирования, в CarLife по USB уменьшено влияние видеопотока карты на передачу музыки.
5. **«Звонки через HSD».** Bluetooth-гарнитура и громкая связь автомобиля имеют приоритет. Проводные Android Auto, CarPlay и CarLife могут использовать магнитолу для разговора на Android 12 и новее, когда телефон распознаёт её динамики и микрофон. Беспроводной режим доступен в совместимых связках Android Auto с Android 13 и новее. Выбранное вручную устройство сохраняется до конца разговора.
6. **Настройки DriveDeck можно перенести.** В меню «Система → Конфигурация и пресеты» можно сохранить настройки в ZIP, выбрать папку через системное окно или сразу записать копию в «Загрузки». Исправлено открытие окна сохранения и восстановления с экрана проекции.
7. **Карта и подсказки на приборной панели.** Исправлено чтение расстояний с разделителями тысяч — например, «1 200 м» могло превратиться в «200 м». Доработаны подсказки Яндекс Навигатора и 2ГИС при смене навигатора. Состав подсказки зависит от данных приложения и возможностей приборной панели. В CarPlay доработано масштабирование карты двумя пальцами на магнитолах, передающих оба касания.
8. **Ещё один вариант подключения — Car-Link (CarAuto Global).** Появились экспериментальные режимы по USB и Wi-Fi. На программном приёмнике проверены видео, звук, касания и повторное соединение. Для CarbitLink улучшена обработка запросов магнитолы. На части штатных ГУ CarAuto запуск видео остаётся открытым, а на Hongqi с сообщением `license not found` прямое подключение CarbitLink пока не подтверждено.
9. **Активация и звук приложений.** HSD повторно использует сохранённое сопряжение Wi-Fi. Если Android отключил беспроводную отладку и службе требуется перезапуск, открыть настройки можно из уведомления. При недоступном захвате звука HSD показывает, когда нужно разрешить передачу звука приложений на сеанс.
10. **Размер APK и диагностика звука.** Универсальный APK HSD стал примерно на 11 % меньше, чем в 0.8.4. На Jolion 2021 с магнитолой Harman A01G-R обычный журнал проводного Android Auto теперь отмечает короткие импульсы на входе и перед отправкой в магнитолу. Причина слышимых щелчков на этой модели ещё проверяется.

**Что ещё проверяется.** В стендовых испытаниях при большой нагрузке картой и музыкой в CarLife встречались задержки звука. На Android 12 остаются различия в выключении экрана телефона по таймеру, а при восстановлении OBD после обрыва имеет значение режим защиты питания. Обновление поверх 0.8.4 и RC70 проверено на эмуляторах. Три последовательных подключения этой сборки к штатной магнитоле в автомобиле пока не подтверждены.

<a id="v085-en"></a>

## HSD 0.8.5 (238) and DriveDeck-HSD 0.7.5 (392)

Requires Android 11 or later. Install both APKs over the previous official release. If DriveDeck 392 is already installed, update HSD alone. Android Auto requires a valid AA certificate accepted by your head unit.

[Download HSD 0.8.5](https://github.com/SadykovIV/HSD/releases/download/v0.8.5/HSD-0.8.5.apk) · [Download DriveDeck 0.7.5](https://github.com/SadykovIV/HSD/releases/download/v0.8.5/DriveDeck-HSD-0.7.5-code392.apk)

### Changes since 0.8.4

1. **Mobile data during wireless projection.** HSD can use Wi-Fi for the head unit while maps and music use mobile data. If you previously joined the car network in Android settings, select the option to join the head unit's Wi-Fi through HSD where available. Turn off auto-connect for that network if Android joins it before HSD starts.
2. **Reconnecting on the next drive.** HSD handles USB unplugging and reopening, including cases that required tapping Stop. DriveDeck can recover on Android 17. The dock button can return you to the car menu in wireless CarPlay. Android Auto handles the return from the camera and the car menu more reliably.
3. **DriveDeck app windows.** Fixed crashes when swiping up from a home widget to select an app and freezes while closing a window. Switching between home, split screen and full screen has been improved. Full-screen navigation controls now have their own space along the edge.
4. **Music, navigation and calls.** Android Auto can restore sound after a call when playback has already resumed. Wired Jolion receivers have improved mixing of prompts over music. CarPlay audio timing has been corrected, and the map's video stream leaves bandwidth for music on wired CarLife.
5. **Calls through HSD.** Bluetooth headsets and the car's hands-free system take priority. Wired Android Auto, CarPlay and CarLife can carry calls on Android 12 or later when the phone recognises both the head unit speakers and microphone. Compatible wireless Android Auto setups can carry calls on Android 13 or later. A manual device selection lasts for the rest of the call.
6. **DriveDeck settings backups.** Under System → Configuration and presets you can export settings as a ZIP, choose a folder in Android's file picker, or save straight to Downloads. The save and restore picker can now open on the projection display.
7. **Maps and directions.** Fixed distances with thousands separators, including a turn 1,200 metres away being shown as 200 metres. Improved guidance updates when switching between Yandex Navigator and 2GIS. The details shown depend on the navigation app and instrument cluster. CarPlay pinch-to-zoom has been updated for receivers that report both contacts.
8. **Car-Link (CarAuto Global).** Experimental USB and Wi-Fi modes are available. Video, audio, touch and reconnects have been tested with a software receiver. CarbitLink also handles additional head unit requests. Video startup on some factory CarAuto units and direct CarbitLink on Hongqi units reporting `license not found` still need confirmation.
9. **Activation and app audio.** HSD reuses an existing Wi-Fi pairing. If Android disables wireless debugging and the desktop service needs to restart, settings can be opened from the notification. HSD indicates when playback capture needs Android's per-session permission.
10. **Download size and Jolion audio diagnostics.** The universal HSD APK is about 11% smaller than 0.8.4. On wired Android Auto with the Jolion 2021 Harman A01G-R, the log can compare short impulses in the incoming music with those in outgoing audio packets. The audible clicks reported in the car are still under investigation.

**Still under test.** Bench tests saw audio delays under heavy map and music load in CarLife, differences in phone screen timeouts on Android 12, and OBD reconnection issues with battery protection enabled. Upgrades from 0.8.4 and RC70 were tested on emulators. Three consecutive connections of this build to a factory head unit still need a field test.

---

# HSD 0.8.4 · Изменения в выпуске

[English](#english)

Рабочий стол телефона в автомобиле. В этот выпуск входят **HSD 0.8.4 (167)** и автомобильный лаунчер **DriveDeck-HSD 0.7.4 (374)**.

**Android 11 и новее** · [Скачать HSD 0.8.4 (167)](https://github.com/SadykovIV/HSD/releases/download/v0.8.4/HSD-0.8.4-code167.apk) · [Скачать DriveDeck-HSD 0.7.4 (374)](https://github.com/SadykovIV/HSD/releases/download/v0.8.4/DriveDeck-HSD-0.7.4-code374.apk)

**Для работы Android Auto (AA) требуются действительные сертификаты AA, которые принимает магнитола.** Выданный вам ZIP установите в **Настройки → Сертификаты → Установить из ZIP**. В режиме Android Auto выберите установленный профиль и нажмите **Сохранить**.

### Что изменилось в HSD 0.8.4 и DriveDeck 0.7.4

1. **Больше способов подключиться**. Добавлены WeLink по USB, CarbitLink / EasyConnection по USB и Wi-Fi и экспериментальный ICCOA Carlink. Теперь DriveDeck можно попробовать и на магнитолах, у которых для связи с телефоном есть один из этих режимов. Для ICCOA на стенде по USB проверили изображение, касания, обложки и подсказки для приборной панели. По Wi-Fi проверили поиск и сопряжение.
2. **Android Auto возвращает изображение после камеры**. При возвращении из штатного меню или с камеры звук мог продолжаться, а экран оставался чёрным. Теперь, когда магнитола снова открывает Android Auto, HSD возобновляет показ рабочего стола в том же сеансе.
3. **Звонки с экрана автомобиля**. Во встроенном «Телефоне» DriveDeck доступны набор номера, контакты, избранное и недавние вызовы, при разблокированном телефоне и с разрешения Android. Входящий можно принять или отклонить на экране магнитолы. Для звонков из мессенджеров доступны действия, которые само приложение передаёт Android.
4. **Уведомления, с которыми можно работать**. Новые сообщения появляются по центру. Свайпните вниз из любой точки верхнего края, чтобы открыть шторку под пальцем. Карточку можно развернуть, нажать кнопку приложения или ответить прямо из неё, если приложение поддерживает быстрый ответ. Верхнюю полоску можно передвинуть или скрыть.
5. **Повторное подключение Android Auto по USB**. Android Auto различает отключение кабеля и временный уход в меню автомобиля. При настоящем обрыве HSD отправляет проигрывателю команду паузы. При быстром возврате кабеля приложение заново открывает соединение и учитывает уже выданный Android доступ к USB.
6. **Громкая связь отдельно от музыки**. В разделе «Звук» появился переключатель «Звук звонков в автомобиле». На Android 12 и новее разговор можно направить на автомобильный профиль звонков Bluetooth или на распознанное системой USB-устройство с микрофоном и динамиками. Для музыки можно выбрать другой выход.
7. **Музыка и голосовые подсказки**. В CarPlay исправлены пропуски, возникавшие при задержках звука на телефоне. Если для музыки выбран Bluetooth, HSD больше не запрашивает музыкальный канал у приёмника CarPlay. В проводном CarLife при снятии кабеля команда паузы уходит плееру сразу.
8. **Более отзывчивая карта**. В проводном CarLife при одновременной передаче изображения и звука в парном тесте медиана времени от касания до изменения картинки составила 147 мс после доработки и 161 мс до неё. В WeLink на стенде проверили масштабирование двумя пальцами и ведение карты одним пальцем после него. В Android Auto доработано попадание в кнопки по краям экрана.
9. **CarbitLink после звонка и при начале поездки**. Кнопка с машинкой сворачивает проекцию и сохраняет музыку. После разговора магнитола может открыть тот же рабочий стол и снова принимать касания. Для Wi-Fi можно выбрать Bluetooth автомобиля. При соединении с ним HSD ждёт EasyConnection до пяти минут и на Android 16 и новее может запросить включение точки доступа, если это разрешено системой.
10. **Возврат в CarbitLink по USB**. Если магнитола при повторном входе присылает данные от прошлого подключения, HSD сам повторяет попытку. На совместимом приёмнике рабочий стол можно снова открыть с магнитолы, оставив кабель на месте.
11. **Возврат картинки в CarLife**. После перезапуска видео магнитола снова получает полный кадр, даже если на экране неподвижная карта. По Wi-Fi она также может заново открыть прерванный канал.
12. **Беспроводной CarPlay в начале поездки**. HSD может начать подключение, когда телефон соединяется с выбранным Bluetooth автомобиля. Можно разрешить запуск для своей машины. Если Android ограничивает фоновый запуск, продолжить можно нажатием на уведомление.
13. **Разрешение и размер интерфейса**. В CarLife на главном экране HSD отображается размер видео текущего сеанса. Разрешение, размер интерфейса, частоту кадров и битрейт можно подобрать вручную. Размер кнопок и чёткость картинки можно настроить отдельно с учётом возможностей магнитолы.
14. **Подсказки и музыка на приборной панели**. В Android Auto доработана передача расстояния до манёвра вместе со стрелкой и улицей. В CarLife исправлена отправка обложки, когда плеер отдаёт её чуть позже названия трека. Что именно появится на приборной панели или HUD, определяет автомобиль.
15. **Виджеты и навигация в DriveDeck**. Нажатие на обложку открывает играющий плеер, если включена эта настройка. Для NavRadio+ отображаются название, частота и логотип станции. Исправлены запуск закреплённых приложений из дока и возврат из звонилки кнопкой «Домой», если она включена в настройках. Кнопку с машинкой можно скрыть.
16. **Клавиатура и затемнение телефона**. В DriveDeck откройте «Отображение → Клавиатура», чтобы выбрать ввод на телефоне или на магнитоле. Выбор применяется после переподключения, если Android поддерживает клавиатуру на внешнем дисплее. В режиме HSD «Затемнять экран» касания магнитолы сохраняют затемнение телефона.
17. **Установка сертификатов Android Auto**. В HSD есть единое место для ручной установки ZIP. В режиме Android Auto видны установленные профили и текущий выбор. Можно посмотреть сведения о сертификате и назначить отдельный профиль для каждой магнитолы.
18. **Первый запуск и настройки**. Мастер по очереди проводит через выбор рабочего стола, разрешения и активацию. При повторной активации по Wi-Fi можно использовать сохранённое сопряжение. Под параметрами изображения, звука, экрана телефона и обслуживания появились короткие пояснения.
19. **Скорость и OBD в DriveDeck**. Можно задать, при каком превышении ограничения скорости прозвучит предупреждение, от 0 до 20 км/ч сверх лимита. Если OBD-адаптер занят другим процессом DriveDeck, приложение показывает причину ожидания и повторяет подключение.
20. **Меньше лишней работы на телефоне**. Когда картинка неподвижна, HSD реже повторяет обработку одного и того же кадра. При передаче звука и видео стало меньше промежуточных копий. Время работы от батареи в автомобиле отдельно не измерялось.

### На экране магнитолы

| Два приложения рядом | Каталог приложений DriveDeck |
| --- | --- |
| [![Два приложения рядом](docs/images/0.8.4/drivedeck-0.7.4-ru-split.png)](docs/images/0.8.4/drivedeck-0.7.4-ru-split.png) | [![Каталог приложений DriveDeck](docs/images/0.8.4/drivedeck-0.7.4-ru-apps.png)](docs/images/0.8.4/drivedeck-0.7.4-ru-apps.png) |

Кадры получены по беспроводному CarLife на стенде Android 14. [Все снимки интерфейса, совместимость и первое подключение](README.md#gallery)

**Если HSD уже установлен.** Обновите оба официальных APK поверх установленных приложений. Сборки с той же подписью сохраняют настройки. Если Android сообщает о конфликте подписи, перед удалением старой установки сохраните нужные данные. После обновления повторите активацию, если HSD её запросит.

## English

Run your phone’s apps on the car display. This release includes **HSD 0.8.4 (167)** and the **DriveDeck-HSD 0.7.4 (374)** car launcher.

**Android 11 or later** · [Download HSD 0.8.4 (167)](https://github.com/SadykovIV/HSD/releases/download/v0.8.4/HSD-0.8.4-code167.apk) · [Download DriveDeck-HSD 0.7.4 (374)](https://github.com/SadykovIV/HSD/releases/download/v0.8.4/DriveDeck-HSD-0.7.4-code374.apk)

**Android Auto (AA) requires valid AA certificates accepted by the head unit.** Install the ZIP issued to you under **Settings → Certificates → Install from ZIP**. Select the installed profile in Android Auto mode and tap **Save**.

### What changed in HSD 0.8.4 and DriveDeck 0.7.4

1. **More ways to connect**. Wired WeLink, USB and Wi-Fi CarbitLink / EasyConnection, and experimental ICCOA Carlink are now available. DriveDeck can use these modes on head units that offer them. Wired ICCOA tests covered video, touch, cover art and instrument cluster directions. Wireless tests covered discovery and pairing.
2. **Android Auto restores the picture after the camera**. Audio could keep playing while the screen stayed black after the car menu or reversing camera. When the head unit gives the display back to Android Auto, HSD now restores the desktop in the same session.
3. **Calls from the car screen**. DriveDeck’s Phone screen offers a keypad, contacts, favourites and recent calls when the phone is unlocked and Android grants access. Accept or decline an incoming call on the head unit. For messenger calls, the available controls depend on the actions the app supplies to Android.
4. **Notifications you can act on**. New messages appear in the centre. Swipe down anywhere along the top edge to open the shade where the gesture began. Expand a notification, use the app’s actions or reply inline if the app supports it. The handle can be moved or hidden.
5. **Reconnecting wired Android Auto**. Android Auto distinguishes an unplugged cable from a temporary switch to the car menu. If the connection is lost, HSD sends the player a pause command. When the cable is plugged back in, HSD reopens the connection and checks whether Android has already granted USB access.
6. **Hands-free calls independently of music**. Audio settings now have a separate call-audio switch. On Android 12 and later, calls can use the car’s Bluetooth hands-free profile or a USB device that Android recognises as having both a microphone and speakers. Music can use a different output.
7. **Music and spoken directions**. CarPlay handles the brief delays in phone audio that caused gaps in music and guidance. When Bluetooth is selected for music, HSD no longer requests a music channel from the CarPlay receiver. Wired CarLife sends the player a pause command as soon as the cable is unplugged.
8. **More responsive maps**. On the wired CarLife bench, median touch-to-picture latency under load was 147 ms after this change, down from 161 ms in the same test. In WeLink, bench tests covered pinch-to-zoom followed by a one-finger drag. Android Auto touch mapping at the edges of the display was also reworked.
9. **CarbitLink after a call and at the start of a trip**. The car button sends projection to the background and keeps music playing. After a call the head unit can reopen the same desktop and resume touch. For Wi-Fi, select the car’s Bluetooth device. When it connects, HSD waits up to five minutes for EasyConnection and can request a hotspot on Android 16 and later if the system allows it.
10. **Reopening wired CarbitLink**. If the head unit sends data from the previous USB connection on re-entry, HSD retries. A compatible receiver can now reopen the desktop from its own menu with the cable still plugged in.
11. **Picture recovery in CarLife**. After a video restart, the receiver gets a fresh full frame even on a stationary map. A wireless CarLife receiver can also reopen an interrupted channel.
12. **Wireless CarPlay at the start of a trip**. HSD can start connecting when the phone joins the car’s selected Bluetooth device. Enable this for your car. If Android restricts background launches, tap the notification to continue.
13. **Picture size and interface scale**. The HSD home screen shows the actual CarLife session resolution. You can adjust resolution, interface scale, frame rate and bitrate manually. This lets you change button size independently of picture sharpness, within the head unit’s capabilities.
14. **Directions and music on the instrument cluster**. Android Auto now handles the distance to a manoeuvre alongside the arrow and street name more reliably. CarLife handles cover art that arrives shortly after the track title. The car determines what its instrument cluster or head-up display can show.
15. **DriveDeck widgets and navigation**. Tapping the cover opens the active player when that option is enabled. NavRadio+ can show the station name, frequency and logo. Pinned dock apps launch correctly, the optional Home button works inside the dialer, and you can hide the car button.
16. **Keyboard and phone-screen dimming**. DriveDeck’s Display → Keyboard setting lets you choose the phone or head unit for text entry. Reconnect to apply the change. The head unit’s on-screen keyboard requires support from Android. Touching the head unit now preserves HSD’s phone-screen dimming.
17. **Installing Android Auto certificates**. HSD has one place to install an issued ZIP manually. Android Auto mode lists installed profiles and shows which is selected. You can inspect certificate details and assign a separate profile to each head unit.
18. **First-time setup and settings**. The wizard guides you through desktop selection, permissions and activation. Wi-Fi activation can reuse an existing pairing. Picture, audio, phone screen and maintenance settings now include short explanations below their names.
19. **Speed warnings and OBD in DriveDeck**. Choose how far over the speed limit you can go before a warning sounds, from 0 to 20 km/h. If another DriveDeck process is using the OBD adapter, the app explains the wait and retries.
20. **Less repeated work on the phone**. HSD processes fewer duplicate frames when the picture is still and makes fewer temporary copies of audio and video data. In-car battery life was not measured.

### On the head unit

| Two phone apps side by side | DriveDeck app drawer |
| --- | --- |
| [![Two phone apps side by side](docs/images/0.8.4/drivedeck-0.7.4-en-split.png)](docs/images/0.8.4/drivedeck-0.7.4-en-split.png) | [![DriveDeck app drawer](docs/images/0.8.4/drivedeck-0.7.4-en-apps.png)](docs/images/0.8.4/drivedeck-0.7.4-en-apps.png) |

Frames decoded by a wireless CarLife receiver on the Android 14 bench. [Full screenshot gallery, compatibility and setup](README.en.md#gallery)

**Updating an existing install.** Install both official APKs over the installed apps. Packages signed with the same key retain their settings. If Android reports a signature conflict, save any data you need before removing the old install. Run activation again after the update if HSD prompts you.
