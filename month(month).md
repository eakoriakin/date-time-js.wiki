## Summary
Sets the month of the date.  

## Parameters
**`month`**  
Type: `number`  
A number between 0 and 11, representing the month. 0 corresponds to January, 1 to February, and so on.  
If a specified number is outside the expected range, the date information is updated accordingly. For example, if the month is 15, the year is incremented by 1, and 3 is used for the month.

## Returns
Type: `DateTime`  
The current DateTime instance.

## Examples
**Sets the month**:

    let date = new DateTime('2015-02-21T10:45:30Z');
    date.month(2);  // '2015-03-21T10:45:30Z'
    date.month(15); // '2016-04-21T10:45:30Z'