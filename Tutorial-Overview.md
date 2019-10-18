# Tutorial List

## UI

### JavaFx
Example.

## Other

### Logger
Use `org.apache.logging.log4j.Logger`.</br>
Create Logger for class Example:</br>
```java
private static final Logger logger = LogManager.getLogger(Example.class);
```

How to log:
```java
        logger.info("Message");
        logger.info("Message with data {}", data);
        logger.info(LogMarkers.UI_NAV, "Message with Marker");
        logger.info(LogMarkers.UI_NAV, "Message with Marker and data {}", data);
```
Example Result
```
01.42.36::046 FX Main  INFO            : fxapp.ApplicationMain                    - Message
01.42.36::051 FX Main  INFO            : fxapp.ApplicationMain                    - Message with data java.lang.Object@1d548d0
01.42.36::053 FX Main  INFO     UI-NAV : fxapp.ApplicationMain                    - Message with Marker
01.42.36::053 FX Main  INFO     UI-NAV : fxapp.ApplicationMain                    - Message with Marker and data java.lang.Object@1d548d0
```

Markers can provide more information to your log statement.
To create a marker use:
```java
MarkerManager.Log4jMarker UI = new MarkerManager.Log4jMarker("UI");
        //Hierarchical Markers
        MarkerManager.Log4jMarker UI_EVENT = new MarkerManager.Log4jMarker("EVENT");
        UI_EVENT.setParents(UI);
        logger.info(UI, "msg");
        logger.info(UI_EVENT, "msg");
```
Example Result:
```
01.42.36::053 FX Main  INFO         UI : fxapp.ApplicationMain                    - msg
01.42.36::053 FX Main  INFO EVENT[ UI  : fxapp.ApplicationMain                    - msg
```
If a marker should be available for the whole project add it to `LogMarkers` class of util module.

Visibility Levels:
ALL > `Trace` > `Debug` > `Info` > `Warn` > `Error` > `Fatal` > None