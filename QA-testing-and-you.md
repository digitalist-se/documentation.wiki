# How to work with QA
## Index
1. Sending tickets to test in time
2. Write a good How to Demo (HTD)
3. Write a good How it was Test (HWT)

## Sending tickets to test in time
To enable a healthy workflow for both the team and QA:
* please move tickets to test when finished 
* not all of the sprint's tickets at once if you can help it
<br>

read more on the QA site [here](https://sites.google.com/digitalistgroup.com/qa-circle/sending-tickets-to-test)


## Write a good How to Demo (HTD)
Tickets without a clear HTD can and will be rejected outright. The HTD should be clear enough so that someone without prior knowledge can test the ticket (There are exceptions, but these are exceptions and not the rule)
<br>

read more on the QA site [here](https://sites.google.com/digitalistgroup.com/qa-circle/htd-how-to-demo)


## Write a good How it was Tested (HWT)
If you are testing a ticket, you **must** include information about how you tested the ticket. Key information that must be included:
* Who tested it
* When it was tested
* A URL to the environment where it was tested
* Which browser(s) it was tested in (for webapps)
* Which devices it was tested on when tested on more than desktop
* Your testcase
* Expected result(s)
* Result
<br>
There is an applescript (mac) that automates writing the HWT. It resides in the selenium repo, ask the QA team for details. <br>

There is also a shellscript that speeds up writing a HWT. This script resides in the selenium repo. <br>
read more on the QA site [here](https://sites.google.com/digitalistgroup.com/qa-circle/hwt-how-it-was-tested)