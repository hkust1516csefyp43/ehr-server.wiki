## SQL for creating tables (vX.X)
```sql
(INSERT the whole thing from vertabelo to here)
```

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

|Data type |Documentation                   |
|----------|--------------------------------|
|text      | |
|smallint  | |
|integer   | |
|bigint    | |
|boolean   | |
|date      | |
|timestamp | |
|timestampz| |

## Explaination of each table

### `Countries`
- Store information of a "country"

|Column             |Data Type |Nullable|PK|FK|Remark|
|-------------------|----------|--------|--|--|------|
|country_id         |text      |        |  |  |      |
|english_name       |text      |        |  |  |      |
|native_name        |text      |        |  |  |      |
|phone_country_code |smallint  |        |  |  |      |
|phone_number_syntax|text      |        |  |  |      |
|create_timestamp   |timestampz|No      |  |  |      |

### `Slums`
- Store information of a "slum"

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Relationships`
- Define relationships between patients

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Patients`
- (It is pretty self-explanatory)

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Users`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Comments`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Visits`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Triages`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Consultations`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Pharmacies`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Roles`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Tokens`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Inventories`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Inventory_updates`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Medications`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Receipts`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Diagnoses`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Diagnosis_histories`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Chief_complains`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Chief_complains_vs_diagnoses`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Blocked_devices`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||

### `Perscriptions`

|Column|Data Type|Nullable|PK|FK|Remark|
|------|------|--------|--|--|------|
|||||||
