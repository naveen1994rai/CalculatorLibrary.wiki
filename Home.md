Welcome to the CalculatorLibrary wiki!

This document contains the description for all the APIs used in this project.

1. Home Page
## Resource Description
Returns a welcome message "Welcome to a simple yet powerful calculator by Megasoft"

## Endpoints
GET /

## Parameters
None

## Request Example
* Via terminal:
curl -X GET -H "Content-Type:application/json" http://127.0.0.1:5000/
* Via browser
http://localhost:5000/

## Response Example
Welcome to a simple yet powerful calculator by Megasoft

2. Addition
## Resource Description
Computes the sum of 2 numbers

## Endpoint
POST /add

## Parameters
INT/REAL "argument1":<<value>>, "argument1=2":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"argument1":215,"argument2":98.42}' http://127.0.0.1:5000/add
* Via browser
http://localhost:5000/add?argument1=215&argument2=98.42

## Response Example
{
  "answer": 313.42
}

3. Subtraction
## Resource Description
Computes the difference of 2 numbers

## Endpoint
POST /sub

## Parameters
INT/REAL "argument1":<<value>>, "argument1=2":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"argument1":215,"argument2":98.42}' http://127.0.0.1:5000/sub

## Response Example
{
  "answer": 116.58
}

4. Multiplication
## Resource Description
Computes the product of 2 numbers

## Endpoint
POST /mul

## Parameters
INT/REAL "argument1":<<value>>, "argument1=2":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"argument1":215,"argument2":98.42}' http://127.0.0.1:5000/mul

## Response Example
{
  "answer": 21160.3
}

5. Division
## Resource Description
Computes the division of 2 numbers

## Endpoint
POST /div

## Parameters
INT/REAL "argument1":<<value>>, "argument1=2":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"argument1":215,"argument2":98.42}' http://127.0.0.1:5000/div

## Response Example
{
  "answer": 2.18
}

6. Sqrt
## Resource Description
Computes the square root of a number

## Endpoint
POST /sqrt

## Parameters
INT/REAL "value":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"value":215}' http://127.0.0.1:5000/sqrt

## Response Example
{
  "answer": 14.66
}

7. Crt
## Resource Description
Computes the cubic root of a number

## Endpoint
POST /crt

## Parameters
INT/REAL "value":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"value":215}' http://127.0.0.1:5000/crt

## Response Example
{
  "answer": 5.99
}

8. Factorial
## Resource Description
Computes the factorial of a number

## Endpoint
POST /factorial

## Parameters
INT "value":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"value":4}' http://127.0.0.1:5000/factorial

## Response Example
{
  "answer": 24
}

9. Power
## Resource Description
Computes the power of a number to the given number

## Endpoint
POST /power

## Parameters
INT/REAL "argument1":<<value>>, "argument1=2":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"argument1":2,"argument2":8.42}' http://127.0.0.1:5000/power

## Response Example
{
  "answer": 342.51
}

10. Modulus
## Resource Description
Computes the modulus of 2 numbers

## Endpoints
POST /modulus

## Parameters
INT "argument1":<<value>>, "argument1=2":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"argument1":233,"argument2":8}' http://127.0.0.1:5000/modulus

## Response Example
{
  "answer": 1
}

11.Vector Length
## Resource Description
Computes the length of a given vector (x,y)

## Endpoints
POST /vector_Length

## Parameters
INT "argument1":<<value>>, "argument1=2":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"argument1":23,"argument2":3}' http://127.0.0.1:5000/vector_Length

## Response Example
{
  "answer": 23.19
}

12. Cosine
## Resource Description
Computes the cosine of an angle (degrees/radians)

## Endpoints
POST /cos

## Parameters
TEXT "format":<<value>>, REAL "angle":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"format":"degrees","angle":45}' http://127.0.0.1:5000/cos

## Response Example
{
  "answer": 0.71
}

13. Sine
## Resource Description
Computes the sine of an angle (degrees/radians)

