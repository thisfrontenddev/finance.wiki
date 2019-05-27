# Record

A record is an account of event. It describes the event in it's entirety, and acts as a template for [[Transactions|transaction]]  

### Name
_The name of the record. Should describes it for the user._

### Type
_The type of the record defines its nature. It basically comes down to the prefixed operator in every bank statement (+ / -)_

Values : `INCOME`, `EXPENSE`

### Occurence
Values : `ONE_TIME`, `EVERY_DAY`, `EVERY_WEEK`, `EVERY_MONTH`, `EVERY_YEAR`

### Amount
_Amount for the record. Cannot be negative. Rounded to cents. Formatted with no thousands separator and `.` as the decimal separator._

Example : `2093.38`