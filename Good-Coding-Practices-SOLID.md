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

Benefits:

- 

Ways to apply it:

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

