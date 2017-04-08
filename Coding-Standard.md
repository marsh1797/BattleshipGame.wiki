# Coding Standard

## 1. Operators
All binary operators must have a space before and after the operator. Unary operators should not have space between the object and the operator.
Example:
Binary Operator: name == “Doge” not name==“Doge”
Unary operator: index++ not index ++

## 2. Control Structures
Always use curly braces and for the opening curly braces should always be on the same line with the statement. As for the closing curly braces, it should always be on the next line after the end of the statement.
Example:
if (SwinGame.MouseClicked (MouseButton.LeftButton)) {
					myShape.X = SwinGame.MouseX ();
					myShape.Y = SwinGame.MouseY ();
				}

## 4. Arrays
If there is an array that has object more than 80 characters, each element should be separate into its own line to make it more readable.

## 5. Comments
Use “//” syntax to change the statement into comment. It is always good to have comment for complicate coding.



## 6. Naming Conventions
Functions name should be name in lowercase and use “_” to separate two words is needed.
Variable name should be named using lowercase, next word should be separate with uppercase character.
Example:
Function name: public magic_spell()
Variable name: private magicSpell
