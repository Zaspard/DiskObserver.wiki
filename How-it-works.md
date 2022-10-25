## How it works

UML:

![image](https://user-images.githubusercontent.com/45457436/197681561-af0806e5-2270-40c9-bfd1-532425565e83.png)

The basic model is DiskObserverVM. 

It contains:
* Collection of available "PhysicalDisks<IPhysicalObject>", which are loaded at application startup;
* Property "DisplayedPhysicalObject<IPhysicalObject>", which allows you to determine which item is currently displayed on the right side of the window;
* Method "FindAllHeavyFiles(IPhysicalObject)", which searches asynchronously for heavy files in the specified object and its descendants;
* Method "OpenInExplorer(IPhysicalObject)", which opens in the "explorer" the passed element and selects it.

IPhysicalObject" interface allows you to recursively work with objects of "PhysicalDisk", "DirectoryModel", "FileModel" types, as well as to display them in the general list on the right side of the window. 

It contains:
* Collection of "PhysicalObjects<IPhysicalObject>", which consist of folders or files;
* Property "Path" - defining the path to the object;
* Property "ParentPhysicalObject" - defines the parent of the object (the "PhysicalDisk" has no parent);
* Method "LazyInit()" - allows you to create the descendant as needed, called when you set "DisplayedPhysicalObject<IPhysicalObject>" or when you start search;
* Method "GetHeavyFiles(List<IFile>, int)" - search method, the collection will return a list of heavy files, the second parameter defines the maximum number in the collection.


***

## Как это работает

UML:

![image](https://user-images.githubusercontent.com/45457436/197681561-af0806e5-2270-40c9-bfd1-532425565e83.png)

Основной моделью является DiskObserverVM. 
Он содержит в себе:
* Коллекцию доступных "PhysicalDisks<IPhysicalObject>", которые загружаются при старте приложения;
* Свойство "DisplayedPhysicalObject<IPhysicalObject>", которое позволяет определить, какой элемент сейчас отображается в правой части окна;
* Метод "FindAllHeavyFiles(IPhysicalObject)", который асинхронно  ищет в указанном объекте и его потомках тяжелые файлы;
* Метод "OpenInExplorer(IPhysicalObject)", который открывает в "проводнике" переданный элемент и выделяет его.

Интерфейс "IPhysicalObject" позволяет рекурсивно работать и объектами типа "PhysicalDisk", "DirectoryModel", "FileModel", а так же отображать их в общем списке в правой части окна.

Он содержит в себе:
* Коллекцию "PhysicalObjects<IPhysicalObject>", которые состоят из папок или файлов;
* Свойство "Path" - определяющее путь до объекта;
* Свойство "ParentPhysicalObject" - определяющее родителя объекта (у "PhysicalDisk" родителя нет);
* Метод "LazyInit()" - позволяет создать потомком по необходимости, вызывается при установке "DisplayedPhysicalObject<IPhysicalObject>" или при запуске поиска;
* Метод "GetHeavyFiles(List<IFile>, int)" - метод поиска, в коллекции вернется список тяжелый файлов, второй параметр определяет максимальное количество в коллекции.