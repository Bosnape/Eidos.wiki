# 1. Project requirements 

| **Requirement identifier** | **Requirement description** | **Developed (Yes / No)** | **Sprint** |
|:--------------------:|------------------|:------------------:|:------:|
| **FR01** | The web application shall provide business managers with the ability to securely log into their account using registered credentials (email and password). | Yes | 2 |
| **FR02** | The web application shall provide users with the ability to securely create an account. | Yes | 1 |
| **FR03** | The Eidos application shall provide the business manager(s) with the ability to manage their dedicated webpage, which will be provided upon successful registration. | Yes | 1 |
| **FR04** | The system should provide businesses with the ability to create staff profiles containing names, photo, job description and phone | Yes | 2 |
| **FR05** | Business can set an status of their employees availability in the event of medical incapacity or a medical condition. | Yes | 3 |
| **FR06** | The Eidos application shall provide users with a view to discover the available services of a business, displaying their reference image, name, pricing, and details about their content. | Yes | 2 |
| **FR07** | The Eidos application shall provide businesses with the ability to display contact information, including address, phone number, and email, with the option to add more fields. | Yes | 1 |
| **FR08** | The web application shall provide users with the ability to search for services, products, and businesses by keyword. | Yes | 1 |
| **FR09** | If the user is logged in, then the Eidos application shall provide the registered user with the ability to book service appointments. | Yes | 3 |
| **FR10** | The web application should feature a calendar interface displaying available date and time slots for users to schedule appointments. | No |  |
| **FR11** | If the user is logged in, then the Eidos application shall provide the user with the ability to cancel existing appointments. | Yes | 3 |
| **FR12** | After an appointment is successfully scheduled, the system should automatically send to the user a confirmation email. | No |  |
| **FR13** | The Eidos application could provide daily, monthly, and annual summaries of key business metrics, including the number of appointments, new clients, average customer rating, and total revenue. | Yes | 3 |
| **FR14** | The web application should provide users with the ability to view past service bookings. | Yes | 3 |
| **FR15** | After completing a service, the Eidos application should provide customers with the ability to rate their experience using a predefined rating system, such as a star rating or numerical scale. | No |  |
| **FR16** | The Eidos application could provide businesses with the ability to create and distribute digital coupons for promotional offers. | No |  |
| **FR17** | During the booking process, the Eidos application could provide customers with the ability to apply digital coupons. | No |  |
| **FR18** | The web application could display additional information about the business (story, values, team details, among others) on its public profile page. | Yes | 2 |
| **FR19** | The web application should provide businesses with the ability to link their profiles to social platforms like Instagram and Facebook. | Yes | 2 |
| **FR20** | If the appointment date is approaching, then the Eidos application should automatically send to the user an email as a form of reminder. | No |  |
| **FR21** | The Eidos application could provide businesses with the ability to add images of previous work. | Yes | 2 |
| **FR22** | The Eidos application shall provide businesses with an administrative view that enables them to manage their service catalog. | Yes | 2 |
| **FR23** | The Eidos application shall provide businesses with the ability to modify existing services, allowing them to update the reference image, name, pricing, and details about their content. | Yes | 2 |
| **FR24** | The Eidos application shall provide businesses with the ability to remove services from their catalog, ensuring that deleted services are no longer visible or accessible to users. | Yes | 2 |
| **FR25** | The Eidos application shall provide businesses with the ability to add services, allowing them to input a reference image, name, pricing, and details about their content. | Yes | 2 |
| **FR26** | The web application shall provide users with the ability to view and access a business’s social media links from its profile page, allowing redirection to external platforms. | Yes | 2 |
| **FR27** | if the business manager is logged in, then the web application shall provide the business manager with the ability to log out of their account securely. | Yes | 2 |
| **FR28** | If the business manager is logged in, then the Eidos application should provide the business manager with the ability to edit business profile information, including business name, email, phone number, address, logo, and description. | Yes | 2 |
| **FR29** | The Eidos application could provide businesses with the ability to list images of previous work. | Yes | 2 |
| **FR30** | The system could provide businesses with the ability to list their staff profiles. | Yes | 2 |
| **FR31** | The Eidos application could provide daily, monthly, and annual performance charts to help businesses visualize key operational metrics over time. Daily charts include: appointments by time slot and new versus repeat customers, focused on today’s data. Monthly charts include: revenue per day, appointments per day, top services, staff performance by revenue, new versus repeat customers, average daily satisfaction, and daily no-show rates. Annual charts include: monthly revenue trends, most booked services, staff leaderboard by revenue, new versus repeat customers, monthly no-show rates, and average monthly ratings. | Yes | 3 |
| **FR32** | The Eidos application could provide AI-powered monthly insights by generating a performance overview and highlighting key trends. This includes a comparative analysis of the current month's business performance against the previous month, identifying growth patterns, declines, and notable changes in key metrics. | Yes | 3 |
| **FR33** | The Eidos application could provide AI-powered annual insights by generating a detailed month-by-month analysis and a year-to-date summary. This includes trend highlights in appointments, revenue, client activity, and customer satisfaction. It identifies top and low-performing months and offers actionable recommendations to guide business growth. | Yes | 3 |
| **FR34** | The Eidos application should provide new users with the ability to register as customers by entering required information such as name, email, password, and ID. Upon successful registration, the user should be able to log in and access features intended for customers. | Yes | 3 |
| **FR35** | The Eidos application should provide registered customers with the ability to securely log in using their email and password. After authentication, the application should redirect the user to their customer dashboard, allowing access to personalized features. | Yes | 3 |
| **FR36** | The web application shall provide businesses with the ability to view the weekly availability calendar of their employees in a visual, user-friendly format. | Yes | 3 |
| **FR37** | The web application shall allow businesses to access a view displaying all scheduled appointments related to their business, organized chronologically and with key appointment details. | Yes | 3 |
| **FR38** | The web application shall enable businesses to delete specific appointments directly from their dashboard, removing them from both the business and customer schedules. | Yes | 3 |
| **FR39** | The web application shall allow businesses to create availability schedules for their employees by specifying working days, time slots, and any recurring patterns. | Yes | 3 |
| **FR40** | The web application shall allow businesses to modify an existing employee’s availability schedule, including adjustments to time slots or days of the week. | Yes | 3 |
| **FR41** | The web application shall allow businesses to delete an existing availability schedule associated with an employee, removing their availability from the calendar. | Yes | 3 |
| **FR42** | The web application shall allow businesses to register a new appointment between a customer and an employee by specifying the service, date, start time, and duration. | Yes | 3 |
| **FR43** | The web application shall allow businesses to edit an existing staff appointment by modifying attributes such as the date, start time, duration, or assigned employee. | Yes | 3 |
| **FR44** | The web application shall provide businesses with the ability to view a complete list of all employee schedules registered in the system, including their availability details. | Yes | 3 |

