![Domain Model P1](https://github.com/user-attachments/assets/01059547-7bf0-46f4-bbde-630baa16d99c)

## Entities
* Client: Represents potential clients who use the website and have an account.

* Business: Represents businesses with a website profile to promote their brand.

* Worker: Represents the workers of a business.

* Eidos Website: Represents the digital place of the Eidos website in itself.

* Appointment: Represents the arrangement made by clients to receive a service from a business's worker.

* Account: Represents the digital account a user creates on the Eidos website. 

* Email: Represents emails sent to a particular receiver.

* Service: Represents services provided by a business.

* Payment: Represents transactions made to the business.

* Administrator: Represents individuals who administrate and grant permissions on the Eidos website.

## Attributes
* Client: Id, FirstName, LastName, DateOfBirth, Age, Phone, Email, Password (of the account).

* Business: Name, Email, Password (of the account).

* Worker: Id, FirstName, LastName, DateOfBirth, Age, Phone, Email, Password (of the account).

* Eidos Website: URL.

* Appointment: NameOfClient, Date, Time, Location, Service, NameOfWorker.

* Account: Email, Username, Password.

* Email: Email, Date, Time, Title, Body.

* Service: Name, Price.

* Payment: NameOfBusiness, Date, Time, NameOfClient, ServiceDescription, Price.

* Administrator: Name, Email, Password (of the account).

## Relationships
* Client-Appointment: 
    * A Client can schedule multiple Appointments.
    * An Appointment is associated with a single Client.

* Appointment-Client:
    * An Appointment is confirmed with one Client via Email.
    * A Client can get many confirmations for different appointments.

* Appointment-Worker:
    * An Appointment is notified to one Worker via Email.
    * A Worker can get notifications of many Appointments.

* Worker-Eidos Website:
    * A Worker can create just one account associated with one Eidos Website. We will refer to the entity Eidos website as THE Eidos Website to indicate that there is only one.
    * On the Eidos Website, many Workers can create an account.

* Client-Eidos Website:
    * A Client can create multiple accounts on the Eidos Website.
    * On the Eidos Website, many Clients can create an account.

* Administrator-Eidos Website:
    * An Administrator can administrate the Eidos Website.
    * On the Eidos Website, there can be many Administrators operating.

* Business-Eidos Website:
    * A Business can personalize a section of the Eidos Website.
    * The Eidos Website can be personalized by many Businesses according to their need.

* Eidos Website-Business:
    * The Eidos Website can grant permission to many businesses to make use of the website's services.
    * A Business can get permission to use the Eidos Website's services only from the website in and of itself.

* Eidos Website-Appointment:
    * The Eidos Website can register many Appointments, made by Clients.
    * The Appointments arranged are associated with the Eidos Website.

* Business-Worker:
    * A Business can hire many Workers.
    * A Worker can be associated with multiple Businesses.

## Business Rules
* Each user (Business, Client, Worker, and Administrator) possesses an account with a unique identifier.
* Each user must sign up with a valid username and email address.
* A particular Business can create just one profile where they personalize a section of the Eidos Website.
* To schedule an Appointment, it is a prerequisite to have an account.
* Appointments are confirmed/notified via Email initially, but there can be other means.
* A Worker can have only one account for each Business they work for.
