The mail templates in the portal use Razor and HTML.
Mail templates for each request type can be found in the portal Settings / Mail Templates. 

Each template can access the dynamic request data that the request consist of and display in the mail.

The example data below is taken from a form and variable request, be aware that an 'form request' does not have the same data as 'variable request'.


* [Form request data](#Form-request-data)
* [Variable request data](#Variable-request-data)

## Form request data

### @Model.RequestData ex.
```
{ 
"RequestResourceId": "cd35ca4d-6dea-45db-8d42-b7e8e16b0510", 
"Name": { "en": "Request Employee", "sv": "Beställ användare", "no": " Bestill brukere", "fi": "Tilaa käyttäjiä" }, 
"QuestionAnswers": { "textBox_EmployeeName": "John Doe" }, 
"AnswerTexts": { "textBox_EmployeeName": "John Doe" }, 
"QuestionTexts"{ "textBox_EmployeeName": "Employee" }, 
"HookOption": "No", 
"HookId": "", 
"EmailOption": "Yes", 
"TargetEmail": "target.user@atea.com" 
} 
```

So to access the English name for the form we would write @Model.RequestData.Name.en  and that would give us 'Request Employee'.

## Variable request data

### @Model.RequestData ex.
```
{ 
"Added": { "MyVariable": "MyValue" }, 
"Changed": { "Platform_AllowUsersToChangeName": "false" } 
} 
```