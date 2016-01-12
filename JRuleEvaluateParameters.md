This class has all the parameters of the method signature.

Using aspectj this class is load by the signature parameters and saving that information inside a map and a list.  This class provide three methods to access the information

***
```java
public <T> T getParameter(Class<T> clazz)
```

```java
public Object getParameter(Integer argumentPosition)
```

```java
public <T> T getParameter(Integer argumentPosition, Class<T> clazz)
```