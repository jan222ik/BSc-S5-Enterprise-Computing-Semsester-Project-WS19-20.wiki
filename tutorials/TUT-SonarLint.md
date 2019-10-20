### SonarQube / SonarLint
Use 
```java
@SuppressWarnings({"squid:S2078", "squid:S2076"})
```

From StackOverflow: [[Link]](https://stackoverflow.com/questions/47369526/how-to-suppress-warning-for-a-specific-method-with-intellij-sonarlint-plugin)
```
The //NOSONAR tag is useful to deactivate all rules at a given line
but is not suitable to deactivate all rules (or only a given rule)
for all the lines of a method or a class. This is why support for
@SuppressWarnings("all") has been added to SonarQube.

SINCE 2.8 of Java Plugin, you can also use @SuppressWarnings annotation with a list of rule keys:

@SuppressWarnings("squid:S2078") or @SuppressWarnings({"squid:S2078", "squid:S2076"}).
```
