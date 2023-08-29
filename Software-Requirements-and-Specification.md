# Functional Requirements
##  Registration
  As a student I can registration for the hall.
###  Confirmation 
- When a student registers for a hall he/she will put all her information.
- After registration all information will be store in the database.
- When registration will done she/he will confirm the registration with email and also provide a student card.
## Hall Allotment
  As a student, I want to be automatically allotted to a suitable hall within the university based on my preferences and availability.
###  Confirmation 
- The system will feature a web-based interface for students to indicate their hall preferences, if desired.
- The hall allotment algorithm will be implemented using a combination of student preferences and availability data.
- Students will receive email notifications about their allotted hall and room assignment.
- Hall administrators will have access to a dashboard displaying allotment statistics and progress.
- Real-time validation will be employed to ensure that rooms are not overbooked during the allotment process.
- Students who don’t provide preferences will be assigned based on availability and efficient space utilization.
- Late joiners will be accommodated through a secondary allotment process, ensuring fairness and optimal room utilization.
- Regular reports will be generated for administrators to assess the success and efficiency of the allotment process.
## Room Allocation
 As a student,
 1. I can apply for a room(2 or 4).
 2. I can also discharge my room.
 3. I can also change my room.
###  Confirmation 
- System will update data into the database When a student will discharge a room system will update the room status from booked to available. Besides 
  when he/she request for discharge system will check if he/she pay his/her all bill or not.
- When a student change his/her room system will update this data and change the condition of these room.
- When a student discharge a room he/she will be notify by email/message.
## Complain Handling
  As a student, I want to submit complaints about any issues or concerns in the hall for quick resolution.
###  Confirmation 
- Develop a user interface for students to submit complaints, including a description of the issue and category selection.
- Store complaint details, such as timestamp, category, and student information, in a dedicated complaints database.
- Implement a notification system that alerts hall staff about newly submitted complaints.
- Provide hall staff with a dashboard or interface to view, manage, and prioritize complaints.
- Enable staff members to update the status of complaints, communicate with students, and track the resolution progress.
- Ensure that students receive notifications about the progress and resolution of their complaints through the system.
- Maintain a historical log of complaints and their resolutions for future reference and analysis.
## Canteen Services 
  As an admin I will fix the daily menu of the canteen ,I can maintain the food list ,food and all other services.
###  Confirmation 
- Admin will set the daily menu list and amount in the menu list.
- Admin provide the money and update the daily cost amount in the database.
- Besides admin will notify all student for special food services.
## Guest Accommodation
  As a student, I want to request a guest room for accommodating my guest during their visit to the university.
###  Confirmation 
- Allow students to access the website and check the availability of guest rooms for specific dates.
- Display a calendar indicating room availability on different dates.
- Enable students to select their preferred room from the available options.
- During the reservation process, display the reservation start and end dates, total number of days of stay, and the chosen room details.
- Provide a confirmation message after successful reservation.
- Display confirmation messages for various steps in the booking process, such as room selection , successful reservation, and cancellation.
## Staff Services
  As a staff member, I want to offer services to students, such as academic assistance or maintenance support.
###  Confirmation 
- Staff can provide various type of services . Here are some common staff services typically associated with a hall:
Office staff:
- All official work in the hall done by the office staff. They also supervise other employee in the hall. Canteen staff:
- A canteen team manages food and beverage service. This includes menu planning, preparation, serving, and ensuring a high-quality dining experience.
Safety and security:
- Security staff ensure the safety of attendees, prevent unauthorized access, and manage emergency situations. They might also handle crowd control for 
  larger events.
Cleaning staff:
- Cleaning staff maintain the cleanliness of the hall, including restrooms, seating areas, and common spaces. They go to student’s room and clean the 
  room timely.
Electrichian: 
- Any electricity problem in the hall, they can solve it. 
Health and Safety staff:
- Especially relevant in the context of public health concerns, these staff members ensure that health and safety guidelines are followed, including 
  sanitation and social distancing measures.
- The system should notify me of service requests from students and provide their contact details.
## Bill Management:
  As a student, I want to view and pay my hall bills through the system.
###  Confirmation 
- On this page, the student can see how many months his bill is due and he can pay his due bill. If he/she want to pay his due bill, he/she can select 
  any option (bkash or nagod) , Then he/she can pay their bill.
