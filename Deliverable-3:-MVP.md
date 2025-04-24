# 1. Architecture & Data 

## 1.1. Deployment Diagram


## 1.2. Component Diagram 
![Diagrama de componentes Eidos (1)](https://github.com/user-attachments/assets/678bc0f0-c1d8-4ae0-a5e5-2855fae5d5ae)

### General Overview

### Functional requirements:
| **FR** | **Function** | **FR** | **Function** | **FR** | **Function** |
|:------:|:------------:|:------:|:------------:|:------:|:------------:|
| **FR01** | loginBusiness | **FR02** | registerBusinessInfo and registerBusinessUser | **FR03** | registerBusinessInfo and registerBusinessUser |
| **FR04** | addEmployee | **FR05** | | **FR06** | displayProfile |
| **FR07** | displayProfile | **FR08** | searchBusiness | **FR09** | bookAppointment |
| **FR10** | | **FR11** | cancelAppointment | **FR12** | |
| **FR13** | getStatisticsSummary | **FR14** | listUserAppointments | **FR15** | | 
| **FR16** | | **FR17** | | **FR18** | displayProfile |
| **FR19** | updateSocialMedia | **FR20** | | **FR21** | addPortfolio |
| **FR22** | dashboardServicesView | **FR23** | editService | **FR24** | deleteService |
| **FR25** | addService | **FR26** | displayProfile | **FR27** | logoutBusiness |
| **FR28** | manageProfile | **FR29** | listPortfolio | **FR30** | listEmployees |
| **FR31** | generateAllCharts | **FR32** | getMonthlySummary | **FR33** | getAnnualSummary | 
| **FR34** | registerCustomer | **FR35** | loginBusiness | **FR36** | | 

## 1.3. Data Model
![image](https://github.com/user-attachments/assets/840b3692-1d2d-4e79-8d35-117d9feada0f)

### 1. Entidades existentes con modificaciones
**Account:**
- Se renombró el atributo register_date a date_joined, para reflejar con mayor claridad la fecha de creación de la cuenta.
- Se conservan email, is_active e is_staff sin cambios adicionales de estructura.

**Employee:**
- El FK original business pasa a denominarse business_id, apuntando ahora a la entidad BusinessAccount.
- job_description cambia su tipo de Varchar a text, permitiendo descripciones de extensión variable.
- Se mantiene la foto (photo), nombre (name) y teléfono (phone) sin más alteraciones funcionales.

**Service:**
- El FK business se renombra a business_id, referenciando BusinessAccount.
- price deja de ser Double para convertirse en decimal, facilitando precisión monetaria.
- creation_date pasa a created_at para homogeneizar con otras marcas temporales.
- PortfolioItem (antes Portfolio_Item)
- El FK business ahora es business_id, enlazando con BusinessAccount.

### 2. Entidades renombradas y atributos consolidados
- BusinessAccount (antes business_account)
- Se homogeneiza el nombre de la entidad a BusinessAccount.
- El antiguo FK id_account se reemplaza por user_id, apuntando a Account.
- business_email pasa a email; se mantiene address, phone y el conjunto de URLs de redes sociales, rebautizadas como instagram, facebook, twitter y tiktok.
- Se añade el campo description (tipo text) para una presentación más rica del negocio.

### 3. Nuevas entidades incorporadas
**Customer:**
- Gestiona al usuario final que agenda servicios.
- Contiene first_name, last_name and identification, con FK user_id → Account.

**Appointment:**
- Representa la reserva de un servicio.
- Atributos clave: date, time, price, payment_method, duration_minutes, customer_satisfaction, repeat_customer, no_show y status.
- FKs: customer_id (→ Customer), business_id (→ BusinessAccount), service_id (→ Service) y barber_id (→ Employee).
- Schedule, Shift y Availability
- Schedule: ventana temporal asignable a un empleado, con start_date, end_date, is_active, created_at y updated_at. FK business_id, employee_id.
- Shift: desglosa días y franjas horarias (campo day_of_week, start_time, end_time) vinculadas mediante FK schedule_id.
- Availability: registra excepciones de disponibilidad (date, is_available, reason) por empleado (FK employee_id).

### 4. Actualización de relaciones
- Se uniformiza la convención de claves foráneas: siempre en formato <entidad>_id.
- Account mantiene relación 1–N con Customer y BusinessAccount.
- BusinessAccount ahora centraliza la gestión de sus servicios, empleados, citas, portafolios y horarios (Service, Employee, Appointment, PortfolioItem, Schedule).
- Se añaden nuevas direcciones de relación:
  * Customer 1–N ↔ Appointment (reserva)
  * Employee 1–N ↔ Schedule / Availability / Appointment
  * Schedule 1–N ↔ Shift

### 5. Tipos de datos y convenciones generales
- Se adopta decimal para montos monetarios, mejorando precisión frente a double.
- Se unifican marcas temporales bajo el sufijo _at (created_at, updated_at, date_joined).

# 2. Corporate Image

### Logo
![Eidos logo 1](https://github.com/user-attachments/assets/8a4b0cda-d711-438f-b7c8-56acb35cf533)

### Slogan
![Eidos Slogan](https://github.com/user-attachments/assets/aef68460-5956-4174-a9c8-2e7613108e8f)

### Main Interfaces
![Screenshot 2025-04-22 233928](https://github.com/user-attachments/assets/ea18dbc5-b9b9-45ff-a896-e39bbfb7d63a)

![Screenshot 2025-04-22 234513](https://github.com/user-attachments/assets/cb05ed3e-d755-4503-afd2-06acb25573fa)

![Screenshot 2025-04-22 234041](https://github.com/user-attachments/assets/79c74a51-422c-4a69-af2e-6ff8e7218856)

# 3. Repository 
[GitHub Repository](https://github.com/Bosnape/Eidos)

# 4. Video


# 5. Project management 
* [Project Wiki](https://github.com/Bosnape/Eidos/wiki)  

* [Project Backlog](https://github.com/users/Bosnape/projects/3/views/2)

