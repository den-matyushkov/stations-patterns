# Диаграммы классов: Factory и Observer

## Factory (фабрика)
```mermaid
classDiagram
    class StationFactory {
        <<Фабрика>>
        +create(type, name) Station
    }
    class Station {
        <<Продукт>>
    }
    class StationType {
        <<Параметр выбора>>
    }
    StationFactory ..> Station : создаёт
    StationFactory ..> StationType : выбирает по типу
```

## Observer (наблюдатель)
```mermaid
classDiagram
    class StationRegistry {
        <<Издатель>>
        -listeners
        +subscribe(listener)
        +add(station)
    }
    class StationListener {
        <<Подписчик>>
        +stationAdded(station)
    }
    StationRegistry o--> StationListener : оповещает всех подписчиков
```