Successful Payment:
- Once a user completes the payment process, the payment gateway or backend system processes the payment and returns a successful payment response. - -- After the successful payment response is received, the website displays a dedicated confirmation page. The confirmation page begins with a prominent
  confirmation message. This message explicitly states that the payment was successful and that the user’s transaction has been completed. After that, 
  as many as month bill are paid, it is deducted from the student due list.
Unsuccessful Payment:
- If the payment is not successful then he will not be able to go to confirmation page, website shows an message. This message explicitly states that 
  the payment was not successful try again.
## Guest Room Reservation:
  As a student, I want to reserve a guest room for my guest’s stay during specific dates.
###  Confirmation 
Reservation Timing Constraints:
- Students are allowed to reserve guest rooms up to 3 days before the intended guest’s stay.
- To cancel a reservation, students must do so at least 12 hours prior to the guest’s stay. Guests can stay in the guest room for a maximum of 3 days.
Student Profile:
- Each student’s profile will maintain a record of their previous guest room reservations, including dates and durations.
- The profile will also track the student’s reservation frequency and notify them when they are eligible to make another reservation.
Reservation Details:
- Display reservation details for each booking, including:
- Guest name and contact information.
- Reserved room information (name or number, description, images, capacity).
- Reservation start and end dates.
- Total number of days of stay.
- Reservation status (confirmed, pending, canceled).
- Reservation creation and cancellation timestamps.
Confirmation Messages:
Reservation creation: 
- After successfully reserving a guest room.
Reservation cancellation: 
- After successfully canceling a reservation.
Eligibility notification: 
- When a student becomes eligible to make a new reservation.
## Notice Board Feature:
  As a hall administrator, I want to post notices and announcements on a digital notice board so that students can stay informed about important 
  updates and events.
###  Confirmation 
- Administrators will have a dedicated "Notice Board" section in their dashboard.
- Notice creation will involve entering notice details and uploading attachments, if necessary.
- Notices will be displayed in a scrollable feed on the student dashboard.
- Unread notices will be visually distinguished from read notices.
- Students will receive in-app notifications about new notices upon logging in.
- Filtering options will include categories and possibly date ranges.
- Students can mark notices as read/unread by interacting with them.
- Archived notices will be accessible through a separate section for historical reference. 
- Notice board access will be restricted to administrators with appropriate privileges.
- Notices will be formatted for readability with consistent styling.
- The administrative panel will display engagement metrics like views and clicks for each notice. Scheduled posting and expiration of notices will be 
  available to administrators.
- Regular updates and improvements to the notice board will be rolled out to enhance user experience.
# Non Functional Requirement
## Performance:
1. Response Time: The system should respond to user actions promptly, with a maximum response time of 2 seconds for most interactions.
2. Scalability: The system should be able to handle a growing number of students, staff, and data without significant performance degradation.
3. Concurrent Users: The system should support at least 500 concurrent users accessing various functionalities simultaneously.
4. Load Handling: The system should be able to handle peak loads, such as during admission periods or exam results announcements, without crashing or 
   slowing down significantly.
## Safety:
1. Data Privacy: The system should ensure the privacy and confidentiality of user data, including personal information, academic records, and financial 
   details.
2. Redundancy: The system should incorporate data backups and redundancy measures to prevent data loss in case of hardware failures or disasters.
3. Fault Tolerance: The system should be designed to recover gracefully from errors or failures, minimizing the impact on users and data integrity.
## Security:
1. User Authentication: The system should use strong authentication mechanisms, such as password hashing and multi-factor authentication, to secure 
   user accounts.
2. Role-Based Access Control: Access to various functionalities should be controlled based on user roles, ensuring that users can only access 
   appropriate features.
3. Data Encryption: Sensitive data, such as passwords and financial information, should be encrypted both during transmission and storage.
4. Session Management: The system should implement secure session management to prevent unauthorized access to user sessions.
## Quality:
1. Usability: The system should have an intuitive and user-friendly interface, with clear navigation and well-organized information.
2. Error Handling: The system should provide meaningful error messages to users, guiding them on how to correct errors and recover from exceptional 
   situations.
3. Testability: The system should be designed with testability in mind, allowing for efficient testing of different functionalities and scenarios.
4. Maintenance: The system code should be well-documented and follow best practices, making it easier for developers to maintain and enhance the system 
   over time.