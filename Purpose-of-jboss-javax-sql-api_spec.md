Within the JTA API module (`java.transaction.api`) there are reference to classes in the `javax.sql` package. Under certain circumstances this can cause `LinkageError` and `ClassCastException`s.

For this purpose this project exists. It overrides all classes that are used through the JTA API module.

See also https://issues.jboss.org/browse/WFCORE-561