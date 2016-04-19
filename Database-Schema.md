<!--## Tips on making changes to the schema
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
	- Easy to fall into performance issue-->
	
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

## Explanation of each table

### `1. attachments`
<!--Attachments includes profile pictures and response of investigations-->

| Column           | Data Type | Nullable | PK | FK             | Remark                               |
|------------------|-----------|----------|----|----------------|--------------------------------------|
| attachment_id    | text      | No       | ✅ |                |                                      |
| cloudinary_url   | text      | Yes      |    |                |                                      |
| cloudinary_url   | text      | Yes      |    |                |                                      |
| file_name        | text      | Yes      |    |                |                                      |
| user_id          | text      | Yes      |    | `users.user_id` | `user_id` of the user who uploads it |
| create_timestamp | twtz      | No       |    |                |                                      |

### `2. blocked_devices`
<!--Remember the time you block that asshole from using his phone with your account to mess with the system? Yea this is how it's done.-->

| Column            | Data Type | Nullable | PK | FK             | Remark                                                      |
|-------------------|-----------|----------|----|----------------|-------------------------------------------------------------|
| blocked_device_id | text      | No       | ✅ |                | Refers to device_id                                         |
| remark            | text      | Yes      |    |                |                                                             |
| create_timestamp  | twtz      | No       |    |                |                                                             |
| expiry_timestamp  | twtz      | Yes      |    |                | `null` == forever until someone with permission revoke this |
| reporter_id       | text      | No       |    | `users.user_id` |                                                             |
| victim_id         | text      | No       |    | `users.user_id` |                                                             |

### `3. clinics`
<!--- Store information of a clinics. E.g.: "Canal side" is a clinic, "Happy Clinic" is a clinic, "House Above Water" is a clinic-->

| Column              | Data Type | Nullable | PK | FK                     | Remark            |
|---------------------|-----------|----------|----|------------------------|-------------------|
| clinic_id           | text      | No       | ✅ |                        |                   |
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
<!--- Comments that attaches to visits-->

| Column           | Data Type | Nullable | PK | FK                | Remark |
|------------------|-----------|----------|----|-------------------|--------|
| comment_id       | text      | No       | ✅ |                  |        |
| comment          | text      | No       |    |                   |        |
| create_timestamp | twtz      | No       |    |                   |        |
| user_id          | text      | No       |    | `users.user_id`   |        |
| visit_id         | text      |          |    | `visits.visit_id` |        |

### `5. consultation_attachments`
<!--- Remember those pictures and pdfs? This table connects them-->

| Column          | Data Type | Nullable | PK | FK                              | Remark |
|-----------------|-----------|----------|----|---------------------------------|--------|
| ca_id           | text      | No       | ✅ |                                 |        |
| file_id         | text      | No       |    | `attachments.attachment_id`     |        |
| consultation_id | text      | No       |    | `consultations.consultation_id` |        |


### `6. consultations`

| Column               | Data Type | Nullable | PK | FK                | Remark                                                  |
|----------------------|-----------|----------|----|-------------------|---------------------------------------------------------|
| consultation_id      | text      | No       | ✅ |                   |                                                         |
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
<!--- Store information of countries-->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| country_id          | text      | No       | ✅ |    |        |
| english_name        | text      | No       |    |    |        |
| native_name         | text      | Yes      |    |    |        |
| phone_country_code  | smallint  | Yes      |    |    |        |
| phone_number_syntax | text      | Yes      |    |    |        |
| create_timestamp    | twtz      | No       |    |    |        |

### `8. document_types`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| documents_type_id   | text      | No       | ✅ |    |
| type                | text      | No       |    |    |

### `9. documents`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| document_id         | text      | No       | ✅ |    |        |
| document_type       | text      | No       |    |  `documents_type.docements_type_id` |        |
| patient_id          | text      | No       |    |  `patients.patient_id`              |        |
| document            | text      | No       |    |    |        |

