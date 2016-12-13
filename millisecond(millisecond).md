## Summary
Sets the milliseconds of the date.

## Returns
Current `DateTime` instance.  
Type: `DateTime`

## Examples
**Sets the milliseconds**:

    var date = new DateTime('2015-02-21T10:45:30.000Z');
    date.millisecond(10);

**Result**:

    '2015-02-21T10:45:30.010Z'