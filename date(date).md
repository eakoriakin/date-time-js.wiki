## Summary
Sets the day of the month of the date.  

## Parameters
**`date`**  
Type: `Number`  
A number representing the day of the month.  
If a specified number is outside of the range of date values for the month, the date information is updated accordingly. 
For example, if the day of the month is 0, the date is set to the last day of the previous month.

## Returns
Type: `DateTime`  
Current `DateTime` instance.

## Examples
**Sets the day of the month**:

    var date = new DateTime('2015-02-21T10:45:30Z');
    date.date(15);                                   // '2015-02-15T10:45:30Z'
    date.date(0);                                    // '2015-01-31T10:45:30Z'