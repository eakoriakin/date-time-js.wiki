## Summary
Sets the seconds of the date.  

## Parameters
**`second`**  
Type: `number`  
A number between 0 and 59, representing the seconds.  
If a specified number is outside the expected range, the date information is updated accordingly. For example, if number of seconds is 100, the number of minutes is incremented by 1, and 40 is used for the seconds.

## Returns
Type: `DateTime`  
The current DateTime instance.

## Examples
**Sets the seconds**:

    let date = new DateTime('2015-02-21T10:45:30Z');
    date.second(10);  // '2015-02-21T10:45:10Z'
    date.second(100); // '2015-02-21T10:46:40Z'