## Checklist

Automations are a powerful tool, therefore it must be used with responsibility to avoid any .

Before starting to work in automations, make sure:

* you have a clear understanding of how the rule system works.
* you have a plan of which rules should be implemented on a particular account.
* minimum and maximum bids are set on account level.
* all records not meant to be updated via automations are locked during execution times.



Recommendations:


Version known bugs
* CRITICAL: last execution date/time displays date of attempt, regardless of whether the rule was executed or not.
* CRITICAL: date scheduler fails to schedule for next immediate date.
* CRITICAL: rule that did not run does not update to the next run date.
* visual bug where bid selector does not display the bidding operation option.
* missing fields trigger success status with no errors, but the rule is not saved.
* 

* archiving rules is not allowed. soft deletes must be created.
* saving operations trigger blank state on rules pages, depending on the amount of rules blank page may give the appearance of "disappearing rules".
* run now button does not trigger any loaders, giving the appearance that the system is "stuck".

Future enhancements
* Filtering with conditions.
* Executing actions via overview.
