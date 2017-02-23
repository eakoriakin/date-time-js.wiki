## Summary
Sets the minutes of the date.  

## Parameters
**`minute`**  
Type: `number`  
A number between 0 and 59, representing the minutes.  
If a specified number is outside the expected range, the date information is updated accordingly. For example, if number of minutes is 100, the number of hours is incremented by 1, and 40 is used for the minutes.

## Returns
Type: `DateTime`  
The current DateTime instance.

## Examples
**Sets the minutes**:

    let date = new DateTime('2015-02-21T10:45:30Z');
    date.minute(10);  // '2015-02-21T10:55:30Z'
    date.minute(100); // '2015-02-21T10:56:40Z'

    