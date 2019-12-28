# Project ID columns are meant to be short text.
## Examples include:

* CC-1234 : An example of a Cost Center in Finance.
* Batch-456A : An example of an entry code in another system.
* Issue: 123 : An example of a Git-hub Issue Number
* Pull:  23:  An example of a Git-hub Pull request
* INC: 123431:  An example of a Service Now incident number
* DWG: 612343A:  An example of an Engineering Drawing number
* ECR: 53234:  An example of an Engineering Change Request

## Special capabilities of Project columns
Use the Project list to create Template tasks with some special abilities.

ProjectID1 & ProjectID2 &  are "SmartText" fields which means you can define the structure of the values you want to save.

## Prefix vs Masked:
Prefix allows pre-filled text to always show up, but allows you to type anything after that.
Masks require you to have a specific number and type of characters and will not allow you to type anything else.

## Defining a Prefix for a Project field:  
Just add text followed by 3 dots in the Project Item's Project ID 1 or 2 columns.
Example:  "Project ..." will pre-fill the word Project, then allow you to add any text you want after that.
Then end result might be something like:  "Project Hi I can write Anything here!"

## Defining a Masked Project field:
Masked fields are similar to Prefix fields except you define a specific structure using mask characters.

### Number mask - use "9" in the mask
Example:  "mask=Phone: (999) 999-9999" will require you to put in numbers where all the 9's are.
The end text that will go in the Project Field will be the entire mask like:  "Phone: (800) 555-1234".

### Character mask - use "a" in the mask
Example:  "mask=Project-aaaaa" will require you to put in characters where all the a's are.
The end text that will go in the Project Field will be the entire mask like:  "Project-AbCdE".

### If you want to have a "9" or "a" in the fixed part of the text, you need to add a "\\" before the a or 9:
"mask=M\ask \9 : a999" will result in something like:  "Mask 9: A123"

