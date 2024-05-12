# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
![Activity Diagram](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/ConsoleAppProject/App01/Activity%20Diagram.png)
### Class Diagram
![Activity Diagram](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/ConsoleAppProject/App01/UML_Class%20Diagram%20(1).png)


## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Unite%20testing%20distance%20converter.png)


### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 |5280  |OK |
| 02 | Miles to Feet | miles = 2.0 | 10560 |10560  |OK |
| 03 | Feet to Miles | feet = 5280 | 1.0 |1.0  |OK |
| 04 | Feet to Miles | feet = 10560 | 2.0 |2.0  |OK |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 |1609.34  |OK|
| 06 | Miles to Metres | miles = 2.0 | 3218.68 |3218.68  |OK|
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 |OK |
| 08 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 |OK |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 |3.28084  |OK |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 |6.56168  |OK |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 |1.0  |OK |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 |2.0  |OK |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat |error: please enter valid number  |OK|
| 02 | Invalid distance | miles = -50 | Error Message & repeat |error: please enter valid number  |Ok |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | error, Invalid Input |Ok |


Miles To Feet


![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Miles%20to%20feet.png)

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App01%20new%20test/miles%20to%20feet%202.png)


Feet To Miles

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Feet%20to%20miles.png)

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App01%20new%20test/feet%20to%20miles%202.png)


Metres To Feet

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Metres%20to%20feet.png)

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App01%20new%20test/metres%20to%20feet%202.png)


Feet To Metres

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Feet%20to%20Metres.png)

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App01%20new%20test/feet%20to%20metres%202.png)


Metres To Miles

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Metres%20to%20Miles.png)

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App01%20new%20test/metres%20to%20miles%202.png)


Miles To Metres

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/Miles%20to%20Metres.png)

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App01%20new%20test/miles%20to%20metres%202.png)

Invalid Distance 1

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App01%20new%20test/invalid%201.png)

Invalid Distance 2

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App01%20new%20test/invalid%202.png)

Invalid Unit Choice

![Screen Shot](https://github.com/husnainsunny36/CO453-Console-Apps15/blob/master/Images/App01%20new%20test/invalid%203.png)




## Evaluation
1. No option to go back and changer the input once is entered.
2. Need user interface improvement for the distance convertor.
3. Converter have only three units to convert. 
4. User should have more conversion option.
5. System only do one conversation at the time.
