**ECE 49595 SD 1, Team 6 – Software Development Plan** 

# **Project Overview** 

By the end of the semester, we will create a Task Journey: a calendar website that will be tailored towards ADHD and neurodivergent minds with executive dysfunction. This will be done using gamified to-do calendar, with rewards from task completion used for avatar and calendar customization. Through incentives that will provide external motivation, we can assist ADHD and neurodivergent groups in organizing, managing, and remembering the tasks that they need to complete so that they can be their most successful. 

# **Scope** 

# In-Scope 

- RQ-01: The system shall provide users with the ability to create, import, view, edit, and delete tasks and events within their personal calendar. 

- RQ-02: The system shall provide a gamified reward system that encourages task completion through virtual currency, progress tracking, and customizable rewards to purchase digital cosmetic and customization items. 

- RQ-03: The system shall allow users to personalize the application's default appearance and interface independent of aesthetical customizations for accessibility. It will feature accessibility settings such as text size, font, reduced motion, and etc. that accommodate different user needs. 

- RQ-04: The system shall provide users with reminders about upcoming tasks and events according to their notification preferences. 

- RQ-05: The system shall provide individual user accounts and securely maintain each user's personal information, tasks, events, and progress. 

- RQ-06: The system shall provide users with access to information and guidance explaining the application's features and functionality. 

- RQ-07: The system shall securely store user tasks, events, and personal information on a cloud database system. 

- RQ-08: The system will accept username and password login information from the user, to allow them to access their personal account and calendar. 

- RQ-09: The system will allow for the creation of a user account, taking only username and password information. The username may be linked to an email 

- RQ-10: The layout of the calendar display and task display mentioned in RQ-02, and other displays such as the total amount of task tokens currently owned, statistics display, and display of completed tasks can be moved according to user preferences, through the use of a widget system. 

- RQ-11: The system will have the capacity to play calm music in the background. 

- RQ-12: The system shall have user guides and tutorials, to explain different functionalities to the user. 

- RQ-13: The system shall allow tasks and events to be edited and deleted. 

- RQ-14: ~~The system shall have adequate documentation of use and functionality.~~ The system shall have separate and in application documentation available to users. 

- RQ-15: The system shall run as a web application, accessible through the internet. 

- RQ-16: The system must allow users an option to recover forgotten passwords in the login page. 

- RQ-17: The system shall allow recurring tasks. Users may mark a task as recurring at their specified frequency while inputting tasks manually or while editing tasks. 

- RQ-18: The system shall allow users to undo completed tasks, refunding the Tokens if a user accidentally marks a task as complete. 

Under Evaluation 

- Digital cosmetics beyond the calendar customization, including backgrounds, ~~avatars,~~ avatar frames, and more. 

   - These features would expand the existing reward system but require additional development of cosmetic assets, customization interfaces, and mechanisms for saving and displaying user selections. The team will prioritize the core calendar, task management, and reward functionality before determining whether sufficient development time remains for these additional features. 

- Pulling info _automatically_ from Brightspace, Canva, and similar student calendar applications and websites, to create automatic tasks and events on the user’s calendar. 

   - Unlike manual .ics uploads, automatic synchronization would require integration with external services, potentially involving authentication, API access, and recurring data retrieval. The availability of these services and the permissions required for accessing individual student accounts may introduce additional development and security challenges. The team will prioritize manual calendar imports and evaluate automatic synchronization if the necessary integrations can be implemented and tested within the remaining development period. 

- Local App (with automatic cloud updates when available) 

   - Developing and maintaining a local application would require additional work to support different operating systems, including MacOS and Windows. It would also require mechanisms for synchronizing locally stored information with the cloud database when an internet connection becomes available. The team will prioritize the web application, which provides cross-platform access through a browser, and evaluate local application development only if sufficient time and resources remain. 

# Out of Scope 

- Co-Op Integration 

   - Multiplayer integration is out of the scope of our project and unimportant to the overall purpose, as this is not intended to be a social application. 

- Minigames 

   - Our program should focus solely on the calendar of mechanics and will not contain any additional minigames within the system. This would only serve to distract users from completing the tasks they are trying to complete. 

- In-App Purchases 

   - Defeats the purpose of our project, as there is no point in completing tasks if the incentives can be purchased. This would likely push students away from wanting to use the site to begin with. 

