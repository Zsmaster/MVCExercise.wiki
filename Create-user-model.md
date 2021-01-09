1. Right click on **Model** folder.
2. Select **Add->Class** menu.
3. Set the class name to **UserModel**.
4. Click **Add** button.
5. Inherit the **UserModell** class from **IdentityUser** class.
6. Add the **Microsoft.AspNetCore.Identity** namespace to the using section.
7. Add the following properties to the UserModel class
``` csharp
public DateTime Registrated { get; set; }
public DateTime LastLogin { get; set; }
```
