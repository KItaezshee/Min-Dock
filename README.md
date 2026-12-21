# Min-Dock
A Windhawk dock for Windows 11 with refractive glass, Spotlight-style search, and compact widgets.

## 1.53.22 · публичная бета / Public beta

[Исходник для Windhawk / Windhawk source](minimal-dock-1.53.22-public.wh.cpp)

Spotlight и меню «…» начинают открываться без прежней серой заливки. Пока полная линза не готова, Spotlight использует облегчённый прозрачный слой. Превью окна может получить стекло до завершения выезда. Возврат окна выполняет Windows: это не новая реализация эффекта Genie. Min Dock Motion и отдельный мод Min Desktop Widgets сюда не входят.

**Установка.** Windows 11 x64 и Windhawk. Сохраните настройки прежнего локального дока. В редакторе исходника Windhawk откройте существующий локальный мод Min Dock (либо создайте новый), замените содержимое на код из файла, скомпилируйте и включите. Не запускайте две версии дока одновременно. Для проверки штатных переходов отключите старый Minimal Dock Motion.

**Данные и значки.** Стекло рисуется локально. Город погоды по умолчанию пуст: пока вы его не укажете, запросов к Open-Meteo нет. Для интеграции с Radeon Guardian можно указать собственный путь. Карточка лимитов Codex читает локальные события квоты; настройка «Скрыть лимиты Codex» отключает чтение. Встроенных изображений WhiteSur нет: доступны значки Windows, исходные векторные значки дока и пользовательские PNG. Не отправляйте в публичные issues снимки рабочего стола с личными данными.

**English.** This is a manual-install x64 beta, not an official Windhawk catalog entry. Save local settings before replacing the mod source, compile it in Windhawk, and enable only one copy. Spotlight now starts on a lightweight material when the full lens is unavailable; preview glass can appear during the slide. Window restore uses native Windows transitions, not a restored Genie effect. Desktop visuals on a live Windows session remain to be verified.

**Компонент стекла.** В исходнике сохранено уведомление MIT для шейдера [OurLiquidGlass](https://github.com/KItaezshee/OurLiquidGlass). Оно относится к компоненту стекла, а не ко всему моду.
