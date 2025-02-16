# 1. Introduction

## 1.1. Purpose
The purpose of the Eidos system is to equip small to medium-sized barbershops and similar businesses with powerful digital tools to enhance their market presence and facilitate essential operations—like effortless appointment management. In an interconnected world crowded with people, institutions, and information, the Eidos website serves as a dynamic platform for businesses to showcase their unique identity and connect with potential clients.

## 1.2. Scope
The Eidos website is a platform designed to give businesses like beauty salons a dedicated digital space in the form of a personalized web page. This page allows businesses to adjust three key aspects according to their needs:
* Identity: This section presents the essence of a business through:
    * Logo and branding elements
    * Basic contact information
    * Social media links
    * Brand story, mission, and vision
    * Other features that represent the business

* Sales: Focused on services and products, this section enables businesses to display:
    * High-quality images
    * Detailed descriptions
    * Information about the price

* Operations: This section streamlines essential business tasks by including:
    * Employee management: Create staff profiles (including the employees' personal information and their role) and manage work schedules.
    * Appointment management: Set available working hours, define service time intervals, and handle appointment arrangements and cancellations.
    * Offers and discounts management: Control discount validity, set promotional details, and customize special offers.

* *Note: Each of the previous specific elements (logo, pricing information, available working hours, among others) are pieces of information that a business can modify to personalize its web page*

In addition to its personalization components, the system allows customers to rate their experience and provide feedback after a completed service. This implementation not only gives businesses valuable insights to refine their marketing strategies but also offers customers a direct channel to express their opinions.

Nearly finishing, the Eidos website also offers a crucial behind-the-scenes feature: data-driven insights. By analyzing appointment trends, peak hours, and customer preferences, the platform presents valuable information that helps businesses make smarter decisions. All with the intention of creating a more engaging customer experience and obtaining a steady flow of clients through strategic actions.

That being said, the Eidos system aims to disrupt the market and redefine the way businesses operate. By enhancing visibility, facilitating operations, and generating long-term customer engagement, the platform is meant to drive sustained growth and maximize revenue potential.

## 1.3. Product Overview 

### 1.3.1. Product perspective
The Eidos platform is an independent software system designed to operate as a central tool for beauty salons and barbershops, empowering them to grow their business by enhancing their visibility, automating operations, and increasing customer engagement. While Eidos functions as a standalone system, it interacts with external systems, user devices, and communication networks to provide its services effectively.

The following subsections describe how Eidos integrates and operates within its environment:

a) System Interfaces

Eidos connects with several external systems to provide a seamless experience:

* Email APIs: For sending automated confirmations, reminders, and promotional notifications.

* Third-Party Appointment Scheduling Services: Integrates with third-party scheduling platforms such as Calendly, enabling businesses to provide appointment booking options for their customers.

* Social Media Platforms: Integrates with platforms like Instagram and Facebook to allow businesses to showcase their identity and increase visibility.

* Scheduling and Calendar Applications: Synchronizes with scheduling tools like Google Calendar and Microsoft Outlook, allowing businesses to maintain up-to-date availability.

* Analytics Services: Interfaces with tools like Google Analytics to provide insights into user behavior and platform performance.

b) User Interfaces

Eidos offers user-friendly, interactive interfaces:

* Business Dashboard: Allows businesses to manage appointments, employees, sales, and branding elements.

* Customer Webpages: Displays a professional, branded website for customers to explore services, make appointments, and view promotions.

* Interactive Calendars: Provides both businesses and customers with a clear and intuitive booking system.

* Customer Feedback Interface: Offers the opportunity for customers to leave ratings and reviews after a completed service.

c) Hardware Interfaces

Eidos operates on standard web-enabled devices:

* Desktop and Laptops: For business administrators to manage their operations.

* Mobile Devices: Optimized for customers to explore the business webpage, book appointments, and leave feedback on the go.

d) Software Interfaces

The platform integrates with the following software systems:

