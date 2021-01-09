It contains our migration files.

1. Right click on **Solution --> Add --> New Project**.
2. Now, we will add our **MVCExercise.Repository** **Class Library (.Net Core)** which contains our Migration files.
3. After adding the project, delete the default class namely Class1.cs.
4. Right-click on Code-First-Demo.Repository --> Add and add a new class.
5. Click on the class and give an appropriate name. Here, I’ll set the name as MyDBContext.
6. Install **Microsoft.EntityFrameworkCore** package.
7. Now, add the reference of EntityFramework, add namespace `using Microsoft.EntityFrameworkCore;` and set access specifier as public and extend from `DbContext`.
8. Create constructor and extend from the base class.
``` csharp
public MyDBContext(DbContextOptions<MyDBContext> options) : base(options)
{ 
        
}
```