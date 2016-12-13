## Summary
Sets the milliseconds of the date.  

## Parameters
**`millisecond`**  
A number between 0 and 999, representing the milliseconds.  
If you specify a number outside the expected range, the date information is updated accordingly. For example, if you specify 1005, the number of seconds is incremented by 1, and 5 is used for the milliseconds.  
Type: `Number`

## Returns
Current `DateTime` instance.  
Type: `DateTime`

## Examples
**Sets the milliseconds**:

    var date = new DateTime('2015-02-21T10:45:30.000Z');
    date.millisecond(10);

**Result**:

    '2015-02-21T10:45:30.010Z'