# 2. System design

## 2.1. Deployment View
![image](https://github.com/user-attachments/assets/99fbf11b-ca35-4a87-840a-6bed4b5a1631)

#### Deployment Diagram Update
No modifications were made to the deployment diagram during this sprint, as the team focused exclusively on refining non-functional requirements. The architecture remains consistent with the prior iteration, ensuring stability while enhancing underlying system performance.

### Recap of Previous Sprint's Changes

### 1. OpenAI Integration
**Cloud Service**: OpenAI  
**Components**:
- **Model**: GPT-3.5
- **Protocol**: HTTP REST API
- **Connection**: Direct link from GCP Server to OpenAI Cloud

**Functionality Enabled**:
-  AI-powered suggestion generation
-  Advanced business metrics analysis

**Changes Made**:
- Added new connection path in diagram
---

### 2. Database Structure Expansion
**Database Technology**: SQLite  
**Purpose**:
- Store data for new features
- Support enhanced system capabilities

**Changes Made**:
- Added relationships to new tables
---

### 3. Customer Application Module
**Component Name**: Customer App  
**Key Features**:
- Customer-facing interface
- Appointment scheduling system

**Technical Details**:
- Built with Django 4.2
- Uses Python 3.10
- Connected to main database


## 2.2. Implementation View
![Diagrama de componentes Eidos F](https://github.com/user-attachments/assets/ceb22d23-49c8-44e2-9361-b91fd90127b5)

Note: In general, there are no new or removed functions compared to the diagram from deliverable #3. This is because, in this sprint (Sprint #4), we focused on usability requirements. 

As there were not many changes, see [deliverable #3](https://github.com/Bosnape/Eidos/wiki/Deliverable-3%3A-MVP) for more information.

### Key changes
- The login and logout functions are now named loginView and logoutView, respectively. For reference, these functions were called loginBusiness and logoutBusiness in deliverable #3.
- The loginView and logoutView functions have been moved to the eidos component.
- Arrows indicating dependency on the login function (loginView) have been removed from the diagram.

For clarity, here is a list of functions that require user authentication (i.e., depend on loginView):  
bookAppointment, cancelAppointment, listUserAppointments, deleteSchedule, manageAvailability, getAnnualSummary, createSchedule, listSchedules, editSchedule, generateAllCharts, displayStaffCalendar, manageAppointments, deleteStaffAppointment, getMonthlySummary, getStatisticsSummary, manageStaffAppointments, editStaffAppointment, createStaffAppointment, deleteService, editService, addService, listPortfolio, addPortfolio, logoutView, listEmployees, addEmployee, manageProfile, updateSocialMedia, provideDashboardSection, and dashboardServicesView.

## 2.3. Data Model
![image](https://github.com/user-attachments/assets/840b3692-1d2d-4e79-8d35-117d9feada0f)

*-* The data model has not undergone any changes during the current sprint. All models representing the database tables have remained the same as in the previous sprint, since the current sprint has primarily focused on non-functional requirements, usability, and related aspects. Therefore, the model has been preserved as it is, and the relationships between the tables remain unchanged.

# 3. Usability analysis

| **Comment / Observation** | **Possible improvement action** | **Improvement implementation (Yes / No)** |
|--------------|-------------|:-------------:|
| The calendar for staff is hard to navigate and doesn't look visually organized. | (UR01) The Eidos app should display a well-organized and visually clear Staff Calendar view. | Yes |
| It is confusing to add or remove shifts when creating a weekly schedule for staff. | (UR02) The Eidos app should provide an intuitive interface for managing Weekly Shifts in staff scheduling. | No |
| The "Manage Availability" view freezes or does not allow exiting the input box. | (UR03) The Eidos app should provide a fully functional "Manage Availability" view without UI restrictions. | Yes |
| When viewing staff appointments, it is not clear who the appointment is with or what service was selected. | (UR04) The Eidos app should display full details in the Staff Appointment Management view, including status. | Yes |
| Appointments are not syncing with employee schedules and it is hard to know what hours are still free. | (UR05) The Eidos app should reflect appointments in staff schedules and clearly show available hours. | Yes |
| Availability blocks are showing in weird intervals like 1:30 PM or 2:45 PM instead of on-the-hour. | (UR06) The Eidos app should present staff availability in fixed one-hour intervals. | No |
| Booking a service feels messy; there is no clear order and it is not obvious what to do next. | (UR07) The Eidos app should offer a step-by-step, user-friendly appointment booking process. | Yes |
| The appointment history works, but it looks plain and lacks important info like the business name. | (UR08) The Eidos app should enhance the design and content of the appointment history view. | Yes |
| I was able to book an appointment at a time when the barber is not actually available. | (UR09) The Eidos app should verify appointment slots against employee availability before booking. | Yes |
| When I book an appointment, it does not show up on the barber's schedule, which causes confusion. | (UR10) The Eidos app should synchronize client-side bookings with staff-side schedules consistently. | Yes |
| The homepage is bland and does not really show what the app offers. | (UR11) The Eidos app should display a visually engaging and informative homepage that highlights key features and value for businesses and clients. | Yes |
| The navigation bar feels clunky and makes it hard to move around the app. | (UR12) The Eidos app should offer a clean and intuitive navigation bar. | Yes |
| The login and signup process is confusing, especially for first-time users. | (UR13) The Eidos app should present a streamlined login/signup flow for both customers and businesses. | Yes |
| The page for searching businesses is too basic and hard to use when there are many options. | (UR14) The Eidos app should offer an improved "Search Businesses" view with effective filters. | Yes |
| As a new business, I do not know how the web app works or how to start using it. | (UR15) The Eidos app should provide a demo video or guide for new businesses on how to use the web app. | No |

# 4. Repository
[GitHub Repository](https://github.com/Bosnape/Eidos)

# 5. Video
 

https://youtu.be/lmSfG_shAUk?si=7tXiq4Wz8fHUf-VU 

# 6. Project management
* [Project Backlog](https://github.com/users/Bosnape/projects/3/views/2)
* [Weekly Meetings](https://github.com/Bosnape/Eidos/wiki/Weekly-Meetings)
* [Retrospectives](https://github.com/Bosnape/Eidos/wiki/Retrospectives)

