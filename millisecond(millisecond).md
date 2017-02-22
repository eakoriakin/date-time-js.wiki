## Summary
Sets the milliseconds of the date.  

## Parameters
**`millisecond`**  
Type: `number`  
A number between 0 and 999, representing the milliseconds.  
If a specified number is outside the expected range, the date information is updated accordingly. For example, if number of milliseconds is 1005, the number of seconds is incremented by 1, and 5 is used for the milliseconds.

## Returns
Type: `DateTime`  
Current `DateTime` instance.

## Examples
**Sets the milliseconds**:

    let date = new DateTime('2015-02-21T10:45:30.000Z');
    date.millisecond(10);   // '2015-02-21T10:45:30.010Z'
    date.millisecond(1005); // '2015-02-21T10:45:31.005Z'

**Result**:

    