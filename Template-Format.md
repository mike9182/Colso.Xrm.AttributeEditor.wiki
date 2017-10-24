## Columns

* Logical Name
* Type
  * Supported Types:
    * Boolean (Two-Option)
    * DateTime
    * Double
    * Integer
    * Lookup
    * Memo
    * Money
    * Picklist
    * Status
    * String
* Field RequiredLevel
  * Options:
    * None
    * SystemRequired (only supported for system attributes)
    * ApplicationRequired
    * Recommended
* LookupAttribute Target
  * Used to specify the target type for Lookup attributes.
* Options
  * Used to specify the options for Picklist attributes. Specify options in the format "Value:Label" Ex: "794540000:Option 1". Place each option on a separate line.
* Global Optionset Name
  * Used to specify a Global OptionsetName for Picklist attributes. Specify the name and display name in the format "Name:Displayname". For example, "new_yesNo:Yes/No" would create a global optionset with the name "new_yesNo" and the Display Name "Yes/No".
* Precision
  * Used to specify the precision of Decimal Attributes.
* DateFormat
  * Used to specify the Date Format for DateTime attributes.
  * Valid Options:
    * DateOnly
    * DateAndTime