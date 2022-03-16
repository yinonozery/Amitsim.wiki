# UML Diagram
![image](https://user-images.githubusercontent.com/74764366/158068184-244508bf-c725-42e1-ae7a-48a9554bf1a5.png)

# Use Cases Templates

**Name** – Watch & Sign up for an event / call.

**Brief Description** – Volunteer can watch relevant events/calls and assign himself to one of them.

**Actors** – Volunteer and Admin.

**Preconditions** – User must be registered, be approved by admin and login to the system.

**Basic Flow** –
1. The user chooses this option.
2. The system display all relevant events/calls by his address and role.
3. The user can assign himself to event/call.
4. The system displays an approval or error message.

**Exception Flows** –
1. Two users are trying to register for the same role at the same time.
2. While the user trying to assign himself to a certain role, the admin changes event/call details and roles.

**Post Conditions** – The system displays an approval or error message.

***
**Name** – Show all volunteers / families.

**Brief Description** – Admin can watch all volunteer's/familie's information.

**Actors** – Admin.

**Preconditions** – Admin user must be registered, login to the system and have admin permissions.

**Basic Flow** –
1. The admin chooses this option.
2. The system displays an option to choose what to see, volunteers' or families' information.
3. The admin chooses an option and then he can modify their information.
4. The admin can export the relevant information into an excel file.

**Exception Flows** –
1. While the admin trying to assign himself to a certain role, the admin changes event/call details and roles.
2. Admin trying to change to invalid details.

**Post Conditions** – The system displays an approval or error message.

***

**Name** - Watch all existing events / calls.

**Brief Description** - The admin should have an option to supervise and update all the active events on the system in real-time.

**Actors** - Admin.

**Preconditions** - The admin should log in as an Admin and has Admin permissions.

**Basic Flow** -
1. The admin chooses this option.
2. The system shows a dashboard of all open events and their statuses, details, and volunteers.
3. The admin can choose to export the information,
4. The admin can choose to change or update an event's details.
5. The system saves the changes to the system database.
 
**Exception Flows** - The admin tries to watch the active event, there is no event to show, the system shows a message that there is no event.

**Post Conditions** - The admin gets a mapping page of all the active events and can supervise all the volunteers and the events statuses.