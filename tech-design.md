# DARTS Technical Design Document

Author: Andrew Pham and Ray Kell

## Document Organization
1. Overview
2. SITREP
3. Modules Overview
4. Stack and Component Diagram
5. Entity Relationship Diagram
6. Flow Diagram
7. System Architecture Diatram
8. Module Descriptions
9. Testing
10. Styling
Appendix: Mission Logging
Appendix: Comm Center
Appendix: Admin Panel

## 1. Overview
DARTS is a Space Force Delta 4 platform that hosts other applications on IL4. The DARTS platform should allow for supra coders to program and applications to the platform.

## 2. SITREP
DARTS is currently applying for its certificate to field and working to complete the tasks in SD Elements. The DARTS structure and Mission Logging application have been built to near completion.

## 3. Modules Overview
   DARTS
      Navigation
      Account Management
      Admin Panel
      Comm Center
   Hosted Applications
      Mission Logging
      Keep Track Space
 
## 4. Stack and Component Diagram

![](https://github.com/Space-Delta-4/supreme-funicular/blob/main/StackAndComponentDiagram.png?raw=true)

## 5. Entity Relationship Diagram

![](https://github.com/Space-Delta-4/supreme-funicular/blob/main/entity_diagram.drawio.png?raw=true)

## 6. Flow Diagram

![](https://raw.githubusercontent.com/Space-Delta-4/supreme-funicular/main/DartsFlowDiagram.png)

## 7. System Architecture Diagram

![](https://github.com/Space-Delta-4/supreme-funicular/blob/main/DARTS_system_architecture.drawio.png?raw=true)

## 8. Module Descriptions
   DARTS
      Navigation
      Account Management
      Admin Panel
      Comm Center
   Hosted Applications
      Mission Logging
      Keep Track Space

Navigation: Contains the top/side bars and shows the application to the user. Also dictates which apps are displayed on the homepage.

Account Management: Allows the user to change personal settings.

Admin Panel: For developer Super Admins to make changes to the database such as adding organizations or application admin permissions.

Comm Center: Has two parts, feedback and service desk. Feedback works like reddit where suggestions for the application can be voted / commented on. Service desk creates tickets and forwards tickets to the correct admin for action.

Mission Logging: This app allows for the creation, editing, and review of mission logs for each ops center.

Keep Track Space: This application is an orbital analysis and astrodynamics software maintained by fellow Supra Coder, Theodore Kruczek. It is a completely encapsulated app with no external dependence.

## 9. Testing
End to End: Cypress
Unit: Jest and React Testing Library, 80% code coverage required

## 10. Styling
Component Library: Material UI
Color Palette: Astro Space UXDS

# Appendix: Mission Logging

## Requirements: 
1.	Admins can create and edit log templates
2.	Admins can edit and delete log entries
3.	Users can add log events and view logs from other users
4.	Users can request creation of a log template
5.	Users can search for logs by header value
6.	Users can filter logs by Ops Center
7.	Users can sort logs by header value

## Use Cases Diagram:
 ![](https://github.com/Space-Delta-4/supreme-funicular/blob/main/MLUseCaseDiagram.png?raw=true)
## Component Diagram:
 ![](https://github.com/Space-Delta-4/supreme-funicular/blob/main/MLComponentDiagram.png?raw=true)
# Appendix: Comm Center

## Feedback

### Requirements: 
1.	Users can submit feedback items such as recommendations for service improvements
2.	Users can view feedback items created by other users and vote on an item’s helpfulness
3.	Users can comment on feedback items

## Service Desk

### Requirements:
1.	Users can submit tickets to resolve issues
2.	Admins can view tickets submitted by users and take corrective action
3.	Ticket activity is tracked through timestamped ticket replies

### Use Cases:
 ![](https://github.com/Space-Delta-4/supreme-funicular/blob/main/ServiceDeskUseCaseDiagram.png?raw=true)
### Component Diagram:
 ![](https://github.com/Space-Delta-4/supreme-funicular/blob/main/ServiceDeskComponentDiagram.png?raw=true)

# Appendix: Admin Panel

## Requirements:
1.	Super Admins can assign super admin privileges to other users
2.	Super Admins can add Deltas to the database
3.	Super Admins can add Ops Centers to the database
4.	Mission Log Admins can assign mission log roles to users

## Component Diagram:
 ![](https://github.com/Space-Delta-4/supreme-funicular/blob/main/AdminPanelComponentDiagram.png?raw=true)
