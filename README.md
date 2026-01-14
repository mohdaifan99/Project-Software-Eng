# Functional Requirements

## 1. User Registration
- The system shall allow users to register by providing their:
  - Full name  
  - Age  
  - Sport type  
  - Email address  
  - Contact number  

## 2. Player Profile Management
- The system shall allow players or administrators to update player profiles, including:
  - Full name  
  - Age  
  - Sport type  
  - Medical notes  

## 3. Team Creation and Management
- The system shall allow administrators and coaches to create, edit, and manage teams.

## 4. Coach Assignment
- The system shall allow administrators to assign coaches to teams or individual players.

## 5. Performance Metrics Logging
- The system shall allow coaches to log player performance metrics such as:
  - Speed  
  - Stamina  
  - Accuracy  
  - Match scores  

## 6. Player Availability Tracking
- The system shall allow coaches to update and track player availability status:
  - Available  
  - Injured  
  - Suspended  

## 7. Training Session Scheduling
- The system shall allow coaches to schedule training sessions with:
  - Date  
  - Time  
  - Objectives  
  - Attendance tracking  

## 8. Tournament Management
- The system shall allow administrators to create and manage tournaments, including:
  - Name  
  - Date  
  - Venue  
  - Participating teams  

## 9. Match Result Recording
- The system shall allow coaches or administrators to record match results, including:
  - Scores  
  - Winning team  
  - MVP  

## 10. Performance Report Generation
- The system shall allow users to generate performance reports in:
  - PDF format  
  - CSV format  
- Reports can be generated for players or teams over custom time periods.

## 11. Automated Notifications
- The system shall send automated notifications via:
  - Email  
  - SMS  
- Notifications are for:
  - Upcoming matches  
  - Training sessions  
  - Important updates

 ## 12.	Role-Based Access Control.
- The system shall provide role-based access control with the following roles:
- Admin (full system access).
- Coach (manage assigned teams and players).
- Player (view own profile and performance data).

## 13.	Data Export and Backup.
- The system shall allow administrators to export and securely back up all academy data.
 

# Non Functional Requirements
## 1.	Performance:
  - Dashboards must load in under 2 seconds with ≤100 users.

## 2.	Security:
  - All personal and health data must be encrypted (in transit and at rest).

## 3.	Usability:
  - Coaches with no tech background can log performance in ≤5 minutes.

## 4.	Reliability:
  - System must be available 99.5% of the time during the sports season.

## 5.	Scalability:
  - Support up to 1,000 players and 50 coaches without slowdown.

## 6.	Compatibility:
  - Works on Chrome, Firefox, Edge, and mobile phones.
