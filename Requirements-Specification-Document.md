# SPEC-001: RFID-Based Student and Employee Management System for SAAS School Management Application

## Requirements

This section outlines the functional and non-functional requirements for the RFID-based student and employee management system to be integrated into the existing CodeIgniter 3 SAAS application. The system will map all RFID activities to the `logged_in_branch_id`, ensuring that the functionality works branch-wise.

### Functional Requirements (MoSCoW)

**Must Have:**
1. **RFID Tag Registration:**
   - Ability to register RFID tags for students and employees.
   - Each tag should be uniquely associated with a user in the system.
   - Mapping of RFID to `logged_in_branch_id` to ensure branch-specific operations.

2. **RFID-Based Recognition:**
   - When a student or employee scans their RFID tag, the system should recognize them in real time.
   - The system should verify the branch association (`logged_in_branch_id`) before accepting or rejecting the scan.

3. **Attendance Marking via RFID:**
   - Upon successful recognition, the system should automatically mark the user's attendance.
   - Attendance records should be stored in the database and be branch-specific.
   - Attendance status should be reflected in existing attendance reports.

4. **Access Control Based on Branch:**
   - The RFID system should only allow access to users within the branch that matches the `logged_in_branch_id`.
   - Unauthorized access should be denied, and the system should log these attempts.

**Should Have:**
1. **Real-Time Notifications:**
   - Notifications for students and employees when attendance is marked successfully via RFID (e.g., SMS or email).
   - Notifications for admins in case of unauthorized access attempts or system errors.

2. **RFID Usage Logging:**
   - The system should maintain logs of all RFID tag scans, including successful and failed scans, with timestamps and branch information.

**Could Have:**
1. **Integration with Existing Timetable System:**
   - Use RFID for tracking class entry and exit, comparing it to the timetable to determine late arrivals or early departures.
   
2. **Additional Use Cases:**
   - **Library Management:** RFID tags can be used for checking in/out books.
   - **Cafeteria or Store Management:** RFID can track purchases in school cafeterias or stores.
   - **Room Access Control:** RFID can be used for granting access to specific areas or rooms within the school based on role or branch.

**Won't Have:**
1. **Cross-Branch RFID Usage:**
   - The RFID system will not support recognizing users across multiple branches at this stage. Users will only be recognized in their assigned branch (`logged_in_branch_id`).
