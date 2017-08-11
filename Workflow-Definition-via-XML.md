The definition of the automata is done using a XML file conform to the XML-Schema workflow.xsd that can be found in the project. The XML is parsed using spring core, so the bean tag can be used instead of the custom schema tag.

A basic example XML for an automata is:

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