## Описание
Для маппинга на коллекцию реализующую подписку на изменения с помощью **INotifyCollectionChanged**
используется класс **ObservableList** из проекта **QS.Extensions.Observable**.

По умолчанию сейчас в TreeView используется новый IObservableList с помощью провайдера TreeModelProvider.
Если есть необходимость использовать другой лист, то можно заменить провайдер модели с помощью свойства в TreeView:
TreeView.TreeModelProvider.

## Есть 3 варианта маппинга:

### **1.** Маппинг напрямую на класс.

В сущности в свойстве коллекции используем **ObservableList<T>** в маппинге при этом ничего специального добавлять не нужно.

Пример:

**Сущность**
```C#
private ObservableList<NomenclatureImage> images = new ObservableList<NomenclatureImage>();
public virtual ObservableList<NomenclatureImage> Images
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


### **2.** Маппинг на интерфейс.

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

### **3.** Маппинг на все интерфейсы по конвенции.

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
