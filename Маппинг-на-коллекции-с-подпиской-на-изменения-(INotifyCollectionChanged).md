# Описание
Если нужны коллекции с подпиской на изменения используйте **IObservableList** из проекта **QS.Extensions.Observable**.
Данные классы реализуют интерфейсы **INotifyCollectionChanged** для отслеживания изменений самой коллекции и **INotifyCollectionElementChanged** для отслеживания изменений в элементах коллекций. 

yTreeView может использовать IObservableList с помощью провайдера TreeModelProvider, что позволяет ему обновлять отображение при изменении коллекции.
Если есть необходимость использовать другой лист, то можно заменить провайдер модели с помощью свойства в TreeView:
TreeView.TreeModelProvider.

Интерфейс **IObservableList** реализуют два класса:
* ObservableList - По сути обычный лист, который можно использовать где угодно и получать уведомления об изменениях
* PersistentGenericObservableBag - Класс коллеции которую создает NHibernate

## Есть 2 варианта маппинга:

### **1.** Маппинг на интерфейс.

В сущности в свойстве коллекции используем IObservableList<T> в маппинге при этом необходимо установить тип коллекции.

Пример:

**Сущность**
```C#
private IObservableList<NomenclatureImage> images = new ObservableList<NomenclatureImage>();
public virtual IObservableList<NomenclatureImage> Images
{
	get => images;
	set => SetField(ref images, value);
}
```

**Маппинг:**
```C#
HasMany(x => x.Images).KeyColumn("nomenclature_id")
	.Inverse()
	.Cascade.AllDeleteOrphan()
	.LazyLoad()
	.CollectionType<ObservableList<NomenclatureImage>>();
```

### **2.** Маппинг на все интерфейсы по конвенции.

В сущности в свойстве коллекции используем IObservableList<T> в маппинге при этом ничего специального добавлять не нужно.
Любые сущности в проекте со свойствами IObservableList<T> будут маппиться автоматически.

Пример:

**Сущность**
```C#
private IObservableList<NomenclatureImage> images = new ObservableList<NomenclatureImage>();
public virtual IObservableList<NomenclatureImage> Images
{
	get => images;
	set => SetField(ref images, value);
}
```

**Маппинг:**
```C#
HasMany(x => x.Images).KeyColumn("nomenclature_id")
	.Inverse()
	.Cascade.AllDeleteOrphan()
	.LazyLoad();
```

Но в конфигурации базы необходимо добавить конвенцию:

в специальное свойство:
```C#
OrmConfig.Conventions = new[] { new ObservableListConvention() };
```
или вручную в конфигураторе:
```C# 
Fluently.Configure().Mappings(m => m.FluentMappings.Conventions.Add(new[] { new ObservableListConvention() }));
```
