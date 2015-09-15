Welcome to the TaskManager wiki!

# **Task Manager**
## Software Requirements Specification

Revision History:

Version No.| Date |  Description | Author | Comment | 
--- |--- | --- | --- | --- |
1.0 | 9/15/2015 | Document Creation | Ahsani | SRS ID [1-106] was added |

***
   
Introduction:
This wiki page represent Software Requirement Specification of TaskManager online application.
We used wiki format in order to simplify future extension of this application by receiving suggestion from You!
So, if you have any suggestion and recommendation which can make final product better go ahead and add it to the following table:

 ID |  TagName | Format | Type/Range | Default | Module |
--- | --- | --- | --- | --- | --- |
 1 | UserName | InputForm | varchar(64)  |    | Registration |
 2 | EmailAddress | InputForm | varchar(64)  |    | Registration |
 3 | Password | InputForm | varchar(128)  |   | Registration |
 4 | ConfirmPassword | InputForm | varchar(128)  |    | Registration |
 5 | Gender | RadioButton | tinyint(1) |    | Registration |
 6 | BirthDate | DatePicker | timestamp  | 01-01-2000  | Registration |
 7 | Location | InputForm | varchar(64) |    | Registration |
 8 | PrivacyPolicy| Checkbox | tinyint(1)  |    | Registration |
 9 | Submit | PushButton  |    |    | Registration  |
 10 | ActivationEmail | Link  |    |    | Registration |
 11 | CongradEmail | Text  |   |    | Registration |
 12 | (reserved) |  |    |    |  |
 13 | (reserved) |   |    |    |   |
 14 | (reserved) |   |    |    |   |
 15 | (reserved) |   |    |    |   |
 16 | (reserved) |   |    |    |   |
 17 | (reserved) |   |    |    |   |
 18 | EmailAddress | InputForm  | varchar(64)  |    | SignIn |
 19 | Password | InputForm |varchar(64)   |    | SignIn |
 20 | RemmemberMe | Checkbox  | tinyint(1)  |    | SignIn |
 21 | ForgotPassword | Link  |   |    | SignIn |
 22 | Submit | PushButton  |   |    | SignIn |
 23 | (reserved) |   |    |    |   |
 24 | (reserved) |   |    |    |   |
 25 | EmailAddress | InputForm  | varchar(64)   |    | ForgotPass |
 26 | ResetPassword | PushButton  |   |    | ForgotPass |
 27 | ResetPassEmail | Link  |   |    | ForgotPass |
 28 | (reserved) |   |   |    |   |
 29 | (reserved) |   |   |    |   |
 30 | (reserved) |   |   |    |   |
 31 | ChangeName | PushButton |   |    | UserProfile |
 32 | UserName | InputForm  | varchar(64)  | UserName  | UserProfile |
 33 | ChangeEmail | PushButton |  |    | UserProfile |
 34 | EmailAddress | InputForm  | varchar(64)  | EmailAddress  | UserProfile |
 35 | ChangePassword | PushButton |   |    | UserProfile  | 
 36 | Password | InputForm| varchar(64)  |  Password  | UserProfile  |
 37 | ChangeLocation | PushButton |   |    | UserProfile  | 
 38 | Location |   |   |    | UserProfile | 
 39 | ChangeBirthDate | PushButton |   |    | UserProfile  | 
 40 | Birthdate | DatePicker  | timestamp  | Birthdate  | UserProfile |
 41 | AddPhoto | PushButton | PictureBox  |    | UserProfile  | 
 42 | (reserved) |   |   |    |   |
 43 | (reserved) |   |   |    |   |
 44 | (reserved) |   |   |    |   |
 45 | (reserved) |   |   |    |   |
 46 | (reserved) |   |   |    |   |
 47 | (reserved) |   |   |    |   |
 48 | (reserved) |   |   |    |   |
 49 | (reserved) |   |   |    |   |
 50 | (reserved) |   |   |    |   |
 51 | (reserved) |   |   |    |   |
 52 | (reserved) |   |   |    |   |
 53 | (reserved) |   |   |    |   |
 54 | (reserved) |   |   |    |   |
 55 | (reserved) |   |   |    |   |
 56 | Title | InputForm  | char(50)  |    | CreateTask |
 57 | Category | ComboBox  | int(5)  |    | CreateTask |
 58 | Priority | ComboBox  | int(3)  |    | CreateTask |
 59 | Creator | TextBox  | char(50)  |    | CreateTask |
 60 | CreateDate | TextBox  | char(50)  |    | CreateTask |
 61 | Description | RichTextBox  | char(500)  |    | CreateTask |
 62 | (reserved) |   |   |    |   |
 63 | (reserved) |   |   |    |   |
 64 | (reserved) |   |   |    |   |
 65 | (reserved) |   |   |    |   |
 66 | (reserved) |   |   |    |   |
 67 | (reserved) |   |   |    |   |
 68 | (reserved) |   |   |    |   |
 69 | (reserved) |   |   |    |   |
 70 | (reserved) |   |   |    |   |
 71 | (reserved) |   |   |    |   |
 72 | (reserved) |   |   |    |   |
 73 | (reserved) |   |   |    |   |
 74 | (reserved) |   |   |    |   |
 75 | (reserved) |   |   |    |   |
 76 | Title | InputForm  | char(50)  | Title  | EditTask |
 77 | Category | ComboBox  | int(5)  | Category   | EditTask |
 78 | Priority | ComboBox  | int(3)  | Priority   | EditTask |
 79 | Creator | TextBox  | char(50)  | Creator   | EditTask |
 80 | CreateDate | TextBox  | char(50)  | CreateDate   | EditTask |
 81 | Description | RichTextBox  | char(500)  | Description   | EditTask |
 82 | (reserved) |   |   |    |   |
 83 | (reserved) |   |   |    |   |
 84 | (reserved) |   |   |    |   |
 85 | (reserved) |   |   |    |   |
 86 | (reserved) |   |   |    |   |
 87 | (reserved) |   |   |    |   |
 88 | (reserved) |   |   |    |   |
 89 | (reserved) |   |   |    |   |
 90 | (reserved) |   |   |    |   |
 91 | (reserved) |   |   |    |   |
 92 | (reserved) |   |   |    |   |
 93 | (reserved) |   |   |    |   |
 94 | (reserved) |   |   |    |   |
 95 | (reserved) |   |   |    |   |
 96 | Title | TextBox  | char(50)  | Title   | ShowTask |
 97 | Category | TextBox  | int(5)  | Category   | ShowTask |
 98 | Priority | TextBox  | int(3)  | Priority   | ShowTask |
 99 | Creator | TextBox  | char(50)  | Creator   | ShowTask |
 100 | CreateDate | TextBox  | char(50)  | CreateDate   | ShowTask |
 101 | Description | RichTextBox  | char(500)  | Description   | ShowTask |
 102 | (reserved) |   |   |    |   |
 103 | (reserved) |   |   |    |   |
 104 | (reserved) |   |   |    |   |
 105 | (Phase II) |   |   |    | ListTask  |
 106 | (Phase III) |   |   |    | AccessLevel  |