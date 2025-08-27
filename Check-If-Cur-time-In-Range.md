# Invokes events depending on if current date and time falls within given range.

### *Start/End*
Expects "*Month/Day/Year Hour:Minute:Second*"  structure.

"*Start*" should always be earlier than *"End"*. Otherwise will always invoke "*On failure()*".

In theory should work with basically any structure, though i have not checked that.

***

### _**BUG**_ 
Throws error at the start of the level if "Compare On Enable" is turned on.

Please activate this script after a second or so through Object Activator.

***

<img width="452" height="342" alt="image" src="https://github.com/user-attachments/assets/935ef622-a9ce-45e5-a32b-f5b9a477d32b" />
