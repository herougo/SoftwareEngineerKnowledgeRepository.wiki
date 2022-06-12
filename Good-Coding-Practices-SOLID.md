A separate page for understanding SOLID (with examples)

Sources:

- https://www.c-sharpcorner.com/UploadFile/damubetha/solid-principles-in-C-Sharp/
- https://www.brainstobytes.com/the-single-responsibility-principle/

## Single-Responsibility Principle

This says

- "Every software module should have only one reason to change."

### Example 1 - [link](https://www.c-sharpcorner.com/UploadFile/damubetha/solid-principles-in-C-Sharp/)

Original code
```C#
public class UserService  
{  
   public void Register(string email, string password)  
   {  
      if (!ValidateEmail(email))  
         throw new ValidationException("Email is not an email");  
         var user = new User(email, password);  
  
         SendEmail(new MailMessage("mysite@nowhere.com", email) { Subject="HEllo foo" });  
   }
   public virtual bool ValidateEmail(string email)  
   {  
     return email.Contains("@");  
   }  
   public bool SendEmail(MailMessage message)  
   {  
     _smtpClient.Send(message);  
   }  
}   
```
Problems with this code

- has ValidateEmail and SendEmail methods which have nothing to do with users.

New code
```C#
public class UserService  
{  
   EmailService _emailService;  
   DbContext _dbContext;  
   public UserService(EmailService aEmailService, DbContext aDbContext)  
   {  
      _emailService = aEmailService;  
      _dbContext = aDbContext;  
   }  
   public void Register(string email, string password)  
   {  
      if (!_emailService.ValidateEmail(email))  
         throw new ValidationException("Email is not an email");  
         var user = new User(email, password);  
         _dbContext.Save(user);  
         emailService.SendEmail(new MailMessage("myname@mydomain.com", email) {Subject="Hi. How are you!"});  
  
      }  
   }  
   public class EmailService  
   {  
      SmtpClient _smtpClient;  
   public EmailService(SmtpClient aSmtpClient)  
   {  
      _smtpClient = aSmtpClient;  
   }  
   public bool virtual ValidateEmail(string email)  
   {  
      return email.Contains("@");  
   }  
   public bool SendEmail(MailMessage message)  
   {  
      _smtpClient.Send(message);  
   }  
}
```

Benefits of this principle:

- 

Ways to apply this principle:

