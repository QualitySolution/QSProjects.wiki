Виджет можно использовать когда необходимо выбрать несколько элементов из списка доступных элементов.

### Возможности: 
* Перенос сразу нескольких элементов из левого списка в правый и обратно.
* Изменение порядка элементов в правом списке, также для множества выбранных элементов

### Вид:

<img width="326" alt="LeftRightListView" src="https://user-images.githubusercontent.com/11902921/191382158-aeae22d3-7b28-4921-8153-e17793a48a79.png">

## Пример использования:
### View
```C#
leftrightlistview.ViewModel = ViewModel.GroupingSelectViewModel;
```

### ViewModel
```C#
var nodes = new[] {
	new TestNode { GroupName = "Test1" },
	new TestNode { GroupName = "Test2" },
	new TestNode { GroupName = "Test3" },
	new TestNode { GroupName = "Test4" },
	new TestNode { GroupName = "Test5" }
};

//Настройка виджета
var leftRightListViewModel = new LeftRightListViewModel<TestNode>();
leftRightListViewModel.LeftLabel = "Доступные группировки";
leftRightListViewModel.RightLabel = "Выбранные группировки";
leftRightListViewModel.SetLeftItems(nodes, x => x.GroupName);
GroupingSelectViewModel = leftRightListViewModel;

//Получение выбранных данных
var selectedItems = GroupingSelectViewModel.GetRightItems();
```