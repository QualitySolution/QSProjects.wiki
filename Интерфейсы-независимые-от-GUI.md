# Простые диалоги
Для вывода простых сообщений и вопросов при этом не привязываясь к графическому инструментарию, можно нужно использовать два интерфейса: [IInteractiveMessage](https://github.com/QualitySolution/QSProjects/blob/master/QS.Project/Dialog/IInteractiveMessage.cs) и [IInteractiveQuestion](https://github.com/QualitySolution/QSProjects/blob/master/QS.Project/Dialog/IInteractiveQuestion.cs)
В целях более простой передачи через зависимостей, для классов которым требуется и выводить сообщения и задавать вопросы есть объединенный интерфейс сервиса [IInteractiveService](https://github.com/QualitySolution/QSProjects/blob/master/QS.Project/Project.Services/IInteractiveService.cs). Которые реализую функции обоих интерфейсов.

## Примеры использования
Вызвать вывод сообщения пользователю, например об ошибке.
```C#
interactive.ShowMessage(ImportanceLevel.Error, "Ты все сломал, больше так не делай!");
```
Задать пользователю вопрос, можно так.
```C#
interactive.Question("Все совсем плохо. Продолжить?");
```

## Реализации
На текущий момент есть реализации:
* Gtk - `GtkMessageDialogsInteractive`, `GtkQuestionDialogsInteractive`, `GtkInteractiveService`
* Console - `ConsoleInteractiveService`, `ConsoleInteractiveQuestion`, `ConsoleInteractiveMessage`

# Отображение прогресса

Существует интерфейс [IProgressBarDisplayable](https://github.com/QualitySolution/QSProjects/blob/master/QS.Project/Dialog/IProgressBarDisplayable.cs) реализующий управление прогресс баром без зависимости(это еще надо проверять, насколько он совместим к примеру с WPF) к определенной GUI.

## Реализации
[QS.Widgets.ProgressWidget](https://github.com/QualitySolution/QSProjects/blob/master/QS.Project.Gtk/Widgets/ProgressWidget.cs) - Реализация виджета на GTK.