- Focus Features 

   - Our program is not meant to force the user to focus. It should not seize control of the user’s device in any way, shape, or form. It is only meant to add additional motivation to complete tasks. 

# Assumptions 

- We will work under an honor system: that the user will honestly mark down their tasks as complete and not ‘cheat’ to get a reward. 

- This system’s userbase will be on the younger side: high school and college students (1525). 

- This system’s userbase has easy access to the internet, as our program is web-based and requires internet access to use. 

# Constraints 

- Language constraints – Our program will only have an English language setting. 

- Time constraints – There is a limited amount of time to develop this product. 

- Internet requirements – Our application will be limited by network connection as it is an online webpage. 

- Budgeting constraints – There is a boundary on how much budget can be spent on APIs, cloud storage space, and other online licensing. 

# **Software Requirements** 

# **_Functional:_** 

SRID: RQ-01, RQ-07 

- ID: FR-01 

   - Title: Manual Task Input 

   - Statement: The system shall allow users to manually create tasks and events by providing relevant information, including a title, due date, description, and difficulty level. 

   - Rationale: A manual input is necessary to allow users to add tasks and events. 

   - Test Method: Create multiple tasks using different combinations of titles, due dates, descriptions, and difficulty levels. Verify that each task is successfully created, that its displayed information matches the submitted input, and that each task is associated with the correct user account. 

   - Supporting Context: Assumes each user has a unique ID, and each input item does not exceed the size limit of 400KB. 

   - Trace: RQ-101: Event Storing 

   - Priority: Must Have 

SRID: RQ-01 

- ID: FR-05 

   - Title: Brightspace Calendar Parsing and Data Entry 

   - Statement: The system shall allow users to import Brightspace calendar events through an uploaded calendar file and convert the imported events into tasks displayed in their personal calendar. 

   - Rationale: Users must be able to recognize their assignments when viewing their calendars through the information provided by imported events. 

   - Test Method: Upload a Brightspace calendar file containing multiple events. Verify that each event appears in the user's calendar with the correct title, due date, and description. Compare the displayed information against the original calendar file. 

   - Supporting Context: Brightspace allows users to download an “.ics” file, which is a text file that stores information necessary for calendar events. 
   
   - Trace: RQ-201: Calendar Data Parsing 
   
   - Priority: Must Have 

SRID: RQ-01, RQ-07 (cont.) 

- ID: FR-06 

   - Title: Avoid Collisions for Brightspace Calendar Reupload 

   - Statement: The system shall prevent duplicate calendar events when users reimport a calendar file and allow users to review and confirm changes to previously imported events. 

   - Rationale: Users should be able to import Calendars multiple times and not experience unwanted duplicated tasks. Additionally, due dates may change for assignments, and the old due dates should be changed while keeping the difficulty if the user has already set it. 

   - Test Method: Upload the same calendar file twice and verify that duplicate events are not created. Next, modify the due date of an existing event in the original calendar file and reimport it. Verify that the system identifies the change, prompts the user to confirm the update, and preserves the task's previously assigned difficulty level. 

   - Supporting Context: Assume there are no two assignments with the same name in the importing calendar file. 

   - Trace: RQ-202: Avoid Duplicate Items 

   - Priority: Medium High 

SRID: RQ-01, RQ-07 

- ID: FR-04 

   - Title: Calendar Event Retrieval 

   - Statement: The system shall display tasks and events in the user's calendar and update the calendar when a task or event is created, modified, or deleted. 

   - Rationale: The calendar must show the events for the correct time and date with the correct text or description to the user by retrieving event data from the DynamoDB table. The calendar display must respond to changes in the database. 

   - Test Method: Create several tasks with different titles and due dates, then verify that each appears on the calendar with the correct information. Modify and delete selected tasks, and verify that the calendar reflects each change. 
   
   - Supporting Context: Assumes DynamoDB responds back after data is inputted or removed. Assumes the user is online, and there are no errors on the database’s end. 
   
   - Trace: RQ-301: Calendar Event Sync 
   
   - Priority: Must Have 

SRID: RQ-02, RQ-05 

- ID: FR-07 

   - Title: Task Completion 

   - Statement: The system shall allow users to mark tasks as complete and award Task Tokens based on the completed task's difficulty. 

   - Rationale: Marking tasks as complete allows users to track their progress and earn rewards for completing their work. 

   - Test Method: Complete several tasks with different difficulty levels. Verify that each completed task is no longer listed as an active task, appears in the completed-task history if that feature is retained, and awards the correct number of Task Tokens. 

   - Supporting Context: Assumes each task has an assigned difficulty level and that each difficulty level corresponds to a defined Task Token reward. 

   - Trace: RQ-401: Task Completion Checkoff 

   - Priority: Must Have 

