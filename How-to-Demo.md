# How to Demo
## Why bother with HTD?
Let's face it: HTD is the least exciting part of a ticket for a developer. For the stakeholder it represents the key element to showing that what we are delivering is what they ordered. To the customer your code is just a “black box”. Their site and the code is a means to an end not an end in itself.

**A ticket consists of a “story” or description which you could consider a “statement of requirements”.**

The HTD is therefore the way to show you have met that requirement.  It should be clear and understandable to all the relevant stakeholders. This means that the level of detail should be reflected in the level of detail understood by all stakeholders. Not all people testing a ticket knows where everything about a site and where everything in it is.

The background to the tickets (the “why” and usually the value to stakeholders) should be included. For example there could be a ticket to add a widget. The purpose of the widget is to reduce the number of people that have to contact their customer service department (the why). If you write a HTD ticket we can test and agree the widget does what it says it does, however may not fulfill the “why” as the widget as designed and implemented which is missing valuable information. This helps QA to ask questions on whether the overall objective is met.

## What to consider when writing a HTD

* Who is your audience? (try and put yourself in their shoes)
* What is the background to the ticket? (helps everyone to understand the aim of the ticket)
* Where am I testing/demonstrating this? (url or environment)
* Do I need to add test data (Users, Values, spreadsheets, links etc.)? 
* What priviliges are needed for the ticket, and where? (editor, admin, user1, member... etc)
* Where is this used (only here or several places)?
* Did I change anything that is used elsewhere that we should also check still works?

## Do(s) and Don't(s)
**Do**
* Specify ulrs where possible.  If you are not testing the menu system don’t over complicate the HTD which menu clicks
* Read through the HTD and update to make it relevant. (It’s obvious to QA if the HTD is not updated that the developer hasn’t followed the HTD. They used their own knowledge )
* In general, put yourself in the customer’s shoes. 
* Where practical write the HTD when you start the ticket. (If we used TDD then that would be obligatory)
* Keep the HTD up to date. Try it yourself. // Really! 
* Consider the scope of what you have done.  A simple “also test ……..” will do
* Test by yourself with Internet Explorer 11 before sending your ticket over to testing

**Don’t**
* Use fluffy descriptions e.g. “go to the place where you set  “xxxxxx”   This is often due to the HTD being written before the ticket is started so there isn’t a url (needs updating)
* Never put dot . in the HTD.  Everyone's time is precious also testers.  We will reject it out of hand in any case.
* Put the bare minimum in to get the ticket moved. You are doing yourself and the beautiful code you produce an injustice
* Hold on to all the tickets for a release and write all the HtD all at once. This makes the workload for QA more uneven since we get a huge blob of tickets to test at once instead of getting them in small bursts.