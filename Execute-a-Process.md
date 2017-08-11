After you have a valid `ProcessDefinition` it is possible to execute all the activities in the defined order simply invoking the method `execute()`:

    WorkflowDefinition workflow = ....
    WorkflowContext context = new WorkflowContext();
    context.put( "key1", value1 );
    context.put( "key2", value2 );
    workflow.execute( context );