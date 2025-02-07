![Domain Model P](https://github.com/user-attachments/assets/9ebe7272-54df-450b-84b1-6033d779cdd7)

## Entities
* Client: Represents potential clients.

* Business: Represents businesses that require a system of appointments to sell their services.

* Worker: Represents the workers of a business.

* Appointment: Represents the arrangement made by clients to receive a service from a business's worker.

## Attributes
* Client: Id, FirstName, LastName, DateOfBirth, Age, Phone.

* Business: Name.

* Worker: Id, FirstName, LastName, DateOfBirth, Age, Phone.

* Appointment: NameOfClient, Date, Time, Location, Service, NameOfWorker.

## Relationships
* Client-Appointment: 
    * A Client can schedule multiple Appointments.
    * An Appointment is associated with a single Client.

* Appointment-Worker:
    * An Appointment is notified to one Worker via Email.
    * A Worker can get notifications of many Appointments.

* Business-Worker:
    * A Business can hire many Workers.
    * A Worker can be associated with multiple Businesses.

* Business-Appointment:
    * A Business can register many Appointments.
    * An Appointment is associated with one Business.

## Business Rules
* A Worker cannot have more than one Appointment for a specific date and hour.
* A Client is required to fill out some minimal personal information to schedule an Appointment. 
* A Worker is to be notified when an Appointment is arranged by a Client.