### `10. emergency_contacts`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| emergency_contact_id          | text      | No       | ✅  |    |        
| user_id                       | text      | No       |   |   `users.user_id`  |    | 
| name                          | text      | No       |   |   |    | 
| phone_number_1                | text      | Yes      |   |   |    | 
| phone_number_2                | text      | Yes      |   |   |    |
| phone_number_3                | text      | Yes      |   |   |    |
| email_1                       | text      | Yes      |   |   |    | 
| email_2                       | text      | Yes      |   |   |    |
| email_3                       | text      | Yes      |   |   |    |
| relationship_description      | text      | Yes      |   |   |    |
| remark                        | text      | Yes      |   |   |    |
| create_timestamp              | twtz   | No    |   |   |    |

### `11. genders`
<!-- the state of being male or female (typically used with reference to social and cultural differences rather than biological ones): traditional concepts of gender.-->

| Column      | Data Type | Nullable | PK | FK | Remark |
|-------------|-----------|----------|----|----|--------|
| gender_id   | text      | No       | ✅ |    |        |
| description | text      | No       |    |    |        |


### `12. investigation_attachments`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| ia_id               | text      | No       | ✅ |    |        |
| file_id             | text      | No       |   |  `attachments.attachment_id`       |        |
| investigation_id    | text      | No       |    | investigations.investigation_id   |        |
| remark              | text      | No       |    |    |       |


### `13. investigations`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| investigation_id          | text      | No       | ✅  |    |      |
| consultation_id           | text      | No       |     |  `consultations.consultations_id`  |      |
| investigation             | text      | No       |     |    |      |
| remark                    | text      | Yes      |     |    |      |
| response                  | text      | Yes      |     |    |      |


### `14. keywords`
<!--- Remember the list of auto-complete suggestions? You're welcome.-->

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
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| medication_variant_id | text      | No       | ✅ |    |        |
| medication_id         | text      | No       |    | `medications.medication_id`   |        |
| strength              | text      | No       |    |    |        |
| form                  | text      | No       |    |    |        |
| stock                 | smallint  | No       |    |    |        |
| user_id               | text      | No       |    |          `users.user_id`               |        |
| suitcase_id           | text      | No       |    | `suitcases_suitcase_id` |     |
| name                  | text      | No       |   |    |        |
| remark                | text      | Yes      |   |    |        |


### `16. medications`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| medication_id       | text      | No       | ✅ |    |        |
| create_timestamp    | twtz      | No       |    |    |        |
| user_id             | text      | No       |    | `users.user_id`   |        |
| medication          | text      | No       |    |    |        |


### `17. notifications`
<!--- -->

| Column          | Data Type | Nullable | PK | FK              | Remark |
|-----------------|-----------|----------|----|-----------------|--------|
| notification_id | text      | No       | ✅ |                 |        |
| message         | text      | No       |    |                 |        |
| read            | boolean   | No       |    |                 |        |
| user_id         | text      | No       |    | `users.user_id` |        |
| remind_date     | date      | No       |    |                 |        |


### `18. patients`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| patient_id          | text      | No       | ✅ |    |        |
| honorific           | text      | Yes      |    |    |        |
| first_name          | text      | No       |    |    |        |
| middle_name         | text      | Yes      |    |    |        |
| last_name           | text      | Yes      |    |    |        |
| address             | text      | Yes      |    |    |        |
| email               | text      | Yes      |    |    |        |
| birth_year          | smallint  | Yes      |    |    |        |
| birth_month         | smallint  | Yes      |    |    |        |
| birth_date          | smallint  | Yes      |    |    |        |
| create_timestamp    | text      | No       |    |    |        |
| clinic_id           | text      | No       |    | `clinics.clinic_id` |
| gender_id           | text      | Yes      |    | `genders.gender_id` |
| image_id            | text      | Yes      |    | `attachments.attachment_id` |
| blood_type_id       | text      | No       |    | `blood_types.bllod_typs` |
| phone_number_country_code   | text      | No       |    |`countries.countrt_id`      |
| phone_number        | text      | Yes      |    |    |
| native_name         | text      | Yes      |    |    |

### `19. pharmacies`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| pharmacy_id         | text      | No       | ✅ |    |        |
| visit_id            | text      | No       |    |`visits.visit_id`  |        |
| user_id             | text      | No       |    |`users.user_id`    |        |


### `20. prescriptions`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
|prescription_id          | text      | No       | ✅|    |       |
|consultation_id          | text      | No       |   | `consultations.consultation_id`   |       |
|medication_id            | text      | No       |   | `medications.medicaiton_id`       |       |
| prescription_detail     | text      | No       |   |  |
| prescribed              | boolean   | No       |   |  |



