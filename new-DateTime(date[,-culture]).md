## Summary
Creates a DateTime instance.  

## Parameters
**`date`**  
Type: `string | Date | DateTime`  
String value representing a date or a Date object, or a DateTime object.

**`culture`**  
Type: `string`  
Supports cultures: `'en-GB', 'en-US', 'ru-RU', 'uk-UA'`

## Returns
Type: `DateTime`  

## Examples
**Creates a DateTime**:

    // Creates a DateTime from a Date object.
    new DateTime(new Date(2015, 1, 7, 12, 0, 7)); // '2015-02-07T12:00:07Z'

    // Creates a DateTime from a string.
    new DateTime('7')                    // '2015-02-07T00:00:00Z' (Current year is 2015 and month is February)
    new DateTime('1/7')                  // '2015-07-01T00:00:00Z' (Current year is 2015)
    new DateTime('1/7/87')               // '1987-07-01T00:00:00Z'
    new DateTime('010787')               // '1987-07-01T00:00:00Z'
    new DateTime('1/7/15')               // '2015-07-01T00:00:00Z'
    new DateTime('1/7/1987')             // '1987-07-01T00:00:00Z'
    new DateTime('1.7.1987')             // '1987-07-01T00:00:00Z'
    new DateTime('1-7-1987')             // '1987-07-01T00:00:00Z'
    new DateTime('1 7 1987')             // '1987-07-01T00:00:00Z'
    new DateTime('01071987')             // '1987-07-01T00:00:00Z'
    
    new DateTime('21 Feb 15')            // '2015-02-21T00:00:00Z'
    new DateTime('21 February 15')       // '2015-02-21T00:00:00Z'
    new DateTime('21 February 2015')     // '2015-02-21T00:00:00Z'
    new DateTime('2015 February 21')     // '2015-02-21T00:00:00Z'
    
    new DateTime('21 фев 15')            // '2015-02-21T00:00:00Z'
    new DateTime('21 фев 2015')          // '2015-02-21T00:00:00Z'
    new DateTime('21 февраль 15')        // '2015-02-21T00:00:00Z'
    new DateTime('21 февраля 15')        // '2015-02-21T00:00:00Z'
    new DateTime('21 февраль 2015')      // '2015-02-21T00:00:00Z'
    new DateTime('2015 февраль 21')      // '2015-02-21T00:00:00Z'
    
    new DateTime('21 лют 15')            // '2015-02-21T00:00:00Z'
    new DateTime('21 лютий 15')          // '2015-02-21T00:00:00Z'
    
    new DateTime('Feb 21, 15')           // '2015-02-21T00:00:00Z'
    new DateTime('Feb21,15')             // '2015-02-21T00:00:00Z'
    new DateTime('Feb 21, 2015')         // '2015-02-21T00:00:00Z'
    new DateTime('Feb21,2015')           // '2015-02-21T00:00:00Z'
    
    new DateTime('1987-07-01T00:00:00Z') // '1987-07-01T00:00:00Z'

    // Creates a DateTime from a string using a culture.
    new DateTime('2015/1/7', 'en-GB')    // '2015-07-01T00:00:00Z'
    new DateTime('2015/1/7', 'en-US')    // '2015-01-07T00:00:00Z'