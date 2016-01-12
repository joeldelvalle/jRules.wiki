public abstract class JRule implements Comparable<JRule>

This class provides a simple methods to create a rule

***

```java
public abstract int getRuleOrder()
```
specifies the order of a rule

***

```java
public abstract RuleResponse execute(JRuleEvaluateParameters jRuleEvaluateParameters) throws JRuleException
```