SRID: RQ-02, RQ-03 

- ID: FR-08 

   - Title: Token Spending 

   - Statement: The system shall allow users to spend earned Task Tokens to purchase and use available digital customization items, such as calendar designs. 

   - Rationale: To motivate a user to succeed, an in-application reward system needs to exist. Having a currency and different prices attached to different customizations will provide additional motivation to gain the points needed to buy each customization they want. 

   - Test Method: Use an account with enough Task Tokens to purchase an available customization item. Verify that the item's cost is deducted from the user's balance and that the purchased item can be applied. 
   
   - Supporting Context: Assumes the application provides available customization items with defined Task Token prices. 
   
   - Trace: RQ-501: Token Spending Verification 
   
   - Priority: Must have 

SRID: RQ-04 

- ID: FR-09 
   
   - Title: Notification System 
   
   - Statement: The system shall remind the user through OS notifications and emails of any events or tasks that are approaching. 
   
   - Rationale: Since the function of the application is to keep users on track for their due dates, notifications that remind the user how much time they have remained and what rewards they stand to gain by completing the task. This is imperative to motivating users so that they can succeed. 
   
   - Test Method: Create tasks with upcoming due dates for multiple test accounts. Verify that notifications are sent to the correct account, identify the corresponding task, and are delivered through each notification method supported by the application. 
   
   - Supporting Context: Assumes users have enabled the notification methods being tested and have provided any information required for delivery, such as a valid email address. 
   
   - Trace: RQ-601: Notifications going to the correct user. 
   
   - Priority: Must Have 

SRID: RQ-04 (cont.) 

- ID: FR-10 

   - Title: Frequency of Notifications 

   - Statement: The system shall allow users to configure when they receive reminders for upcoming tasks relative to each task's due date. 

   - Rationale: Users know when in relation to when a task is due they should receive a reminder in order for it to be both effective and motivating. 

   - Test Method: Configure reminders for selected tasks to be sent at different intervals before their due dates. Verify that each reminder is delivered at the configured time. Change the reminder settings for another task and verify that the updated settings are followed. 

   - Supporting Context: Assumes tasks have due dates and users have enabled notifications. Reminder intervals must be supported by the application's notification system. 
   
   - Trace: RQ-602: Notifications going at user chosen times. 
   
   - Priority: Must Have 

SRID: RQ-01, RQ-07 

- ID: FR-03 

   - Title: Task management error handling 

   - Statement: The system shall notify users when a task creation, modification, or deletion cannot be completed and allow them to retry the operation. 

   - Rationale: Users need to know when an operation fails so they can take corrective action without mistakenly assuming their changes were saved. 

   - Test Method: Attempt to create, modify, and delete a task while the application cannot complete the operation. Verify that an appropriate error message is displayed and that the user can retry the operation. Confirm that unsuccessful changes are not incorrectly displayed as saved. 

   - Supporting Context: Assumes that task operations may occasionally fail because of connectivity or service errors DynamoDB is generally reliable but may fail in rare cases. 

   - Trace: RQ-701: Database Error Management 

   - Priority: Medium 

SRID: RQ-05, RQ-08, RQ-09 

- ID: FR-13 

   - Title: User Login 

   - Statement: The system will allow for the creation of a user account, taking only username and password information. 

   - Rationale: To keep user information separate and secure, a login is required. 

   - Test Method: We will make sure that there is no way to access any page beyond the login page. We will also try to make logins with duplicate usernames which should not be allowed to be made. 

   - Supporting Context: Assume usernames are user emails. 

   - Trace: RQ-901: Login 

   - Priority: Must Have 

SRID: RQ-03, RQ-10 

- ID: FR-15 

   - Title: Display Customization 

   - Statement: The layout of the calendar display and task display mentioned in RQ02, and other displays such as the total amount of task tokens currently owned, statistics display, and display of completed tasks can be moved according to user preferences, through the use of a widget system. 

   - Rationale: For the user to be their most successful, the layout of the site should show what is the most intuitive to the user. The user can then customize the layout to their liking. 

   - Test Method: We will move all moveable items to all possible locations on the page. We will then check that all data is appearing as it should no matter the location. 

   - Supporting Context: Assumes the user wants to customize beyond the original template provided. 

   - Trace: RQ-1001: Website Customization 

   - Priority: Must Have 

