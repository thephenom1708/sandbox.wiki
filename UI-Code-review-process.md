### Table of Contents

- [Process overview](#process-overview)
- [Who can review ?](#who-can-review-)
- [List of items that might help when reviewing a CR](#list-of-items-that-might-help-when-reviewing-a-cr)
- [Notes for reviewers](#notes-for-reviewers)
- [Notes for reviewee](#notes-for-reviewee)

### Process overview
1. Whenever a developer thinks that the changes required for the give Jira ticket are completed, he/she needs to raise a code-review for that in phabricator. Checkout [here]() to find steps for this. 
2. Once the code-review is raised, developer has to announce the code review in the [#calm-ui](https://nutanix.slack.com/archives/G29CTA0LU) slack channel by tagging @calm-ui-reviewers group. 
3. Mandatory one approval from @calm-ui-reviewers and green jenkins build is required to merge the changes to master branch.
4. Currently we cannot directly land changes from phabricator, so developer has to raise a github PR for the same branch targeted to master and ask @calm-ui-reviewers again to approve and merge the PR. 

### Who can review ?
- Any other developer interested in the review can review any phabricator review. Taking interest/ownership is welcome, if you are so inclined.
- Additionally reviewee can ask other developers to review their changes if those developers have more context about the changes.
- But mandatory review and approval is required from any one member of @calm-ui-reviewers `(UI All)` group before landing the changes.
- If the code-review also includes translation i18n changes, then additional review and approval is required from `UI i18n` group. 

### List of items that might help when reviewing a CR
- Is the functionality working as expected ?
- Were current coding standards and best practices followed ?
- Look out for any liniting discrepancies.
- Are there any redundant debug comments/console-logs left out in the codebase?
- Was any functionality or code copy+pasted? If so think about a abstracting that logic into different component or helper methods.
- Are changes 100% covered by unit tests?  If not, why not.
- Is the change written in a way that a new developer could understand it, or would someone need to be very close to the functionality? (Check for code readability and maintainability) 
- Does the naming of variables, functions, components seem reasonable for a developer to understand its purpose?
- Watch out if any deprecated piece of code/component is being consumed newly (currently applicable for calm-design components)
- If code was removed, is it called anywhere else or are there any breaking changes?
- If new package/library is imported, then check for its reliability and authenticity.

### Notes for reviewers
- Reviewer must keep track of the comment-threads added by him/her and resolve/update it whenever reviewee/author has addressed that comment.
- You can also appreciate the reviewee if he/she has done some splendid work in the changes made. So if you see something awesome, Leave a complement! 

### Notes for reviewee
- Its reviewee's responsibility to acknowledge and address each and every actionable comment added by any reviewer.
- Reviewee has every right to question a comment or make a suggestion to change in a different way than was proposed.
- If reviewee agrees with a suggested change in a review comment but feels out of scope for the given work, a new bug/improvement/task can be filed in Jira for the same.