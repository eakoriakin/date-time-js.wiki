## Summary
Sets the year of the date.  

## Parameters
**`year`**  
Type: `Number`  
A number representing the year.

## Returns
Type: `DateTime`  
Current `DateTime` instance.

## Examples
**Sets the year**:

    var date = new DateTime('2015-02-21T10:45:30Z');
    date.year(2022);  // '2022-03-21T10:45:30Z'