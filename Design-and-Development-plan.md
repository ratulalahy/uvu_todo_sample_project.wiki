## Intro
The **UVU To Do** application is a graphical user interface (GUI) based task management tool designed to organize personal and professional tasks efficiently. It allows users to create to-do lists visually, set reminders, and track deadlines, and it integrates with Microsoft services like _Outlook Calendar_ and _OneNote_ for comprehensive management. This document details the application's functionality with user stories and use cases tailored for a GUI environment.

## Objective
The objective is to offer a visually intuitive and user-friendly platform for task management, enhancing productivity by simplifying the management of tasks, deadlines, and personal goals through a graphical interface.

## User Stories

1. _**As a UVU student**_, I want to organize my tasks by class so that I can focus on specific course requirements without getting overwhelmed.
Assignment Tracking

2. _**As a UVU student**_, I need to set reminders for my assignment due dates so that I can manage my study schedule effectively and meet all my deadlines.

3. _**As a UVU student**_, I want to share task lists with classmates for group assignments so that we can collaborate efficiently and ensure all parts of the project are completed on time.

4. _**As a UVU instructor**_, I want to create a list of assignments and share it with my students so that they are clear about the expectations and deadlines for the course.

5. _**As a member of the UVU community**_, I want to manage both my academic and personal tasks in one place so that I can maintain a healthy work-life balance.


## Use Cases
To adjust the use cases for the UVU TODO GUI-based application, emphasizing a graphical user interface and enhancing the user experience for Utah Valley University students and staff, let's refine and expand upon the original use cases to cover more specific functionalities and scenarios pertinent to the university setting.

#### 1. Create a Task with Course Tagging
- **Actor**: User (Student/Instructor)
- **Preconditions**: User is logged in and has courses listed.
- **Main Flow**: User clicks the "New Task" button, fills out the form with task details including selecting a course tag from a dropdown menu of their current courses, and submits the form.
- **Postconditions**: Task is added to the app, tagged with the selected course for easy filtering.

#### 2. Edit an Existing Task
- **Actor**: User
- **Main Flow**: User selects a task, clicks "Edit", modifies details in a form, including changing the course tag if needed, and saves changes.
- **Postconditions**: Task is updated with new details.

#### 3. Delete a Task with Confirmation
- **Actor**: User
- **Main Flow**: User selects a task, clicks "Delete", and receives a confirmation prompt to avoid accidental deletions. Upon confirming, the task is deleted.
- **Postconditions**: Task is removed, ensuring user confirmation was received.

#### 4. Set a Task Reminder with Notifications
- **Actor**: User
- **Main Flow**: User selects a task, clicks "Set Reminder", chooses a time through a graphical calendar and time picker, and activates the reminder.
- **Postconditions**: System schedules a notification reminder for the task.

#### 5. Organize Tasks into Custom and Course-Specific Lists
- **Actor**: User
- **Preconditions**: Tasks and courses exist.
- **Main Flow**: User creates a new list, either custom or linked to a specific course. Tasks can be added directly to course-specific lists or custom lists for broader categories.
- **Postconditions**: Tasks are organized into the selected list, aiding in segregation by course or category.

#### 6. Prioritize Tasks with Visual Indicators
- **Actor**: User
- **Main Flow**: User selects a task and sets a priority level (e.g., high, medium, low) through a dropdown or visual icons. The task visually reflects this priority in the list.
- **Postconditions**: Task is displayed with an appropriate priority indicator.

#### 7. Collaboratively Edit Shared Task Lists
- **Actor**: User
- **Preconditions**: Task list exists and is sharable.
- **Main Flow**: User shares a task list with other UVU users via email or app invite. Shared users can view and edit tasks within the list.
- **Postconditions**: Collaborative editing of task lists is enabled for group projects or study groups.

#### 8. Integrate with UVU Academic Calendar
- **Actor**: User
- **Preconditions**: User opts in for integration.
- **Main Flow**: User enables syncing with the UVU academic calendar. Important academic dates (e.g., exam schedules, registration deadlines) are automatically added as tasks.
- **Postconditions**: Users receive reminders for academic dates, integrating university schedules directly into their task management.