* Web Browsers: Compatible with popular browsers like Chrome, Safari, and Firefox.

* Cloud-based Databases: For securely storing user, business, and appointment data.

e) Communication Interfaces

Eidos leverages various communication protocols:

* HTTPS: Ensures secure data transmission between the platform and its users.

* Email Protocols (SMTP): For sending email confirmations and updates.

f) Memory

Eidos requires scalable cloud storage to manage:

* User data (e.g., customer profiles, appointment history).

* Business-specific resources (e.g., logos, service images).

* Analytics data for reporting and decision-making.

g) Operations

Eidos operates under a Software-as-a-Service (SaaS) model, offering the following operational features:

* Cloud Hosting: All data is stored and managed on cloud servers, ensuring reliability and scalability.

* Automated Backups: Regular backups of business and customer data to prevent data loss.

* 24/7 Availability: Ensures that businesses and customers can access the platform at any time.

h) Site Adaptation Requirements

Eidos can adapt to specific business needs through configurable modules:

* Localization Options: Supports multiple languages and time zones for diverse regions.

* Custom Branding: Allows businesses to personalize their webpages with logos, colors, and unique content.

* Service-Specific Adaptations: Enables customization of service durations, pricing models, and employee assignments based on business requirements.

### 1.3.2. Product functions
Eidos' main function is to help businesses like beauty salons create a personalized digital space with a custom web page. The platform enables businesses to manage their identity, sales, and operations easily.  

Eidos has many functions as a website that aims for businesses to grow and improve the quality of their customer services. The primary functions will be:  

1. To help businesses manage their identity, allowing customization of their page. They can upload the logo, add social media links, and display information such as direction, contact number, mission, vision, and the about section.  

2. To manage the time availability of their workers, allowing customers to schedule an appointment.  

3. To improve customer experience by asking customers for feedback and allowing them to rate the services while offering discounts. 

### 1.3.3. User characteristics
Our target group is businesses, especially beauty salons that are looking to enhance their digital presence and optimize their logistics operations. Our platform users are supposed to know basic tech skills, like how to navigate a website, manage simple settings, and follow simple instructions. The platform will be accessible for a wide range of small business owners and managers, even those with limited technical experience. Eidos is being designed to be intuitive and easy to use, so everyone can access this kind of technological tool. 

### 1.3.4. Limitations

#### a) Regulatory Policies:
The platform must adhere to Colombian data protection regulations (Law 1581 of 2012) regarding the storage and processing of personal data from both businesses and customers. Additionally, any promotional activities involving digital coupons and loyalty rewards must comply with applicable consumer protection laws.

#### b) Hardware Limitations:
The platform should be optimized to function on devices with low processing power, limited memory, and storage capacities, ensuring smooth operation on budget smartphones, tablets, and desktops.

#### c) Interfaces to Other Applications:
Integration with external services, such as social media platforms for linking profiles and third-party analytics tools, is required. Compliance with API standards and security protocols of these services is necessary.

#### d) Parallel Operation:
The system must support concurrent user sessions, allowing multiple customers to book, cancel, or modify appointments simultaneously while businesses manage staff schedules and monitor analytics without performance degradation.

#### e) Audit Functions:
The platform must maintain logs for critical user actions, including account creation, appointment scheduling, cancellations, coupon redemptions, and changes to loyalty rewards points. This ensures traceability and transparency in platform operations.

#### f) Control Functions:
User access must be controlled through secure log-in and sign-up mechanisms. Role-based access should differentiate between customer, staff, and business owner functionalities. Data encryption should be employed for sensitive information.

#### g) Signal Handshake Protocols:
The platform should use secure communication protocols such as HTTPS for all data exchanges between clients and servers, ensuring encryption and protection against potential cyber threats.

#### h) Quality Requirements:
* The platform must maintain an uptime of at least 95% over a 12-month period.

* Loading times for primary functions, such as appointment booking and schedule display, should not exceed 2 seconds for 95% of user interactions.

