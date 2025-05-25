# General User

## Book an Appointment  
As a ***user,***  
I want to book an appointment for a service,  
so that I can schedule a time to use the service.  

**Acceptance Criteria:**  
- User can select a service and appointment date/time.  
- Appointment is saved linked to the user and service.

## View My Appointments  
As a ***user,***  
I want to view all my scheduled appointments,  
so that I can keep track of my upcoming and past bookings.  

**Acceptance Criteria:**  
- User can see all appointments with details (date, service, status).  
- Status shows if appointment is completed or cancelled.

## Cancel My Appointment  
As a ***user,***  
I want to cancel any of my scheduled appointments,  
so that I can change my plans if needed.  

**Acceptance Criteria:**  
- User can cancel appointments that are not completed.  
- Appointment status updates to cancelled.

# Helper

## View Upcoming Appointments  
As a ***helper,***  
I want to see only upcoming appointments,  
so that I know which services I need to assist with.  

**Acceptance Criteria:**  
- Helper can view appointments with future dates and status not completed.  
- Past or cancelled appointments are hidden.

## Mark Appointment Completed  
As a ***helper,***  
I want to mark an appointment as completed,  
so that the system knows the service is fulfilled.  

**Acceptance Criteria:**  
- Helper can update the appointment status to completed.  
- Completed appointments are excluded from upcoming list.

# Owner

## View All Appointments  
As an ***owner,***  
I want to view all appointments,  
so that I can monitor all bookings.  

**Acceptance Criteria:**  
- Owner can see all appointments including past, upcoming, and cancelled.  
- Owner can filter appointments by date range.

## Add New Services  
As an ***owner,***  
I want to add new services,  
so that I can offer new options to users.  

**Acceptance Criteria:**  
- Owner can create a service with name, description, price, details, and images.  
- New service appears in the service list immediately.

## Edit Services  
As an ***owner,***  
I want to edit existing services,  
so that I can update details like price, images, and descriptions.  

**Acceptance Criteria:**  
- Owner can update any part of a service record.  
- Changes are saved and visible immediately.

## Remove Services  
As an ***owner,***  
I want to remove services,  
so that obsolete or unavailable services no longer show.  

**Acceptance Criteria:**  
- Owner can delete services.  
- Related upcoming appointments should be handled properly (blocked or notified).

## Cancel Any Appointment  
As an ***owner,***  
I want to cancel any appointment,  
so that I can manage bookings proactively.  

**Acceptance Criteria:**  
- Owner can cancel any appointment regardless of who booked it.  
- Appointment status updates to cancelled.

## View Revenue Analytics  
As an ***owner,***  
I want to view revenue analytics for any date range,  
so that I can track business performance.  

**Acceptance Criteria:**  
- Owner can filter analytics by date range.  
- Owner sees total revenue, total appointments, and paid appointments per service.  
- Data is shown clearly (tables or charts).

## View All Users and Roles  
As an ***owner,***  
I want to view all users and their roles,  
so that I can manage access permissions.  

**Acceptance Criteria:**  
- Owner can see a list of users with roles and basic info.

## Change User Roles  
As an ***owner,***  
I want to change a user's role between general user and helper,  
so that I can control who can assist with appointments.  

**Acceptance Criteria:**  
- Owner can update user roles.  
- Role changes take effect immediately.
