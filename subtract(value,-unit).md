## Summary
Subtracts time from the date.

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
**Subtracts time**:

    let date = new DateTime('2015-02-21T10:45:30Z');
    date.subtract(2, 'minute').subtract(1, 'month'); // '2015-01-21T10:43:30Z'