* Notifications (confirmation, reminders) must be sent within 5 seconds of triggering events.

#### i) Criticality of the Application:
Given its role in managing key business operations, the application is mission-critical for barbershops and salons that rely on it for client management, performance analytics, and appointment scheduling.

#### j) Safety and Security Considerations:
Data protection measures must be in place to secure customer reviews, loyalty program data, and business profile information. The platform should also include measures to prevent unauthorized access and protect against data breaches.

#### k) Physical/Mental Considerations:
The user interface must prioritize simplicity and ease of use for business owners with varying levels of technical expertise. Features such as drag-and-drop scheduling and intuitive calendar views should be emphasized to enhance user experience.

## 1.4. Definitions

# 2. References
[1] Problemas de salones de belleza: ¿Cómo solucionarlos? Flowww.  
https://www.flowww.com.mx/blog/problemas-de-salones-de-belleza-como-solucionarlos

[2] 5 Problemas que tienen las barberías consolidadas. AgendaPro Blog.  
https://agendapro.com/blog/problemas-que-tienen-las-barberias-consolidadas/

[3] ¿Problemas para gestionar citas en tu barbería o peluquería? Conoce los 5 errores más comunes?. iDiari.  
https://idiari.com/blog/Problemas-para-gestionar-citas-en-tu-barberia-o-peluquer%C3%ADa-Conoce-los-5-errores-mas-comunes

[4] Gestión administrativa en las barberías del barrio la Rosita de la ciudad de Villavicencio. Análisis sistemático de literatura. Universidad Cooperativa de Colombia.  
https://repository.ucc.edu.co/server/api/core/bitstreams/658cd7af-1b13-4266-8442-c8609e6558fa/content

# 3. Specific requirements

## 3.1. External interfaces

### 1. Email APIs:
The Email Notification System automates communication between businesses and their customers by sending appointment confirmations, reminders,and promotions. It seamlessly integrates with the Eidos platform, receiving input from appointment bookings, promotions, and customer interactions while delivering output to customer and business email accounts. Using HTML email templates with dynamic content, it ensures messages are visually engaging and accessible across various email clients, helping businesses maintain professional communication.

### 2. Third-Party Appointment Scheduling Services:
The Third-Party Appointment Scheduling Services feature allows businesses to expand their booking capabilities by integrating with external appointment platforms. This enables customers to schedule appointments through third-party services while ensuring that bookings are reflected within the Eidos platform. The system processes input from external scheduling providers and updates business calendars accordingly, allowing businesses to manage their availability efficiently. The interface is designed with a user-friendly appointment booking system, ensuring a smooth experience for both businesses and their customers while preventing scheduling conflicts.

### 3. Scheduling and Calendar Applications:
The Calendar Integration feature connects the Eidos platform with widely used external calendar applications such as Google Calendar and Outlook, allowing businesses and employees to manage schedules efficiently. It processes and synchronizes input between Eidos and external calendar services, ensuring consistency across platforms. Similar to the appointment management and employee scheduling systems, this integration helps prevent overlapping bookings and scheduling errors. The interface is structured as an intuitive calendar view displaying event details, making it easy for users to navigate and plan their time effectively.

### 4. Analytics Services:
The Business Performance Analytics system provides businesses with actionable insights by integrating Eidos with third-party analytics platforms like Google Analytics. It collects input from various sources, including appointment bookings, customer feedback, and sales data, transforming them into valuable metrics. These insights are then presented through visually rich dashboards featuring graphs, charts, and reports. Businesses can access analytics directly within Eidos or through external links to integrated platforms, enabling strategic decision-making to optimize customer engagement and revenue growth.

## 3.2. Functions
* **FR01.** The web application shall provide users with the ability to securely log into their account using registered credentials.

    *Validation criterion: Successful login requires a valid email and password combination with encryption for stored data.*

* **FR02.** The web application shall provide users with the ability to securely create an account.

    *Validation criterion: Users must provide a unique email and password that meets security standards.*