### `21. related_data`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| rd_id               | text      | No       | ✅  |    |        |
| data                | text      | No       |    |  |
| remark              | text      | Yes      |    |  |
|consultation_id      | text      | No       |   | `consultations.consultation_id`   | |
| category            | smallint      | No       |    |  |


### `22. relationships`
<!--the way in which two or more people or things are connected, or the state of being connected: the study will assess the relationship between unemployment and political attitudes.-->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| relationship_id     | text      | No       | ✅  |    |       |
|patient_id_1         | text      | No       |   | `patients.patient_id`   | |
|patient_id_2         | text      | No       |   | `patients.patient_id`   | |
| remark              | text      | Yes       |    |  |


### `23. roles`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| role_id                 | text         | No       | ✅|    |      |
| name                    | text         | No       |   |    |Default: false      |
| attachments_read        | boolean      | No       |   |    |Default: false      |
| attachments_write       | boolean      | No       |   |    |Default: false      |
| blocked_devices_read    | boolean      | No       |   |    |Default: false      |
| blocked_devices_write   | boolean      | No       |   |    |Default: false      |
| blood_types_read        | boolean      | No       |   |    |Default: false      |
| blood_types_write       | boolean      | No       |   |    |Default: false      |
| clinics_read            | boolean      | No       |   |    |Default: false      |
| clinics_write           | boolean      | No       |   |    |Default: false      |
| comments_read           | boolean      | No       |   |    |Default: false      |
| comments_write          | boolean      | No       |   |    |Default: false      |
| consultation_attachments_read  | boolean      | No       |   |    |Default: false      |
| consultation_attachments_write | boolean      | No       |   |    |Default: false      |
| consultations_read      | boolean      | No       |   |    |Default: false      |
| consultations_write     | boolean      | No       |   |    |Default: false      |
| countries_read          | boolean      | No       |   |    |Default: false      |
| countries_write         | boolean      | No       |   |    |Default: false      |
| document_types_read     | boolean      | No       |   |    |Default: false      |
| document_types_write    | boolean      | No       |   |    |Default: false      |
| documents_read          | boolean      | No       |   |    |Default: false      |
| documents_write         | boolean      | No       |   |    |Default: false      |
| emergency_contacts_read        | boolean      | No       |   |    |Default: false      |
| emergency_contacts_write       | boolean      | No       |   |    |Default: false      |
| genders_read            | boolean      | No       |   |    |Default: false      |
| genders_write           | boolean      | No       |   |    |Default: false      |
| investigation_attachments_read | boolean      | No       |   |    |Default: false      |
| investigation_attachments_write| boolean      | No       |   |    |Default: false      |
| investigations_read     | boolean      | No       |   |    |Default: false      |
| investigations_write    | boolean      | No       |   |    |Default: false      |
| keywords_read           | boolean      | No       |   |    |Default: false      |
| keywords_write          | boolean      | No       |   |    |Default: false      |
| medication_variants_read       | boolean      | No       |   |    |Default: false      |
| medication_variants_write      | boolean      | No       |   |    |Default: false      |
| medications_read        | boolean      | No       |   |    |Default: false      |
| medications_write       | boolean      | No       |   |    |Default: false      |
| notifications_read      | boolean      | No       |   |    |Default: false      |
| notifications_write          | boolean      | No       |   |    |Default: false      |
| patinets_read           | boolean      | No       |   |    |Default: false      |
| patients_write          | boolean      | No       |   |    |Default: false      |
| pharmacies_read         | boolean      | No       |   |    |Default: false      |
| pharmacies_write        | boolean      | No       |   |    |Default: false      |
| prescriptions_read      | boolean      | No       |   |    |Default: false      |
| prescriprions_write     | boolean      | No       |   |    |Default: false      |
| related_data_read       | boolean      | No       |   |    |Default: false      |
| related_data_write      | boolean      | No       |   |    |Default: false      |
| relationship_types_read       | boolean      | No       |   |    |Default: false      |
| relationship_types_write      | boolean      | No       |   |    |Default: false      |
| relationships_read      | boolean      | No       |   |    |Default: false      |
| relationships_write     | boolean      | No       |   |    |Default: false      |
| roles_read              | boolean      | No       |   |    |Default: false      |
| roles_write             | boolean      | No       |   |    |Default: false      |
| suitcases_read          | boolean      | No       |   |    |Default: false      |
| suitcases_write         | boolean      | No       |   |    |Default: false      |
| tokens_read             | boolean      | No       |   |    |Default: false      |
| tokens_write            | boolean      | No       |   |    |Default: false      |
| triages_read            | boolean      | No       |   |    |Default: false      |
| triages_write           | boolean      | No       |   |    |Default: false      |
| users_read              | boolean      | No       |   |    |Default: false      |
| users_write             | boolean      | No       |   |    |Default: false      |
| visits_read             | boolean      | No       |   |    |Default: false      |
| visits_write            | boolean      | No       |   |    |Default: false      |




