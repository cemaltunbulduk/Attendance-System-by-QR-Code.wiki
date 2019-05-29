# 1. Introduction
## i. Purpose of the system
The aim of this document is; delineate the project which called QR Attendance System. We developed a attendece system for mobile/pc app to save more time for class and we want to get rid of clumsiness of old attendence method.
## ii. The scope of the system
The purpose of this project is providing a quick and basic solution for attendance system. The target audiences are teachers who want to count the student number in a class (taking attendance). This mobile/pc application will help them by showing a QR code on the teacher's screen for 10 seconds so students can scan the QR code and teacher can see who is in the class or not. After 10 seconds the attendance will be locked down so students can't send the QR code picture to their friends who want to be in attendance but not in the class. We use Java and PHP in our project. We are implementing our project using Android Studio and MySQL. With Android Studio students allowed to scan QR Code on screen and provide the class polling. MySQL has enabled us to keep polling data.


## iii. Objectives and success criteria of the project
By creating a attendence system our objective is making a simple and user-friendly system that students and teachers saves time with a practical and technologycial method. Our success criteria is a creating a fluently and fully functional QR Attendence Sytem.

iv. Definitions, acronyms, and abbreviations


IDE: An integrated development environment (IDE) is a software suite that consolidates basic tools required to write and test software.

## v.References
[MySQL](https://www.mysql.com)

[Java Programming Language](https://www.java.com/tr/download/)

[Android Studio IDE](https://developer.android.com/studio)

[Stack Overflow](https://stackoverflow.com)

## vi.Overview
We will apply the attendence system for schools. Users will log in to the app with school mails and scan the QR code. Once the scanning is completed, they will be seen  as in the class. This will create practicality and time saving with technology involved.

# 2.Current system
Java, MySQL are all connected during creating our system.

# 3.Proposed system
i.Overview
For mobile Android operating system and for PC any browser that owns internet connection are able to run the system.

## ii.Functional requirements
### User Log In:
1. A user enters mail and password.
2. The user logs in as a student via role selector.
3. The user logs in as a teacher via role selector.
4. Each user are able to access different types of data.

### QR Scanning for Students:
1. After log-in students automatically directed to QR Scanning Screen.
2. User will allow the camera of her/his mobile phone.
3. With stable angle app will scan the code and sends info to database.

