## Summary
Sets the UTC offset of the date. Does not change the time of the date.

## Parameters
**`offset`**  
Type: `number | string`  
A number between -720 and 840, or a string representing the offset. The string can be in one of the following formats `'Z', '00:00', '-00:00', '+00:00', '01:30', '-01:30', '+01:30', 'GMTZ', 'GMT+01:30', 'GMT-01:30'`.

## Returns
Type: `DateTime`  
The current DateTime instance.

## Examples
**Sets the offset**:

    let date = new DateTime('2015-02-21T10:45:30Z');
    date.offset(-180);    // '2015-02-21T10:45:30-03:00'
    date.offset('01:30'); // '2015-02-21T10:45:30+01:30'