#### 9. Task Search with Advanced Filters
- **Actor**: User
- **Main Flow**: User enters keywords in the search bar and applies filters (e.g., by course, due date, priority) to refine search results.
- **Postconditions**: User can quickly find specific tasks or sets of tasks matching their criteria.

#### 10. Review and Reflect on Completed Tasks
- **Actor**: User
- **Preconditions**: Completed tasks exist.
- **Main Flow**: User accesses a "Completed" section to review tasks they've completed over a selected time frame, providing a sense of accomplishment and a record for reflection.
- **Postconditions**: User can review and reflect on their completed tasks, aiding in personal productivity assessment.


#### Design Considerations for GUI
- **Usability**: The GUI should be clean, intuitive, and consistent, with a layout that minimizes user effort to perform common tasks.
- **Accessibility**: Include features like keyboard shortcuts, screen reader compatibility, and configurable text sizes to accommodate all users.
- **Responsive Design**: Ensure the GUI adapts gracefully to different screen sizes and resolutions, especially important for users accessing the application across various devices.

#### Adjustments for Constraints and Assumptions
- The development timeline and budget may need to accommodate the additional complexity of designing and implementing a GUI, including the iterative process of user interface design, prototyping, and user testing.



## Design and Development Plan (Details)

#### Step 1: Define the Scope and Objectives 👁️‍🗨️

**Objective:**  
Our main goal is to build a graphical user interface (GUI) application that makes managing tasks easy and efficient. This app will let users handle their daily to-dos with essential features, all through a user-friendly GUI. We aim to prove that managing tasks can be simple and visually appealing with this prototype.

**Scope:**  
This prototype will:
- Use a GUI, making it user-friendly and accessible on different operating systems, without relying solely on text-based commands.
- Include key features for managing tasks, like adding, viewing, completing tasks, and keeping tasks saved between uses.

#### Step 2: Identify Key Functionalities 📥

1. **Add Task**:  
   Allows users to enter a new task with details such as title, an optional description, and a due date through a form in the GUI.

2. **View Tasks**:  
   Users can see a list of their tasks, showing titles, descriptions, due dates, and which tasks are finished or pending.

3. **Complete Task**:  
   Lets users mark a task as done. This changes the task's status to show it's completed.

4. **Save and Load Tasks**:  
   Ensures users' tasks are saved and can be loaded the next time they open the app, so no task is lost when the app is closed and reopened.

#### Step 3: Design the User Interface ✏️

The app will have a graphical interface that is straightforward and easy to use. Here's what it will include:

- **Main Window**: This is where users will spend most of their time. It will show a list of tasks and buttons for adding a new task, editing, or deleting tasks.

- **Adding Tasks**: When users want to add a task, they'll click an "Add Task" button. This will open a new window where they can type in their task's details and save it.

- **Editing Tasks**: By selecting a task and clicking an "Edit" button, users can change the task's details in a new window that pops up.

- **Completing Tasks**: Next to each task will be a checkbox. When users finish a task, they can check this box, and the task will move to a "Completed" section.

- **Menu Options**: The app will have a simple menu for extra options like "Save Tasks", "Load Tasks", and "Exit".

- **Error Messages**: If something goes wrong, like missing a task title, the app will show a friendly message explaining what needs to be fixed.

#### Step 4: Plan for Data Management 💾

**Task Representation:**  
For our GUI application, we'll keep track of tasks with clear details:
- **Title**: Every task has a name.
- **Description** (optional): More info about what needs to be done.
- **Due Date** (optional): When the task should be finished, in a simple date format like YYYY-MM-DD.
- **Completion Status**: Shows if a task is done or not, using simple terms like `pending` or `completed`.

This setup makes sure we know everything important about each task, making them easy to manage and show in the app.

**Storage:**  
To save tasks, we'll use formats like JSON or CSV because they're simple and work well with most programming languages:
- **JSON** is great for details and can handle more complex info if we add features later.
- **CSV** is super straightforward, perfect for a list of tasks and can even be opened in spreadsheet programs.

