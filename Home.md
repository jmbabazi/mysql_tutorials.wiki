Welcome to the mysql_tutorials wiki!

* select gender, given_name, middle_name, family_name from person right join person_name ON person_name.person_id=person.person_id;

* select gender, given_name, middle_name, family_name from person inner join person_name  where person_name.person_id=person.person_id;

* select gender, given_name, middle_name, family_name from person left join person_name ON person_name.person_id=person.person_id;

* select gender, given_name, middle_name, family_name from person left outer join person_name ON person_name.person_id=person.person_id;

Number of concepts so far created
* select max(concept_id) from concept_name;
