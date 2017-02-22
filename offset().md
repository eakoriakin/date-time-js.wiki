## Summary
Gets the offset from UTC of the date.

## Returns
Type: `number`

## Examples
**Gets the offset**:

    let date = new DateTime('2015-02-21T10:45:30Z');
    let offset = date.offset(); // 0

    date = new DateTime('2015-02-21T10:45:30-03:00');
    offset = date.offset(); // -180