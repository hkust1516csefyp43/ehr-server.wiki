## Tips on making changes to the schema
- Use `text` instead of `character(n)` for performance reason
- Considering usering `smallint` when possible
- Storage size of `twtz` < Storage size of `date` + `timez`, although it is not always a good idea
- Use `boolean` to store boolean
	- `TRUE` == `true` == `t` == `yes` == `on` == `1` == `y` 
	- `FALSE` == `false` == `f` == `no` == `off` == `0` == `n` 
- `json` is a valid datatype, use if only when absolutely necessary
- Avoid array in pgsql, use more tables instead
	- Easy to fall into performance issue
	
## Data Types

| Data type                                                                                                   | Value                                                  |
|-------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| TEXT                                                                                                        | Any string                                             |
| [smallint](http://www.postgresql.org/docs/current/static/datatype-numeric.html)                             | 2 byte of -32768 to +32767                             |
| [integer](http://www.postgresql.org/docs/current/static/datatype-numeric.html)                              | 4 byte of -2147483648 to +2147483647                   |
| [bigint](http://www.postgresql.org/docs/current/static/datatype-numeric.html)                               | 8 byte of -9223372036854775808 to +9223372036854775807 |
| [real](http://www.postgresql.org/docs/current/static/datatype-numeric.html)                                 | 8 byte of -9223372036854775808 to +9223372036854775807 |
| [double precision](http://www.postgresql.org/docs/current/static/datatype-numeric.html)                     | 8 byte of -9223372036854775808 to +9223372036854775807 |
| [boolean](http://www.postgresql.org/docs/current/static/datatype-boolean.html)                              | 1 byte of `true` or `false`                            |
| [date](http://www.postgresql.org/docs/current/static/datatype-datetime.html)                                | 4 byte of                                              |
| [timestamp without time zone (twotz)](http://www.postgresql.org/docs/current/static/datatype-datetime.html) | time                                                   |
| [timestamp with time zone (twtz)](http://www.postgresql.org/docs/current/static/datatype-datetime.html)     | time with timezone                                     |

## Explaination of each table

### `1. Countries`
- Store information of a "country"

| Column              | Data Type  | Nullable | PK  | FK | Remark |
|---------------------|------------|----------|-----|----|--------|
| country_id          | TEXT       | No       | Yes |    |        |
| english_name        | TEXT       | No       |     |    |        |
| native_name         | TEXT       | Yes      |     |    |        |
| phone_country_code  | SMALLINT   | Yes      |     |    |        |
| phone_number_syntax | TEXT       | Yes      |     |    |        |
| create_timestamp    | twtz       | No       |     |    |        |

### `2. Slums`
- Store information of a "slum"

| Column       | Data Type  | Nullable | PK  | FK | Remark           |
|--------------|------------|----------|-----|----|------------------|
| slum_id      | TEXT       | No       | Yes |    |                  |
| active       | BOOLEAN    | No       |     |    | Default = `true` |
| english_name | TEXT       | No       |     |    |                  |
| native_name  | TEXT       | Yes      |     |    |                  |
| latitude     | real       | Yes      |     |    |                  |
| longitude    | real       | Yes      |     |    |                  |
| country_id   | TEXT       | Yes      |     |    |                  |
| last_visit   | twtz       | Yes      |     |    |                  |

### `3. Relationships`
- Define relationships between patients

| Column               | Data Type | Nullable | PK  | FK                                       | Remark                                       |
|----------------------|-----------|----------|-----|------------------------------------------|----------------------------------------------|
| relationship_id      | TEXT      | No       | Yes |                                          |                                              |
| patient_1_id         | TEXT      | No       |     | `Patients.patient_id`                    |                                              |
| patient_2_id         | TEXT      | No       |     | `Patients.patient_id`                    |                                              |
| relationship_type_id | TEXT      | Yes      |     | `RelationshipTypes.relationship_type_id` | Patient 1 is patient 2's (Relationship Type) |
| create_timestamp     | twtz      | No       |     |                                          |                                              |

### `4. RelationshipTypes`

| Column               | Data Type | Nullable | PK  | FK | Remark                                        |
|----------------------|-----------|----------|-----|----|-----------------------------------------------|
| relationship_type_id | TEXT      | No       | Yes |    |                                               |
| description          | TEXT      | No       |     |    | e.g. "Son", "Mother", "Father", "Friend", etc |

### `5. Genders`

| Column    | Data Type | Nullable | PK  | FK | Remark |
|-----------|-----------|----------|-----|----|--------|
| gender_id | TEXT      | No       | Yes |    |        |
| gender    | TEXT      | No       |     |    |        |

### `6. Patients`
- (It is pretty self-explanatory)

| Column           | Data Type | Nullable | PK  | FK                     | Remark                                   |
|------------------|-----------|----------|-----|------------------------|------------------------------------------|
| patient_id       | TEXT      | No       | Yes |                        |                                          |
| honorific        | TEXT      | Yes      |     |                        |                                          |
| first_name       | TEXT      | No       |     |                        |                                          |
| middle_name      | TEXT      | Yes      |     |                        |                                          |
| last_name        | TEXT      | Yes      |     |                        |                                          |
| phone_country_id | TEXT      | Yes      |     | `Countries.country_id` |                                          |
| phone_number     | BIGINT    | Yes      |     |                        |                                          |
| address          | TEXT      | Yes      |     |                        |                                          |
| email            | TEXT      | Yes      |     |                        |                                          |
| birth_year       | INTEGER   | Yes      |     |                        | Patient can don't know their birth year  |
| birth_month      | INTEGER   | Yes      |     |                        | Patient can don't know their birth month |
| birth_date       | INTEGER   | Yes      |     |                        | Patient can don't know their birth date  |
| gender_id        | TEXT      | Yes      |     |                        |                                          |
| photo_id         | TEXT      | Yes      |     |                        |                                          |
| slum_id          | TEXT      | Yes      |     |                        |                                          |
| blood_type       | TEXT      | Yes      |     |                        |                                          |
| create_timestamp |           | No       |     |                        |                                          |
| last_seen        |           | No       |     |                        |                                          |

### `7. Users`

| Column             | Data Type  | Nullable | PK  | FK                     | Remark |
|--------------------|------------|----------|-----|------------------------|--------|
| user_id            | TEXT       | No       | Yes |                        |        |
| honorific          | TEXT       | Yes      |     |                        |        |
| first_name         | TEXT       | No       |     |                        |        |
| middle_name        | TEXT       | Yes      |     |                        |        |
| last_name          | TEXT       | Yes      |     |                        |        |
| phone_country_id   | TEXT       | Yes      |     | `Countries.country_id` |        |
| phone_number       | BIGINT     | Yes      |     |                        |        |
| photo_id           | TEXT       | Yes      |     |                        |        |
| address            | TEXT       | Yes      |     |                        |        |
| email              | TEXT       | No       |     |                        |        |
| gender_id          | TEXT       | Yes      |     | `Genders.gender_id`    |        |
| salt               | TEXT       | No       |     |                        |        |
| processed_password | TEXT       | No       |     |                        |        |
| birth_year         | INTEGER    | Yes      |     |                        |        |
| birth_month        | INTEGER    | Yes      |     |                        |        |
| birth_date         | INTEGER    | Yes      |     |                        |        |
| role_id            | TEXT       | No       |     | `Roles.role_id`        |        |
| create_timestamp   | twtz       | No       |     |                        |        |
| last_seen          | twtz       | No       |     |                        |        |

### `8. Comments`

| Column           | Data Type | Nullable | PK  | FK              | Remark |
|------------------|-----------|----------|-----|-----------------|--------|
| comment_id       | TEXT      | No       | Yes |                 |        |
| user_id          | TEXT      | No       |     | `Users.user_id` |        |
| comment          | TEXT      | No       |     |                 |        |
| create_timestamp | twtz      | No       |     |                 |        |
| visit_id         | TEXT      | No       |     |                 |        |

### `9. Visits`

| Column          | Data Type | Nullable | PK  | FK                              | Remark |
|-----------------|-----------|----------|-----|---------------------------------|--------|
| visit_id        | TEXT      | No       | Yes |                                 |        |
| triage_id       | TEXT      | Yes      |     | `Traiges.triage_id`             |        |
| consultation_id | TEXT      | Yes      |     | `Consultations.consultation_id` |        |
| pharmacy_id     | TEXT      | Yes      |     | `Pharmacies.pharmacy_id`        |        |
| patient_id      | TEXT      | No       |     | `Patients.patient_id`           |        |
| date            | date      | No       |     |                                 |        |
| tag_number      | SMALLINT  | Yes      |     |                                 |        |
| next_station    | SMALLINT  | No       |     |                                 |        |

### `10. Triages`

| Column                   | Data Type | Nullable | PK  | FK              | Remark                                                        |
|--------------------------|-----------|----------|-----|-----------------|---------------------------------------------------------------|
| triage_id                | TEXT      | No       | Yes |                 |                                                               |
| user_id                  | TEXT      | No       |     | `Users.user_id` |                                                               |
| start_time               | twtz      | No       |     |                 |                                                               |
| end_time                 | twtz      | No       |     |                 |                                                               |
| diastolic                | SMALLINT  | Yes      |     |                 |                                                               |
| systolic                 | SMALLINT  | Yes      |     |                 |                                                               |
| heart_rate               | SMALLINT  | Yes      |     |                 |                                                               |
| weight                   | REAL      | Yes      |     |                 | In kg                                                         |
| height                   | REAL      | Yes      |     |                 | In m                                                          |
| temperature              | REAL      | Yes      |     |                 | In celsius                                                    |
| spo2                     | SMALLINT  | Yes      |     |                 | In %                                                          |
| martial_status           | SMALLINT  | Yes      |     |                 | 0 == never married, +1 = married, -1 = married, divorced, etc |
| raspiratory_rate         | SMALLINT  | Yes      |     |                 | How many beats/minute                                         |
| last_deworming_date      | DATE      | Yes      |     |                 |                                                               |
| currently_pregnant       | SMALLINT  | Yes      |     |                 | How many child(ren) you are currently carrying (0..N)         |
| currently_breast_feeding | BOOLEAN   | Yes      |     |                 |                                                               |
| amount_of_child          | SMALLINT  | Yes      |     |                 |                                                               |
| amount_of_miscarriage    | SMALLINT  | Yes      |     |                 |                                                               |
| amount_of_abortion       | SMALLINT  | Yes      |     |                 |                                                               |
| last_menstrual_period    | DATE      | Yes      |     |                 |                                                               |

### `11. Consultations`

| Column            | Data Type | Nullable | PK  | FK                              | Remark                                        |
|-------------------|-----------|----------|-----|---------------------------------|-----------------------------------------------|
| consultation_id   | TEXT      | No       | Yes |                                 |                                               |
| user_id           | TEXT      | No       |     | `Users.user_id`                 |                                               |
| start_time        | twtz      | No       |     |                                 |                                               |
| end_time          | twtz      | No       |     |                                 |                                               |
| medication_remark | TEXT      | Yes      |     |                                 | The remark session O2O is currently using -_- |
| diagnosis_id      | TEXT      | Yes      |     | `Diagnoses.diagnosis_id`        |                                               |
| perscription_id   | TEXT      | Yes      |     | `Perscriptions.perscription_id` |                                               |

### `12. Pharmacies`

| Column      | Data Type | Nullable | PK  | FK              | Remark |
|-------------|-----------|----------|-----|-----------------|--------|
| pharmacy_id | TEXT      | No       | Yes |                 |        |
| user_id     | TEXT      | No       |     | `Users.user_id` |        |
| start_time  | twtz      | No       |     |                 |        |
| end_time    | twtz      | No       |     |                 |        |

### `13. Roles`

| Column               | Data Type | Nullable | PK  | FK | Remark |
|----------------------|-----------|----------|-----|-----|--------|
| role_id              | TEXT      | No       | Yes |    |        |
| get_patient          | BOOLEAN   |          |     |    |        |
| add_patient          | BOOLEAN   |          |     |    |        |
| edit_patient         | BOOLEAN   |          |     |    |        |
| delete_patient       | BOOLEAN   |          |     |    |        |
| add_inventory        | BOOLEAN   |          |     |    |        |
| get_inventory        | BOOLEAN   |          |     |    |        |
| edit_inventory       | BOOLEAN   |          |     |    |        |
| delete_inventory     | BOOLEAN   |          |     |    |        |
| add_inventory_update | BOOLEAN   |          |     |    |        |
|                      | BOOLEAN   |          |     |    |        |

### `14. Tokens`

| Column           | Data Type | Nullable | PK  | FK              | Remark                        |
|------------------|-----------|----------|-----|-----------------|-------------------------------|
| token            | TEXT      | No       | Yes |                 |                               |
| user_id          | TEXT      |          |     | `Users.user_id` |                               |
| expiry_timestamp | twtz      |          |     |                 |                               |
| device_id        | TEXT      |          |     |                 |                               |
| access_token     | BOOLEAN   |          |     |                 | Is this token an access token |

### `15. Inventories`

| Column         | Data Type | Nullable | PK  | FK                          | Remark                                                                         |
|----------------|-----------|----------|-----|-----------------------------|--------------------------------------------------------------------------------|
| inventory_id   | TEXT      | No       | Yes |                             |                                                                                |
| name           | TEXT      | No       |     |                             |                                                                                |
| batch_number   | TEXT      | Yes      |     |                             |                                                                                |
| barcode_number | TEXT      | Yes      |     |                             |                                                                                |
| expiry_date    | twtz      | Yes      |     |                             | Cause some may come with an exact exipry time -_-  <br> Null >> no expiry date |
| medication_id  | TEXT      | Yes      |     | `Medications.medication_id` |                                                                                |

### `16. InventoryUpdates`

| Column              | Data Type | Nullable | PK  | FK                          | Remark |
|---------------------|-----------|----------|-----|-----------------------------|--------|
| inventory_update_id | TEXT      | No       | Yes |                             |        |
| inventory_id        | TEXT      | No       |     | `Inventories.inventory_id`  |        |
| user_id             | TEXT      | No       |     | `Users.user_id`             |        |
| new_value           | INTEGER   | No       |     |                             |        |
| create_timestamp    | twtz      | No       |     |                             |        |
| remark              | TEXT      | Yes      |     |                             |        |
| receipt_id          | TEXT      | Yes      |     | `Receipts.reciept_id`       |        |


### `17. Medications`

| Column        | Data Type | Nullable | PK  | FK                       | Remark |
|---------------|-----------|----------|-----|--------------------------|--------|
| medication_id | TEXT      | No       | Yes |                          |        |
| name          | TEXT      |          |     |                          |        |
| usage         |           |          |     |                          |        |
| form          |           |          |     |                          |        |
| concentration |           |          |     |                          |        |
| webmd_url     | TEXT      |          |     |                          |        |
| diagnosis_id  | TEXT      |          |     | `Diagnoses.diagnosis_id` |        |

### `18. Receipts`

| Column           | Data Type | Nullable | PK  | FK              | Remark                |
|------------------|-----------|----------|-----|-----------------|-----------------------|
| receipt_id       | TEXT      | No       | Yes |                 | Is also the file name |
| user_id          | TEXT      |          |     | `Users.user_id` |                       |
| create_timestamp | twtz      |          |     |                 |                       |
| remark           | TEXT      |          |     |                 |                       |

### `19. Diagnoses`

| Column       | Data Type | Nullable | PK  | FK | Remark |
|--------------|-----------|----------|-----|----|--------|
| diagnosis_id | TEXT      | No       | Yes |    |        |


### `20. DiagnosisHistories`

| Column               | Data Type | Nullable | PK  | FK | Remark |
|----------------------|-----------|----------|-----|----|--------|
| diagnosis_history_id | TEXT      | No       | Yes |    |        |

### `21. Chief_complains`

| Column            | Data Type | Nullable | PK  | FK | Remark |
|-------------------|-----------|----------|-----|----|--------|
| chief_complain_id | TEXT      | No       | Yes |    |        |
| name              | TEXT      |          |     |    |        |

### `22. ChiefComplainsVsDiagnoses`

| Column            | Data Type | Nullable | PK  | FK                                 | Remark |
|-------------------|-----------|----------|-----|------------------------------------|--------|
| ccd_id            | TEXT      | No       | Yes |                                    |        |
| chief_complain_id | TEXT      |          |     | `ChiefComplains.chief_complain_id` |        |
| diagnosis_id      | TEXT      |          |     | `Diagnoses.diagnosis_id`           |        |

### `23. BlockedDevices`

| Column            | Data Type                | Nullable | PK  | FK              | Remark                            |
|-------------------|--------------------------|----------|-----|-----------------|-----------------------------------|
| blocked_device_id | TEXT                     | No       | Yes |                 | the device_id                     |
| victim_id         | TEXT                     |          |     | `Users.user_id` | The account this device was using |
| user_id           | TEXT                     |          |     | `Users.user_id` | The user who blocked this device  |
| create_timestamp  | twtz                     |          |     |                 |                                   |

### `24. Perscriptions`

| Column          | Data Type | Nullable | PK  | FK                          | Remark |
|-----------------|-----------|----------|-----|-----------------------------|--------|
| perscription_id | TEXT      | No       | Yes |                             |        |
| medication_id   | TEXT      | No       |     | `Medications.medication_id` |        |
| frequency       |           |          |     |                             |        |
| dosage          |           |          |     |                             |        |
| duration        |           |          |     |                             |        |
| remark          | TEXT      | Yes      |     |                             |        |

## SQL for creating tables (v2.0)
```sql
(INSERT the whole thing from vertabelo to here)
```

## SQL for inserting static values
```sql
//Insert role admin
//Insert countries
```

## SQL for inserting One-2-One specific values
```sql
//Create other roles
//Insert slums 
//Create admin user
//Insert chief complains
//Insert diagnosis
```