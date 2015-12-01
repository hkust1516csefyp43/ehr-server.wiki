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

| Column       | Data Type  | Nullable | PK | FK | Remark |
|--------------|------------|----------|----|----|--------|
| slum_id      | text       | No       |    |    |        |
| active       | boolean    | No       |    |    |        |
| english_name | text       | No       |    |    |        |
| native_name  | text       | Yes      |    |    |        |
| latitude     | real       | Yes      |    |    |        |
| longitude    | real       | Yes      |    |    |        |
| country_id   | text       | Yes      |    |    |        |
| last_visit   | timestampz | Yes      |    |    |        |

### `3. Relationships`
- Define relationships between patients

| Column               | Data Type  | Nullable | PK | FK | Remark                                       |
|----------------------|------------|----------|----|----|----------------------------------------------|
| relationship_id      | text       |          |    |    |                                              |
| patient_1_id         | text       |          |    |    |                                              |
| patient_2_id         | text       |          |    |    |                                              |
| relationship_type_id | text       |          |    |    | Patient 1 is patient 2's (Relationship Type) |
| create_timestamp     | timestampz | No       |    |    |                                              |

### `4. RelationshipTypes`

| Column               | Data Type | Nullable | PK  | FK | Remark                                        |
|----------------------|-----------|----------|-----|----|-----------------------------------------------|
| relationship_type_id | text      | No       | Yes |    |                                               |
| description          | text      | No       |     |    | e.g. "Son", "Mother", "Father", "Friend", etc |

### `5. Genders`

| Column    | Data Type | Nullable | PK | FK | Remark |
|-----------|-----------|----------|----|----|--------|
| gender_id |           |          |    |    |        |
| gender    |           |          |    |    |        |

### `6. Patients`
- (It is pretty self-explanatory)

| Column           | Data Type | Nullable | PK | FK | Remark |
|------------------|-----------|----------|----|----|--------|
| patient_id       |           |          |    |    |        |
| honorific        |           |          |    |    |        |
| first_name       |           |          |    |    |        |
| middle_name      |           |          |    |    |        |
| last_name        |           |          |    |    |        |
| phone_country_id |           |          |    |    |        |
| phone_number     |           |          |    |    |        |
| address          |           |          |    |    |        |
| email            |           |          |    |    |        |
| birth_year       |           |          |    |    |        |
| birth_month      |           |          |    |    |        |
| birth_date       |           |          |    |    |        |
| gender_id        |           |          |    |    |        |
| photo_id         |           |          |    |    |        |
| slum_id          |           |          |    |    |        |
| blood_type       |           |          |    |    |        |
| create_timestamp |           |          |    |    |        |
| last_seen        |           |          |    |    |        |

### `7. Users`

| Column             | Data Type | Nullable | PK | FK | Remark |
|--------------------|-----------|----------|----|----|--------|
| user_id            |           |          |    |    |        |
| honorific          |           |          |    |    |        |
| first_name         |           |          |    |    |        |
| middle_name        |           |          |    |    |        |
| last_name          |           |          |    |    |        |
| phone_country_id   |           |          |    |    |        |
| phone_number       |           |          |    |    |        |
| photo_id           |           |          |    |    |        |
| address            |           |          |    |    |        |
| email              |           |          |    |    |        |
| gender_id          |           |          |    |    |        |
| salt               |           |          |    |    |        |
| processed_password |           |          |    |    |        |
| birth_year         |           |          |    |    |        |
| birth_month        |           |          |    |    |        |
| birth_date         |           |          |    |    |        |
| role_id            |           |          |    |    |        |
| email              |           |          |    |    |        |
| gender_id          |           |          |    |    |        |
| create_timestamp   |           |          |    |    |        |
| last_seen          |           |          |    |    |        |

### `8. Comments`

| Column           | Data Type  | Nullable | PK  | FK  | Remark |
|------------------|------------|----------|-----|-----|--------|
| comment_id       | text       | No       | Yes |     |        |
| user_id          | text       | No       |     |     |        |
| comment          | text       | No       |     |     |        |
| create_timestamp | timestampz | No       |     |     |        |
| visit_id         | text       | No       |     |     |        |

### `9. Visits`

| Column          | Data Type | Nullable | PK | FK | Remark |
|-----------------|-----------|----------|----|----|--------|
| visit_id        |           |          |    |    |        |
| consultation_id |           |          |    |    |        |
| triage_id       |           |          |    |    |        |
| pharmacy_id     |           |          |    |    |        |
| patient_id      |           |          |    |    |        |
| date            |           |          |    |    |        |
| tag_number      |           |          |    |    |        |
| next_station    |           |          |    |    |        |

### `10. Triages`

| Column                   | Data Type | Nullable | PK | FK | Remark  |
|--------------------------|-----------|----------|----|----|---------|
| triage_id                |           |          |    |    |         |
| user_id                  |           |          |    |    |         |
| start_time               |           |          |    |    |         |
| end_time                 |           |          |    |    |         |
| diastolic                |           |          |    |    |         |
| systolic                 |           |          |    |    |         |
| heart_rate               |           |          |    |    |         |
| weight                   |           |          |    |    |         |
| height                   |           |          |    |    |         |
| temperature              |           |          |    |    | Celsius |
| spo2                     |           |          |    |    |         |
| martial-status           |           |          |    |    |         |
| raspiratory_rate         |           |          |    |    |         |
| last_deworming_date      |           |          |    |    |         |
| currently_pregnant       |           |          |    |    |         |
| currently_breast_feeding |           |          |    |    |         |
| amount_of_child          |           |          |    |    |         |
| amount_of_miscarriage    |           |          |    |    |         |
| amount_of_abortion       |           |          |    |    |         |
| last_menstrual_period    | date      |          |    |    |         |

