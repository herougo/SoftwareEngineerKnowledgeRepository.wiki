### Repository Design Pattern (and Gateways)

(not to be confused with a code repository)

Sources:

- https://softwareengineering.stackexchange.com/questions/300906/what-data-type-should-gateway-return-in-repository-pattern-to-eliminate-refactor
- http://code.tutsplus.com/tutorials/the-repository-design-pattern--net-35804

We have three main concerns that need their own classes:

- The "Repository," which takes and returns Domain Models.
- The "Gateway," which takes data from the Domain Model and returns some sort of generic data
- The "Factory," which takes the "generic" data from the Gateway and maps it to the Domain Model

A Repository needs two objects in order to do its job:

A "Gateway" for interacting with persistent storage
A "Factory" to translate data from the Gateway into the Domain Model

Code example:

```C#
public interface IBlogGateway
{
    // Returns generic data type so switching persistence
    // does not require refactoring in the Repository
    object Find(long id);
}
public interface IBlogFactory
{
    // Accepts generic data type so switching persistence
    // does not require refactoring in the Repository
    Blog Make(object data);
}
public interface IBlogRepository
{
    Blog Find(long id);
}
public class SqlBlogGateway : IBlogGateway
{
    public object Find(long id)
    {
        DataTable table = // Find from database
        DataRow row = table.Rows.Count == 1
                    ? table.Rows[0]
                    : null;

        // Implicit cast from DataRow to object (this code smells)
        return row;
    }
}
public class SqlBlogFactory : IBlogFactory
{
    public Blog Make(object data)
    {
        // Explicit cast from object to DataRow (this code smells)
        DataRow row = (DataRow)data;
        Blog blog = new Blog(long.Parse(row["ID"].ToString()))
        {
            Title = row.Field<string>("TITLE")
        };

        return blog;
    }
}
public class BlogRepository : IBlogRepository
{
    private IBlogFactory factory;
    private IBlogGateway gateway;

    public BlogRepository(IBlogFactory factory, IBlogGateway gateway)
    {
        this.factory = factory;
        this.gateway = gateway;
    }

    public Blog Find(long id)
    {
        object data = gateway.Find(id);

        if (data == null)
            return null;

        return factory.Make(data);
    }
}
```

Notes:

- CAUTION: need to be mindful of what gateway returns and have the factory make use of it
- Alternative: drop factory if it's not needed (combine Gateway and Repository class and call it either Gateway or Repository)