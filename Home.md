Welcome to the GymSubProject327- wiki!

#** 1. Introduction**
## 1.1 Purpose
This document defines the software requirements for the Gym Subscription Management System (GSMS). It will support gym staff in managing members, subscriptions, routines, trainers, and member activity while improving operational efficiency and user experience.

## # 1.2 Intended Audience
- Gym owners/managers 
- Staff/receptionists
- Trainers - Members
- Development team 
- QA team
## 1.3 Intended Use
Managing membership details, tracking active/inactive members, subscription and package management, personalized workout routines, trainer recommendations, attendance, and progress tracking.
1.4 Product Scope
A web-based and optionally mobile-compatible system for centralized gym management, offering subscription, member progress, trainer assignment, and operational reporting modules.
1.5 Risk Definitions
Technical, operational, security, scope, and maintenance risks.


**## 2.1 User Classes and Characteristics**
Admin, Staff, Trainer, and Member with distinct access levels.
## 2.2 User Needs
Simplified member management, timely subscription renewal alerts, personalized workout and trainer assignment, member performance tracking, and secure and responsive access.
## 2.3 Operating Environment
Web application, compatible with modern browsers, Django/Flask or Node.js backend, React/Angular frontend, PostgreSQL/MySQL database.
## 2.4 Constraints
Max 5,000 concurrent users, data privacy compliance, operational response within 3 seconds.
## 2.5 Assumptions
Internet access at the gym, basic digital literacy, trainers update plans via templates.

# **3. Requirements**

## 3.1 Functional Requirements (User Story Format)
- As a Staff member, I want to register a new member with their personal and payment details, so I can manage memberships. Confirmation: The Member appears in the active members list after registration.
- As a Staff member, I want to track active and inactive members, so I can monitor subscriptions. Confirmation: Member status automatically updates based on subscription end date.
- As a Staff member, I want to assign a subscription package to a member, so their start and end dates are recorded. Confirmation: Subscription details saved and visible in the member’s profile.
- As a Staff member, I want to design personalized workout routines for members, so each member has a tailored plan. Confirmation: Routine successfully linked to member profile and is viewable by the member.
- As a Trainer, I want to see my assigned members and their workout plans, so I can track their progress. Confirmation: Assigned members and plans display on the trainer dashboard.
- As a Member, I want to view my subscription details, workout plan, and trainer, so I can follow my fitness journey. Confirmation: Dashboard displays up-to-date subscription, routine, and trainer info.
- As a Staff member, I want to generate reports on active/inactive members and revenue, so I can assess gym performance. Confirmation: Reports are generated and exported in PDF/Excel format.
- As a Member, I want to get notified before my subscription expires, so I can renew on time. Confirmation: Automated notification sent 5 days before expiry.
- As a Staff, I want to track member attendance history, so we can monitor gym usage. Confirmation: Attendance log updates daily with check-in data.
3.2 Non-Functional Requirements
Performance: - The system shall handle up to 5,000 concurrent users. - Average response time per operation shall not exceed 3 seconds.
Safety: - Regular backups every 24 hours. - Data recovery support within 1 business day.
Security: - Encrypted storage of personal and payment data. - Secure login with role-based access control. - Multi-factor authentication for admin and staff.
Quality: - User-friendly, mobile-responsive interface. - Availability of 99.5% uptime during operational hours. - System shall be maintainable with modular code for future updates.

![Sequence Diagram](https://github.com/user-attachments/assets/4400110d-ef05-48dd-aabb-de1e1b27e88e)
