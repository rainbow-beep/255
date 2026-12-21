# CS 255 | DriverPass

DriverPass wanted to help students prepare for the DMV exam by giving them a way to study online and get practice behind the wheel. I designed a web application where students could purchase a training package, take practice tests, and schedule driving lessons. Employees could also book lessons over the phone using the same calendar.

## Project documents

- [Project One – Business Requirements](DriverPass_Business_Requirements.docx)
- [Project Two – System Design](DriverPass_System_Design.docx)

## What I did well

I think I did particularly well accounting for what could go wrong when scheduling a lesson. For example, an instructor might be available at the time a student wants, but the student might have already used all the hours in their package. My design checks the student’s remaining hours and makes sure the student, instructor, and car are all available for the full two hours.

## What I would revise

I would expand the activity diagram for scheduling a lesson to show what happens when a student reschedules. If someone else takes the new time slot while the student is making the change, the student should still have their original appointment. I would show the system keeping that reservation until it can confirm the new one.

## How I accounted for user needs

I went through the client interview and looked at how different people would use the system to accomplish the same task. For example, a student could book a lesson online or call the secretary to book it for them. I designed both options around a shared calendar so a reservation made over the phone would immediately affect what students could book online. Considering both users helped me catch a potential scheduling conflict I might have missed if I had only looked at the student’s side.

## How I approach software design

I start by figuring out who will use the system and what they need to do. I use a use case diagram to organize those tasks and activity diagrams to work through the steps involved. In the future, I would also walk through a few examples with the client before finalizing the design. Asking what should happen if a student tries to move a lesson at the last minute could reveal a cancellation policy that never came up in the initial interview.
