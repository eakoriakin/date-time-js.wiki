## Summary
Sets the offset from UTC of the date.

## Parameters
**`offset`**  
Type: `number`  
A number between -720 and 840, representing the offset.  

## Returns
Type: `DateTime`  
Current `DateTime` instance.

## Examples
**Sets the offset**:

    let date = new DateTime('2015-02-21T10:45:30Z');
    date.offset(-180); // '2015-02-21T10:45:30-03:00'