The definition of the automata is done using a XML file conform to the XML-Schema [workflow.xsd](https://github.com/Inspiredsoft/processor/blob/master/src/main/resources/workflow.xsd) that can be found in the project. The XML is parsed using Spring parser since the schema is an extension of the Spring schema (see [Appendix F. Extensible XML authoring](http://docs.spring.io/spring/docs/3.2.x/spring-framework-reference/html/extensible-xml.html)). Therefore the same workflow can be defined using spring markup language or its extension as defined in workflow.xsd.

A Spring based  XML example is:

    <beans xmlns="http://www.springframework.org/schema/beans"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xmlns:context="http://www.springframework.org/schema/context"
        xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context-3.0.xsd">

        <bean id="defaultExceptionHandler" class="it.inspired.wf.impl.ConsoleExceptionHandler" />

        <bean id="calculator" class="it.inspired.wf.Calculator" />

        <bean id="activity1" class="it.inspired.wf.impl.DelegateActivity">
            <property name="delegate" ref="calculator" />
            <property name="method" value="sum" />
            <property name="parameters">
                <list>
                    <value>addendum1</value>
                    <value>addendum2</value>
                </list>
            </property>
            <property name="resultParameter" value="sum1" />
        </bean>
        <bean id="activity2" class="it.inspired.wf.impl.DelegateActivity">
            <property name="delegate" ref="calculator" />
            <property name="method" value="sum" />
            <property name="parameters">
                <list>
                    <value>sum1</value>
                    <value>sum1</value>
                </list>
            </property>
            <property name="resultParameter" value="sum2" />
        </bean>
        <bean id="activity3" class="it.inspired.wf.impl.DelegateActivity">
            <property name="delegate" ref="calculator" />
            <property name="method" value="mult" />
            <property name="parameters">
                <list>
                    <value>addendum1</value>
                    <value>addendum2</value>
                </list>
            </property>
            <property name="resultParameter" value="mult" />
        </bean>
        <bean id="sequence" class="it.inspired.wf.impl.SequenceProcessor">
            <property name="activities">
                <list>
                    <ref bean="activity1" />
                    <ref bean="activity2" />
                </list>
            </property>
            <property name="defaultExceptionHandler" ref="defaultExceptionHandler" />
        </bean>
        <bean id="concurrent" class="it.inspired.wf.impl.ConcurrentProcessor">
            <property name="activities">
                <list>
                    <ref bean="activity1" />
                    <ref bean="activity3" />
                </list>
            </property>
            <property name="defaultExceptionHandler" ref="defaultExceptionHandler" />
        </bean>
        <bean id="workflow" class="it.inspired.wf.impl.WorkflowDefinition">
            <property name="processors">
                <list>
                    <ref bean="sequence" />
                    <ref bean="concurrent" />
                </list>
            </property>
            <property name="defaultExceptionHandler" ref="defaultExceptionHandler" />
        </bean>
    </beans>

The same workflow can be defined using custom XML obtaining a more concise file:

    <?xml version="1.0" encoding="UTF-8"?>
    <beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:context="http://www.springframework.org/schema/context" xmlns:wf="http://www.inspiredsoft.it/schema/workflow"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans     
			http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
			http://www.springframework.org/schema/context
			http://www.springframework.org/schema/context/spring-context-3.0.xsd
			http://www.inspiredsoft.it/schema/workflow
			http://www.inspiredsoft.it/schema/workflow.xsd">
	<wf:workflow id="workflow" name="Workflow" exceptionHandler="it.inspired.wf.impl.ConsoleExceptionHandler">
		<!--
			The first process is a sequence of delegate activities 
		-->
		<wf:sequence id="sequence" name="Sequence process">
			<wf:activity class="it.inspired.wf.Calculator" method="sum" result="sum1">
				<wf:parameter name="addendum1" />
				<wf:parameter name="addendum2" />
			</wf:activity>
			<wf:activity class="it.inspired.wf.Calculator" method="sum" result="sum2">
				<wf:parameter name="sum1" />
				<wf:parameter name="sum1" />
			</wf:activity>
		</wf:sequence>
		<!--
			The second process is a parallel delegate activities
		-->
		<wf:concurrent id="concurrent" name="Concurrent process">
			<wf:activity class="it.inspired.wf.Calculator" method="sum" result="sum1">
				<wf:parameter name="addendum1" />
				<wf:parameter name="addendum2" />
			</wf:activity>
			<wf:activity class="it.inspired.wf.Calculator" method="mult" result="mult">
				<wf:parameter name="addendum1" />
				<wf:parameter name="addendum2" />
			</wf:activity>
		</wf:concurrent>
		<!--
			The third process is a single activity
		-->
		<wf:sequence id="sequence2" name="Sequence process">
			<wf:activity class="it.inspired.wf.SumActivity" />
		</wf:sequence>
	</wf:workflow>
    </beans>