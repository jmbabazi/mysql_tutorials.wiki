`select identifier as EMR_ID from patient_identifier`

`select patient_identifier.identifier as "EMR ID", obs.person_id from patient_identifier inner join obs on obs.person_id=patient_identifier.patient_id;`  **SAME AS** `select table_name1.column_name1 as "TITLE", table_name2.column_name2 from table_name1 inner join table_name2 on table_name1.column_name1=table_name2.column_name3`


### select one row without duplicate entries.
`select **DISTINCT** patient_identifier.identifier as "EMR ID", obs.person_id from patient_identifier inner join obs on obs.person_id=patient_identifier.patient_id;`
