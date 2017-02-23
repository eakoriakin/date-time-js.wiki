## Summary
Adds time to the date.

## Parameters
**`value`**  
Type: `number`  
An amount of time.

**`unit`**  
Type: `string`  
A unit of time (`'year'`, `'quarter'`, `'month'`, `'week'`, `'day'`, `'hour'`, `'minute'`, `'second'`, `'millisecond'`).

## Returns
Type: `DateTime`  
The current DateTime instance.

## Examples
**Adds time**:

    let date = new DateTime('2015-02-21T10:45:30Z');
    date.add(2, 'millisecond').add(1, 'month'); // '2015-03-21T10:45:30Z'