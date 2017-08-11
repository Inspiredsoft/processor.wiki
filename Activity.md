An activity can be any kind of bean that implements the interface `it.inspired.wf.Activity`. According to this interface the bean have to implements a method `execute()` receiving as input a `WorkflowContext`. A workflow context is simply a concurrent hashmap, so can be access concurrently from different threads.

A very basic activity bean is a class that sum tho integer numbers:

    public class SumActivity implements Activity {
        public WorkflowContext execute(WorkflowContext context) throws Exception {
            Integer addendum1 = (Integer) context.get( "addendum1" );
            Integer addendum2 = (Integer) context.get( "addendum2" );
            context.put( "sum", addendum1 + addendum2 );
            return context;
        }
    }

The activity manipulate the context to get and to set parameter value according to its purpose.

An activity can be also defined delegating its execution to a generic bean using a `DelegateActivity`. Therefore a delegate activity similar to the `SumActivity` defined above can be defined delegating its execution to a `Calculator` bean in the following way:

    DelegateActivity activity = ActivityBuilder
        .newDelegateActivity( new Calculator() )
        .method("sum")
        .parameter("addendum1")
        .parameter("addendum2")
        .resultParameter("sum1")
        .build();

In this case we have to define the method to call and the parameters in the context to use for the invocation. Finally we can set, if necessary, the destination parameter for the invocation result.