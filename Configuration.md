### Configure web.xml to use jRules.

Add the context param and listener

```xml
<context-param>
   <param-name>
	contextConfigLocation
   </param-name>
   <param-value>
	classpath*:ar/com/jrules/core/config/jRulesConfig.xml
   </param-value>
</context-param>
```