We'll make a part of the app specifically for saving and loading these tasks, so nothing gets lost when the app is closed and reopened.

#### Step 5: Consider Future Expansion 💭

- **Modular Design**: We're building our app in parts (like lego blocks) so we can easily add new things later without having to redo everything. This could be new ways to sort tasks, reminders, or working with calendars.
- **Documentation**: We'll write down how we made the app and why we made it that way. This helps anyone who works on the app in the future understand it quickly, including what each part of the code does and how to use any tools or outside code we included.

#### Step 6: Collaborative Development Plan 🖇️

**Divide Responsibilities ⚖️ :**  
Our team will share the work, with each person focusing on what they're best at:
- **Interface Design**: Making the app easy and pleasant to use.
- **Data Management**: Setting up how tasks are saved, loaded, and organized.
- **Testing**: Checking that everything in the app works as it should, catching any mistakes.

We'll make sure everyone has a clear part to play in both adding new stuff and keeping the app running smoothly.

**Source Control:**  
We're using GitHub to keep track of all the changes to our code. It lets us work together better by reviewing each other's code before it becomes part of the project and helps us keep track of different versions of the app as we develop it. We'll set up our project with a clear guide on how to contribute, and organize our work with branches for each new feature or fix.

**Regular Check-ins:**  
We'll have regular meetings to talk about how the project is going, any problems we're running into, and what we'll do next. These check-ins make sure everyone knows what's happening, can ask for help if they need it, and can share their ideas for the app.

Following these steps, we're making sure our GUI-based task management app is not just easy and fun to use but also ready for anything new we want to add later. This plan keeps our work organized and helps everyone stay on the same page, making our development process smooth and efficient.

### Step 7: Testing Strategy for GUI-Based Application 🧪

**Manual Testing Approach:**

- **Simulate User Interactions**: Testers will interact with the graphical interface just like users would, performing tasks such as creating, editing, and deleting tasks using the GUI elements. This ensures the app is user-friendly and functions as expected.
- **Test Environment Setup**: Set up testing environments that reflect the variety of systems users might have, including different operating systems and screen sizes, to ensure the GUI is responsive and functional across all platforms.

**Development of Test Cases:**

- **Normal Usage**: Develop scenarios that cover everyday use of the app, such as:
  - Creating tasks with different levels of detail.
  - Viewing tasks in various sorts and filters.
  - Marking tasks as complete using the GUI controls.
- **Edge Cases**: Test unusual scenarios to check the app's robustness, like:
  - Creating tasks for leap days or invalid dates.
  - Inputting excessively long task titles or descriptions.
  - Trying to mark a non-existent task as complete.
- **Error Conditions**: Evaluate the app's handling of errors, for instance:
  - Input validation for dates and required fields.
  - Handling unsaved changes when closing the app or navigating away.

**Documentation of Testing Procedures:**

- Create a clear, step-by-step testing guide that outlines how to perform each test case, what the expected results are, and how to log observations. This guide will help ensure consistent and comprehensive testing.

### Step 8: Documentation for GUI-Based Application 📰

**Prototype Design and Functionality:**

- **Overview**: Offer a brief description of the app, highlighting its key features and how it stands out from other task management tools, focusing on its graphical interface.
- **Technical Architecture**: Explain the app's structure, including how the GUI is built, the backend logic, and how data is stored and retrieved, emphasizing any frameworks or libraries used.

**User Instructions**:
- Write a user manual with screenshots and step-by-step instructions on using the app, covering all features from basic task management to any advanced functionalities. Make sure this manual is easy to understand for all potential users.

**Guide for Future Development**:
- Provide a detailed account of the app’s code organization and architecture, making it easier for future developers to understand the project and contribute to it.
- Include guidelines for contributing to the project, such as coding conventions, the process for submitting changes, and how to report bugs.
- Outline potential areas for expansion or improvement, considering user feedback and technological advancements.

**Team Contributions**:
- Document each team member's contributions, ensuring everyone's work is recognized. This includes coding, design, testing, and documentation.
- This record not only highlights team efforts but also provides a comprehensive view of the project's collaborative nature.
