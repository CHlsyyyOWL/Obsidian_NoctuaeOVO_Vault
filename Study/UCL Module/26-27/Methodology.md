---
tags:
  - UK/ucl
Module: ECON0117
Daily Notes: 2026-11-16
---
⬇️Download Course Material From UCL
	https://moodle.ucl.ac.uk/my/
⬇️Download Course Material From Scpo
	https://moodle.sciences-po.fr/my/

🎓DashBoard: [[Academia.components]]

---
Borrowing ratio (i,t)= $$\beta1 Pilot(c) × Post(t) × Connected(i) + \beta2 Post(t) × Connected(i) + \beta3 Pilot(c) × Post(t) + Controls(i,t−1) + Firm FE + Year FE + error $$
control for=
1. Firm size：log (total assets)
2. Profitability：ROA
3. Tangibility：Fixed assets/Total assets
4. Growth：growth rate of annual total rev
5. Firm age: longer may seem more reliable  to bank
6. Ownership concentration：how much affected 
7. GDP per capita (city) ?

**or simpleDID only in pilot cities**
Borrowing ratio (i,t)= $$\beta1 Post(t) × Connected(i) + Controls(i,t−1) + Firm FE + Year FE + error $$
might be affected by national-wide anti-corruption movement 

**or 2 simpleDID grouped by connection**
Borrowing ratio (i,t)= $$\beta1 Post(t) × Pilot(c) + Controls(i,t−1) + Firm FE + Year FE + error $$
and then compare 2 $\beta$ , need a test of significance 


### Introduction

### literture review

### methodology
#### method
- triple DID grouped by connection**
	Borrowing ratio (i,t)= $$\beta1 Pilot(c) × Post(t) × Connected(i) + \beta2 Post(t) × Connected(i) + \beta3 Pilot(c) × Post(t) + Controls(i,t−1) + Firm FE + Year FE + error $$
		where $Controls(i,t−1)$ =
		1. Firm size：log (total assets)
		2. Profitability：ROA
		3. Tangibility：Fixed assets/Total assets
		4. Growth：growth rate of annual total rev
		5. Firm age: longer may seem more reliable  to bank
		6. Ownership concentration：how much affected 
		
	compare 2 $\beta$ , will conduct a test of significance 
		
#### - Justification
- comparing for firms in pilot and non-pilot firms show how borrowing would have changed with and without the policy.
- Comparing before and after removes shocks that hit all firms, such as national monetary policy.
- Running the DID separately for connected and unconnected firms answers the question directly. The gap narrows only if unconnected firms' borrowing rises more. and more feasible 
- Zhejiang only keeps provincial policy and the banking environment the same for both groups.

##### - Strengths
- efficiently compare as did removes the influence of xx
- reasonable amount of data to provide reliable outcome

##### - Limitations and responses

- Pilot cities were not chosen at random → compare pilot and non-pilot borrowing trends in 2010–2015.
- First batch began in August 2015, inside the before period → re-run without 2015.
- A 2016 national guideline covered all cities → the estimate measures earlier and stronger implementation in pilot cities.
- Borrowings include non-bank financial institutions, interpret results as credit from financial institutions as a whole.
- one province may not generalise → add Jiangsu if estimates are too imprecise.


#### - data plan:
- Connections fixed in 2014;  before first pilot implementation in aug 2015  after File 18 (2013) forced officials off company boards (Berkowitz, Lin & Liu 2022).
- 2016 excluded: The second batch of pilots, a transition year in which some pilot cities were treated for only part of the year
- Sample ends in 2019: From 2020, COVID-19 and the credit support that followed changed firm borrowing sharply, which would mix with the SCS effect.
![[data plan econ0117.png]]
How do I get them: 
- AkShare, an open-source Python library that collects publicly available Chinese financial data from websites such as Eastmoney
- 2014 annual reports are downloaded from CNINFO
- downloaded in bulk using Python scripts