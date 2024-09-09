# System Architecture for RFID-Based Student and Employee Management System

## Overview

The RFID system will be integrated into the existing CodeIgniter 3-based SAAS school management system. It will consist of hardware (RFID readers and tags), the application layer (CodeIgniter 3 module), and a database layer. This system will ensure that each action is tied to the specific branch (`logged_in_branch_id`) of the user.

## High-Level Architecture

### Components

1. **RFID Readers:**
   - RFID readers will be installed at strategic locations (e.g., entrances, classrooms, library, etc.).
   - They will communicate with the CodeIgniter backend via an API to transmit RFID tag information.

2. **CodeIgniter 3 Application:**
   - A new module will be developed to handle RFID requests, record attendance, and log access attempts.
   - This module will interact with existing user, attendance, and branch management systems.

3. **API Layer:**
   - The RFID readers will communicate with the backend through an API.
   - The API will handle RFID requests, tag validation, and attendance updates.

4. **Database Layer:**
   - New tables will be added to store RFID tag mappings and logs of usage.
   - Attendance records will be updated based on successful scans and mapped to the `logged_in_branch_id`.

## Diagram

Below is a PlantUML diagram illustrating how the components interact:

```plantuml
@startuml
actor "Student/Employee" as user
actor "RFID Reader" as reader

user --> reader: Scans RFID Tag
reader --> API: Send Tag Info

API --> DB: Validate Tag and Branch ID
DB --> API: Tag Validation Response

API --> App: Update Attendance (Branch-Specific)
API --> reader: Acknowledge Success/Failure
@enduml
