# Mini-Project-PowerBI-College-Admission-Data
Data Visualization ,Apply Dax, Dashboard creation
Find new Measuers-Average of Admission Probability = AVERAGE('Mini Project College_Admission'[admission_probability])
Percentage of admission = DIVIDE([Total Admission],[Total Students],0)*100
Scholorship elegible students = CALCULATE(COUNTROWS('Mini Project College_Admission'),'Mini Project College_Admission'[scholarship_eligibility]="Yes") 
Total Admission = CALCULATE(COUNTROWS('Mini Project College_Admission'),'Mini Project College_Admission'[admission_status]="Admitted")
Total Rejected = CALCULATE(COUNTROWS('Mini Project College_Admission'),'Mini Project College_Admission'[admission_status]="Rejected")
Total Students = COUNTROWS('Mini Project College_Admission')
