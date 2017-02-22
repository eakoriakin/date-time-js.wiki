## Summary
Gets the month of the date.

## Returns
Type: `number`  
A number between 0 and 11, representing the month. 0 corresponds to January, 1 to February, and so on.

## Examples
**Gets the month**:

    let date = new DateTime('2015-02-21T10:45:30Z');
    let month = date.month(); // 1