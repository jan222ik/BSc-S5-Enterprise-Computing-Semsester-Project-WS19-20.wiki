# Tutorial List

## UI

### JavaFx
Example.

## Other

### SonarQube / SonarLint
From StackOverflow: [[Link]](https://stackoverflow.com/questions/47369526/how-to-suppress-warning-for-a-specific-method-with-intellij-sonarlint-plugin)
```
The //NOSONAR tag is useful to deactivate all rules at a given line but is not suitable to deactivate all rules (or only a given rule) for all the lines of a method or a class. This is why support for @SuppressWarnings("all") has been added to SonarQube.

SINCE 2.8 of Java Plugin, you can also use @SuppressWarnings annotation with a list of rule keys:

@SuppressWarnings("squid:S2078") or @SuppressWarnings({"squid:S2078", "squid:S2076"}).
```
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