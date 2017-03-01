## Summary
Adds time to the date. If a unit of time is 'offset' then the method adds an offset to the date after converting it to minutes (it does not change the offset of the date).

## Parameters
**`value`**  
Type: `number | string`  
An amount of time. A unit of time representing the offset ('offset') can be a number between -720 and 840, or a string. The string can be in one of the following formats `'Z', '00:00', '-00:00', '+00:00', '01:30', '-01:30', '+01:30', 'GMTZ', 'GMT+01:30', 'GMT-01:30'`.

**`unit`**  
Type: `string`  
A unit of time (`'year', 'quarter', 'month', 'week', 'day', 'hour', 'minute', 'second', 'millisecond', 'offset'`).

## Returns
Type: `DateTime`  
The current DateTime instance.

## Examples
**Adds time**:

    let date = new DateTime('2015-02-21T10:45:30Z');
    date.add(2, 'minute').add(1, 'month'); // '2015-03-21T10:47:30Z'
    date.add('-01:00', 'offset');          // '2015-03-21T09:47:30Z'
