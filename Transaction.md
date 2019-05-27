# Transaction

A transaction is an incoming or outgoing flow of money. It is represented by using a [[Record|record]] as a template, and freezing itself to a date and a certain amount.


### Type
_The type of the transaction defines its nature. It basically comes down to the prefixed operator in every bank statement (+ / -)_

Values : `INCOME`, `EXPENSE`

### Amount
_Amount for the record. Cannot be negative. Rounded to cents. Formatted with no thousands separator and `.` as the decimal separator._

Example : `2093.38`

### Created at
_Date and time at which the Transaction is effective_