## Database Schema

### New Tables

1. **rfid_tags**
```sql
CREATE TABLE rfid_tags (
    id INT AUTO_INCREMENT PRIMARY KEY,
    tag_number VARCHAR(255) NOT NULL UNIQUE,
    user_id INT NOT NULL,
    branch_id INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (branch_id) REFERENCES branches(id) ON DELETE CASCADE
);

2. **rfid_logs**

CREATE TABLE rfid_logs (
    id INT AUTO_INCREMENT PRIMARY KEY,
    tag_number VARCHAR(255) NOT NULL,
    user_id INT NOT NULL,
    branch_id INT NOT NULL,
    scan_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('success', 'failure') NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (branch_id) REFERENCES branches(id) ON DELETE CASCADE
);


3. **attendance**

ALTER TABLE attendance 
ADD COLUMN rfid_tag_number VARCHAR(255) DEFAULT NULL, 
ADD COLUMN attendance_method ENUM('manual', 'rfid') DEFAULT 'manual';


Modifications to Existing Tables

1. **users**
No direct modifications to the users table, but it will be linked to the rfid_tags table through user_id.

-- No changes needed directly in users table, but ensure the foreign key is respected in rfid_tags table.
