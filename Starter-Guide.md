# DARTS

DARTS is an effort from Delta 4 Combat Developments to field multiple applications related to data collection and management. DARTS is essentially a collection of other smaller apps. DARTS the overarching application has very few pieces of interest: the homepage, navigation panels, admin panels, comm center, and user profile. Currently there are two functional applications within DARTS, Mission Logging and KeepTrack. KeepTrack is exclusively developed by TK so really only mission logging is of concern to those reading this.

## Points of Contact
Space Delta 4 Combat Developments
* Scott Hubert, Director
* Andrew Pham
* Ray Kell

Discord: https://discord.gg/fAKtxj6P

## Tech Stack at a Glance: MERN

* React
* React Testing Library
* TypeScript
* Node.js
* Express
* MongoDB 
* Mongoose

# Getting Started: From Gaining Access to Staging

## 1. Downloads

1. Node.js
2. Git
3. Appgate: https://confluence.il2.dso.mil/pages/viewpage.action?spaceKey=P1&title=Platform+One+CNAP+AppGate+SDP+Client
4. Docker

Repository: https://code.il4.dso.mil/spacecamp/delta4/darts

If you don't have access to the il2 confluence linked above, have a 4cdt member add you via an Application Access Update Jira ticket.

## 2. Setting Up a Development Environment

GitLab can be accessed from 1l4 on  Appgate. If you do not have access to that tile in Appgate, have someone from 4CDT fill out the Application Access Update jira ticket, tell them your P1 SSO Account username and email. Once you have access to GitLab, have someone from 4CDT add you to the DARTs project as a dev.

help@dsop.io

https://code.il4.dso.mil/spacecamp/delta4/darts/instructions

1. JWT Utility
2. Backend
3. Frontend

## 3. Checking Out Stories

Now that you have a working dev env, you can check out a story to work on. Ask Andrew or the dev lead for a story assignment, he will try to ensure that your track of work will not conflict with others in progress.

The dev lead will link you to an issue or assign you to a track of work. He will explain the story in full if not reviewed during the sprint meeting. On each issue you should find the user story, acceptance criteria, designs, and commentary.

## 4. Development 

create and publish a new branch or git fetch and checkout your branch if you made one in gitlab

Implement code to pass the test.

Remember to switch driver navigator pairs if you are pairing and take breaks.

Ensure you are passing all of your tests by running "npm run unit:test"

You can run only one test suite by running "npm run unit:test TestSuiteName"

If the output is too long for you to see in the VS code terminal and you can't tell which tests are failing, run the command in a separate command prompt.

Check over the code coverage table from the test command to ensure all of the lines of code you wrote are tested. If not, write a test to cover the code.

## 5. Committing and Signing Code

You must be logged in to appgate and sign the commit with your cac to commit code: https://confluence.il2.dso.mil/display/P1MDOHD/HowTo+-+GitLab+-+Code+Signing+with+CAC

Once you've implemented the feature and tested the code, you can commit to the branch. A commit will run a hook that runs all tests and lints the code.

## 6. Pipelining and SCAs

Once your code has been committed to the remote branch, create a merge request from your branch to the development branch. Have a member of the combat devs team review the merge.

Once the code has been merged into dev, the pipeline will build, lint, test, and check the code. It's uncommon to see a build lint or testing failure here if the code passed those tests locally. If one of those fails, ask Andrew or Scott to re-run the test.

The primary challenge of pipelining is passing the software composition analysis. Once the unit tests are passing, the pipeline will run 4 software composition analysis tools: a sonarqube dependency check, fortify, sonarqube vulnerability check, and trufflehog. You can see details by accessing the respective app in appgate. So if sonarqube is failing you can go to the sonarqube tile in appgate, select the darts repo, and see the issues. If you don't have access to sonarqube you can request it here: https://jira.il2.dso.mil/servicedesk/customer/portal/73/create/419

1. Dependency checks fail when a package is out of date. It's possible that you haven't npm installed an update since your last push. Go to appgate and open sonarqube and navigate to the dependency project corresponding to the repo you just pushed to. Find the failing dependency and check update it to the latest version.

 - Note that the failing dependency may be a dependency of a dependency, check in the package lock to see if this is the case. If it is the case, you need to update the top level dependency that's failing, not necessarily the dependency sonarqube is flagging.

2. Fortify failures are rare. Requires case by case handling.

3. Sonarqube vulnerabilities typically identifies complexity issues. If a page is too "complex" refactor the functions into another file and import them to the original page.

4. Trufflehog typically identifies things that it believes are secrets, IDs or other strings the looks like a hash. This data typically only appears in mocks. Replace the mock data with something simpler.

## 7. Merging to Master and Staging

Once the pipeline on dev has passed a member of the combat devs team will merge to master once the dev branch is stable. The staging environment deploys automatically after the master pipeline passes, though it typically takes 5-10 minutes before the website updates.