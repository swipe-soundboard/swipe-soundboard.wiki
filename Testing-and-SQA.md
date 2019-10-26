# Testing and SQA

Our test plan is built in to our workflow. Check it out.

# Change Workflow
For a change to be merged into master, it must meet three minimum requirements:
1. It passes the CI build
2. At least one person reviews it and accepts the changes
3. No merge conflicts

With that in mind, here are the general process for adding a new feature or fixing a bug. (They may be adjusted as needed)
- Make sure you have the latest code from the master branch
- From there, checkout a new branch for your feature/bug fix
  - Make changes
  - Commit changes
- Open a pull request on Github
  - Request a review from one or more members of the organization
  - If the reviewer accepts the changes and the CI build passes, merge the pull request and delete the branch
  - If the reviewer requests changes and/or the CI build fails and/or there are merge conflicts, make the necessary changes. Then merge it into master and delete the branch.

# Testing
We use the JUnit testing framework where we can (which will run on our CI system)

Many of the features of our app will be UI flow (clicking, sounds playing, navigation, etc). Testing these features can be automated to a degree using things like Expresso, robot framework, appium, etc. However, the features of our app are few enough that setting up such automated testing would not give us enough value to be worth the work. Therefore, we will test these kinds of things manually as often as needed.

# Defect/Feature Management

Defects and features should be addressed in the most effective way possible. If opening an issue on Github is the best way to go, do it. If slacking the team is better, do that. If setting up a time to meet up and discuss it in person or over Zoom is better, do that. If just fixing the issue yourself and the opening a PR for it is the best way, then do that.
