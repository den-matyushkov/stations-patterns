# Лабораторная работа №5. Шаблоны проектирования

## 1. Singleton
**Класс:** Config

**Фрагмент кода:**
```java
private static Config instance;

private Config() {
}

public static Config getInstance() {
    if (instance == null) {
        instance = new Config();
    }
    return instance;
}
```

**Признак:** конструктор закрытый (`private Config()`), есть статическое поле `instance` и статический метод `getInstance()`, который создаёт объект только при первом вызове, а потом возвращает один и тот же.

**Зачем нужен:** общие настройки программы (например, название отделения дороги) хранятся в единственном экземпляре, и все классы видят одни и те же данные. Создать второй `Config` через `new` нельзя.

## 2. Factory
**Класс:** StationFactory

**Фрагмент кода:**
```java
public static Station create(StationType type, String name) {
    switch (type) {
        case PASSENGER:
            return new Station(name, type, 4);
        case FREIGHT:
            return new Station(name, type, 8);
        case SORTING:
            return new Station(name, type, 20);
        default:
            throw new IllegalArgumentException("Неизвестный тип: " + type);
    }
}
```

**Признак:** метод `create(...)`, который по параметру `type` выбирает, какую станцию построить.

**Зачем нужен:** вызывающий код не знает, сколько путей у станции каждого типа и как она создаётся. Он передаёт только тип и название, а детали создания скрыты внутри фабрики.

## 3. Observer
**Классы:** StationRegistry (издатель), StationListener (подписчик)

**Фрагмент кода:**
```java
public void subscribe(StationListener listener) {
    listeners.add(listener);
}

public void add(Station station) {
    stations.add(station);
    for (StationListener listener : listeners) {
        listener.stationAdded(station);
    }
}
```

**Признак:** в `StationRegistry` есть список подписчиков `listeners`, метод `subscribe()` и цикл оповещения в методе `add()`, который вызывает `stationAdded()` у каждого подписчика.

**Зачем нужен:** реестр сообщает всем заинтересованным объектам о появлении новой станции и не знает, кто именно подписан. Новых подписчиков можно добавлять без изменения реестра.

## 4. Strategy
**Классы:** TariffStrategy, StandardTariff, DiscountTariff

**Фрагмент кода:**
```java
public interface TariffStrategy {
    double cost(int wagons);
}

public class DiscountTariff implements TariffStrategy {
    @Override
    public double cost(int wagons) {
        double total = wagons * 10.0;
        return wagons > 10 ? total * 0.8 : total;
    }
}
```

**Признак:** интерфейс `TariffStrategy` с одним методом `cost()` и две его реализации: `StandardTariff` и `DiscountTariff`.

**Зачем нужен:** способ расчёта стоимости обработки вагонов можно подменять, не меняя вызывающий код. Чтобы добавить новый тариф, достаточно написать новый класс, реализующий `TariffStrategy`.
## Вывод
Замена цепочки if на таблицу Map<StationType, String> сделала StationDescriber проще: описание каждого типа хранится отдельной записью, а метод describe не содержит ветвлений. Новый тип BORDER добавлен одной строкой в конструктор, при этом код уже существующих типов не менялся. Благодаря этому меньше риск сломать то, что работало. Существующие тесты остались без изменений и подтвердили, что поведение не изменилось.