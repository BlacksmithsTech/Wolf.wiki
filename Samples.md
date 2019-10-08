# Code Samples

All code samples assume you have a reference to `IDataConnection connection`.
To obtain this reference for your type of project, see the [readme](https://github.com/BlacksmithsTech/Wolf).

## Reading Data
Begin by expressing which database stored procedures you would like to execute.

### Loosely typed stored procedures
Quick to code, but fragile if your schema changes. Avoid loose typing where possible.

*Simple parameterized stored procedure execution*
```csharp
var Result = new StoredProcedure("uspGetManagerEmployees")
    .AddParameter("BusinessEntityID", 2)
    .Execute(connection);
```
* The parameter data types are automatically inferred for you. You can override this by using .AddParameter&lt;T>().

*Usage of output parameters*
```csharp
int Five = new Utils.Wolf.StoredProcedure("uspAdd")
    .AddParameter("Value1", 2)
    .AddParameter("Value2", 3)
    .AddOutputParameter<int>("Calculation")
    .Execute(connection)
    .ToStoredProcedure()
    .GetParameterValue<int>("Calculation");
```

### Strongly typed stored procedures
*Defining the stored procedure*
```csharp
public class uspAdd : StoredProcedure
{
    public int? Value1 { get; set; }
    public int? Value2 { get; set; }
    [Parameter(Direction = System.Data.ParameterDirection.InputOutput)]
    public int? Calculation { get; set; }
}
```
* Your class must inherit `StoredProcedure`.
* The Wolf CLI can automatically generate these classes for you. Updating your generated code regularly can help identify issues where the schema has been changed without maintaining the C#.

*Simple parameterized stored procedure execution*
```csharp
int? Five = new uspAdd() { Value1 = 2, Value2 = 3, }
    .Execute(connection)
    .ToStoredProcedure()
    .Calculation;
```

### Fetching results from more than one stored procedure
More typically, there will be multiple stored procedures involved with a data read operation. **This is the recommended usage** for most read use cases.

*Combination example of a sproc which requires no parameters, a sproc with input parameters, and obtaining the value of output parameters.*
```csharp
var addingSproc = new uspAdd() { Value1 = 10, Value2 = 20, };
var result = connection.NewRequest()
    .Add(new Sprocs.uspGetBusinessEntities())
    .Add(new Sprocs.uspGetManagerEmployees() { BusinessEntityID = 2, })
    .Add(addingSproc)
    .Execute();
int? Thirty = addingSproc.Calculation;
```
* All stored procedures will be executed using the same database connection.
* Uses framework connection pooling under the hood.

## Mapping Data
Once data reads are executed, the results can be piped/mapped into objects (as with most modern ORMs) or into an ADO.NET DataSet.
### Mapping data into a simple plain object (POCO) model
*Defining the POCO*
```csharp
public class uspGetBusinessEntities
{
    public int BusinessEntityID { get; set; }
    public Guid rowguid { get; set; }
    public DateTime ModifiedDate { get; set; }
}
```
* There are no inheritance requirements for data model classes.
* The Wolf CLI can automatically generate these classes for you. Updating your generated code regularly can help identify issues where the schema has been changed without maintaining the C#.
* Classes where the class name matches the stored procedure name require no further metadata attributes.
* 1:0, 1:1 and 1:M relationships are supported during mapping.
    * Further documentation RE: relational mapping to follow soon.

*Mapping the result*
```csharp
var model = connection.NewRequest()
    .Add(new Sprocs.uspGetBusinessEntities())
    .Execute();
    .ToSimpleModel<Models.uspGetBusinessEntities>();

Models.uspGetBusinessEntities firstResult = model.Results.FirstOrDefault();
```
* `ToSimpleModel<T>()` provides `T[] Results`.
* The reference back to the model provides change tracking.
### Mapping data into a strongly typed DataSet
Strongly typed ADO.NET DataSets can be created using a WYSIWYG Visual Studio designer.

*Piping into a pre-defined strongly typed DataSet*
```csharp
var data = connection.NewRequest()
    .Add(new Sprocs.uspGetBusinessEntities())
    .Execute();
    .ToDataSet<XsdSchema.Company>();

var firstRow = Result.uspGetBusinessEntities.FirstOrDefault();
```
* `ToDataSet()` provides various overloads for either creating new instances of a DataSet or merging into an existing instance.
* Using `ToDataSet()` without parameters will provide a loosely typed DataSet - i.e. the raw results of your request.
* The DataSet itself provides built-in change tracking.
* Mapping is automatic where the DataTable table name matches the stored procedure name.
## Submitting Data
Wolf provides an automatic data model submission function. This can be used to perform record inserts, updates and deletions as an alternative to calling specific create, update and delete stored procedures for your entities.

Wolf expects the following workflow:
1. Request data and map it into a model
1. Work with that data model (create, read, update, delete)
1. Submit that data model

For stateless applications, such as web applications, you should:
1. Request the data and send the model to the client application.
1. On submission from the client application, request the data again and replace the returned model results with the model results from your client.
1. Submit that data model.

This workflow will ensure the data submitted is based on change tracking, and thusly you receive INSERTs, UPDATEs and DELETEs to your database as you expect. If data is not requested prior to submission, Wolf will assume you are INSERTing rows. This behaviour can be forcibly overriden using `AsUpdate()` and `AsDelete()`.

Wolf provides concurrency protection, and an exception will be raised if your underlying rows change between requesting the model and submitting it.

Relationships within your model will be automatically resolved during submission and therefore parent data is submitted before child data. All changes performed occur within a database transaction.

*Example workflow requesting data, modifying it, and submitting the change back to the database*
```csharp
var model = connection.NewRequest()
    .Add(new Sprocs.uspGetBusinessEntities())
    .Execute();
    .ToSimpleModel<Models.uspGetBusinessEntities>();

model.Results[0].ModifiedDate = DateTime.Now;

connection.WithModel(model).Commit();
```
* Result set length is not checked for brevity.
* This example results in a single UPDATE command being sent to the database.