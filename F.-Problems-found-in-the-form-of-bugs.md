### All of the bugs can be found in the Jira project, but here we will mention the most important ones.
## Bug in buy ticket and get price
Some bugs were found in the purchase notifications and obtain a price, when the corresponding spaces were not filled it appeared that the purchase had been made and when obtaining the price, a number indifferent to the real one appeared, this was solved by introducing some conditions and alerts in the Web.
### Bug when showing the stations
At the beginning the stations did not appear, fixed by changing configurations in sigma

### Bug showing distances 
This error has not been fixed, but an alternative was created to have that functionality

### Bug with nodes
an error occurred if an event was created, deleted and created again, in this it could not be added routes, the problem was solved with a small change, it was an error with a "-" sign

### Bug when trying to purchase a ticket to a nonexistent route.
When we tried to purchase a ticket to a nonexistent route without pressing ctrl+F5 beforehand chrome saved some references and crashes our page.

### Bug when trying to purchase a ticket to a new added station
You can purchase the ticket after adding a second route to the new station