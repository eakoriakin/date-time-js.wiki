## Summary
Sets the year of the date.  

## Parameters
**`year`**  
Type: `number`  
A number representing the year.

## Returns
Type: `DateTime`  
The current DateTime instance.

## Examples
**Sets the year**:

    let date = new DateTime('2015-02-21T10:45:30Z');
    date.year(2022); // '2022-02-21T10:45:30Z'