- Instead of having one big class, split it up into a Facade ([example](https://www.brainstobytes.com/the-single-responsibility-principle/))

## Open/Closed Principle

This means

- "A software module/class is open for extension and closed for modification"
  - in other words you can extend a module/class, but you shouldn't modify existing code
- examples of extension
  - adding fields, add parameters to the constructor, generalize with an interface, add new methods
- examples of modification
  - modifying existing methods?

### Example 1 - [link](https://www.c-sharpcorner.com/UploadFile/damubetha/solid-principles-in-C-Sharp/)

Original Code
```C#
public class Rectangle{  
   public double Height {get;set;}  
   public double Wight {get;set; }  
}  
public class Circle{  
   public double Radius {get;set;}  
}  
public class AreaCalculator  
{  
   public double TotalArea(object[] arrObjects)  
   {  
      // (area code which checks the type of each shape and computes area)
   }  
}  
```
Problems with this code:

- it modifies the TotalArea method

Proposed Code
```C#
public abstract class Shape  
{  
   public abstract double Area();  
}
public class Rectangle: Shape  
{  
   public double Height {get;set;}  
   public double Width {get;set;}  
   public override double Area()  
   {  
      return Height * Width;  
   }  
}
public class Circle: Shape  
{  
   public double Radius {get;set;}  
   public override double Area()  
   {  
      return Radius * Radus * Math.PI;  
   }  
}
```
Benefits of this principle:

- 

Ways to apply this principle:

- As seen above, take a calculation class and turn it into a method for each input class to implement.

## Liskov Substitution Principle

This means

- "You should be able to use any derived class instead of a parent class and have it behave in the same manner without modification"
  - In other words, if you're using parent class methods on a derived class, it should behave similarly.

### Example 1 - [link](https://www.c-sharpcorner.com/UploadFile/damubetha/solid-principles-in-C-Sharp/)

Original Code
```C#
public class SqlFile  
{  
   public string FilePath {get;set;}  
   public string FileText {get;set;}  
   public string LoadText()  
   {  
      /* Code to read text from sql file */  
   }  
   public string SaveText()  
   {  
      /* Code to save text into sql file */  
   }
}
public class ReadOnlySqlFile: SqlFile  
{  
   public string FilePath {get;set;}  
   public string FileText {get;set;}  
   public string LoadText()  
   {  
      /* Code to read text from sql file */  
   }  
   public void SaveText()  
   {  
      /* Throw an exception when app flow tries to do save. */  
      throw new IOException("Can't Save");  
   }
}
```
Problems with this code:

- When using these classes, you have to check whether it is read-only first to avoid an exception.

Proposed code:
```C#
public interface IReadableSqlFile  
{  
   string LoadText();  
}  
public interface IWritableSqlFile  
{  
   void SaveText();  
}
public class ReadOnlySqlFile: IReadableSqlFile  
{  
   public string FilePath {get;set;}  
   public string FileText {get;set;}  
   public string LoadText()  
   {  
      /* Code to read text from sql file */  
   }  
}
public class SqlFile: IWritableSqlFile,IReadableSqlFile  
{  
   public string FilePath {get;set;}  
   public string FileText {get;set;}  
   public string LoadText()  
   {  
      /* Code to read text from sql file */  
   }  
   public void SaveText()  
   {  
      /* Code to save text into sql file */  
   }
}
public class SqlFileManager  
{  
   public string GetTextFromFiles(List<IReadableSqlFile> aLstReadableFiles)  
   {  
      StringBuilder objStrBuilder = new StringBuilder();  
      foreach(var objFile in aLstReadableFiles)  
      {  
         objStrBuilder.Append(objFile.LoadText());  
      }  
      return objStrBuilder.ToString();  
   }  
   public void SaveTextIntoFiles(List<IWritableSqlFile> aLstWritableFiles)  
   {  
      foreach(var objFile in aLstWritableFiles)  
      {  
         objFile.SaveText();  
      }  
   }  
}
```
Benefits of this principle:

- 

Ways to apply this principle:

- abstracting with interfaces

## Interface Segregation Principle

This means

- "Clients should not be forced to implement interfaces they don't use. Instead of one fat interface, many small interfaces are preferred based on groups of methods, each one serving one submodule."

# Example 1 - [link](https://www.c-sharpcorner.com/UploadFile/damubetha/solid-principles-in-C-Sharp/)

```C#
public Interface ILead  
{  
   void CreateSubTask();  
   void AssginTask();  
   void WorkOnTask();  
}  
public class TeamLead : ILead  
{
   public void AssignTask()  {  //Code to assign a task.  }  
   public void CreateSubTask() {  //Code to create a sub task  }  
   public void WorkOnTask() {  //Code to implement perform assigned task. } 
}
public class Manager: ILead  
{  
   public void AssignTask()  {  //Code to assign a task.  }  
   public void CreateSubTask() {  //Code to create a sub task  } 
   public void WorkOnTask()  
   {  
      throw new Exception("Manager can't work on Task");  
   }  
}  
```
Problems with this code:

- We "implement" WorkOnTask by throwing an exception. This should not have been needed to be implemented in the first place.

Proposed code:

```C#
public interface IProgrammer  
{  
   void WorkOnTask();  
}
public interface ILead  
{  
   void AssignTask();  
   void CreateSubTask();  
}
public class Programmer: IProgrammer  
{  
   public void WorkOnTask()  
   {  
      //code to implement to work on the Task.  
   }  
}  
public class Manager: ILead  
{  
   public void AssignTask()  
   {  
      //Code to assign a Task  
   }  
   public void CreateSubTask()  
   {  
   //Code to create a sub taks from a task.  
   }
}
public class TeamLead: IProgrammer, ILead  
{  
   public void AssignTask()  
   {  
      //Code to assign a Task  
   }  
   public void CreateSubTask()  
   {  
      //Code to create a sub task from a task.  
   }  
   public void WorkOnTask()  
   {  
      //code to implement to work on the Task.  
   }  
}
```
Benefits of this principle:

- 

Ways to apply this principle:

- split up interfaces