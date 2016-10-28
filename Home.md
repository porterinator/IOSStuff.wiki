| Вопрос        | Ответ           | Question in english  | Answer in english  |
| ------------- |-------------| -----|-----|
| что такое void *?| Это значает указатель на какой либо случайную область памяти  | what is void*?| void * means "a reference to some random chunk o' memory with untyped/unknown contents"|
|а что означает просто void? | Означает возвращаемое значение функции. Метод не возвращает ничего, результат не может быть ничему присвоен | and what does simply void mean?| The (void) indicates the return type. This method doesn't return anything, so its result can't be assigned to anything.|
|в чем разница между void * и id?|id означает ссылку на случайный объект objective-c неизвестного класса| what's the difference between void* and id |id means "a reference to some random Objective-C object of unknown class"|
|что такое id? | указатель на объект неизвестного класса| what is id?|refrence to some random object of unknown class|
|как определен id?|typedef struct objc_object { Class isa; } *id;|how id id defined?|typedef struct objc_object { Class isa; } *id;|
|можно ли создать структуру и привести к id?|можно использовать NSValue valueWithPointer|Can we cast struct to id?|Use NSValue's +valueWithPointer: method to encapsulate the pointer in ani object for the purposes of spinning off the thread. NSValue does no automatic memory management on the pointer-- it really is juste an opaque object wrapper for pointer values.|
|id vs instancetype|Лучше использовать instancetype потому, что id не дает никакой проверки типов. С instancetype IDE и компилятор знают какой тип возврщается  и могут проверить код лучше и лучше отработает автокомплит|id vs instancetype|There definitely is a benefit of using instancetype. When you use 'id', you get essentially no type checking at all. With instancetype, the compiler and IDE know what type of thing is being returned, and can check your code better and autocomplete better.|
|что значит root класс?|Рутовый класс эт класс у которого нет родительского супер класса|what does root class mean?|A root class in ObjC is a class which has no superclass; it is the ultimate base class from which other classes are typically derived. The standard root class for almost all objects in the Cocoa frameworks is NSObject, although there are others eg NXProxy|
|можно ли создать свой root класс?
|какие есть еще root классы кроме NSObject и NSProxy?|Никакие|Are there any other root classes except NSObject and NSProxy| No|
|можно ли использовать NSObject вместо NSProxy?|Плюс NSProxy в том что он не имплементирует большинтсов методов. Если использвоать NSObject то множество методов будет отправлено без возмжности перенаправить их|Can we use NSObject instead of NSProxy|The point of NSProxy is that it doesn't implement most methods. That's necessary to be sure that the Objective-C forwarding machinery gets invoked to begin with. If you start with NSObject, there are a lot of methods which will just be directly dispatched without you having an opportunity to forward them.|
|если ответ «да», то зачем тогда нужен NSProxy?|См выше|If the anser is yes why do we need NS Proxy?|Look above|
|как происходит выравнивание указателей на объекты в objc?
|с чем это связано?
|какие оптимизации с этим связаны при хранении данных?
|почему нельзя делать свою реализацию?
|что такое bridge и зачем это нужно?
|что такое мета-класс?
|objc_msgSend, что это за функция?
|как это связано с [obj foo]? какие еще есть связанные функции?
|что такое dispatch table?
|как происходит отправка сообщения?
|всегда ли сообщения отправляются с одинаковой скоростью?
|что будет если метод не найден в dispatch table?
|есть ли в objc приватные методы?
|как протестировать метод, не объявленный в публичном интерфейсе
|exception отправки сообщения, кто выбрасывает?
|что такое NSInvocation. Привести пример использования
|что такое swizzling?
|можно ли сделать private ivar как property, через категорию?
|какие проблемы могут быть?
|как в категории сделать свою property?
|как сделать так, чтобы по селектору был вызван не метод, а блок?
|что такое селектор?
|что такое блок?
|какие типы блоков бывают?
|от какого класса наследуются?
|всегда ли использование self внутри блока означает retain cycle?
|почему внутри блока используется неявное const?
|как работает __block?
|как происходит вызов блока?
|внутри блока используется assert, какие проблемы возникают?
|как их устранить без выделения в отдельный метод?
|что такое assert и когда использовать?
|что такое __autoreleasing?
|что такое autorelease pool?
|что такое run loop?
|как связаны NSTimer и run loop?
|как запустить таймер на отдельном потоке?
|что будет если запустить таймер и держать UIScrollView?
|как это исправить?
|как связаны run loop и autorelease pool?
|почему в этом коде утечка памяти и как устранить?
|какие типы управления памятью есть в objc?
|garbage collection vs reference counting?
|отличия ARC от MRC?
|как работает ARC? магически определяет когда удалять объект?
|напишите реализацию сеттера на MRC
|чем отличается weak от strong и почему так много runtime функций для этого?
|почему weak невозможно использовать на некоторых классах?
|на каких именно?
|как быть в этом случае?
|ARC, как работает dealloc?
|когда расставляются release сообщения для ivar?
|что такое union?
|что такое volatile?
|что такое inline функции?
|в чем отличие потока от процесса?
|NSThread vs pthread
|сокет, как это связано с вопросами выше?
|tcp, udp когда что применять?
|гонка потоков, методы синхронизации, защита критической секции, семафор, мьютекс, барьер, что это и зачем нужно?
|что такое OSSpinLock?
|как передавать данные между NSOperation?
|когда операция отправленная в NSOperationQueue начинает выполняться, можно ли отложить выполнение?
|как тестировать асинхронные методы?
|как написать синхронную обертку для асинхронного метода?
|что такое стек вызовов и как это работает?
|в чем отличие стека от кучи?
|int8_t matrix[2048][2024], допустимо ли?
|рекурсивные функции и хвостовая рекурсия, любая ли рекурсия может быть хвостовой?
|что происходит со счетчиком ссылок когда объект добавляется в array, dictionary, set?
|если нужно другое поведение, что использовать?
|можно ли узнать, какой объект сколько раз был добавлен в set? (bag)
|как использовать свой класс как ключ?
|в чем плюсы использования immutable?
|в чем минусы?
|зачем нужен атрибут copy для property и какую проблему решает?
|почему и как работает KVC?
|key-path, хаки для коллекций
|зачем нужен NSMapTable, какие отличия от NSHashTable
|проблемы при работе с KVO и как это все работает
|frame, bounds, center, как все это между собой связано?
|как изменятся свойства, если применить поворот на 45º?
|как передвинуть все subviews на 3 pt вверх и влево?
|отличие view от layer?
|responder принцип работы
|как отправить сообщение по responder chain?
|как работают категории?
|в какой момент происходит влияние на классы?
|что будет если категории пересекутся?
|зачем у категории есть имя?
|зачем нужен NSCache? В чем от реализации кэша на NSDictionary?
|поддерживает ли NSURLConnection протокол HTTP/2?
|какая типизация у objc? Сильная/слабая, явная/не явная, статическая/динамическая?
|в чем отличие QoS User-interactive и user-initiated?
|в чем отличие nil/Nil/NULL/NSNull?