## Endpoints
POST /sin

## Parameters
TEXT "format":<<value>>, REAL "angle":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"format":"degrees","angle":60}' http://127.0.0.1:5000/sin

## Response Example
{
  "answer": 0.5
}

14. Tan
## Resource Description
Computes the tan of an angle (degrees/radians)

## Endpoints
POST /tan

## Parameters
TEXT "format":<<value>>, REAL "angle":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"format":"degrees","angle":60}' http://127.0.0.1:5000/tan

## Response Example
{
  "answer": 1.73
}

15. Acos
## Resource Description
Computes the cosine inverse of a value and returns the angle in radians

## Endpoints
POST /acos

## Parameters
 REAL "value":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"value":1}' http://127.0.0.1:5000/acos

## Response Example
{
  "answer": 0.0, 
  "format": "radians"
}

16.Asin
## Resource Description
Computes the sine inverse of a value and returns the angle in radians

## Endpoints
POST /asin

## Parameters
 REAL "value":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"value":1}' http://127.0.0.1:5000/asin

## Response Example
{
  "answer": 1.57, 
  "format": "radians"
}

17. Atan
## Resource Description
Computes the tan inverse of a value and returns the angle in radians

## Endpoints
POST /tan

## Parameters
 REAL "value":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"value":1}' http://127.0.0.1:5000/atan

## Response Example
{
  "answer": 0.79, 
  "format": "radians"
}

18. Log
## Resource Description
Computes the log of a number for the given base (default base is e)

## Endpoints
POST /log

## Parameters
 REAL "number":<<value>>; INT "base":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"number":2.35, "base":10}' http://127.0.0.1:5000/log

## Response Example
{
  "answer": 0.37
}

19. Delete memory register value (MR)
## Resource Description
Removes the stored value

## Endpoints
POST /var_Remove

## Parameters
None

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" http://127.0.0.1:5000/var_Remove

## Response Example
{
  "answer": "cleared memory register"
}

20. Store value in memory register
## Resource Description
Stores a given value to be used later for computations.

## Endpoints
POST /var_Store

## Parameters
REAL "value":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"value":23.65}' http://127.0.0.1:5000/var_Store

## Response Example
{
  "answer": 23.65, 
  "status": "successfully stored new value"
}

21. Display the stored value
## Resource Description
Displays the stored value

## Endpoints
GET /print_Store

## Parameters
None

## Request Example
* Via terminal:
 curl -X GET -H "Content-Type:application/json" http://127.0.0.1:5000/print_Store

## Response Example
{
  "answer": 23.65
}

22. Using stored value for calculations
## Resource Description
Uses the stored value for add/sub

## Endpoints
POST /add_sub_Store

## Parameters
TEXT "operation":<<text>>; REAL "value":<<value>>

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"operation":"add","value":43.2}' http://127.0.0.1:5000/add_sub_Store

## Response Example
{
  "answer": 66.85
}

23. Retrieve records via the specified date
## Resource Description
Retrieves the history of all calculations executed on a given day from the sqlite database.
Writes the output in a csv file.

## Endpoints
POST /query_by_Date

## Parameters
TEXT "date":<<2019-08-01>>
The format for date is 'YYYY-MM-DD'.

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"date":"2019-08-03"}' http://127.0.0.1:5000/query_by_Date

## Response Example
{
  "answer": "file successfully created"
}

24. Retrieve records within the specified dates
## Resource Description
Retrieves the history of all calculations executed within the given dates.
Writes the output in a csv file.

## Endpoints
POST /query_by_range_Date

## Parameters
TEXT "start":<<2019-08-01>>; "end":<<2019-08-03>>
The format for date is 'YYYY-MM-DD'.

## Request Example
* Via terminal:
 curl -X POST -H "Content-Type:application/json" -d '{"start":"2019-08-01","end":"2019-08-03"}' http://127.0.0.1:5000/query_by_range_Date

## Response Example
{
  "answer": "file successfully created"
}