* **FR03.** The Eidos application shall provide the business manager(s) with the ability to personalize a webpage containing different elements outlined in other functional requirements. 

    *Validation criterion: The system saves and reflects changes immediately on the business page.*

* **FR04.** The system should provide businesses with the ability to create staff profiles containing names and roles.

    *Validation criterion: Staff details should be editable and deletable.*

* **FR05.** The system should provide businesses with the ability to manage employee schedules.

    *Validation criterion: Businesses can set employee working hours.*

* **FR06.** The Eidos application shall provide businesses with the ability to showcase products and services with descriptions that include a reference image, name, pricing, and details about their content.

    *Validation criterion: System must display changes in real time.*

* **FR07.** The Eidos application shall provide businesses with the ability to display contact information, including address, phone number, and email, with the option to add more fields.

    *Validation criterion:

* **FR08.** The web application shall provide users with the ability to search for services, products, and businesses by keyword.

    *Validation criterion:

* **FR09.** If the user is logged in, then the Eidos application shall provide the user with the ability to book service appointments. 

    *Validation criterion:

* **FR10.** The web application should feature a calendar interface displaying available date and time slots for users to schedule appointments.

    *Validation criterion:

* **FR11.** If the user is logged in, then the Eidos application shall provide the user with the ability to cancel existing appointments.

    *Validation criterion:

* **FR12.** After an appointment is successfully scheduled, the system should automatically send to the user a confirmation email.  

    *Validation criterion:

* **FR13.** The Eidos application could generate insights about appointment trends, peak hours, and customer preferences.

    *Validation criterion:

* **FR14.** The web application should provide users with the ability to view past service bookings.

    *Validation criterion:

* **FR15.** After completing a service, the Eidos application should provide customers with the ability to rate their experience using a predefined rating system, such as a star rating or numerical scale.

    *Validation criterion:

* **FR16.** The Eidos application could provide businesses with the ability to create and distribute digital coupons for promotional offers.  

    *Validation criterion:

* **FR17.** During the booking process, the Eidos application could provide customers with the ability to apply digital coupons.

    *Validation criterion:

* **FR18.** The web application could provide businesses with the ability to put additional information about their story, values, and team details. 

    *Validation criterion:

* **FR19.** The web application should provide businesses with the ability to link their profiles to social platforms like Instagram and Facebook. 

    *Validation criterion:

* **FR20.** If the appointment date is approaching, then the Eidos application should automatically send to the user an email as a form of reminder. 

    *Validation criterion:

* **FR21.** The Eidos application could provide businesses with the ability to showcase images of previous work.

    *Validation criterion:

## 3.3. Usability requirements
* **UR01.** The web app shall have a harmonious visual structure across the pages, using the same style, color palette, and design components to ensure a comfortable user experience.   

* **UR02.** The web app shall allow businesses to easily update their contact information, such as phone, social media links, and address, from the business profile section in less than one minute.   

* **UR03.** The web app shall ensure that all forms (e.g., registration, employee profile creation, and service listings) have clear labels and instructions, reducing user errors during input.   

* **UR04.** The web app should display confirmation messages or notifications when actions are successfully completed (booking confirmed, profile updated, appointment canceled), ensuring users that their actions have been processed.   

* **UR05.** The web app shall load in three seconds on any device with a stable internet connection for fast accessibility.   

* **UR6.** The web app should handle errors by displaying clear and informative error messages.   

## 3.4. Performance requirements
* **PR01.** The web app shall load the business profile page within 5 seconds after login, securing a fast Access to business details.

* **PR02.** The web app shall sabe changes to a business profile within 3 seconds under normal conditions. 

* **PR03.** The web app should process appointment bookings or cancellations within 5 seconds, ensuring smooth customer interactions.

* **PR04.** The web app should support up to 5 simultaneous users without performance issues, ensuring a smooth experience during regular usage.

## 3.5. Logical database requirements