SRID: RQ-11 

- ID: FR-12 

   - Title: Embed Music File in HTML 

   - Statement: The project shall have audio file(s) in MP3 or WAV form embedded using the <audio> tag to the webpage and loops. 

   - Rationale: The audio files are stored locally and embedded in the page for simple playback. 

   - Test Method: Open the project web page and see if there is sound playing. Check that the audio loops after it finished playing. 

   - Supporting Context: Assume audio files are short, under 5 minutes. We will make at least one piece of original music, between 1-5 minutes, looping. 

   - Trace: RQ-1101: Music Playback 

   - Priority: Low Medium 

SRID: RQ-06, RQ-12 

- ID: FR-11 

   - Title: Display Information for Each Element 

   - Statement: When the user’s mouse hovers on an element such as a button, statistic, or layout, display text at the bottom of the screen with a brief description of the element’s function. The user can enable this mode by toggling an information button. 
   
   - Rationale: Users may want information on the function of the calendar even outside tutorial mode. 
   
   - Test Method: Toggle on information mode and hover the mouse over various elements like the token display, calendar view, to-do list view to see if the text shows up. 
   
   - Supporting Context: Assuming we will write descriptions for each functional element in the calendar. 
   
   - Trace: RQ-1201: Information Display 
   
   - Priority: Low Medium 

SRID: RQ-01, RQ-13 

- ID: FR-12 

   - Title: Task Modification 

   - Statement: The system shall allow users to edit events. During editing, users may change any text box in the event description, title, and time. After saving, the system sends the request to DynamoDB where the event data is updated in the table. 

   - Rationale: Users must be able to easily edit their events without having to delete and re-input events. 

   - Supporting Context: There will be an option to edit events when clicking on one in the system. The system will display the input view but with all fields already populated with the previous input. 

   - Trace: RQ-1301: Task Editing 

   - Priority: Must Have 

SRID: RQ-01, RQ-02, RQ-13 (cont.) 

- ID: FR-14 

   - Title: Task Deletion and Difficulty Assignment 

   - Statement: The system shall allow users to delete an active task from the calendar and update the task's difficulty rating prior to completion, when a task is deleted rather than marked complete, the system shall remove the item from the calendar event table without awarding Task Tokens. 
   
   - Rationale: Users must be able to remove events (RQ-13) without triggering the reward logic of FR-07 and must be able to assign a difficulty level to imported .ics tasks (RQ-02) that lack a native difficulty field. 
   
   - Trace: RQ-1302: Task Deletion 
   
   - Priority: Must Have 

SRID: RQ-03, RQ-10 

- ID: FR-22 

   - Title: Preset Layouts 

   - Statement: The system shall offer at least three preset layouts, including a minimized layout that only shows calendar and task display. 

   - Rationale: Arranging widgets takes effort and time that users with executive dysfunction may not want to do. Presets give a starting point that can be adjusted later as users get more familiar with the website. 

   - Test Method: We will apply each of the three presets and confirm widgets are displayed correctly, and confirm manual customization still works. 

   - Supporting Context: FR-15 assumes users want to customize beyond the original template, presets give them something to start with. 

   - Trace: RQ-1001: Website Customization 

   - Priority: Could Have 

SRID: RQ-02, RQ-05 

- ID: FR-15 

   - Title: Completed Task History 

   - Statement: The system shall store completed tasks and allow users to view their task names, completion dates, and Task Tokens earned through a completed task history display. 

   - Rationale: I think being able to look back at completed tasks could help users recognize their progress and stay motivated. It would also give users a way to see their accomplishments beyond just earning tokens for customization. 

   - Test Method: Create and complete fifteen tasks. Check that each task appears in the completed task history with the correct date and tokens earned. Verify that completed tasks are no longer displayed as active tasks. 

   - Supporting Context: Assumes completed tasks are saved in the database instead 

   - `o` Priority: Medium 

SRID: RQ-05, RQ-08, RQ-09, RQ-16 

