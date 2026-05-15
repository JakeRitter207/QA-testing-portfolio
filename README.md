This repository contains manual QA test case examples created from my Capstone project proposal during my Associate degree in Computer Coding.

The original Capstone project focused on designing a desktop-based catering inquiry and reservation management application intended for small catering and restaurant businesses. The goal was to create a streamlined, form-based workflow that reflected real-world conversational intake and operational needs while reducing opportunities for user error and workflow breakdowns.


The proposed system included:
- Structured customer inquiry capture
- Validation rules for required information
- Booking conflict detection
- Local JSON-based data persistence
- Workflow protections to reduce invalid or incomplete submissions

The primary focus of this repository is demonstrating:
- Test case design
- Workflow validation thinking
- Edge-case identification
- Systems-oriented problem solving
- Structured QA documentation

The included test cases were designed to evaluate:
- Required field validation
- Invalid or incomplete user input
- Date and scheduling conflicts
- Workflow consistency
- Data integrity protections

## Technologies Referenced
- C#
- WinForms
- JSON
- GitHub
- Visual Studio

This project was heavily influenced by the real-world background in food service and restaurants of my partner and I. My background was in restaurant management, combined with my partner’s experience in hospital cafeteria operations, highlighted a common issue in high-volume service environments: important information can easily be lost or miscommunicated when workflows are unclear or inconsistent. In industries such as catering, hospitality, and healthcare, these failures can have significant operational and customer-facing consequences. Because of this, the project focused heavily on validation logic, structured workflows, and reliable data capture. Starting with simple rules and database structure as we built to more complex uses of both. 

The validation is all based on business need and customers understanding, in essence this application is the communication medium for this interaction. The application was designed around the idea that software should support human communication rather than complicate it. By requiring fields during the conversation and optional fields to include extra information, these workflow protections were intended to reduce incomplete submissions and improve consistency throughout the booking process.

Something that focuses and cares deeply on the human interaction of data capture about important events in people's lives is deeply important on multiple levels. 

Required fields, optional supporting information, and 
From a QA perspective, the project emphasized:
- identifying workflow failure points
- validating required user input
- protecting data integrity
- reducing opportunities for operational error
- designing systems around realistic user behavior

The long-term design vision included transitioning from a local JSON structure into a more scalable SQL database architecture capable of supporting more advanced relationships and business workflows as the application expanded.
