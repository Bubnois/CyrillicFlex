# CyrillicFlex - Magisk module

Заменяет системный шрифт Google Sans Flex на AOSP-подобных системах или устройствах Google Pixel на **[KittyTune Flex](https://github.com/alan7383/KittyTuneFlex)** с поддержкой кириллицы - система более не подменяет кириллицу на Roboto-Regular. 

### Что делает:

- Заменяет `GoogleSansFlex-Regular.ttf` на KittyTune Flex без изменения системных разделов (через оверлей).
- Сохраняет все шесть осей вариативного шрифта: толщина (`wght`), ширина (`wdth`), наклон (`slnt`), скругление (`ROND`), контраст (`GRAD`), оптический размер (`opsz`).
- Сам находит нужный раздел при установке (`/product`, `/system_ext`, `/vendor` или `/system`).

Часы на экране блокировки (`GoogleSansFlexClock`) и файлы `GoogleSans-Regular/Italic` остаются без изменений.

Протестированное на Android 17 QPR2. Должно работать на любой AOSP-подобной системе с Android 16 QPR1+

## Авторы и лицензия

- **Модуль:** [bubnois](https://t.me/bubnois)
- **Шрифт KittyTune Flex:** [alan7383](https://github.com/alan7383) — кириллическое расширение Google Sans Flex 3.007, репозиторий [alan7383/KittyTuneFlex](https://github.com/alan7383/KittyTuneFlex)
- **Оригинальный шрифт Google Sans Flex:** © The Google Sans Flex Project Authors, [googlefonts/googlesans-flex](https://github.com/googlefonts/googlesans-flex)
