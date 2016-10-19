concept table
+---------------+--------------+------+-----+---------+----------------+
| Field         | Type         | Null | Key | Default | Extra          |
+---------------+--------------+------+-----+---------+----------------+
| concept_id    | int(11)      | NO   | PRI | NULL    | auto_increment |
| retired       | tinyint(1)   | NO   |     | 0       |                |
| short_name    | varchar(255) | YES  |     | NULL    |                |
| description   | text         | YES  |     | NULL    |                |
| form_text     | text         | YES  |     | NULL    |                |
| datatype_id   | int(11)      | NO   | MUL | 0       |                |
| class_id      | int(11)      | NO   | MUL | 0       |                |
| is_set        | tinyint(1)   | NO   |     | 0       |                |
| creator       | int(11)      | NO   | MUL | 0       |                |
| date_created  | datetime     | NO   |     | NULL    |                |
| version       | varchar(50)  | YES  |     | NULL    |                |
| changed_by    | int(11)      | YES  | MUL | NULL    |                |
| date_changed  | datetime     | YES  |     | NULL    |                |
| retired_by    | int(11)      | YES  | MUL | NULL    |                |
| date_retired  | datetime     | YES  |     | NULL    |                |
| retire_reason | varchar(255) | YES  |     | NULL    |                |
| uuid          | char(38)     | NO   | UNI | NULL    |                |
+---------------+--------------+------+-----+---------+----------------+

concept_name table
+-------------------+--------------+------+-----+---------+----------------+
| Field             | Type         | Null | Key | Default | Extra          |
+-------------------+--------------+------+-----+---------+----------------+
| concept_name_id   | int(11)      | NO   | PRI | NULL    | auto_increment |
| concept_id        | int(11)      | YES  | MUL | NULL    |                |
| name              | varchar(255) | NO   | MUL |         |                |
| locale            | varchar(50)  | NO   |     |         |                |
| locale_preferred  | tinyint(1)   | YES  |     | 0       |                |
| creator           | int(11)      | NO   | MUL | 0       |                |
| date_created      | datetime     | NO   |     | NULL    |                |
| concept_name_type | varchar(50)  | YES  |     | NULL    |                |
| voided            | tinyint(1)   | NO   |     | 0       |                |
| voided_by         | int(11)      | YES  | MUL | NULL    |                |
| date_voided       | datetime     | YES  |     | NULL    |                |
| void_reason       | varchar(255) | YES  |     | NULL    |                |
| uuid              | char(38)     | NO   | UNI | NULL    |                |
+-------------------+--------------+------+-----+---------+----------------+


