## Summary
Sets the hours of the date.  

## Parameters
**`hour`**  
Type: `number`  
A number between 0 and 23, representing the hours.  
If a specified number is outside the expected range, the date information is updated accordingly. For example, if number of hours is 30, the day of month is incremented by 1, and 6 is used for the hours.

## Returns
Type: `DateTime`  
The current DateTime instance.

## Examples
**Sets the hours**:

    let date = new DateTime('2015-02-21T10:45:30Z');
    date.hour(15); // '2015-02-21T15:45:30Z'
    date.hour(30); // '2015-02-22T06:45:30Z'