public abstract class JRule implements Comparable<JRule>

This class provides a simple methods to create a rule

***

```java
public abstract int getRuleOrder()
```
Specifies the order of a rule

***

```java
public abstract RuleResponse execute(JRuleEvaluateParameters param) throws JRuleException
```
Principal rule method, develop here any logic for your business rule.
This method received a [JRuleEvaluateParameters](https://github.com/joeldelvalle/jRules/wiki/JRuleEvaluateParameters)
and need to return a [RuleResponse](https://github.com/joeldelvalle/jRules/wiki/RuleResponse)
