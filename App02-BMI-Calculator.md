# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### Activity Diagram
![Activity Diagram](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/ConsoleAppProject/App02/Activity_Diagram.png)
### UML Class Diagram
![Activity Diagram](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/ConsoleAppProject/App02/App02_classes_Diagrams.png)
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/app2%20screenshot1.png)    
![BMI Calculator](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/app2%20screenshot2.png)    


### Web Screen Shots 
   
 
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test        | Data Entered                        | Expected Result | Actual Result | Comments |
|:-------:|----------------------|------------------------------------|------------------|---------------|----------|
| 01      | Underweight min      | height = 1.625, weight = 45.5       | BMI = 17.23      | 17.23         | OK       |
| 02      | Underweight max      | height = 1.625, weight = 47.1       | BMI = 17.84      | 17.84         | OK       |
| 03      | Normal weight        | height = 1.75, weight = 60.0        | BMI = 19.59      | 19.59         | OK       |
| 04      | Normal Weight           | height = 1.80, weight = 70.0        | BMI = 21.60      | 21.60         | OK       |
| 05      | Over weight        | height = 1.65, weight = 68.0        | BMI = 24.97      | 24.97         | OK       |
| 06      | Overweight                | height = 1.70, weight = 80.0        | BMI = 27.68      | 27.68         | OK       |
| 07      | Obese Class I          | height = 1.57, weight = 75.0        | BMI = 30.42      | 30.42         | OK       |
| 08      | Obese Class I           | height = 1.77, weight = 95.0        | BMI = 30.32      | 30.32         | OK       |
| 09      | Obese Class II           | height = 1.54, weight = 84.0        | BMI = 35.41      | 35.41         | OK       |
| 10      | Obese Class II           | height = 1.62, weight = 95.0        | BMI = 36.19      | 36.19         | OK       |
| 11      | Obese Class III        | height = 1.54, weight = 97.0        | BMI = 40.90      | 40.90         | OK       |
| 12      | Obese Class III                 | height = 1.60, weight = 110.0        | BMI = 42.96      | 42.96         | OK       |
| 13      | Underweight min      | stones = 7, pounds = 10, feet = 5, inches = 8 | BMI = 16.42  | 16.42         | OK       |
| 14      | Underweight max      | stones = 8, pounds = 0, feet = 6, inches = 0 | BMI = 15.19  | 15.19         | OK       |
| 15      | Normal weight        | stones = 10, pounds = 5, feet = 5, inches = 10 | BMI = 20.80 | 20.80         | OK       |
| 16      | Normal Weight           | stones = 11, pounds = 1, feet = 5, inches = 8 | BMI = 23.56 | 23.56         | OK       |
| 17      | Overweight                 | stones = 15, pounds = 0, feet = 6, inches = 4 | BMI = 25.55 | 25.55         | OK       |
| 18      | Overweight          | stones = 13, pounds = 1, feet = 5, inches = 8 | BMI = 27.82 | 27.82         | OK       |
| 19      | Obese Class I           | stones = 13, pounds = 1, feet = 5, inches = 3 | BMI = 32.41 | 32.41         | OK       |
| 20      | Obese Class I                 | stones = 14, pounds = 2, feet = 5, inches = 6 | BMI = 31.95 | 31.95         | OK       |
| 21      | Obese Class II          | stones = 15, pounds = 1, feet = 5, inches = 3 | BMI = 37.37 | 37.37         | OK       |
| 22      | Obese Class II                 | stones = 14, pounds = 1, feet = 5, inches = 2 | BMI = 36.02.88 | 36.02         | OK       |
| 23      | Obese Class III        | stones = 16, pounds = 2, feet = 5, inches = 1 | BMI = 42.69 | 42.69         | OK       |
| 24      | Obese Class III                 | stones = 17, pounds = 3, feet = 5, inches = 0 | BMI = 47.06 | 47.06         | OK       |



Test 1

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/1B.png)   

Test 2

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/2b.png)   

Test 3

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/3b.png)   


Test 4

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/4b.png)   

Test 5

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/5bbb.png)   

Test 6

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/6b.png)   

Test 7

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/7bb.png)   

Test 8

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/8bb.png)   

Test 9

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/9bb.png)   

Test 10

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/10bb.png)   

Test 11

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/11bb.png)   

Test 12

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/12bb.png) 

Test 13

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/13b.png)   

Test 14

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/14b.png)   

Test 15

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/15b.png) 

Test 16

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/16b%20(2).png) 

Test 17

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/17b.png) 

Test 18

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/18b.png) 

Test 19

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/19b.png) 

Test 20

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/20b.png) 

Test 21

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/21b.png) 

Test 22

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/22b.png) 

Test 23

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/23b.png) 

Test 24

![Screenshot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App02%20new%20test/24b.png) 


  




*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
1. Need to have a more user details (Name, age, gender).
2. The system provides the user to have many options to calculate the BMI.
3. Allow the users to define custom BMI categories to help meet their specific health guidelines.
4. Introduce graphs or visual aids that display the user’s BMI in relation to the BMI categories.
5. Provide more detailed information on health risks associated with different BMI ranges. This could include not just BAME groups but other demographics like age and sex.