### `24. suitcases`
<!--- A suitcase of medicaiton. I don't know how to explain-->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| suitcase_id         | text      | No       | ✅  |    |        |
| suitcase_name       | text      | No       |    |    |        |


### `25. tokens`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| token_id            | text      | No       | ✅ |    |        |
| expiry_timestamp    | twtz      | No       |    |    |        |
| device_id           | text      | No       |    |    |        |
| is_access_token     | boolean   | No       |    |    |        |
| user_id             | text      | No       |    |`users.user_id`|        |


### `26. triages`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| triage_id           | text      | No       | ✅ |    |        |
| visit_id            | text      | No       |    |`visits.visit_id`|       |
| user_id             | text      | No       |    |`users.user_id`  |        |
| systolic            | smallint  | Yes      |    |    |        |
| diastolic           | smallint  | Yes      |    |    |        |
| heart_rate          | smallint  | Yes      |    |    |        |
| respiratory_rate    | smallint  | Yes      |    |    |        |
| weight              | real      | Yes      |    |    |        |
| height              | real      | Yes      |    |    |        |
| temperature         | real      | Yes      |    |    |        |
| spo2                | smallint  | Yes      |    |    |        |
| last_deworming_tablet   | date  | Yes      |    |    |        |
| chief_complains     | text      | Yes      |    |    |        |
| remark              | text      | Yes      |    |    |        |
| start_timestamp     | twtz      | No       |    |    |        |
| end_timestamp       | twtz      | No       |    |    |        |
| edited_in_consultation| boolean | No       |    |    |Default: false        |
| head_circumference  | real      | Yes      |    |    |        |



### `27. users`
<!--- -->

| Column              | Data Type | Nullable | PK | FK | Remark |
|---------------------|-----------|----------|----|----|--------|
| user_id             | text      | No       | ✅  |    |        |
| gender_id           | text      | Yes      |    | `genders.gender_id` |        |
| role_id             | text      | Yes      |    | `roles.role_id` |        |
| honorific           | text      | Yes      |    |    |        |
| first_name          | text      | No       |    |    |        |
| middle_name         | text      | Yes      |    |    |        |
| last_name           | text      | Yes      |    |    |        |
| nickname            | text      | Yes      |    |    |        |
| username            | text      | No       |    |    |        |
| email               | text      | Yes      |    |    |        |
| salt                | text      | No       |    |    |        |
| processed_password  | text      | No       |    |    |        |
| birth_year          | smallint  | Yes      |    |    |        |
| birth_month         | smallint  | Yes      |    |    |        |
| birth_date          | smallint  | Yes      |    |    |        |
| create_timestamp    | text      | No       |    |    |        |
| image_id            | text      | Yes      |    | `attachments.attachment_id` |
| phone_number_country_code   | text      | No       |    |`countries.countrt_id`      |
| phone_number        | text      | Yes      |    |    |


### `28. visits`
<!--- The thing that connects triage, consultation and pharmacy records together 
-->
| Column           | Data Type | Nullable | PK | FK | Remark |
|------------------|-----------|----------|----|----|--------|
| visit_id         | text      | No       | ✅  |    |        |
| create_timestamp | twtz      | No       |    |    |        |
| tag              | text      | No       |    |    |        |
| next_station     | text      | Yes      |    |    |        |
| patient_id       | text      | No       |    |    |        |


<!--## SQL for creating tables (v2.0)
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
```-->