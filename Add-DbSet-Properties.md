1. Add `using Code_First_Demo.Models;` namespace.
2. Change the DBContext
``` csharp
public class MyDBContext : DbContext
{
    public MyDBContext(DbContextOptions<MyDBContext> options) : base(options)
    { 
        
    }

    public DbSet<UserModel> Users { get; set; }
}
```
3. Open the **appsettings.json** file
4. Change the connection string if it is necessary.