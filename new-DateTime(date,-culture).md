## Summary
Creates an instance of DateTime.  

## Parameters
**`date`**  
Type: `string | Date | DateTime`  
String value representing a date, or Date object, or DateTime object.

**`culture`**  _optional_  
Type: `string`  
The culture of the date.  
Supported cultures: `'en-GB', 'en-US', 'ru-RU', 'uk-UA'`

## Returns
Type: `DateTime`  

## Examples
**Creates an instance of DateTime from a Date object**:

    new DateTime(new Date(2015, 1, 7, 12, 0, 7)); // '2015-02-07T12:00:07Z'

**Creates an instance of DateTime from a string**:

    new DateTime('7');                    // '2015-02-07T00:00:00Z' (Takes a current year and month)
    new DateTime('1/7');                  // '2015-07-01T00:00:00Z' (Takes a current year)
    new DateTime('1/7/87');               // '1987-07-01T00:00:00Z'
    new DateTime('010787');               // '1987-07-01T00:00:00Z'
    new DateTime('1/7/15');               // '2015-07-01T00:00:00Z'
    new DateTime('1/7/1987');             // '1987-07-01T00:00:00Z'
    new DateTime('1.7.1987');             // '1987-07-01T00:00:00Z'
    new DateTime('1-7-1987');             // '1987-07-01T00:00:00Z'
    new DateTime('1 7 1987');             // '1987-07-01T00:00:00Z'
    new DateTime('01071987');             // '1987-07-01T00:00:00Z'
    
    new DateTime('21 Feb 15');            // '2015-02-21T00:00:00Z'
    new DateTime('21 February 15');       // '2015-02-21T00:00:00Z'
    new DateTime('21 February 2015');     // '2015-02-21T00:00:00Z'
    new DateTime('2015 February 21');     // '2015-02-21T00:00:00Z'
    
    new DateTime('21 фев 15');            // '2015-02-21T00:00:00Z'
    new DateTime('21 фев 2015');          // '2015-02-21T00:00:00Z'
    new DateTime('21 февраль 15');        // '2015-02-21T00:00:00Z'
    new DateTime('21 февраля 15');        // '2015-02-21T00:00:00Z'
    new DateTime('21 февраль 2015');      // '2015-02-21T00:00:00Z'
    new DateTime('2015 февраль 21');      // '2015-02-21T00:00:00Z'
    
    new DateTime('21 лют 15');            // '2015-02-21T00:00:00Z'
    new DateTime('21 лютий 15');          // '2015-02-21T00:00:00Z'
    
    new DateTime('Feb 21, 15');           // '2015-02-21T00:00:00Z'
    new DateTime('Feb21,15');             // '2015-02-21T00:00:00Z'
    new DateTime('Feb 21, 2015');         // '2015-02-21T00:00:00Z'
    new DateTime('Feb21,2015');           // '2015-02-21T00:00:00Z'
    
    new DateTime('1987-07-01T00:00:00Z'); // '1987-07-01T00:00:00Z'

**Creates an instance of DateTime from a string using a culture**:

    new DateTime('2015/1/7', 'en-GB');    // '2015-07-01T00:00:00Z'
    new DateTime('2015/1/7', 'en-US');    // '2015-01-07T00:00:00Z'