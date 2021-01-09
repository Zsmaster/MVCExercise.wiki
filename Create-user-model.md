1. Right-click on **MVCExercise.Repository**, Select **Add --> Folder**. The folder name be **Membership**.
2. Right click on **Membership** folder.
3. Select **Add->Class** menu.
4. Set the class name to **UserModel**.
5. Click **Add** button.
6. Inherit the **UserModell** class from **IdentityUser** class.
7. Add the **Microsoft.AspNetCore.Identity** namespace to the using section.
8. Add the following properties to the UserModel class
``` csharp
public DateTime Registrated { get; set; }
public DateTime LastLogin { get; set; }
```