- ID: FR-16 

   - Title: Password Recovery 

   - Statement: When a user selects "Forgot password" on the login page, the system shall send a password reset link to the email address used as their username. The link shall be single-use and expire 30 minutes after it is sent. The new password must meet the complexity rules in FR-14. 

   - Rationale: Users with executive dysfunction are likely to forget passwords. Without recovery, a user permanently loses their calendar, tasks, and Task Tokens, which defeats the motivation system. 

   - Test Method: Request a reset for a test account and confirm the email arrives within 5 minutes. Use the link to set a new password and log in. Then confirm that reusing the link, using it after 30 minutes, and setting a password that fails FR-14 are all rejected. Request a reset for an email with no account and confirm the page shows the same message as for a real account, so account existence is not revealed. 

   - Supporting Context: Assumes usernames are user emails, as stated in FR-13, and that the email service used for FR-09 notifications is available. 

   - Trace: RQ-1601: Password Recovery 

   - Priority: Medium High 

SRID: RQ-03 

- ID: FR-17 

   - Title: Accessibility Customization 

   - Statement: The system shall allow users to customize supported accessibility settings, including text size, font, display theme, and reduced motion. 

   - Rationale: Accessibility settings allow users to adjust the application's appearance and behavior to better accommodate their individual needs. 

   - Test Method: Change each supported accessibility setting and verify that the application reflects the selected preference. Verify that settings remain applied when navigating between application pages and after logging out and back in, if preferences are saved to the account. 

   - Supporting Context: Assumes the application provides the accessibility settings listed in this requirement. 
   
   - Trace: RQ-0301: Accessibility Customization 
   
   - Priority: Must Have 

SRID: RQ-06 

- ID: FR-18 

   - Title: User Tutorial and Guidance 

   - Statement: The system shall provide users with access to instructions explaining how to use the application's main features, including task management, calendar imports, notifications, and the reward system. 

   - Rationale: Clear instructions help new users understand the application's functionality and use its features effectively. 

   - Test Method: Navigate to the application's help or tutorial section and verify that instructions are available for each listed feature. Follow the instructions for selected features and confirm that they accurately describe how to use them. 

   - Supporting Context: Assumes instructions are provided for all major features included in the application. 

   - Trace: RQ-0601: User Guidance 

   - Priority: Must Have 

SRID: RQ-17 

- ID: FR-19 

   - Title: Recurring Tasks 

   - Statement: The system shall allow users to create recurring tasks by specifying a recurrence frequency when manually creating or editing a task. 

   - Rationale: Recurring tasks allow users to manage regularly scheduled responsibilities without having to manually recreate each occurrence. This reduces repetitive input and helps users keep track of ongoing responsibilities. 

   - Test Method: Create tasks with different recurrence frequencies and verify that future occurrences are generated according to the selected frequency. Edit the recurrence frequency of an existing task and verify that subsequent occurrences reflect the updated frequency. 

   - Supporting Context: Users may specify a recurrence frequency during manual task creation or when editing an existing task. 

   - Trace: RQ-1701: Recurring Tasks 

   - Priority: Must Have 

SRID: RQ-18 

- ID: FR-20 

   - Title: Undo Task Completion 

   - Statement: The system shall allow users to undo the completion of a task, restore the task to their active task list, and refund the Task Tokens awarded for completing it. 

   - Rationale: Users may accidentally mark tasks as complete. Allowing them to undo this action prevents accidental completion from affecting their task progress or Task Token balance. 

   - Test Method: Complete a task and verify that the corresponding Task Tokens are awarded. Undo the completion and verify that the task returns to the active task list, is removed from completed task history, and the awarded Task Tokens are refunded. 

   - Supporting Context: Assumes the user has not otherwise spent the Task Tokens awarded for the completed task before undoing its completion. 

   - Trace: RQ-1801: Undo Completed Task 

   - Priority: Must Have 

# **_Non-functional:_** 

SRID: RQ-01, RQ-06 

- ID: NFR-04 

   - Title: Simplicity of External Calendar Integration 

   - Statement: The system shall explain how external calendars can be imported into the website. 

   - Rationale: Users may not be familiar with how to download static versions of other calendar applications. The website will provide them with this so that they do not have to waste time manually importing tasks because they do not know how to import other calendars. 

   - Test Method: We will ensure that first time users can both find and understand the instructions on how to 

   - Supporting Context: Assume users are importing from external calendar sources in the .ics form. 

   - Trace: RQ-203: Calendar Importability 
   
   - Priority: Must have 

SRID: RQ-05, RQ-07 