### Data Types and Entities
The database must store and manage essential entities for system functionality:

* Client: Represents individuals scheduling appointments. Key attributes include Id, FirstName, LastName, DateOfBirth, Age, and Phone.

* Business: Represents service providers using the platform. The primary attribute is Name.

* Worker: Represents employees of a business. Attributes include Id, FirstName, LastName, DateOfBirth, Age, and Phone.

* Appointment: Represents bookings linking clients, workers, and services. Key attributes include NameOfClient, Date, Time, Location, Service, and NameOfWorker.

### Data Relationships
To ensure proper data organization and functional processes, the following relationships must be defined:

* Client-Appointment Relationship: A client can schedule multiple appointments, and each appointment belongs to a single client (1:N).

* Appointment-Worker Relationship: A worker can handle multiple appointments; each appointment is associated with one worker (1:N).

* Business-Worker Relationship:A business can employ multiple workers, and each worker is associated with only one business (1:N).

* Business-Appointment Relationship: A business manages multiple appointments, and each appointment belongs to a single business (1:N).

### Frequency of Use
Different types of data will be accessed with varying frequencies:

* Client Data: Frequently accessed and modified when clients schedule or cancel appointments.

* Appointment Data: Continuously accessed by both clients and businesses for scheduling, rescheduling, and tracking purposes.

* Business and Worker Data: Occasionally accessed for updates or changes by business administrators.

### Accessing Capabilities
To ensure secure and appropriate access to data, the following permissions will be defined:

* Clients: Authorized to create, view, and cancel appointments, as well as update personal information.

* Businesses: Authorized to manage workers, register new appointments, and view business analytics.

* Workers: Authorized to view assigned appointments and receive notifications.

* Administrators: Authorized to maintain database integrity and resolve system issues.

### Integrity Constraints
To maintain the accuracy and consistency of data, the following constraints will be enforced:

* Appointment.Date + Time + WorkerId: Unique combination constraint to prevent appointment conflicts.

* Client.Phone: Required and validated to avoid duplicate entries.

* Business.Name: Unique constraint to avoid duplicate records.

* Worker.DateOfBirth: Required and validated as a valid date format.

* Referential integrity between entities will be enforced through ForeignKey constraints.

### Data Retention Requirements
Data retention policies must comply with operational and security needs:

* Appointment History: Retained for a minimum period of three years.

* Worker Information: Retained indefinitely unless specifically deleted by the business.

* Client Data: Retained until account deletion by the client.

* Business Information: Stored until the business account is closed.

## 3.6. Design constraints

### 1. Platform Limitation:
The system shall be developed exclusively as a web application optimized for desktop PCs. This constraint limits the design to desktop browsers, and mobile or tablet compatibility will not be supported in this MVP.

### 2. Online Data Repository:
The system shall maintain all critical data such as business profiles, client information, appointment details, and worker records in a secure online repository. This repository must adhere to secure storage standards and comply with applicable data protection regulations.

### 3. MVP and Pilot Project Scope:
The system shall be built as a Minimum Viable Product (MVP) for a small-scale pilot. Consequently, only core functionalities (user authentication, appointment booking and cancellation, business profile creation, and basic service catalog management) will be implemented. Additional features (advanced analytics, mobile responsiveness, extensive third-party integrations) are explicitly excluded from the initial release.

### 4. Regulatory Compliance:
The system design shall comply with external regulatory requirements, such as Colombia’s Statutory Law 1581 of 2012 regarding data protection, as well as standards for secure data transmission. These requirements impose fixed constraints on the security, privacy, and data management aspects of the design.

### 5. Resource and Time Constraints:
Given the limitations inherent in a university project, the design is constrained by available resources, including time, budget, and technical capabilities. As a result, the solution will employ readily available, cost-effective technologies and avoid high-complexity features that require extensive development or computational resources.

# 4. Video

# 5. Project management
[GitHub Repository](https://github.com/Bosnape/Eidos)