### `11. Consultations`

| Column            | Data Type | Nullable | PK | FK | Remark                                        |
|-------------------|-----------|----------|----|----|-----------------------------------------------|
| consultation_id   |           |          |    |    |                                               |
| user_id           |           |          |    |    |                                               |
| start_time        |           |          |    |    |                                               |
| end_time          |           |          |    |    |                                               |
| medication_remark |           |          |    |    | The remark session O2O is currently using -_- |
| diagnosis_id      |           |          |    |    |                                               |
| perscription_id   |           |          |    |    |                                               |

### `12. Pharmacies`

| Column      | Data Type | Nullable | PK | FK | Remark |
|-------------|-----------|----------|----|----|--------|
| pharmacy_id |           |          |    |    |        |
| user_id     |           |          |    |    |        |
| start_time  |           |          |    |    |        |
| end_time    |           |          |    |    |        |

### `13. Roles`

| Column               | Data Type | Nullable | PK | FK | Remark |
|----------------------|-----------|----------|----|----|--------|
| role_id              |           |          |    |    |        |
| get_patient          |           |          |    |    |        |
| add_patient          |           |          |    |    |        |
| edit_patient         |           |          |    |    |        |
| delete_patient       |           |          |    |    |        |
| add_inventory        |           |          |    |    |        |
| get_inventory        |           |          |    |    |        |
| edit_inventory       |           |          |    |    |        |
| delete_inventory     |           |          |    |    |        |
| add_inventory_update |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |
|                      |           |          |    |    |        |

### `14. Tokens`

| Column           | Data Type | Nullable | PK | FK | Remark                        |
|------------------|-----------|----------|----|----|-------------------------------|
| token_id         |           |          |    |    |                               |
| user_id          |           |          |    |    |                               |
| expiry_timestamp |           |          |    |    |                               |
| device_id        |           |          |    |    |                               |
| access_token     | boolean   |          |    |    | Is this token an access token |

### `15. Inventories`

| Column         | Data Type | Nullable | PK | FK | Remark |
|----------------|-----------|----------|----|----|--------|
| inventory_id   |           |          |    |    |        |
| name           |           |          |    |    |        |
| batch_number   |           |          |    |    |        |
| barcode_number |           |          |    |    |        |
| expiry_date    |           |          |    |    |        |
| medication_id  |           |          |    |    |        |

### `16. InventoryUpdates`

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| inventory_update_id |           |          |    |    |        |
| inventory_id        |           |          |    |    |        |
| new_value           |           |          |    |    |        |
| create_timestamp    |           |          |    |    |        |
| remark              |           |          |    |    |        |
| user_id             |           |          |    |    |        |
| receipt_id          |           |          |    |    |        |


### `17. Medications`

| Column        | Data Type | Nullable | PK | FK | Remark |
|---------------|-----------|----------|----|----|--------|
| medication_id |           |          |    |    |        |
| name          |           |          |    |    |        |
| usage         |           |          |    |    |        |
| form          |           |          |    |    |        |
| concentration |           |          |    |    |        |
| webmd_url     |           |          |    |    |        |
| diagnosis_id  |           |          |    |    |        |

### `18. Receipts`

| Column           | Data Type | Nullable | PK | FK | Remark                |
|------------------|-----------|----------|----|----|-----------------------|
| receipt_id       |           |          |    |    | Is also the file name |
| user_id          |           |          |    |    |                       |
| create_timestamp |           |          |    |    |                       |
| remark           |           |          |    |    |                       |

### `19. Diagnoses`

| Column    | Data Type | Nullable | PK | FK | Remark |
|-----------|-----------|----------|----|----|--------|
|           |           |          |    |    |        |


### `20. DiagnosisHistories`

| Column    | Data Type | Nullable | PK | FK | Remark |
|-----------|-----------|----------|----|----|--------|
|           |           |          |    |    |        |

### `21. Chief_complains`

| Column            | Data Type | Nullable | PK | FK | Remark |
|-------------------|-----------|----------|----|----|--------|
| chief_complain_id |           |          |    |    |        |
| name              |           |          |    |    |        |

### `22. ChiefComplainsVsDiagnoses`

| Column            | Data Type | Nullable | PK | FK | Remark |
|-------------------|-----------|----------|----|----|--------|
| ccd_id            |           |          |    |    |        |
| chief_complain_id |           |          |    |    |        |
| diagnosis_id      |           |          |    |    |        |

### `23. BlockedDevices`

| Column            | Data Type | Nullable | PK | FK | Remark                            |
|-------------------|-----------|----------|----|----|-----------------------------------|
| blocked_device_id |           |          |    |    | the device_id                     |
| victim_id         |           |          |    |    | The account this device was using |
| user_id           |           |          |    |    | The user who blocked this device  |
| create_timestamp  |           |          |    |    |                                   |

### `24. Perscriptions`

| Column          | Data Type | Nullable | PK | FK | Remark |
|-----------------|-----------|----------|----|----|--------|
| perscription_id |           |          |    |    |        |
| medication_id   |           |          |    |    |        |
| frequency       |           |          |    |    |        |
| dosage          |           |          |    |    |        |
| duration        |           |          |    |    |        |
| remark          |           |          |    |    |        |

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