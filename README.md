# Cyrillic Flex - Magisk module
<img width="1488" height="837" alt="p" src="https://github.com/user-attachments/assets/dd8874ef-f27a-4859-b827-c43feae435cf" />


Заменяет системный шрифт Google Sans Flex на AOSP-подобных системах или устройствах Google Pixel на **[KittyTune Flex](https://github.com/alan7383/KittyTuneFlex)** с поддержкой кириллицы - интерфейс более не использует неуместный Roboto.

### Что делает:

- Изменяет `GoogleSansFlex-Regular.ttf` на KittyTune Flex без изменения системных разделов (через оверлей).
- Сохраняет все шесть осей вариативного шрифта: толщина (`wght`), ширина (`wdth`), наклон (`slnt`), скругление (`ROND`), контраст (`GRAD`), оптический размер (`opsz`).
- Сам находит нужный раздел при установке (`/product`, `/system_ext`, `/vendor` или `/system`).
- Часы на экране блокировки (`GoogleSansFlexClock`) и файлы `GoogleSans-Regular/Italic` без изменений.

### Требования:
- Прошить в любой магискосодержащий продукт\KSU и т.д.
- Протестировано на Google Pixel - Android 17 QPR2. Должно работать на любой AOSP-подобной системе с Android 16 QPR1+

***

**Автор KittyTune Flex:** [alan7383](https://github.com/alan7383) — кириллическое расширение Google Sans Flex 3.007, репозиторий [alan7383/KittyTuneFlex](https://github.com/alan7383/KittyTuneFlex)
