# 1. Project requirements 

| **Requirement identifier** | **Requirement description** | **Developed (Yes / No)** | **Sprint** |
|:--------------------:|------------------|:------------------:|:------:|
| **FR01** | The web application shall provide business managers with the ability to securely log into their account using registered credentials (email and password). |  |  |
| **FR02** | The web application shall provide users with the ability to securely create an account. |  |  |
| **FR03** | The Eidos application shall provide the business manager(s) with the ability to manage their dedicated webpage, which will be provided upon successful registration. |  |  |
| **FR03** |  |  |  |
| **FR03** |  |  |  |
| **FR03** |  |  |  |
| **FR03** |  |  |  |
| **FR03** |  |  |  |
| **FR03** |  |  |  |
| **FR03** |  |  |  |
| **FR03** |  |  |  |
| **FR03** |  |  |  |
| **FR03** |  |  |  |
| **FR03** |  |  |  |
| **FR03** |  |  |  |
| **FR03** |  |  |  |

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


# 6. Project management
* [Project Backlog](https://github.com/users/Bosnape/projects/3/views/2)
* [Weekly Meetings](https://github.com/Bosnape/Eidos/wiki/Weekly-Meetings)
* [Retrospectives](https://github.com/Bosnape/Eidos/wiki/Retrospectives)

