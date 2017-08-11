Several builder classes are provided to build workflow definitions, processors and delegate activities. The following code snippet shows how these builders can be used:

    DelegateActivity activity1 = ActivityBuilder
                .newDelegateActivity( new Calculator() )
                .method("sum")
                .parameter("addendum1")
                .parameter("addendum2")
                .resultParameter("sum1")
                .build();
	
    DelegateActivity activity2 = ....; 
		
    DelegateActivity activity3 = ...; 
		
    WorkflowDefinition workflow = WorkflowBuilder
                .newDefinition( "sum2number" )
                .defaultExceptionHandler( new ConsoleExceptionHandler( false ) )
                .processor( ProcessorBuilder.newSequence()
                                .activity( activity1 )
                                .activity( activity2 )
                                .build() )
                .processor( ProcessorBuilder.newConcurrent()
                                .activity( activity1 )
                                .activity( activity3 )
                                .build() )
                .build();

The resulting process id represented in the following image:

<p align="center">
<img src="https://user-images.githubusercontent.com/3941297/29214434-a0ab58ba-7ea7-11e7-8621-c105e10555eb.png" width="700">
</p>
