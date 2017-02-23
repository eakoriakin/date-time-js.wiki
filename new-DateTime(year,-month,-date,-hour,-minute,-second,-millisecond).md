## Summary
Creates an instance of DateTime.  

## Parameters
**`year`**  
Type: `number`  
A number representing the year.

**`month`**  _optional_  
Type: `number`  
A number between 0 and 11, representing the month. 0 corresponds to January, 1 to February, and so on.

**`date`**  _optional_  
Type: `number`  
A number representing the day of the month.

**`hour`**  _optional_  
Type: `number`  
A number between 0 and 23, representing the hours.

**`minute`**  _optional_  
Type: `number`  
A number between 0 and 59, representing the minutes.

**`second`**  _optional_  
Type: `number`  
A number between 0 and 59, representing the seconds.

**`millisecond`**  _optional_  
Type: `number`  
A number between 0 and 999, representing the milliseconds.

## Returns
Type: `DateTime`  

## Examples
**Creates an instance of DateTime**:

    new DateTime(2015);                         // '2015-01-01T00:00:00Z'
    new DateTime(2015, 1);                      // '2015-02-01T00:00:00Z'
    new DateTime(2015, 1, 10);                  // '2015-02-10T00:00:00Z'
    new DateTime(2015, 1, 10, 15);              // '2015-02-10T15:00:00Z'
    new DateTime(2015, 1, 10, 15, 30);          // '2015-02-10T15:30:00Z'
    new DateTime(2015, 1, 10, 15, 30, 45);      // '2015-02-10T15:30:45Z'
    new DateTime(2015, 1, 10, 15, 30, 45, 500); // '2015-02-10T15:30:45.500Z'