- ID: NFR-03 

   - Title: Database security and accessibility 

   - Statement: The system shall securely store user tasks and personal information on a cloud database system through AWS DynamoDB, which can be viewed by the user from within the application. Through AWS DynamoDB, the system will implement server-side encryption, and Transport Layer Security (TLS) for API calls. 

   - Rationale: Because all data is being stored remotely it is necessary to maintain confidentiality and accessibility to only the right people to follow both ethical and legal requirements. 

   - Test Method: We will attempt to access personal information and task information when not logged in through a variety of methods. 

   - Supporting Context: Assume AWS DynamoDB is secure. 

   - Trace: RQ-701: Database Security Checks 

   - Priority: Must Have 

SRID: RQ-05, RQ-08, RQ-09 

- ID: NFR-02 

   - Title: Website Security 

   - Statement: The system must maintain proper security between users and sessions; if one user shares a link of their calendar, another entity will not be able to access it and will be prompted to log in. The system may not display one user’s data to another user and each user’s data must be strictly tied to the user. 

   - Rationale: Ensuring security of user information is vital to follow ethical and legal requirements. 

   - Test Method: We will attempt to access one user’s calendar with another user’s account or without login and see if the website prompts the user to login. 

   - Supporting Context: Users should not gain access to another user’s data 

   - Trace: RQ-801: Website Login Requirements 

   - Priority: Must Have 

SRID: RQ-06, RQ-14 

- ID: NFR-05 

   - Title: Website Documentation 

   - Statement: The website shall be maintained through user and developer documentation. 

   - Rationale: User and developer documentation is vital for a system to be maintainable. Documentation ensures that the end goal is being upheld even if the development team changes and limits the amount of work that is needed for the new team to figure out how the application works. 

   - Test Method: Having non-development team members read through the documentation to ensure that it makes sense and could be used if there were a change in development team. 

   - Supporting Context: Assumes that those reading the developer documentation have a background in software. 

   - Trace: RQ-1401: Web Page Documentation 

   - Priority: Must have 

# **Deliverable:** 

Deliverable: A fully deployed, publicly accessible calendar web application with user login support and all core project features implemented. 

Requirements: NFR-01, NFR-04, FR-13, RQ-15 

Deliverable: In-website user documentation explaining how the different functions of the applications work, and an in-codebase developer documentation such that the application can be maintained even if there are changes to the development team. 

Requirements: NFR-05, RQ-14 

# **Standards:** 

<u>ISO 27001 -- Information Security Management Systems: This standard is applicable to this</u> system because we will be storing user information. Following a standard on cyber safety is important to the trust of users. This will impact our design and code by ensuring that we have additional security measures on all aspects of our code to ensure that user information is kept secure. We plan to ensure compliance by using Transport Layer Security as well as requiring users to make complex passwords. We will also make sure all software updates for services are up to date. 

<u>ISO 8601 -- Date and Time Format: This standard is applicable to our project because we use</u> dates and times in the tracking of tasks. It is important for our design to have a standardized date format so that reminders are all sent out at time. It will change how we make our design as will have to ensure that all inputs of date and time are in the correct format. We will ensure that this standard is followed by preforming an initial data transform on all dates and times coming into the application and also preforming multiple checks throughout the pipeline. 

<u>ISO/IEC 30071 -- Development of user interface accessibility: This standard is applicable to our</u> project because we are building this website to be accessible to everyone. This will change our design process as following this standard will change priorities to ensure accessibility. We will make sure there are proper accessibility options such as alternative fonts and text size. We will also make sure to document accessibility choices in both user and developer documentation. 

# **GenAI Statement** 

GenAI was used to draft the second deliverable, in addition to spell-check for the documentation. GenAI was used in the revision to make the Software Requirements and RQs 01-06 less detailed. GenAI was also used to draft FRQs 18-20 and to check the RQs for each SKRID to make them consistent with the updated requirements. 

- International Organization for Standardization. “ISO/IEC 27001 Standard – Information Security Management Systems.” _ISO_ , 2022, https://www.iso.org/standard/27001. Accessed 15 Oct. 2026. 

- International Organization for Standardization. “ISO - ISO 8601 — Date and Time Format.” _ISO_ , https://www.iso.org/iso-8601-date-and-time-format.html. Accessed 15 Oct. 2026. 

- International Organization for Standardization. “ISO/IEC 30071-1:2019.” _ISO_ , https://www.iso.org/standard/70913.html. Accessed 15 Oct. 2026. 

