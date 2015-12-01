## Tips on making changes to the schema
- Use `text` instead of `character(n)` for performance reason
- Considering usering `smallint` when possible
- Storage size of `timestampz` < Storage size of `date` + `timez`, although it is not always a good idea
- Use `boolean` to store boolean
	- `TRUE` == `true` == `t` == `yes` == `on` == `1` == `y` 
	- `FALSE` == `false` == `f` == `no` == `off` == `0` == `n` 
- `json` is a valid datatype, use if only when absolutely necessary
- Avoid array in pgsql, use more tables instead
	- Easy to fall into performance issue
	
## Data Types

| Data type                                                                               | Value                                                  |
|-----------------------------------------------------------------------------------------|--------------------------------------------------------|
| text                                                                                    | Any string                                             |
| [smallint](http://www.postgresql.org/docs/current/static/datatype-numeric.html)         | 2 byte of -32768 to +32767                             |
| [integer](http://www.postgresql.org/docs/current/static/datatype-numeric.html)          | 4 byte of -2147483648 to +2147483647                   |
| [bigint](http://www.postgresql.org/docs/current/static/datatype-numeric.html)           | 8 byte of -9223372036854775808 to +9223372036854775807 |
| [real](http://www.postgresql.org/docs/current/static/datatype-numeric.html)             | 8 byte of -9223372036854775808 to +9223372036854775807 |
| [double precision](http://www.postgresql.org/docs/current/static/datatype-numeric.html) | 8 byte of -9223372036854775808 to +9223372036854775807 |
| [boolean](http://www.postgresql.org/docs/current/static/datatype-boolean.html)          | 1 byte of `true` or `false`                            |
| [date](http://www.postgresql.org/docs/current/static/datatype-datetime.html)            | 4 byte of                                              |
| [timestamp](http://www.postgresql.org/docs/current/static/datatype-datetime.html)       | time                                                   |
| [timestampz](http://www.postgresql.org/docs/current/static/datatype-datetime.html)      | time with timezone                                     |

## Explaination of each table

### `1. Countries`
- Store information of a "country"

| Column              | Data Type  | Nullable | PK  | FK | Remark |
|---------------------|------------|----------|-----|----|--------|
| country_id          | text       | No       | Yes |    |        |
| english_name        | text       | No       |     |    |        |
| native_name         | text       | Yes      |     |    |        |
| phone_country_code  | smallint   | Yes      |     |    |        |
| phone_number_syntax | text       | Yes      |     |    |        |
| create_timestamp    | timestampz | No       |     |    |        |

### `2. Slums`
- Store information of a "slum"

| Column       | Data Type  | Nullable | PK  | FK | Remark |
|--------------|------------|----------|-----|----|--------|
| slum_id      | text       | No       | Yes |    |        |
| active       | boolean    | No       |     |    |        |
| english_name | text       | No       |     |    |        |
| native_name  | text       | Yes      |     |    |        |
| latitude     | real       | Yes      |     |    |        |
| longitude    | real       | Yes      |     |    |        |
| country_id   | text       | Yes      |     |    |        |
| last_visit   | timestampz | Yes      |     |    |        |

### `3. Relationships`
- Define relationships between patients

| Column               | Data Type  | Nullable | PK  | FK | Remark                                       |
|----------------------|------------|----------|-----|-----|----------------------------------------------|
| relationship_id      | text       | No       | Yes |    |                                              |
| patient_1_id         | text       | No       |     | Patients.patient_id   |                                              |
| patient_2_id         | text       | No       |     | Patients.patient_id |                                              |
| relationship_type_id | text       | Yes      |     | RelationshipTypes.relationship_type_id | Patient 1 is patient 2's (Relationship Type) |
| create_timestamp     | timestampz | No       |     |    |                                              |

### `4. RelationshipTypes`

| Column               | Data Type | Nullable | PK  | FK | Remark                                        |
|----------------------|-----------|----------|-----|-----|-----------------------------------------------|
| relationship_type_id | text      | No       | Yes |    |                                               |
| description          | text      | No       |     |    | e.g. "Son", "Mother", "Father", "Friend", etc |

### `5. Genders`

| Column    | Data Type | Nullable | PK  | FK | Remark |
|-----------|-----------|----------|-----|----|--------|
| gender_id | text      | No       | Yes |    |        |
| gender    | text      | No       |     |    |        |

### `6. Patients`
- (It is pretty self-explanatory)

| Column           | Data Type | Nullable | PK  | FK | Remark |
|------------------|-----------|----------|-----|----|--------|
| patient_id       | text      | No       | Yes |    |        |
| honorific        | text      | Yes      |     |    |        |
| first_name       | text      | No       |     |    |        |
| middle_name      | text      | Yes      |     |    |        |
| last_name        | text      | Yes      |     |    |        |
| phone_country_id | text      | Yes      |     |    |        |
| phone_number     | text      | Yes      |     |    |        |
| address          | text      | Yes      |     |    |        |
| email            | text      | Yes      |     |    |        |
| birth_year       | integer   | Yes      |     |    | Patient can don't know their birth year  |
| birth_month      | integer   | Yes      |     |    | Patient can don't know their birth month |
| birth_date       | integer   | Yes      |     |    | Patient can don't know their birth date  |
| gender_id        | text      | Yes      |     |    |        |
| photo_id         | text      | Yes      |     |    |        |
| slum_id          | text      | Yes      |     |    |        |
| blood_type       | text      | Yes      |     |    |        |
| create_timestamp |           | No       |     |    |        |
| last_seen        |           | No       |     |    |        |

### `7. Users`

| Column             | Data Type  | Nullable | PK  | FK | Remark |
|--------------------|------------|----------|-----|----|--------|
| user_id            | text       | No       | Yes |    |        |
| honorific          | text       | Yes      |     |    |        |
| first_name         | text       | No       |     |    |        |
| middle_name        | text       | Yes      |     |    |        |
| last_name          | text       | Yes      |     |    |        |
| phone_country_id   | text       | Yes      |     |    |        |
| phone_number       | text       | Yes      |     |    |        |
| photo_id           | text       | Yes      |     |    |        |
| address            | text       | Yes      |     |    |        |
| email              | text       | No       |     |    |        |
| gender_id          | text       | Yes      |     |    |        |
| salt               | text       | No       |     |    |        |
| processed_password | text       | No       |     |    |        |
| birth_year         | integer    | Yes      |     |    |        |
| birth_month        | integer    | Yes      |     |    |        |
| birth_date         | integer    | Yes      |     |    |        |
| role_id            | text       | No       |     |    |        |
| create_timestamp   | timestampz | No       |     |    |        |
| last_seen          | timestampz | No       |     |    |        |

### `8. Comments`

| Column           | Data Type  | Nullable | PK  | FK  | Remark |
|------------------|------------|----------|-----|-----|--------|
| comment_id       | text       | No       | Yes |     |        |
| user_id          | text       | No       |     |     |        |
| comment          | text       | No       |     |     |        |
| create_timestamp | timestampz | No       |     |     |        |
| visit_id         | text       | No       |     |     |        |

### `9. Visits`

| Column          | Data Type | Nullable | PK  | FK | Remark |
|-----------------|-----------|----------|-----|----|--------|
| visit_id        | text      | No       | Yes |    |        |
| triage_id       | text      | Yes      |     |    |        |
| consultation_id | text      | Yes      |     |    |        |
| pharmacy_id     | text      | Yes      |     |    |        |
| patient_id      | text      | No       |     |    |        |
| date            | date      | No       |     |    |        |
| tag_number      | integer   |          |     |    |        |
| next_station    |           | No       |     |    |        |

### `10. Triages`

| Column                   | Data Type | Nullable | PK  | FK | Remark  |
|--------------------------|-----------|----------|-----|-----|---------|
| triage_id                | text      |          | Yes |    |         |
| user_id                  | text      |          |     |    |         |
| start_time               |           |          |     |    |         |
| end_time                 |           |          |     |    |         |
| diastolic                |           |          |     |    |         |
| systolic                 |           |          |     |    |         |
| heart_rate               |           |          |     |    |         |
| weight                   |           |          |     |    |         |
| height                   |           |          |     |    |         |
| temperature              |           |          |     |    | Celsius |
| spo2                     |           |          |     |    |         |
| martial-status           |           |          |     |    |         |
| raspiratory_rate         |           |          |     |    |         |
| last_deworming_date      |           |          |     |    |         |
| currently_pregnant       |           |          |     |    |         |
| currently_breast_feeding |           |          |     |    |         |
| amount_of_child          |           |          |     |    |         |
| amount_of_miscarriage    |           |          |     |    |         |
| amount_of_abortion       |           |          |     |    |         |
| last_menstrual_period    | date      |          |     |    |         |

### `11. Consultations`

| Column            | Data Type | Nullable | PK  | FK | Remark                                        |
|-------------------|-----------|----------|-----|-----|-----------------------------------------------|
| consultation_id   | text      |          | Yes |    |                                               |
| user_id           | text      |          |     |    |                                               |
| start_time        |           |          |     |    |                                               |
| end_time          |           |          |     |    |                                               |
| medication_remark | text      |          |     |    | The remark session O2O is currently using -_- |
| diagnosis_id      | text      |          |     |    |                                               |
| perscription_id   | text      |          |     |    |                                               |

### `12. Pharmacies`

| Column      | Data Type | Nullable | PK  | FK | Remark |
|-------------|-----------|----------|-----|-----|--------|
| pharmacy_id | text      |          | Yes |    |        |
| user_id     | text      |          |     |    |        |
| start_time  |           |          |     |    |        |
| end_time    |           |          |     |    |        |

### `13. Roles`

| Column               | Data Type | Nullable | PK  | FK | Remark |
|----------------------|-----------|----------|-----|-----|--------|
| role_id              | text      |          | Yes |    |        |
| get_patient          | boolean   |          |     |    |        |
| add_patient          | boolean   |          |     |    |        |
| edit_patient         | boolean   |          |     |    |        |
| delete_patient       | boolean   |          |     |    |        |
| add_inventory        | boolean   |          |     |    |        |
| get_inventory        | boolean   |          |     |    |        |
| edit_inventory       | boolean   |          |     |    |        |
| delete_inventory     | boolean   |          |     |    |        |
| add_inventory_update | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |
|                      | boolean   |          |     |    |        |

### `14. Tokens`

| Column           | Data Type | Nullable | PK  | FK | Remark                        |
|------------------|-----------|----------|-----|-----|-------------------------------|
| token            | text      |          | Yes |    |                               |
| user_id          | text      |          |     |    |                               |
| expiry_timestamp |           |          |     |    |                               |
| device_id        | text      |          |     |    |                               |
| access_token     | boolean   |          |     |    | Is this token an access token |

### `15. Inventories`

| Column         | Data Type | Nullable | PK  | FK | Remark |
|----------------|-----------|----------|-----|-----|--------|
| inventory_id   | text      |          | Yes |    |        |
| name           | text      |          |     |    |        |
| batch_number   | text      |          |     |    |        |
| barcode_number | text      |          |     |    |        |
| expiry_date    |           |          |     |    |        |
| medication_id  | text      |          |     |    |        |

### `16. InventoryUpdates`

| Column              | Data Type | Nullable | PK  | FK | Remark |
|---------------------|-----------|----------|-----|-----|--------|
| inventory_update_id | text      |          | Yes |    |        |
| inventory_id        | text      |          |     |    |        |
| new_value           |           |          |     |    |        |
| create_timestamp    |           |          |     |    |        |
| remark              | text      |          |     |    |        |
| user_id             | text      |          |     |    |        |
| receipt_id          | text      |          |     |    |        |


### `17. Medications`

| Column        | Data Type | Nullable | PK  | FK | Remark |
|---------------|-----------|----------|-----|-----|--------|
| medication_id | text      |          | Yes |    |        |
| name          | text      |          |     |    |        |
| usage         |           |          |     |    |        |
| form          |           |          |     |    |        |
| concentration |           |          |     |    |        |
| webmd_url     | text      |          |     |    |        |
| diagnosis_id  | text      |          |     |    |        |

### `18. Receipts`

| Column           | Data Type | Nullable | PK  | FK | Remark                |
|------------------|-----------|----------|-----|-----|-----------------------|
| receipt_id       | text      |          | Yes |    | Is also the file name |
| user_id          | text      |          |     |    |                       |
| create_timestamp |           |          |     |    |                       |
| remark           | text      |          |     |    |                       |

### `19. Diagnoses`

| Column       | Data Type | Nullable | PK  | FK | Remark |
|--------------|-----------|----------|-----|-----|--------|
| diagnosis_id | text      |          | Yes |    |        |


### `20. DiagnosisHistories`

| Column               | Data Type | Nullable | PK  | FK | Remark |
|----------------------|-----------|----------|-----|----|--------|
| diagnosis_history_id | text      |          | Yes |    |        |

### `21. Chief_complains`

| Column            | Data Type | Nullable | PK  | FK | Remark |
|-------------------|-----------|----------|-----|----|--------|
| chief_complain_id | text      |          | Yes |    |        |
| name              | text      |          |     |    |        |

### `22. ChiefComplainsVsDiagnoses`

| Column            | Data Type | Nullable | PK  | FK | Remark |
|-------------------|-----------|----------|-----|-----|--------|
| ccd_id            | text      |          | Yes |    |        |
| chief_complain_id | text      |          |     |    |        |
| diagnosis_id      | text      |          |     |    |        |

### `23. BlockedDevices`

| Column            | Data Type | Nullable | PK  | FK | Remark                            |
|-------------------|-----------|----------|-----|-----|-----------------------------------|
| blocked_device_id | text      |          | Yes |    | the device_id                     |
| victim_id         | text      |          |     |    | The account this device was using |
| user_id           | text      |          |     |    | The user who blocked this device  |
| create_timestamp  |           |          |     |    |                                   |

### `24. Perscriptions`

| Column          | Data Type | Nullable | PK  | FK | Remark |
|-----------------|-----------|----------|-----|-----|--------|
| perscription_id | text      |          | Yes |    |        |
| medication_id   | text      |          |     |    |        |
| frequency       |           |          |     |    |        |
| dosage          |           |          |     |    |        |
| duration        |           |          |     |    |        |
| remark          | text      |          |     |    |        |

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