Как в Avalonia-библиотеках организованы папки и пространства имен, и список уже существующих контролов, view и окон, чтобы не делать повторно. Конвертеры описаны отдельно, см. [[Конвертеры]].

# Где что лежит
Есть два проекта:
* **QS.Controls.Avalonia** - общие контролы без ViewModel. Не зависит от `QS.Project.*`.
* **QS.Project.Avalonia** - реализация Avalonia-интерфейса остальных модулей: журналы, навигация, диалоги, удаление и т.д.

Слово *Widget* в Avalonia-библиотеках не используем (в GTK-библиотеках оно остается как есть).

# Как выбрать место для нового класса
| Что это | Где лежит и какое пространство имен | Пример |
|---------|--------------------------------------|--------|
| View диалога или страницы с ViewModel | В папке модуля `<Модуль>/Views`, пространство имен `<Модуль>.Views`. Имя `<Имя>View` для `<Имя>ViewModel`: ViewModel находится в `...ViewModels.<Сабмодуль>`, view подбирается в `...Views.<Сабмодуль>` | `QS.Journal.Views.JournalView` |
| View-контрол для ViewModel, который вставляется в другие view (свойство `ViewModel`) | `QS.Project.Avalonia/Views/Control`, пространство имен `QS.Views.Control`. Совпадает с GTK, в GTK-аналогах тоже `QS.Views.Control` | `QS.Views.Control.EntityEntryView` |
| Контрол без ViewModel | Пространство имен `QS.Controls`. Если контролу не нужны `QS.Project.*`, то проект `QS.Controls.Avalonia`, иначе папка `Controls` в `QS.Project.Avalonia`, пространство имен то же | `QS.Controls.EnumCheckList`, `QS.Controls.ProgressPanel` |
| Окно без ViewModel, связанное с диалогами | `QS.Project.Avalonia/Dialog/Windows`, пространство имен `QS.Dialog.Windows` | `QS.Dialog.Windows.MessageWindow` |
| Конвертер | `QS.Project.Avalonia/Converters`, пространство имен `QS.Project.Converters`, см. [[Конвертеры]] | `GuidToStringConverter` |

Правила:
* Суффикс **View** только у классов, для которых есть ViewModel. Загрузчик view подбирает их по имени ViewModel, поэтому контрол без ViewModel с таким суффиксом путает.
* Контролу, который может появиться в других проектах, при выборе проекта смотрите на зависимости: если нужен `QS.Project.*` (например, диспетчер или интерфейсы диалогов), контрол остается в `QS.Project.Avalonia`. Перенос в `QS.Controls.Avalonia` позже ничего не ломает, пространство имен то же.

# Существующие контролы и окна

## Контролы без ViewModel (`QS.Controls`)
| Контрол | Проект | Что делает |
|---------|--------|------------|
| EnumCheckList | QS.Controls.Avalonia | Значения перечисления в виде списка флажков. Свойства `EnumType`, `SelectedValues`, `ExcludeZeroValue`. |
| ProgressPanel | QS.Project.Avalonia | Подпись и полоса прогресса. Реализует `IProgressBarDisplayable`, методы можно вызывать из любого потока. Аналог `ProgressWidget` из GTK. |

## View-контролы для ViewModel (`QS.Views.Control`)
| Контрол | ViewModel | Что делает |
|---------|-----------|------------|
| EntityEntryView | `IEntityEntryViewModel` | Поле выбора сущности с автодополнением, выбором из журнала и открытием диалога. См. [[Контрол EntityEntry]]. Аналог `EntityEntry` из GTK. |
| ChoiceListView | `IChoiceListViewModel` | Список сущностей с флажками, поиск с подсветкой, кнопки выбрать все и снять выбор. Аналог `ChoiceListView` из GTK. |

## Окна без ViewModel (`QS.Dialog.Windows`)
| Окно | Что делает |
|------|------------|
| MessageWindow | Окно сообщения или вопроса с иконкой (`MessageIcon`: Info, Warning, Error, Success, Question) и кнопками. Его показывают `AvaloniaInteractiveMessage` и `AvaloniaInteractiveQuestion`, напрямую обычно создавать не нужно. |

## View модулей
| View | Пространство имен | Для чего |
|------|-------------------|----------|
| JournalView, SearchView, ButtonJournalActionsView | `QS.Journal.Views` | Журнал, строка поиска и панель кнопок действий. |
| NavigationManagerView | `QS.Navigation.Views` | Вкладки и меню навигации. |
| ProgressWindowView | `QS.Dialog.Views` | Окно прогресса операции (содержит `ProgressPanel`). |
| DeletionView, PrepareDeletionView, DeletionProcessView | `QS.Deletion.Views` | Диалоги удаления сущностей. |
| ChangeLogView | `QS.Project.Versioning.Views` | История версий программы. |
| NewVersionView | `QS.Updater.App.Views`, библиотека `QS.Updater.App.Avalonia` | Диалог обновления программы. Подключение: [[Обновления программы]]. |

# Стили темы
Общие стили лежат в `QS.Project.Avalonia/Themes/QSProjectTheme.axaml`, цвета приложение задает своей палитрой `QsBrush*`. Из того, что используется в диалогах:
* `HeaderedContentControl.card` - карточка с рамкой и заголовком над ней (`Header`).
* `Button.primary` - главная кнопка, `Button.icon` - квадратная кнопка только с иконкой, `Button.quiet` - кнопка без рамки.
* `TextBlock.section-title` - заголовок раздела.
