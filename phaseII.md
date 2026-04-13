# Phase II: Refining interaction and designing wireframes

## Introduction
A brief summary of the UX team's focus for this phase of work.

## Methods
To further evaluate and refine the design of the Campus Resource Scheduler, our UX team used additional research methods that focused on user interaction and usability. These methods helped the team examine how users would move through the system and gather feedback on whether the design was clear and useful. The main research methods used in this phase were cognitive walkthroughs and informal feedback collection.  

The first method used was a cognitive walkthrough. This method was chosen because it helps evaluators examine how easily a user can move through a design to complete a task and whether the interface provides enough clarity at each step. External evaluators (n = 4), consisting of members from other UX teams in the class, participated in the cognitive walkthrough. The evaluators reviewed the team’s wireframes and used the persona and scenario of Alex, an undergraduate student whose goal was to reserve a quiet study room. This scenario was used to guide evaluators through the task the user would be expected to complete in the system.  

During the cognitive walkthrough, the evaluators were asked to first list each step they believed the user would take in order to complete the scenario. For each step, they then answered two questions: whether the user would know what to do at that step, and whether the user would know that they had done the right thing and were making progress toward the goal if they completed the correct action. The evaluators kept notes throughout this process to document their observations for each step. This allowed the team to review how well the wireframes supported the user’s decision making and progress through the task.  

The second method used was informal feedback collection. This method was used to gather general input from students about their experiences accessing campus resources online and to learn what additional features they believed would be useful in the project. To collect this feedback, the Software Engineering (SE) team presented the project during a demonstration to a classroom of undergraduate software engineering students. During the demonstration, the students were asked a small set of open ended questions to guide discussion and responses.  

The questions asked during the demonstration were: “What difficulties do you as a student have when accessing campus resources online?” and “What other features do you think our project should have?” These questions were chosen to help the team better understand common student frustrations with current campus systems and to gather suggestions that could influence later design improvements. Using informal feedback in this way gave the team a broader view of student expectations and allowed additional user perspectives to be considered alongside the cognitive walkthrough.

These methods helped the team evaluate the usability of the wireframes and gather user centered input to support continued enhancement of Campus Resource Scheduler.


## Findings
### Cognitive Walkthrough
The feedback that the evaluators gave for the initial wireframes generally indicated that for the "Alex" persona and scenario, it is clear where the user would need to go and what specific actions they would need to complete in the interface to book a room for studying. There were a few minor issues pointed out by the evaluators that needed to be fixed, however. 

The main issue with the initial wireframes was that they did not have any interface to book a room for a specific day and time, only a vague schedule button which does not indicate what date/time the room is being booked for, or if it is already reserved. This vague interface could easily make users unsure of how to complete/continue the booking process, so it was important to improve it. To improve the interface, text was first added to the scheduling window to indicate there would be a calendar of the availability for the room in the large rectangular box in the center of the window. Additionally, new wireframes were created to indicate what happens after clicking the schedule button. These new interfaces show new pop-up windows which allow the user to pick the day/time they would like to schedule the room for via drop-down menus. After the user selects this date and time, a reserve button lights up indicating that it can be pressed. Pressing this button causes a final dialog window to appear indicating that the room has been reserved for the specified date/time. In addition to these changes, a checkbox was added to the room booking catalog which when checked would allow users to filter by rooms that are available on the same day that the user is booking. Though not mentioned in the wireframe evaluations, this was added out of consideration for users who are using the interface to try and book a room that same day.

### Informal Feedback From Students
The answers to the first question which was asked indicated that students were confused about where to start when trying to book resources with the currently in use campus interface, and that they had trouble finding contact information and office-hours schedules for professors as well.

The answers to the second question indicated that students would appreciate if the campus resource website could also be used to schedule meetings with professors on campus.

The concern about confusion in figuring out where to start to book resources we feel was already addressed by our initial wireframes, as we tried to make it as clear as possible where to go for a specific resource by including large tabs at the top of the page which are clearly labelled with the resource they take the user to when clicked.

The suggestion to add contact information and meeting scheduling with professors as resources to the site is a reasonable one, however we have not yet taken action to implement these features in our wireframes, though we may consider adding these functionalities as we continue with the UX design for the Campus Resource Manager site.



## Conclusions
The cognitive walkthrough and informal feedback both provided meaningful insights on both the initial wireframes and the general approach we should take with our design for the remainder of the project. The feedback from the cognitive walkthroughs indicated that our initial wireframes were already fairly simple to understand, as most of the evaluators said that it was easy to figure out where to go to find a specific resource. Some modifications still did need to be made to this interface however, as some evaluators noted the incomplete and ambiguous scheduling interface would confuse and possibly frustrate users trying to book a study room. The key insight that both the negative and positive feedback provided was that our wireframes had almost enough fidelity to guide a user through an interaction already, but they just needed a few extra frames and features to allow the user to complete their interaction, which is why we added the date/time selection and reservation confirmation windows to the wireframes.

The informal feedback from students also reinforced the need for clarity in our interface, as students had expressed dissatisfaction with the clarity of current web interfaces used to book resources, stating that they were confused on where to begin the interaction. Additionally, students had suggestions for additional resources to add to the Campus Resource Scheduler, such as an interface for booking meeting minutes with a professor. These suggestions indicated the broad expectations that students have about our design as a whole, as they seem to want a centralized interface that allows them to find nearly any resource they need. Due to time constraints, we certainly can't design an interface for every possible campus resource, but we can identify several specific resources which are most often used. This is why we are currently only focusing on study rooms, loanables, books, and tutoring, as we feel these are the resources most frequently used by students.

The research methods used in this phase of the design broadly indicated that we should continue to focus on maintaining clarity and user feedback, to ensure users can understand the interaction process and the outcome of different actions they can perform in the interface. With this feedback, we can now more easily focus on improving these specific aspects of the interface.


## Caveats
Considerations and/or limitations to the methods you chose and the findings/conclusions drawn from them. In other words, give warnings if there are limitations to your research such as not being able to find enough users of a particular demographic, the methods not being able to expose certain information, assumptions you made, etc.