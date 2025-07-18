# Game Input Research (Rus.)

Так, теперь необходимо проанализировать весь солюшн и разобраться, как устроен game input. Кажется, сейчас реализовано только управление через тач-скрин? Необходимо расширить управление на мышку и клавиатуру. Для мышки движения влево-вправо-вверх-вниз и нажатия (клик) левой кнопки мыши необходимо добавить, а для клавиатуры - клавиши влево-вправо-вверх-вниз и пробел.

Revert
Error during tool execution
9063af71036446838e77deed404c6504
Planned for 36s

View Plan
The plan will be updated to mark the .csproj content resource conversion as fully complete and closed, and to start a new task: analyze the solution's input system, confirm if only touchscreen input is implemented, and plan extension for mouse (directional and left click) and keyboard (arrows + space) support.

I'll update the plan now to reflect this new direction.

Completed
Save and validate the modified .csproj file
Searched filesystem
12 results
Searchedinc:\Users\Admin\source\repos\!WindSurf\GuitarHero5\Srcwith depth6with pattern*input*
Semantic searched codebase
54 results
Semantic searchedc:\Users\Admin\source\repos\!WindSurf\GuitarHero5\Srcwith querytouch
Semantic searched codebase
84 results
Semantic searchedc:\Users\Admin\source\repos\!WindSurf\GuitarHero5\Srcwith querymouse|keyboard|key|Pointer|Input
Planned for 43s

View Plan
The plan needs an update to reflect the findings from the recent codebase search: there is an existing MouseUtil class (suggesting at least partial mouse support utilities), but there is no clear evidence yet of mouse or keyboard input being fully integrated into the gameplay or UI logic. The analysis step is partially complete, but further investigation is needed to confirm the extent of current input support and to plan the integration of mouse and keyboard input.

I'll update the plan to reflect these findings and progress.

Completed
Analyze the codebase for input-related classes/utilities (e.g., TouchUtil, MouseUtil)
Added
Investigate integration of MouseUtil and search for keyboard input handling
Confirm if only touchscreen input is implemented in gameplay/UI logic
Semantic searched codebase
104 results
Semantic searchedc:\Users\Admin\source\repos\!WindSurf\GuitarHero5\Srcwith queryKeyDown|KeyUp|KeyPress|keyboard
Анализ текущей системы ввода
Тач-скрин:
Вся логика тач-скрина реализована через классы 
TouchUtil
, 
CTouchArea
, и методы вида 
TouchPressed
, 
TouchMove
 в различных UI/экранных классах (например, 
CWidgetScreen
).
Вызовы обрабатываются через универсальный обработчик событий, который получает координаты касания и тип действия (нажатие, движение и т.д.).
Мышь:
В проекте присутствует утилита 
MouseUtil
 (аналогично 
TouchUtil
), но нет признаков интеграции мышиных событий в игровой/интерфейсный цикл.
Нет методов типа OnMouseMove, OnMouseDown, OnMouseUp в игровых/экранных классах.
Нет передачи координат мыши или кликов в обработчики, где сейчас работают только координаты тач-скрина.
Клавиатура:
В кодовой базе нет признаков обработки событий клавиатуры (KeyDown, KeyUp, KeyPress).
Нет методов или логики, связанных с обработкой нажатий стрелок или пробела.
Следующие шаги для расширения управления
1. Интеграция мыши
Добавить глобальный обработчик событий мыши (движение, клик) в главный игровой цикл или окно приложения.
При движении мыши — вызывать аналоги 
TouchMove
 с координатами мыши.
При клике левой кнопкой мыши — вызывать аналоги 
TouchPressed
 (или создавать отдельный метод, если требуется различие).
Для "влево-вправо-вверх-вниз" — анализировать смещение мыши и генерировать соответствующие события (например, свайпы или перемещения).
2. Интеграция клавиатуры
Добавить глобальный обработчик событий клавиатуры.
При нажатии стрелок — генерировать события движения (аналогично свайпам/перемещениям).
При нажатии пробела — генерировать событие "нажатие/выбор" (аналогично тапу или клику).
Рекомендации по реализации
В UWP: Подписаться на события CoreWindow.KeyDown, KeyUp, PointerPressed, PointerMoved и т.д.
Внести изменения:
В главный класс приложения (например, App.xaml.cs или основной экран/окно).
В обработчиках событий мыши и клавиатуры преобразовывать их в "виртуальные" touch-события, чтобы минимально менять существующую логику.
Примерный план внедрения
Добавить подписку на события мыши и клавиатуры в точке входа приложения.
Реализовать обработчики, которые будут:
Преобразовывать координаты мыши в координаты тач-скрина и вызывать соответствующие методы.
Преобразовывать нажатия клавиш в вызовы нужных методов (например, стрелки — движение, пробел — нажатие).
Протестировать работу на эмуляторе и реальном устройстве.