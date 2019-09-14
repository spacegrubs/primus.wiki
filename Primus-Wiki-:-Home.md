# Welcome to the primus wiki!
Please read on and be sure to put to practice any of the on-boarding techniques listed below. 

- [ ] Make a ticket!
- [ ] Pre-work labeling
- [ ] Complete the task!
- [ ] Post-work label
- [ ] Close a ticket

### Make a ticket
1. Click on the tab called `Issues`. 
2. Click the button called `New Issue`
3. Choose to "Get Started" using an applicable template or to "Open a regular issue."
3. Simply fill out the required text fields: Title (descriptive), Body (details)
4. Be sure to add relevant [labels](https://github.com/serelium/BonneMaman/labels) 
5. Either assign yourself the ticket, or if you've discussed with a teammate and they have agreed to take on the work, you can assign it to them, or simply leave it unassigned and add the label, `Status: Available`.
6. If you know which sprint you're in or what project this ticket is a part of, you can include it. Otherwise it's safe to skip `Milestone`, & `Project`.
7. Once everything is filled out, just click `Submit New Issue`.

🎉 Congratulations on becoming a contributor and making your first ticket!  
🎈  Welcome to the team! 

## Ticketiquette
Some good guidelines on writing a ticket. 
If you're not using a template and are in a hurry, just make the ticket readable by another human being and submit. Remember, you can always come back to it later and edit any part of the ticket. However, if you have a minute or two, your teammates will appreciate the time you took to make a very clearly communicated ticket. So here are some guidelines to help you communicate effectively. 

### 1. The ticket is alive! 💀 
The best part about having a ticket open is that it's a living document for yourself and your team to follow the progress on any work you might be doing. So as you're working, if you have a thought, an idea, a breakthrough, or a joke that the work you're doing has inspired: bring it to the ticket in the form of an update comment! Remember that a GitHub ticket supports images and emojis, so go nuts! Have fun with it! Most of GitHub also support the [`Markdown`](https://www.markdownguide.org/basic-syntax) language which is a super simple formatting syntax that can be applied pretty much anywhere on the site where there is text input. It would be good to get familiar with some of the more commonly used elements of Markdown, but almost all formatting options can also be applied by pressing the buttons along the top of the editor window. 

### 2. Be definitive 📝 
Tickets are the main way of maintaining the clearest possible form of communication with our team. So if you have the time to really think about what you're making a ticket for, try to be as descriptive as possible in the title. Then, if needed, get granular in the description. As mentioned above, the text editors have a few formatting tools that allow you to create bullets, numbered lists, even a checklist. So if for instance, you're keeping a todo list for yourself or someone else, then consider using actionable language in the title and make a nice checklist to keep up with as you complete each action item. Also *be sure to define what done means*. Getting the last action item on a checklist typically means that you're finished, but if that doesn't make it obvious what *done* means, be sure to add a small header with a definition for what constitutes this ticket as `Status: Complete`. Oh and of course, don't forget to add the label once you're done. For more on labels; check the Labeling section below.

### 3. Apply liberally
Participate in as many tickets as possible! Jump into a teammates ticket and tell them what a great job they're doing! Add a helpful link that you came across that you think might help them. You can look for tickets with `Status: Complete` to close them as well as tickets with `Status: Needs Testing` or `Status: Available` and assign them to yourself! Our awesome GitHub bot will inform the discord of the changes and you'll be celebrated as a hero because being proactive is always a good thing. 


## 🏷Labeling 
[Labels](https://github.com/serelium/BonneMaman/labels) are broken down into three distinct categories: Type, Status, and Priority. 

### Type:
_This describes the type of ticket this is and what will be detailed within the ticket._
- **Bug**: Something is not working. A fix may be required.
- **Enhancement**: A new feature or design request.
- **Maintenance**: Adjusting something that already exists in an effort to improve upon it.
- **Question**: I'd like to know something...
- **Research**: Here's a topic I have learned about that may be useful to the team.
- **(ノಠ益ಠ)ノ彡┻━┻**: table flip

### Status:
_The current state of the issue. This can change throughout the process of an issue's life cycle and should! For instance if a ticket has been **accepted**, but is now **in progress**, correct labeling will help the rest of the team to know that it is being worked on._
- **Abandoned**: Will no longer be worked on.
- **Accepted**: I'll take this on and get to it ASAP. 
- **Available**: This ticket can be picked up by whoever wants it.
- **Blocked**: There is some prerequisite to continuing work on or closing this ticket.
- **Complete**: Verified fix/response/test result. This ticket can be closed.
- **In Progress**: This is the thing I am currently working on. (try to only have one of these at a time)
- **Review Needed**: I've committed a fix that needs testing and verification. 

### Priority:
_Priority labels can be either Low, Medium, High or Critical depending on who is affected, if there is a deadline, and how difficult it may be to resolve the issue._
- Low: This work doesn't affect anyone; has no deadline; and will be easy to implement or resolve.
- Medium: This work might affect one other person; is far from due; I know exactly how to find a solution.
- High: This work affects multiple people; is due soon; May require some research to find a solution.
- Critical: Game breaking. This affects everyone including users; is due imminently; I have no idea where to begin looking for a solution and may need help.

## QA
When fixing a bug:
1. Pick up the ticket > Fix the bug
2. push the fix onto the environment you're working on.
3. Comment on the ticket as needed
4. Relabel the ticket with `Status: Review Needed` 
5. Reassign to the reporter for verification.

This process ensures parity across multiple machines and ensures the quality of the commit.


