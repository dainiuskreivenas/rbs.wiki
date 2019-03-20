+,-,/,* Operations can be perfomed in Test conditions and Asserting new items.

Test Condtions Example:

("Test",({operator},({calcOperator}, {leftValue}, {rightValue1}),{rightValue2})) - this will pass as True

- {operator} - <,>,=,<>
- ({calcOperator}, {leftValue}, {rigthValue}) - left value of Test operation
    - {calcOperator} - +,-,/,*
    - {leftValue} - left value of calculation
    - {rightValue} - right value of calculation
- {rightValue2} - right value of Test Operation

Similary, the attribute values in the Assert statements can be calculated values:

("assert, ("factName", (("+",2,2),"Attribute2"))) - will assert a fact: ("factName", (4,"Attribute"))