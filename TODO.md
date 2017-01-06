#use cases:
#Phase 1

1. A new organization wants to join. They create an administrator login. The login should rely on email/password. This login creates a token to validate all future api actions. 

2. They then want to add a mentor and mentee. they navigate to the add person page, enter name and email for the person they want to add and click add. These are created as individual people-- they will not yet be marked as a mentor/mentee.

    2.1 There should be an option to disable individuals, which requires that the individuals have no future meetings. There is some kind of warning to prevent users with meeting from being disabled. Disabled individuals do not appear in scheduling search bars. They are listed in the user list so they can be re-enabled. 

3. The administrator wants to create a relationship between previously entered people. This is accomplished separately from scheduling meetings. (Separate story: see 3.1)

4. The administrator wants to schedule a meeting between 2 or more people. These people are marked as mentors/mentees for the purpose of the meeting (they must be either a mentor and mentee in the same meeting, and not both). The date and time of the meeting is specified. (see use case 4.1). 

5. After completed meetings, individuals involved receive an email containing a link to a survey, upon completion the results are stored in a blob in the database. The survey should contain "did you meet", what did you discuss?, how long was the meeting. All fields should be required. The survey is specific to mentor or mentee. 

6. The administrator can view a list of completed meetings. these are arranged in descending date, they can be clicked to display an injected view listing the individuals and indicating survey completion. The completed surveys are linked from here for the administrator to access. The status of survey completion is indicated somehow at-a-glance to indicate "all completed", newly completed (since last login), "none completed", "at least 1 completed but not all". 

2.1 There should be an option to disable individuals, which requires that the individuals have no future meetings. There is some kind of warning to prevent users with meeting from being disabled. Disabled individuals do not appear in scheduling search bars. They are listed in the user list so they can be re-enabled. 


#Phase 2
3.1 we can indicate relationships which are not active: stagnating. There can be reminders when existing relationships are not active and options to postpone and configure these reminders to schedule planned breaks in a relationship

4.1 we should be able to schedule recurring meetings such that they are created in a specified period. Check how Google calendars does this.  

4.2 schedule bulk meetings by selecting multiple dates (on a calendar, not necessarily THE calendar) while selecting a group of people.

4.3 display a calendar displaying a past and future meetings

2.2 The administrator wants to remove people from the organization. On the same screen where people are entered, there is the option to select individuals to remove. removed individuals should still be named in past meetings and their surveys are still accessible. The user no longer appears on any other list. 

5.1 customizable surveys

6.1 The calendar can be used to obtain completed surveys by clicking on past meetings and seeing a list of names from the meeting and indication of survey completion. There is a link to the completed surveys (requires 4.3)

7. payment collection

#Pages: 
##(subject to heavy, heavy revision)##

Login page
Calendar. Schedule meetings here and view meetings/events that have occurred since the last login.
organization management. Adding/removing people
----------------------
Mentor Survey
Mentee Survey
Email Mock-up

#API Calls
(use case 1)
* Create organization
* _Delete organization_
* Update organization (password, email)
* Get organization

(use case 2)
* Create person
* Delete person
* Update person 
* Get person

(use case 3)
* Create relationship
* Delete relationship
* Get relationship

(use case 4)
* Get all people in organization
* Create meeting
* Delete meeting
* _Update meeting_

(use case 5)
* Get completed survey (behind authentication)
* Get survey to fill out (using token in emailed link)
* Create survey (save data from completed survey, associate it with users related to token generated and provided to link in email) 
(flag in meetings table that survey has been completed or sent out)

(use case 6)
* Get all meetings for organization
