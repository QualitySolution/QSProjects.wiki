В пространстве имён QS.Tools есть NHibernateChangeMonitor реализующий IChangeMonitor, для отслеживания изменений внутри ViewModel, с его помощи можно собрать id изменёных через Nhibernate, доменых объектов для их дальнейшей обработки.

Регистрация в autofac
```C#
builder.RegisterGeneric(typeof(NHibernateChangeMonitor<>))
				.As(typeof(IChangeMonitor<>));
```

# Ограничение по IUnitOfWork
По умолчанию сервис регистрирует все изменения сохраняемы через Nhibernate не зависимо в какой сессии они сделаны. Для ограничение по UnitOfWork конкретного диалога или по нескольким диалогам, используется метод SetTargetUnitOfWorks(IUnitOfWork unitOfWork);

```C#

changeMonitor.SetTargetUnitOfWorks(UoW);

```

#Выборка id конкретного поля при изменении класса

Если надо записать id какого-то поля у изменяемого объекта, а не самого объекта, то можно указать это поле через TargetField;

```C#

changeMonitor.SubscribeAllChange(
					x => DomainHelper.EqualDomainObjects(x.Document, Entity))
				.TargetField(x => x.Employee);

```

