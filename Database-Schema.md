## Tips on making changes to the schema
- Vertabelo is a very helpful tool
- Things that vertabelo cannot do: set schema for reference >> after you download the *.sql, please fine all `REFERENCES ` and add `v2.` to each table name
- Use `text` instead of `character(n)` for performance reason
- table name should be plural
- table name should consists of only `a-z`, `0-9` and `_`. Avoid capital letters
- Considering usering `smallint` when possible >> space saving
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
| [text](http://www.postgresql.org/docs/current/static/datatype-character.html)                               |                                                        |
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

### `1. attachments`
Attachments includes profile pictures and response of investigations

| Column           | Data Type | Nullable | PK | FK             | Remark                               |
|------------------|-----------|----------|----|----------------|--------------------------------------|
| attachment_id    | text      | No       | ✅  |                |                                      |
| cloudinary_url   | text      | Yes      |    |                |                                      |
| cloudinary_url   | text      | Yes      |    |                |                                      |
| file_name        | text      | Yes      |    |                |                                      |
| user_id          | text      | Yes      |    | `users.user_id` | `user_id` of the user who uploads it |
| create_timestamp | twtz      | No       |    |                |                                      |

### `2. blocked_devices`
Remember the time you block that asshole from using his phone with your account to mess with the system? Yea this is how it's done.

| Column            | Data Type | Nullable | PK | FK             | Remark                                                      |
|-------------------|-----------|----------|----|----------------|-------------------------------------------------------------|
| blocked_device_id | text      | No       | ✅  |                | Refers to device_id                                         |
| remark            | text      | Yes      |    |                |                                                             |
| create_timestamp  | twtz      | No       |    |                |                                                             |
| expiry_timestamp  | twtz      | Yes      |    |                | `null` == forever until someone with permission revoke this |
| reporter_id       | text      | No       |    | `users.user_id` |                                                             |
| victim_id         | text      | No       |    | `users.user_id` |                                                             |

### `3. clinics`
- Store information of a clinics. E.g.: "Canal side" is a clinic, "Happy Clinic" is a clinic, "House Above Water" is a clinic

| Column              | Data Type | Nullable | PK | FK                     | Remark            |
|---------------------|-----------|----------|----|------------------------|-------------------|
| clinic_id           | text      | No       | ✅  |                        |                   |
| country_id          | text      | Yes      |    | `countries.country_id` |                   |
| active              | boolean   | No       |    |                        | Default = `true`  |
| english_name        | text      | No       |    |                        |                   |
| native_name         | text      | Yes      |    |                        |                   |
| latitude            | real      | Yes      |    |                        |                   |
| longitude           | real      | Yes      |    |                        |                   |
| create_timestamp    | twtz      | No       |    |                        |                   |
| remark              | text      | No       |    |                        |                   |
| global              | booolean  | No       |    |                        | Default = 'false' |
| default_suitcase_id | text      | No       |    |                        |                   |

### `4. comments`
- Comments that attaches to visits

| Column           | Data Type | Nullable | PK | FK                | Remark |
|------------------|-----------|----------|----|-------------------|--------|
| comment_id       | text      | No       | ✅  |                   |        |
| comment          | text      | No       |    |                   |        |
| create_timestamp | twtz      | No       |    |                   |        |
| user_id          | text      | No       |    | `users.user_id`   |        |
| visit_id         | text      |          |    | `visits.visit_id` |        |

### `5. consultation_attachments`
- Remember those pictures and pdfs? This table connects them

| Column          | Data Type | Nullable | PK | FK                              | Remark |
|-----------------|-----------|----------|----|---------------------------------|--------|
| ca_id           | text      | No       | ✅  |                                 |        |
| file_id         | text      | No       |    | `attachments.attachment_id`     |        |
| consultation_id | text      | No       |    | `consultations.consultation_id` |        |


### `6. consultations`

| Column               | Data Type | Nullable | PK | FK                | Remark                                                  |
|----------------------|-----------|----------|----|-------------------|---------------------------------------------------------|
| consultation_id      | text      | No       | ✅  |                   |                                                         |
| visit_id             | text      | No       |    | `visits.visit_id` |                                                         |
| user_id              | text      | No       |    | `users.user_id`   |                                                         |
| start_timestamp      | twtz      | No       |    |                   | When did the consultation starts (for analytic purpose) |
| end_timestamp        | twtz      | No       |    |                   | When did the consultation ends (for analytic purpose)   |
| ros_ga               | text      | Yes      |    |                   |                                                         |
| ros_respi            | text      | Yes      |    |                   |                                                         |
| ros_cardio           | text      | Yes      |    |                   |                                                         |
| ros_gastro           | text      | Yes      |    |                   |                                                         |
| ros_gential          | text      | Yes      |    |                   |                                                         |
| ros_ent              | text      | Yes      |    |                   |                                                         |
| ros_skin             | text      | Yes      |    |                   |                                                         |
| ros_other            | text      | Yes      |    |                   |                                                         |
| preg_lmp             | text      | Yes      |    |                   |                                                         |
| preg_curr_preg       | smallint  | Yes      |    |                   |                                                         |
| preg_gestration      | smallint  | Yes      |    |                   |                                                         |
| preg_breast_feeding  | boolean   | Yes      |    |                   |                                                         |
| preg_contraceptive   | boolean   | Yes      |    |                   |                                                         |
| preg_num_preg        | smallint  | Yes      |    |                   |                                                         |
| preg_num_live_birth  | smallint  | Yes      |    |                   |                                                         |
| preg_num_abortion    | smallint  | Yes      |    |                   |                                                         |
| preg_num_still_birth | smallint  | Yes      |    |                   |                                                         |
| preg_remark          | text      | Yes      |    |                   |                                                         |
| pe_general           | text      | Yes      |    |                   |                                                         |
| pe_respiratory       | text      | Yes      |    |                   |                                                         |
| pe_cardio            | text      | Yes      |    |                   |                                                         |
| pe_gastro            | text      | Yes      |    |                   |                                                         |
| pe_genital           | text      | Yes      |    |                   |                                                         |
| pe_ent               | text      | Yes      |    |                   |                                                         |
| pe_skin              | text      | Yes      |    |                   |                                                         |
| pe_other             | text      | Yes      |    |                   |                                                         |
| rf_alertness         | text      | Yes      |    |                   |                                                         |
| rf_breathing         | text      | Yes      |    |                   |                                                         |
| rf_circulation       | text      | Yes      |    |                   |                                                         |
| rf_dehydration       | text      | Yes      |    |                   |                                                         |
| rf_defg              | text      | Yes      |    |                   |                                                         |
| disgnosis            | text      | Yes      |    |                   |                                                         |
| advice               | text      | Yes      |    |                   |                                                         |
| follow_up            | text      | Yes      |    |                   |                                                         |
| education            | text      | Yes      |    |                   |                                                         |
| remark               | text      | Yes      |    |                   |                                                         |

### `7. countries`
- Store information of countries

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| country_id          | text      | No       | ✅  |    |        |
| english_name        | text      | No       |    |    |        |
| native_name         | text      | Yes      |    |    |        |
| phone_country_code  | smallint  | Yes      |    |    |        |
| phone_number_syntax | text      | Yes      |    |    |        |
| create_timestamp    | twtz      | No       |    |    |        |

### `8. document_types`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |

### `9. documents`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |

### `10. emergency_contacts`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `11. genders`
> the state of being male or female (typically used with reference to social and cultural differences rather than biological ones): traditional concepts of gender.

| Column      | Data Type | Nullable | PK | FK | Remark |
|-------------|-----------|----------|----|----|--------|
| gender_id   | text      | No       | ✅  |    |        |
| description | text      | No       |    |    |        |


### `12. investigation_attachments`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `13. investigations`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `14. keywords`
- Remember the list of auto-complete suggestions? You're welcome.

| Column               | Data Type | Nullable | PK | FK | Remark         |
|----------------------|-----------|----------|----|----|----------------|
| keyword_id           | text      | No       | ✅  |    |                |
| keyword              | text      | No       |    |    | Default: false |
| chief_complaint      | boolean   | No       |    |    | Default: false |
| diagnosis            | boolean   | No       |    |    | Default: false |
| screening            | boolean   | No       |    |    | Default: false |
| allergen             | boolean   | No       |    |    | Default: false |
| follow_up            | boolean   | No       |    |    | Default: false |
| advice               | boolean   | No       |    |    | Default: false |
| education            | boolean   | No       |    |    | Default: false |
| general              | boolean   | No       |    |    | Default: false |
| medication_route     | boolean   | No       |    |    | Default: false |
| medication_form      | boolean   | No       |    |    | Default: false |
| unit                 | boolean   | No       |    |    | Default: false |
| investigation        | boolean   | No       |    |    | Default: false |
| medication_frequency | boolean   | No       |    |    | Default: false |
| relationship_type    | boolean   | No       |    |    | Default: false |

### `15. medication_variants`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `16. medications`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `17. notifications`
- 

| Column          | Data Type | Nullable | PK | FK              | Remark |
|-----------------|-----------|----------|----|-----------------|--------|
| notification_id | text      | No       | ✅  |                 |        |
| message         | text      | No       |    |                 |        |
| read            | boolean   | No       |    |                 |        |
| user_id         | text      | No       |    | `users.user_id` |        |
| remind_date     | date      | No       |    |                 |        |


### `18. patients`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `19. pharmacies`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `20. prescriptions`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `21. related_data`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `22. relationships`
> the way in which two or more people or things are connected, or the state of being connected: the study will assess the relationship between unemployment and political attitudes.

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `23. roles`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `24. suitcases`
- A suitcase of medicaiton. I don't know how to explain

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| suitcase_id         | text      | No       | ✅  |    |        |
| suitcase_name       | text      | No       |    |    |        |


### `25. tokens`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `26. triages`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `27. users`
- 

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| _id          | text      | No       | ✅  |    |        |


### `28. visits`
- The thing that connects triage, consultation and pharmacy records together 

| Column           | Data Type | Nullable | PK | FK | Remark |
|------------------|-----------|----------|----|----|--------|
| visit_id         | text      | No       | ✅  |    |        |
| create_timestamp | twtz      | No       |    |    |        |
| tag              | text      | No       |    |    |        |
| next_station     | text      | Yes      |    |    |        |
| patient_id       | text      | No       |    |    |        |
















### `3. Relationships`
- Define relationships between patients

| Column               | Data Type | Nullable | PK  | FK                                       | Remark                                       |
|----------------------|-----------|----------|-----|------------------------------------------|----------------------------------------------|
| relationship_id      | text      | No       | Yes |                                          |                                              |
| patient_1_id         | text      | No       |     | `Patients.patient_id`                    |                                              |
| patient_2_id         | text      | No       |     | `Patients.patient_id`                    |                                              |
| relationship_type_id | text      | Yes      |     | `RelationshipTypes.relationship_type_id` | Patient 1 is patient 2's (Relationship Type) |
| create_timestamp     | twtz      | No       |     |                                          |                                              |

### `4. RelationshipTypes`

| Column               | Data Type | Nullable | PK  | FK | Remark                                        |
|----------------------|-----------|----------|-----|----|-----------------------------------------------|
| relationship_type_id | text      | No       | Yes |    |                                               |
| description          | text      | No       |     |    | e.g. "Son", "Mother", "Father", "Friend", etc |

### `5. Genders`

| Column    | Data Type | Nullable | PK  | FK | Remark |
|-----------|-----------|----------|-----|----|--------|
| gender_id | text      | No       | Yes |    |        |
| gender    | text      | No       |     |    |        |

### `6. Patients`
- (It is pretty self-explanatory)

| Column           | Data Type | Nullable | PK  | FK                     | Remark                                   |
|------------------|-----------|----------|-----|------------------------|------------------------------------------|
| patient_id       | text      | No       | Yes |                        |                                          |
| honorific        | text      | Yes      |     |                        |                                          |
| first_name       | text      | No       |     |                        |                                          |
| middle_name      | text      | Yes      |     |                        |                                          |
| last_name        | text      | Yes      |     |                        |                                          |
| phone_country_id | text      | Yes      |     | `Countries.country_id` |                                          |
| phone_number     | BIGINT    | Yes      |     |                        |                                          |
| address          | text      | Yes      |     |                        |                                          |
| email            | text      | Yes      |     |                        |                                          |
| birth_year       | integer   | Yes      |     |                        | Patient can don't know their birth year  |
| birth_month      | integer   | Yes      |     |                        | Patient can don't know their birth month |
| birth_date       | integer   | Yes      |     |                        | Patient can don't know their birth date  |
| gender_id        | text      | Yes      |     | `Genders.gender_id`    |                                          |
| photo_id         | text      | Yes      |     |                        |                                          |
| slum_id          | text      | Yes      |     | `Slums.slum_id`        |                                          |
| blood_type       | text      | Yes      |     |                        |                                          |
| create_timestamp |           | No       |     |                        |                                          |
| last_seen        |           | No       |     |                        |                                          |

### `7. Users`

| Column             | Data Type  | Nullable | PK  | FK                     | Remark |
|--------------------|------------|----------|-----|------------------------|--------|
| user_id            | text       | No       | Yes |                        |        |
| honorific          | text       | Yes      |     |                        |        |
| first_name         | text       | No       |     |                        |        |
| middle_name        | text       | Yes      |     |                        |        |
| last_name          | text       | Yes      |     |                        |        |
| phone_country_id   | text       | Yes      |     | `Countries.country_id` |        |
| phone_number       | BIGINT     | Yes      |     |                        |        |
| photo_id           | text       | Yes      |     |                        |        |
| address            | text       | Yes      |     |                        |        |
| email              | text       | No       |     |                        |        |
| gender_id          | text       | Yes      |     | `Genders.gender_id`    |        |
| salt               | text       | No       |     |                        |        |
| processed_password | text       | No       |     |                        |        |
| birth_year         | integer    | Yes      |     |                        |        |
| birth_month        | integer    | Yes      |     |                        |        |
| birth_date         | integer    | Yes      |     |                        |        |
| role_id            | text       | No       |     | `Roles.role_id`        |        |
| create_timestamp   | twtz       | No       |     |                        |        |
| last_seen          | twtz       | No       |     |                        |        |

### `8. Comments`

| Column           | Data Type | Nullable | PK  | FK                | Remark |
|------------------|-----------|----------|-----|-------------------|--------|
| comment_id       | text      | No       | Yes |                   |        |
| user_id          | text      | No       |     | `Users.user_id`   |        |
| comment          | text      | No       |     |                   |        |
| create_timestamp | twtz      | No       |     |                   |        |
| visit_id         | text      | No       |     | `Visits.visit_id` |        |

### `9. Visits`

| Column          | Data Type | Nullable | PK  | FK                              | Remark |
|-----------------|-----------|----------|-----|---------------------------------|--------|
| visit_id        | text      | No       | Yes |                                 |        |
| triage_id       | text      | Yes      |     | `Traiges.triage_id`             |        |
| consultation_id | text      | Yes      |     | `Consultations.consultation_id` |        |
| pharmacy_id     | text      | Yes      |     | `Pharmacies.pharmacy_id`        |        |
| patient_id      | text      | No       |     | `Patients.patient_id`           |        |
| date            | date      | No       |     |                                 |        |
| tag_number      | smallint  | Yes      |     |                                 |        |
| next_station    | smallint  | No       |     |                                 |        |

### `10. Triages`

| Column                   | Data Type | Nullable | PK  | FK                                  | Remark                                                |
|--------------------------|-----------|----------|-----|-------------------------------------|-------------------------------------------------------|
| triage_id                | text      | No       | Yes |                                     |                                                       |
| user_id                  | text      | No       |     | `Users.user_id`                     |                                                       |
| start_time               | twtz      | No       |     |                                     |                                                       |
| end_time                 | twtz      | No       |     |                                     |                                                       |
| diastolic                | smallint  | Yes      |     |                                     |                                                       |
| systolic                 | smallint  | Yes      |     |                                     |                                                       |
| heart_rate               | smallint  | Yes      |     |                                     |                                                       |
| weight                   | REAL      | Yes      |     |                                     | In kg                                                 |
| height                   | REAL      | Yes      |     |                                     | In m                                                  |
| temperature              | REAL      | Yes      |     |                                     | In celsius                                            |
| spo2                     | smallint  | Yes      |     |                                     | In %                                                  |
| martial_status_id        | text      | Yes      |     | `MaritalStatuses.marital_status_id` |                                                       |
| raspiratory_rate         | smallint  | Yes      |     |                                     | How many beats/minute                                 |
| last_deworming_date      | DATE      | Yes      |     |                                     |                                                       |
| currently_pregnant       | smallint  | Yes      |     |                                     | How many child(ren) you are currently carrying (0..N) |
| currently_breast_feeding | boolean   | Yes      |     |                                     |                                                       |
| amount_of_child          | smallint  | Yes      |     |                                     |                                                       |
| amount_of_miscarriage    | smallint  | Yes      |     |                                     |                                                       |
| amount_of_abortion       | smallint  | Yes      |     |                                     |                                                       |
| last_menstrual_period    | DATE      | Yes      |     |                                     |                                                       |

### `11. Consultations`

| Column            | Data Type | Nullable | PK  | FK                              | Remark                                        |
|-------------------|-----------|----------|-----|---------------------------------|-----------------------------------------------|
| consultation_id   | text      | No       | Yes |                                 |                                               |
| user_id           | text      | No       |     | `Users.user_id`                 |                                               |
| start_time        | twtz      | No       |     |                                 |                                               |
| end_time          | twtz      | No       |     |                                 |                                               |
| medication_remark | text      | Yes      |     |                                 | The remark session O2O is currently using -_- |

### `12. Pharmacies`

| Column      | Data Type | Nullable | PK  | FK              | Remark |
|-------------|-----------|----------|-----|-----------------|--------|
| pharmacy_id | text      | No       | Yes |                 |        |
| user_id     | text      | No       |     | `Users.user_id` |        |
| start_time  | twtz      | No       |     |                 |        |
| end_time    | twtz      | No       |     |                 |        |

### `13. Roles`

| Column               | Data Type | Nullable | PK  | FK | Remark |
|----------------------|-----------|----------|-----|-----|--------|
| role_id              | text      | No       | Yes |    |        |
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

### `14. Tokens`

| Column           | Data Type | Nullable | PK  | FK              | Remark                        |
|------------------|-----------|----------|-----|-----------------|-------------------------------|
| token            | text      | No       | Yes |                 |                               |
| user_id          | text      | No       |     | `Users.user_id` |                               |
| expiry_timestamp | twtz      | No       |     |                 |                               |
| device_id        | text      | No       |     |                 |                               |
| access_token     | boolean   | No       |     |                 | Is this token an access token |

### `15. Inventories`

| Column         | Data Type | Nullable | PK  | FK                          | Remark                                                                         |
|----------------|-----------|----------|-----|-----------------------------|--------------------------------------------------------------------------------|
| inventory_id   | text      | No       | Yes |                             |                                                                                |
| name           | text      | No       |     |                             |                                                                                |
| batch_number   | text      | Yes      |     |                             |                                                                                |
| barcode_number | text      | Yes      |     |                             |                                                                                |
| expiry_date    | twtz      | Yes      |     |                             | Cause some may come with an exact exipry time -_-  <br> Null >> no expiry date |
| medication_id  | text      | Yes      |     | `Medications.medication_id` |                                                                                |

### `16. InventoryUpdates`

| Column              | Data Type | Nullable | PK  | FK                          | Remark |
|---------------------|-----------|----------|-----|-----------------------------|--------|
| inventory_update_id | text      | No       | Yes |                             |        |
| inventory_id        | text      | No       |     | `Inventories.inventory_id`  |        |
| user_id             | text      | No       |     | `Users.user_id`             |        |
| new_value           | integer   | No       |     |                             |        |
| create_timestamp    | twtz      | No       |     |                             |        |
| remark              | text      | Yes      |     |                             |        |
| receipt_id          | text      | Yes      |     | `Receipts.reciept_id`       |        |

### `17. Medicines`

Usage: connecting differen form/concentration of the same medication

| Column      | Data Type | Nullable | PK  | FK | Remark |
|-------------|-----------|----------|-----|----|--------|
| medicine_id | text      | No       | Yes |    |        |
| name        | text      | No       |     |    |        |

### `18. Medications`

Remark: Store different concentration(strength)/form of the same drug here

| Column             | Data Type | Nullable | PK  | FK                                   | Remark      |
|--------------------|-----------|----------|-----|--------------------------------------|-------------|
| medication_id      | text      | No       | Yes |                                      |             |
| medicine_id        | text      | No       |     | `Medicines.medicine_id`              |             |
| medication_form_id | text      | No       |     | `MedicationForms.medication_form_id` |             |
| usage              | text      | Yes      |     |                                      | Description |
| concentration      | smallint  | Yes      |     |                                      |             |
| webmd_url          | text      | Yes      |     |                                      |             |

### `19. Receipts`

| Column           | Data Type | Nullable | PK  | FK              | Remark                |
|------------------|-----------|----------|-----|-----------------|-----------------------|
| receipt_id       | text      | No       | Yes |                 | Is also the file name |
| user_id          | text      | No       |     | `Users.user_id` |                       |
| create_timestamp | twtz      | No       |     |                 |                       |
| remark           | text      | Yes      |     |                 |                       |

### `20. Diagnoses`

| Column       | Data Type | Nullable | PK  | FK | Remark |
|--------------|-----------|----------|-----|----|--------|
| diagnosis_id | text      | No       | Yes |    |        |
| name         ||||||
| description  ||||||
| webmd_url    ||||||

### `21. DiagnosisHistories`

p.s. also include the "Previous Medical History" in the UI

| Column               | Data Type | Nullable | PK  | FK                       | Remark |
|----------------------|-----------|----------|-----|--------------------------|--------|
| diagnosis_history_id | text      | No       | Yes |                          |        |
| visit_id             | text      | No       |     | `Visits.visit_id`        |        |
| which_station_id     | smallint  | No       |     |                          | 1T2C3P |
| disgnosis_id         | text      | Yes      |     | `Diagnoses.diagnosis_id` |        |
| remission_date       | DATE      | Yes      |     |                          |        |
| is_under_treatment   | boolean   | Yes      |     |                          |        |
| treatment_start_date | DATE      | Yes      |     |                          |        |
| remark               | text      | Yes      |     |                          |        |

### `22. ChiefComplains`

| Column            | Data Type | Nullable | PK  | FK | Remark |
|-------------------|-----------|----------|-----|----|--------|
| chief_complain_id | text      | No       | Yes |    |        |
| name              | text      | No       |     |    |        |

### `23. ChiefComplainsVsDiagnoses`

| Column            | Data Type | Nullable | PK  | FK                                 | Remark |
|-------------------|-----------|----------|-----|------------------------------------|--------|
| ccd_id            | text      | No       | Yes |                                    |        |
| chief_complain_id | text      | No       |     | `ChiefComplains.chief_complain_id` |        |
| diagnosis_id      | text      | No       |     | `Diagnoses.diagnosis_id`           |        |

### `24. BlockedDevices`

| Column            | Data Type                | Nullable | PK  | FK              | Remark                            |
|-------------------|--------------------------|----------|-----|-----------------|-----------------------------------|
| blocked_device_id | text                     | No       | Yes |                 | the device_id                     |
| victim_id         | text                     | No       |     | `Users.user_id` | The account this device was using |
| user_id           | text                     | No       |     | `Users.user_id` | The user who blocked this device  |
| create_timestamp  | twtz                     | No       |     |                 |                                   |

### `25. Perscriptions`

| Column                    | Data Type | Nullable | PK  | FK                                               | Remark                                                    |
|---------------------------|-----------|----------|-----|--------------------------------------------------|-----------------------------------------------------------|
| perscription_id           | text      | No       | Yes |                                                  |                                                           |
| consultation_id           | text      | No       |     | `Consultations.consultation_id`                  |                                                           |
| medication_id             | text      | No       |     | `Medications.medication_id`                      |                                                           |
| perscription_frequency_id | text      | No       |     | `PerscriptionFrequencies.perscription_frequency` | How many hours between each dose <br> `NULL` == once only |
| dosage                    | REAL      | No       |     |                                                  | per dose, not total                                       |
| duration                  | integer   | No       |     |                                                  | How many hours in total <br> e.g. 7 days = `168`          |
| medication_route          | text      | No       |     | `MedicationRoutes.medication_route`              |                                                           |
| start_date                | DATE      | No       |     |                                                  | When should the patient start take the medication         |
| create_timestamp          | twtz      | No       |     |                                                  |                                                           |
| remark                    | text      | Yes      |     |                                                  |                                                           |

### `26. MedicationForms`

Usage: Limit the choices of forms of medications
e.g. `syrup` >> must be `mL` or `bottle`, unless someone POST a new one allowing it in `bag`

 `TODO: add create_timestamp & user_id?`

| Column             | Data Type | Nullable | PK  | FK | Remark                      |
|--------------------|-----------|----------|-----|----|-----------------------------|
| medication_form_id | text      | No       | Yes |    |                             |
| form               | text      | No       |     |    | e.g. powder/tablet/bottle   |
| unit               | text      | No       |     |    | e.g. mL/bottle/bag/pill(粒) |

### `27. MedicinesVsDiagnoses`

We should probably skip this table for now

| Column        | Data Type | Nullable | PK  | FK                          | Remark |
|---------------|-----------|----------|-----|-----------------------------|--------|
| md_id         | text      | No       | Yes |                             |        |
| medication_id | text      | No       |     | `Medicines.medicinen_id` |        |
| diagnosis_id  | text      | No       |     | `Diagnoses.diagnosis_id`    |        |

### `28. MedicationRoutes`
Usage: Limit the amount of choices 

| Column              | Data Type | Nullable | PK  | FK | Remark              |
|---------------------|-----------|----------|-----|----|---------------------|
| medication_route    | text      | No       | Yes |    | e.g. `PO`/`PR`/`IM`       |
| description         | text      | No       |     |    | e.g. `PO` == `by mouth` |

### `29. PerscriptionFrequencies`
| Column                 | Data Type | Nullable | PK  | FK | Remark                                                                     |
|------------------------|-----------|----------|-----|----|----------------------------------------------------------------------------|
| perscription_frequency | text      | No       | Yes |    | e.g. BID/TID/QID/Daily                                                     |
| description            | text      | No       |     |    | e.g. BID == Twice a day                                                    |
| actual_amount_per_day  | REAL      | No       |     |    | Usage: inventory calculation </br> e.g. `1` >> consume 1 unit of medication per day (daily/every bedtime/etc); `0.1428` >> consume 0.1428 unit of medication per day (weekly/every sunday/etc) |

### `30. TriagesVsChiefComplains`
| Column            | Data Type | Nullable | PK  | FK                  | Remark |
|-------------------|-----------|----------|-----|---------------------|--------|
| tcc_id            | text      | No       | Yes |                     |        |
| triage_id         | text      | No       |     | `Triages.triage_id` |        |
| chief_complain_id | text      | No       |     |                     |        |

### `31. ConsultationsVsDiagnoses`
| Column          | Data Type | Nullable | PK  | FK                              | Remark |
|-----------------|-----------|----------|-----|---------------------------------|--------|
| cd_id           | text      | No       | Yes |                                 |        |
| consultation_id | text      | No       |     | `Consultations.consultation_id` |        |
| diagnosis_id    | text      | No       |     | `Diagnoses.diagnosis_id`        |        |

### `32. Allergens`

The other type of allergen is medication allegens (in the `Medications` table)

[Wikipedia](https://en.wikipedia.org/wiki/Allergen)

`TODO more information about each allergen`

| Column              | Data Type | Nullable | PK  | FK | Remark            |
|---------------------|-----------|----------|-----|----|-------------------|
| allergen_id         | text      | No       | Yes |    |                   |
| name                | text      | No       |     |    |                   |
| type                | text      | Yes      |     |    | Default = `Other` |

### `33. MatitalStatuses`
| Column              | Data Type | Nullable | PK  | FK | Remark |
|---------------------|-----------|----------|-----|----|--------|
| marital_status_id   | text      | No       | Yes |    |        |
| marital_status      | text      | No       |     |    |        |

### `34. Screenings`
| Column       | Data Type | Nullable | PK  | FK | Remark |
|--------------|-----------|----------|-----|----|--------|
| screening_id | text      | No       | yes |    |        |
| screening    | text      | No       |     |    |        |

### `35. TriagesVsScreenings`
| Column       | Data Type | Nullable | PK  | FK                        | Remark |
|--------------|-----------|----------|-----|---------------------------|--------|
| tvs_id       | text      | No       | Yes |                           |        |
| triage_id    | text      | No       |     | `Triages.triage_id`       |        |
| screening_id | text      | No       |     | `Screenings.screening_id` |        |

### `36. TriagesVsDrugHistories`
| Column      | Data Type | Nullable | PK  | FK                      | Remark |
|-------------|-----------|----------|-----|-------------------------|--------|
| tvdh_id     | text      | No       | Yes |                         |        |
| triage_id   | text      | No       |     | `Triages.triage_id`     |        |
| medicine_id | text      | No       |     | `Medicines.medicine_id` |        |

### `37. TriagesVsAllergens`


## SQL for creating tables (v2.0)
```sql
(INSERT the whole thing to here)
```

## SQL for inserting static values
```sql
//Insert role admin
//Insert countries
//Create admin user
//Insert Medication routes
//Insert Perscription frequencies
```

## SQL for inserting One-2-One specific values
```sql
//Create other roles
//Insert slums 
//Insert chief complains
//Insert diagnosis
//Insert medication forms
```