# Tech Debt

## DARTS
### Documentation

Background: Self documenting code practices, unit tests, the repo wiki, and minimal in line comments are the primary means of code explanation.

Problem: The code often gets looked at by new developer unfamiliar with the codebase, this approach may be insufficient to explain the code.

Solution: Implement JS docs.

### App Modularity

Background: Applications developed for this platform need to be encapsulated with minimal interaction with the DARTS platform as a whole.

Problem: Currently any application that is added generates required modifications to the codebase in the admin panel, service desk, navigation, and overall DARTS user.

Solution: Dynamically generate these requirements based off of application data stored in the database when an application is added. Application specific admins should have a panel internal to their app. Users of each application should inherit properties from the overall DARTS user, not use the same collection.

### Standardize Notifications / Errors

Background: Notifications and errors are handled in a snackbar.

Problem: Each notification / error is a custom programmed snackbar for every use case. Many of these are similar enough to be handled by DARTs in a standard manner.

Solution: Create a snackbar that can be called from navigation for all apps.

### Standardize Component Styling

Background: Components are styled using a common theme that handles color palette. Otherwise each component is styled in line using the MUI 5 sx tag.

Problem: Some component designs such as dialogs can be standardized. As more apps are added, a lack of standardized component styling adds programming overhead.

Solution: Create a theme for standard components to implement a universal look.

## Mission Logging
### Components Lack Logical Organization

Background: Mission Logging is made up of 5 components that do not follow a logical hierarchical structure or localized division.

Problem: Working on Mission Logging gets confusing as one has to trace properties through many files. Since the organization is not logical, developers often have to click through multiple files to find states and calls.

Solution: Refactor mission logging with a logical file structure and design, update the documentation.

### Mission Logging Test Mocks Failing

Background: Mission Logging tests are currently being skipped.

Problem: Mocks fail to render page in testing despite aligning with what is given to the frontend in networking.

Solution: Debug.

## Navigation
### App Data Modular Design

Background: AppData is an object that holds information about DARTs apps. It populates the homepage and sidebar.

Problem: AppData was created before any apps were present and stores some unnecessary information. It's also a static object in the frontend that needs to be changed with every additional app.

Solution: Refactor AppData to be pulled from the database.

## Com Center
### Inefficient API Call in Feedback

Background: Feedback cards currently all perform an API call on load.

Problem: If there are large amounts of feedback cards, this will lead to a huge amount of API calls.

Solution: Bundle all of these calls into one.

## Backend
### Standardize Permissions Checking

Background: In the backend, each route that requires elevated permissions does a specialized permissions check.

Problem: Permissions checking should be standardized at least by app so that we aren't reprogramming it every time.

Solution: Create a permissions checking function.

## Database
### Cascade Sanitize Database for Delete Operations

Background: Deleting database entries leaves behind dirty data.

Problem: Some frontend page loads are dependent on grabbing data from related collections. If there is data that no longer exists from deleted entries but is still being referenced, this could cause an app crash.

Solution: Have any delete routes cascade a delete for all related entries in all collections.