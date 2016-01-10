### Configure web.xml to use jRules.

Add the context param and listener

`<context-param>
<param-name>`
	`<param-name>`
	     `contextConfigLocation`
	`</param-name>`
	`<param-value>`
		classpath*:ar/com/jrules/core/config/jRulesConfig.xml
        </param-value>
</context-param>
<listener>
	<listener-class>
	   org.springframework.web.context.ContextLoaderListener
        </listener-class>
</listener>
		
<listener>
	<listener-class>
	      ar.com.jrules.core.listener.JRuleListener
	</listener-class>
</listener>`
			