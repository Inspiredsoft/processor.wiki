After you have a valid `ProcessDefinition` it is possible to execute all the activities in the defined order simply invoking the method `execute()`:

    WorkflowDefinition workflow = ....
    WorkflowContext context = new WorkflowContext();
    context.put( "key1", value1 );
    context.put( "key2", value2 );
    workflow.execute( context );

Two utility class are defined to manage a workflow.
- `GenericWorkflowManager`: manages a workflow given a definition as constructor argument.

        GenericWorkflowManager workflowManager = new GenericWorkflowManager( workflow );
        workflowManager.addContextParameter( "key1", value1 ); 
        workflowManager.addContextParameter( "key2", value2 );
        workflowManager.execute();
        System.out.println(  workflowManager.getContextParameter( "key3" ) );


- `XmlWorkflowManager`: load an XML and manages all the workflows and processors defined in it.

        XmlWorkflowManager workflowManager = XmlWorkflowManager.load( "workflow.xml" );
        workflowManager.addContextParameter( "key1", value1 ); 
        workflowManager.addContextParameter( "key2", value2 ); 
        workflowManager.execute( "workflow" );
         System.out.println(  workflowManager.getContextParameter( "key3" ) );

