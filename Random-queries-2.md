Calculating patients on DLM and BDQ, check where I have ###################
################
SELECT GROUP_CONCAT(DISTINCT patient_identifier.identifier) AS 'EMR ID',  
(SELECT MIN(CAST(scheduled_date  AS DATE)) from orders where (date_created BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00') 
and orders.order_action = 'NEW'
and orders.concept_id=1251 and orders.voided=0 and orders.patient_id=patient_identifier.patient_id) 
AS 'SCHEDULED START DATE OF BDQ'
from orders  
JOIN patient_identifier on orders.patient_id=patient_identifier.patient_id   
 GROUP BY patient_identifier.identifier ORDER BY patient_identifier.identifier LIMIT 0, 1000;
################

####DLM###############
SELECT COUNT(patient_id)
from orders where (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00'  and 
            order_action = 'NEW' and concept_id=1252 and 
            voided=0);
            
#########BDQ#################
###1
SELECT COUNT(
			IF (
			DATE(scheduled_date) BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00', 1,0
            ))
from orders where (date_created BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00' and concept_id=1251 and 
            voided=0) ;
            
######2
SELECT COUNT(DISTINCT patient_id)
from orders where (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00'  and 
					date_created BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00' and
					order_action = 'NEW' and concept_id=1251 and 
					voided=0);

###########3 to this day.
SELECT COUNT(DISTINCT patient_id)
from orders where (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00'  and 
					date_created BETWEEN '2016-01-01 00:00:00' AND '2016-10-18 00:00:00' and
					order_action = 'NEW' and concept_id=1251 and 
					voided=0);

#########GROUP CONCAT
SELECT GROUP_CONCAT(patient_id) AS 'Orders',
	(SELECT COUNT(DISTINCT patient_id)
		from orders where (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00'  and 
					date_created BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00' and
					order_action = 'NEW' and concept_id=1251 and 
					voided=0)) AS 'Patients on BDQ',
	(SELECT COUNT(DISTINCT patient_id)
		from orders where (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00'  and 
					date_created BETWEEN '2016-01-01 00:00:00' AND '2016-10-18 00:00:00' and
					order_action = 'NEW' and concept_id=1251 and 
					voided=0)) AS 'Patients on BDQ to this date',
	(SELECT COUNT(DISTINCT patient_id)
		from orders where (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00'  and 
					date_created BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00' and
					order_action = 'NEW' and concept_id=1252 and 
					voided=0)) AS 'Patients on DLM to this date',
	(SELECT COUNT(DISTINCT patient_id)
		from orders where (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00'  and 
					date_created BETWEEN '2016-01-01 00:00:00' AND '2016-10-18 00:00:00' and
					order_action = 'NEW' and concept_id=1252 and 
					voided=0)) AS 'Patients on DLM to this date',
	(SELECT COUNT(DISTINCT patient_id)
		from orders) AS 'TOTAL number of Patients(Patients who atleast have a TB drug entered into the EMR'
from orders;



######################
 

SELECT GROUP_CONCAT(DISTINCT patient_identifier.identifier) AS 'EMR ID',  
(SELECT MIN(CAST(scheduled_date  AS DATE)) from orders where (date_created BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00') 
and orders.order_action = 'NEW'
and orders.concept_id=1251 and orders.voided=0 and orders.patient_id=patient_identifier.patient_id) 
AS 'SCHEDULED START DATE OF BDQ'
(SELECT MIN(CAST(scheduled_date  AS DATE)) from orders where (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00') 
and orders.concept_id=1252 and orders.voided=0 and orders.patient_id=patient_identifier.patient_id)          AS 'SCHEDULED START DATE OF DLM', 
(SELECT MIN(CAST(date_created  AS DATE)) from orders where (date_created BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00') and orders.concept_id=1251 and 
orders.voided=0 and orders.patient_id=patient_identifier.patient_id)          AS 'DATE BDQ DATE WAS ENTERED INTO THE EMR',   
(SELECT MIN(CAST(date_created  AS DATE)) from orders where (date_created BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00') 
and orders.concept_id=1252 and orders.voided=0 and orders.patient_id=patient_identifier.patient_id)          
AS 'DATE DLM DATE WAS ENTERED INTO THE EMR'  from orders  
JOIN patient_identifier on orders.patient_id=patient_identifier.patient_id   
 GROUP BY patient_identifier.identifier ORDER BY patient_identifier.identifier LIMIT 0, 1000;

SELECT GROUP_CONCAT(DISTINCT patient_identifier.identifier) AS 'EMR ID',  (SELECT MIN(CAST(scheduled_date  AS DATE)) from orders where
 (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00') and orders.concept_id=1251 and orders.voided=0 and orders.patient_id=patient_identifier.patient_id)   
 AS 'SCHEDULED START DATE OF BDQ',  (SELECT MIN(CAST(scheduled_date  AS DATE)) from orders where (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00') and
 orders.concept_id=1252 and orders.voided=0 and orders.patient_id=patient_identifier.patient_id)         
 AS 'SCHEDULED START DATE OF DLM'
 #(SELECT MIN(CAST(date_created  #AS DATE)) from orders where orders.concept_id=1251 and orders.voided=0 and orders.patient_id=patient_identifier.patient_id)         
 #AS 'DATE BDQ DATE WAS ENTERED INTO THE EMR',   (SELECT MIN(CAST(date_created  AS DATE)) 
 #from orders where orders.concept_id=1251 and orders.voided=0 and orders.patient_id=patient_identifier.patient_id)         
 #AS 'DATE DLM DATE WAS ENTERED INTO THE EMR'  
 from orders   JOIN patient_identifier on orders.patient_id=patient_identifier.patient_id   
 GROUP BY patient_identifier.identifier ORDER BY patient_identifier.identifier LIMIT 0, 1000;


SELECT   p.patientProgramId        AS patientProgramId,  
 p.patient_id as patientID,   p.startDate AS startDate,   p.drugName      AS drugName FROM   
 (SELECT      pp.patient_program_id                                                                           
 AS patientProgramId,       pp.patient_id AS patient_id,      IF(drug_order.drug_non_coded IS NULL, drug.name, drug_order.drug_non_coded)               
 AS drugName,      MIN(IF(Date(orders.scheduled_date) IS NULL, Date(orders.date_activated), Date(orders.scheduled_date))) AS startDate    FROM
 patient_program pp      INNER JOIN episode_patient_program epp ON epp.patient_program_id = pp.patient_program_id and pp.voided=0 
 INNER JOIN episode_encounter ee ON epp.episode_id = ee.episode_id     
 INNER JOIN orders orders ON ee.encounter_id = orders.encounter_id AND orders.order_action != 'DISCONTINUE' AND orders.voided = 0   
 INNER JOIN drug_order drug_order ON orders.order_id = drug_order.order_id      INNER JOIN drug drug ON drug_order.drug_inventory_id = drug.drug_id AND drug.retired = 0   
 GROUP BY pp.patient_program_id, drug.name   ) p WHERE   p.startDate <= "#endDate#"   AND   p.startDate >= "#startDate#"   AND   (cast(p.startDate AS DATE) >= "2015-04-01") LIMIT 0, 1000 ;
 
# SELECT   p.patientProgramId        AS patientProgramId,   p.patient_id as patientID,   p.startDate AS startDate,   p.drugName     
# AS drugName FROM   (SELECT      pp.patient_program_id                                                                            
# AS patientProgramId,       pp.patient_id AS patient_id,      IF(drug_order.drug_non_coded IS NULL, drug.name, drug_order.drug_non_coded)            
# AS drugName,      MIN(IF(Date(orders.scheduled_date) IS NULL, Date(orders.date_activated), Date(orders.scheduled_date))) AS startDate    FROM      patient_program pp   
# INNER JOIN episode_patient_program epp ON epp.patient_program_id = pp.patient_program_id and pp.voided=0      INNER JOIN episode_encounter ee ON epp.episode_id = ee.episode_id     
# INNER JOIN orders orders ON ee.encounter_id = orders.encounter_id AND orders.order_action != 'DISCONTINUE' AND orders.voided = 0     
# INNER JOIN drug_order drug_order ON orders.order_id = drug_order.order_id      INNER JOIN drug drug ON drug_order.drug_inventory_id = drug.drug_id AND drug.retired = 0  
# GROUP BY pp.patient_program_id, drug.name   ) p WHERE   p.startDate <= "2016-07-01"   AND   p.startDate >= "2015-12-31"   AND   (cast(p.startDate AS DATE) >= "2015-04-01") LIMIT 0, 1000
 
 SELECT GROUP_CONCAT(DISTINCT patient_identifier.identifier) AS 'EMR ID',  (SELECT MIN(CAST(scheduled_date  AS DATE)) 
 from orders where (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00') and orders.order_action != 'DISCONTINUE' 
 and orders.concept_id=1251 and orders.voided=0 and orders.patient_id=patient_identifier.patient_id)         
 AS 'SCHEDULED START DATE OF BDQ',  (SELECT MIN(CAST(scheduled_date  AS DATE)) from orders where (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00') 
 and orders.order_action != 'DISCONTINUE' and orders.concept_id=1252 and orders.voided=0 and orders.patient_id=patient_identifier.patient_id)         
 AS 'SCHEDULED START DATE OF DLM',  (SELECT MIN(CAST(date_created  AS DATE)) from orders where (date_created BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00')
 and orders.order_action != 'DISCONTINUE' and orders.concept_id=1251 and orders.voided=0 and orders.patient_id=patient_identifier.patient_id)     
 AS 'DATE BDQ DATE WAS ENTERED INTO THE EMR',   (SELECT MIN(CAST(date_created  AS DATE)) from orders where (date_created BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00')
 and orders.order_action != 'DISCONTINUE' and orders.concept_id=1252 and orders.voided=0 and orders.patient_id=patient_identifier.patient_id)       
 AS 'DATE DLM DATE WAS ENTERED INTO THE EMR'  from orders   JOIN patient_identifier on orders.patient_id=patient_identifier.patient_id   
 GROUP BY patient_identifier.identifier ORDER BY patient_identifier.identifier LIMIT 0, 1000 ;
 
 SELECT count(DISTINCT patient_id)
 from orders where (scheduled_date BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00') and 
 (date_created BETWEEN '2016-01-01 00:00:00' AND '2016-07-01 00:00:00') and orders.concept_id=1251 and orders.voided=0 and orders.order_action != 'NEW' LIMIT 0, 1000 ;