# Lab 11: Hospital Triage Database Design

Schema for an emergency department triage system modeled on the Canadian Triage and Acuity Scale (CTAS). A patient arrives, a staff member registers a triage visit and assigns a CTAS priority level, the level can be revised over time with a full audit trail, and the injuries involved in the visit are classified against a fixed catalog of injury types.

## Entities

- **staff**: employees who register visits and apply triage decisions. Stores identity (full name, email, password hash for application login), a role taken from a fixed set of values, and a creation timestamp.
- **patients**: people receiving care. The table is provided by the health department, holding health card holder info. Stores identity and contact data (full name, health card number, date of birth, phone) plus clinical context (allergies, medical notes).
- **visits**: one emergency visit per patient. Stores the CTAS level assigned at triage, the staff member who registered it, a short visit code, an optional pain rating, a workflow status, timestamps from registration to closure, and treatment notes.
- **priorities**: catalog of the five CTAS levels. Stores the level number, its name, and the target assessment time in minutes (level 1 is immediate, level 5 allows up to 120 minutes).
- **level_changes**: audit trail of triage revisions. Stores which visit was changed, which staff member made the change, the old and new CTAS levels, and when it happened.
- **injury_types**: fixed catalog of injury classifications (for example fracture, burn, laceration). Stores a unique name.
- **visit_injuries**: junction table that resolves the many to many relationship between visits and injury types.

## Attributes

### staff
| Column | Type | Constraints | Description |
|---|---|---|---|
| staff_id | INT | PRIMARY KEY, AUTO_INCREMENT | Surrogate identifier |
| full_name | VARCHAR(100) | NOT NULL | Employee name |
| email | VARCHAR(255) | NOT NULL, UNIQUE | Login identifier, unique per employee |
| password_hash | VARCHAR(255) | NOT NULL | Hashed credential, never stored in plain text |
| role | ENUM('nurse', 'physician', 'admin') | NOT NULL | Function in the department |
| created_at | TIMESTAMP | NOT NULL | When the record was created |

### patients
| Column | Type | Constraints | Description |
|---|---|---|---|
| patient_id | INT | PRIMARY KEY, AUTO_INCREMENT | Surrogate identifier |
| health_card_number | VARCHAR(20) | NULL, UNIQUE | Optional: walk in patients can register without one; unique when present |
| full_name | VARCHAR(100) | NOT NULL | Patient name |
| date_of_birth | DATE | NOT NULL | Birth date |
| phone | VARCHAR(20) | NULL | Contact number |
| allergies | VARCHAR(255) | NULL | Known allergies |
| medical_notes | TEXT | NULL | Free form clinical background |
| created_at | TIMESTAMP | NOT NULL | When the record was created |

### priorities
| Column | Type | Constraints | Description |
|---|---|---|---|
| ctas_level | TINYINT | PRIMARY KEY | Natural key, values 1 through 5 |
| name | VARCHAR(30) | NOT NULL, UNIQUE | Level name (for example Resuscitation, Non urgent) |
| target_minutes | INT | NOT NULL | Maximum recommended wait before physician assessment |

### visits
| Column | Type | Constraints | Description |
|---|---|---|---|
| visit_id | INT | PRIMARY KEY, AUTO_INCREMENT | Surrogate identifier |
| ctas_level | TINYINT | NOT NULL, FOREIGN KEY → priorities(ctas_level) | Current triage level |
| patient_id | INT | NOT NULL, FOREIGN KEY → patients(patient_id) | The patient being treated |
| added_by | INT | NOT NULL, FOREIGN KEY → staff(staff_id) | Staff member who registered the visit |
| code | CHAR(3) | NOT NULL | Short three character code identifying the visit |
| pain_level | TINYINT | NULL | Optional pain rating recorded at intake |
| status | ENUM('active', 'in_progress', 'inactive') | NOT NULL | Current workflow state |
| registered_at | TIMESTAMP | NOT NULL | When the visit was registered |
| closed_at | TIMESTAMP | NULL | Stays NULL while the visit is open |
| treatment_notes | TEXT | NULL | Free form notes on treatment given |

### level_changes
| Column | Type | Constraints | Description |
|---|---|---|---|
| change_id | INT | PRIMARY KEY, AUTO_INCREMENT | Surrogate identifier |
| visit_id | INT | NOT NULL, FOREIGN KEY → visits(visit_id) | Visit whose level changed |
| staff_id | INT | NOT NULL, FOREIGN KEY → staff(staff_id) | Staff member who performed the change |
| old_level | TINYINT | NOT NULL, FOREIGN KEY → priorities(ctas_level) | Level before the change |
| new_level | TINYINT | NOT NULL, FOREIGN KEY → priorities(ctas_level) | Level after the change |
| changed_at | TIMESTAMP | NOT NULL | When the change happened |

### injury_types
| Column | Type | Constraints | Description |
|---|---|---|---|
| injury_type_id | INT | PRIMARY KEY, AUTO_INCREMENT | Surrogate identifier |
| name | VARCHAR(30) | NOT NULL, UNIQUE | Injury classification name |

### visit_injuries
| Column | Type | Constraints | Description |
|---|---|---|---|
| visit_id | INT | PRIMARY KEY (composite), FOREIGN KEY → visits(visit_id) | Visit involved |
| injury_type_id | INT | PRIMARY KEY (composite), FOREIGN KEY → injury_types(injury_type_id) | Injury classified on the visit |

The composite primary key prevents recording the same injury type twice for one visit.

## Relationships

| Relationship | Cardinality | Meaning |
|---|---|---|
| priorities → visits (visits.ctas_level) | One to many (1:N) | Each visit has exactly one CTAS level; a level applies to many visits |
| patients → visits (visits.patient_id) | One to many (1:N) | A patient can have many visits over time; each visit belongs to one patient |
| staff → visits (visits.added_by) | One to many (1:N) | A staff member can register many visits; each visit is registered by one staff member |
| visits → level_changes (level_changes.visit_id) | One to many (1:N) | A visit can have its level revised many times |
| staff → level_changes (level_changes.staff_id) | One to many (1:N) | A staff member can perform many level changes |
| priorities → level_changes (old_level and new_level) | One to many (1:N), two foreign keys | Each change references both the previous and the new CTAS level |
| visits ↔ injury_types via visit_injuries | Many to many (M:N) | A visit can involve several injury types and an injury type can appear in many visits; the junction table resolves this |

## Design notes

- `ctas_level` is a natural primary key (the CTAS scale is fixed at five levels) rather than a surrogate id.
- `level_changes` stores both `old_level` and `new_level` as foreign keys into `priorities`, so every recorded change stays valid against the scale.
- UNIQUE indexes on `staff.email`, `patients.health_card_number`, `injury_types.name`, and `priorities.name` prevent duplicate identity records. In MySQL a UNIQUE index permits multiple NULLs, which is what allows several walk in patients without a health card.
- `visits.status` advances from `active` to `in_progress` to `inactive`, and `closed_at` remains NULL until the visit is marked inactive.
- `pain_level` follows the standard 0 to 10 rating convention; range validation happens at the application level, so the column itself stays a plain TINYINT.

## ERD

![Database Schema](schema.png)
