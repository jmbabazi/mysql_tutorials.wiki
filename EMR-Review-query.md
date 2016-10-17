**Review questions**
* EMR ID / Treatment ID
* Individual & Date of review
* Treatment start date
* Indications for New Drugs (Treatment Initiation Form)
* Past TB treatment (previously treated for DS TB?)
* Past TB treatment (previously treated for DR TB?)
* Start date of most recent past treatment
* Case definition (WHO registration group or previously treated group)
* Situation
* Start date of AML
* Have any drugs been stopped? 

**sql query**

` SELECT   
	GROUP_CONCAT(DISTINCT patient_identifier.identifier) AS 'EMR ID',   
	(SELECT DISTINCT CAST(obs_datetime AS DATE) from obs where obs.concept_id=1210 and obs.voided=0 and obs.person_id=patient_identifier.patient_id)     
			AS 'Treatment start date',
	GROUP_CONCAT(if(obs.concept_id=338, (SELECT name from concept_name where concept_name.concept_id=obs.value_coded and concept_name_type='SHORT' and locale='en' and       
		concept_name.voided=0 and obs.voided=0), NULL)) AS 'Indications for New Drugs (Treatment initiation from)',
	GROUP_CONCAT(if(obs.concept_id=339, (select DISTINCT name from concept_name where concept_name.concept_id=obs.value_coded and concept_name_type='SHORT' and locale='en' and 
		concept_name.voided=0 and obs.voided=0), NULL))   AS 'Indication for new drugs: high risk of unfavourable outcome',
	GROUP_CONCAT(if(obs.concept_id=1583,
		(SELECT DISTINCT name from concept_name where concept_name.concept_id=obs.value_coded and concept_name_type='SHORT' and locale='en' and   
		concept_name.voided=0 and obs.voided=0), NULL)) AS 'Baseline, Has the patient ever been treated for TB in the past?', 
	GROUP_CONCAT(if(obs.concept_id=274, (SELECT DISTINCT name from concept_name where concept_name.concept_id=obs.value_coded and      
		concept_name_type='SHORT' and locale='en' and    concept_name.voided=0 and obs.voided=0 ), NULL)) AS 'Past TB treatment(previously treated for DSTB)',  
	GROUP_CONCAT(if(obs.concept_id=276, (SELECT DISTINCT name from concept_name where concept_name.concept_id=obs.value_coded and      concept_name_type='SHORT' and locale='en' and   
		concept_name.voided=0 and obs.voided=0), NULL)) AS 'Past TB treatment(previously treated for DRTB)',     
	(SELECT MAX(CAST(obs.value_datetime AS DATE)) from obs where obs.concept_id=714 and obs.person_id=patient_identifier.patient_id and  
		obs.voided=0) AS 'Start Date of the most recent TB treatment',  
	GROUP_CONCAT(if(obs.concept_id=326, (select DISTINCT name from concept_name where concept_name.concept_id=obs.value_coded and concept_name_type='FULLY_SPECIFIED' and locale='en' and 
		concept_name.voided=0 and obs.voided=0), NULL))   AS 'Case Definition(WHO registration group or previously treated group)',
	GROUP_CONCAT(if(obs.concept_id=1208, (select DISTINCT name from concept_name where concept_name.concept_id=obs.value_coded and concept_name_type='FULLY_SPECIFIED' and locale='en' and 
		concept_name.voided=0 and obs.voided=0), NULL))   AS 'Previously treated group'
 from obs 
 RIGHT JOIN patient_identifier on obs.person_id=patient_identifier.patient_id 
 GROUP BY patient_identifier.identifier ORDER BY patient_identifier.identifier;`