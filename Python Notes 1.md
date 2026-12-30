NOTE: This cheat sheet is split into Python Notes 1 and Python Notes 2 

Python Notes 1  
Andre Staubo

Syntax:

| score and Score are different | Python is case-sensitive |
| :---- | :---- |
| import, print, if (except True, False, None) | Keywords are lowercase |
| Line 1 runs before line 2 | Code runs top to bottom |
| \# this is a note | \# makes a comment (Python ignores it) |
| print("hi") not print("hi" | Brackets must open and close |
| x \= 5 then y \= 6 on the next line | One statement per line |

Section 1: Intro to Python

Variables

| city \= "Boston" | A variable is a name that stores a value |
| :---- | :---- |
| score \= 5 puts 5 into score | \= means "put into", not "equals" |
| 1st\_place would not work | Names can't start with a number |
| place\_1st | No spaces, use underscores |
| No \-, \!, @ | Only letters, numbers and underscores |
| No print, if, for, True, import | Don't use keywords as names |
| Assigning a new value replaces the old one | Variables can change |
| Otherwise you get a NameError | You must create a variable before using it |
| total\_price is better than tp | Use clear names |

Variable example

| city \= "Boston" temperature \= 72 print(city) print(temperature) |  This creates City and Temperature that are both variables with different values.  |
| :---- | :---- |
| Boston 72 |  |

Using variables

| price \= 10 quantity \= 3 total \= price \* quantity print(total) | Multiplying variable numbers |
| :---- | :---- |
| 30 |  |

| first \= "Andre" greeting \= "Hi " \+ first print(greeting) |  Adding words to form a sentence (concatenation) |
| :---- | :---- |
| Hi Andre |  |

| score \= 5 score \= score \+ 1 score \+= 1 print(score) | Score equals 5, score (5) plus 1 equals 6,  (+= is a shorter way to say x \= x \+) score plus 1 equals 7\. |
| :---- | :---- |
| 7 |  |

Quotes and Strings

| "72" is text, 72 is a number | Text needs quotes, numbers don't |
| :---- | :---- |
| They just need to match: "hi" or 'hi' | Double or single quotes don't matter |
| "It's raining" | Use the other quote type if text has a quote |
| "Hi " \+ "Andre" → Hi Andre | \+ joins text (concatenation) |
| f"I am {age}" | f-strings put variables inside text |
| "Hi"\[0\] → "H" | Positions start at 0 |
| len("Hi") → 2 | len() counts characters |

Operators

| 5 \== 5 → True | \== checks if two values are equal |
| :---- | :---- |
| 5 \!= 3 → True | \!= means not equal |
| 10 \> 3 → True | \> \< \>= \<= compare values |
| 10 / 2 → 5.0 | \+ \- \* / do math |
| 7 // 2 → 3 | // divides and drops the decimal |
| 7 % 2 → 1 | % gives the remainder |
| 2 \*\* 3 → 8 | \*\* is power |
| x \+= 1 is the same as x \= x \+ 1 | \+= adds to the current value |

Data types

| "Boston" | String \= text |
| :---- | :---- |
| 72 | Integer \= whole number |
| 9.99 | Float \= decimal number |
| is\_ready \= True | Boolean \= True or False (capital first letter) |
| type(72) → int | type() shows a value's type |
| "Age: " \+ 30 gives an error | You can't \+ text and a number |
| "Age: " \+ str(30) | Convert with str(), int(), float() |

Indentation

| if x \> 5: | Lines that start a block end with : |
| :---- | :---- |
|     print("big") | Code inside a block is indented 4 spaces |
| Otherwise IndentationError | All lines in a block use the same indent |

Printing and Functions

| print(), len() | Functions are called with () |
| :---- | :---- |
| print(x) | print() shows output |
| df.head() | In Colab, the last line of a cell shows on its own |

Common errors

| SyntaxError | Typo, missing :, bracket, or quote |
| :---- | :---- |
| NameError | Variable misspelled or not created yet |
| TypeError | Mixing types, like text \+ number |
| IndentationError | Spaces are off |

True or False

| is\_raining \= True | Booleans store True or False |
| :---- | :---- |
| is\_open \= False | Capital first letter, no quotes |
| "True" | With quotes it's text, not a boolean |
| print(5 \> 3\) → True | Comparisons give back a boolean |
| print(10 \== 4\) → False | \== checks if values are equal |
| type(True) → bool | The type name is boolean |
| not True → False | not flips it |

Number equality

| 5 \== 5 → True | \== checks if two values are equal |
| :---- | :---- |
| 5 \== 6 → False | Not equal gives False |
| 5 \!= 6 → True | \!= means not equal |
| x \= 10 then x \== 10 → True | Works with variables |
| 10 \== 10.0 → True | A whole number and its decimal are equal |
| 5 \== "5" → False | A number and text are never equal |
| x \= 5 vs x \== 5 | \= stores a value, \== asks a question |

Formatting Strings

| name \= "Andre" age \= 30 print(f"My name is {name} and I am {age}") | f is format and tells python that this text has {blank} and to replace that with values |
| :---- | :---- |
| print("I am " \+ age)  | Can’t  text \+ number |
| print("I am " \+ str(age))  | Works but weird |
| print(f"I am {age}")  | Works with no str(age)) needed as shown before |

Comparing Numbers

| print(10 \> 5\)  | True greater than  |
| :---- | :---- |
| print(10 \< 5\)  | False less than  |
| print(5 \>= 5\)  | True greater than OR equal  |
| print(4 \<= 3\)  | False less than OR equal  |
| score \= 85 passed \= score \>= 70 print(passed) | True |
| print("cat" \== "cat")  | True |
| print("cat" \== "dog")  | False |
| print("cat" \!= "dog")  | True |

Discovering Types

| print(type("hello"))  | String \- Text |
| :---- | :---- |
| print(type(42))  | Integer \- whole number |
| print(type(3.14))  | Float \- decimal |
| print(type(True))  | Boolean \- true/false |
| print(type("72"))  | Quotes change value to string/text |
| int(“5”) | Text → number |
| str(5) | Number → text |
| float(“2.5”) | Text → decimal |
| int(9.99) | Drops decimal and doesn't round up |
| print(5 \== "5")  | False number vs text |
| print(5 \== int("5"))  | True converts to integer  |
| print(10 \== 10.0)  | True both are equal |

Section 2: Flow Control

Making Decisions

![][image1]

Indentation Rules

| if x \> 5: | A line ending in : starts a block |
| :---- | :---- |
|     print("big") | Code inside the block is indented 4 spaces or tab |
| print("done") (no indent) | Going back to the left edge ends the block |
| Every line in the same block lines up | Mixed indents give an IndentationError |
| print("hi") at the left edge | Code outside any block has no indent |
| An indent with no : above it | Gives an IndentationError (unexpected indent) |
| A : with nothing indented under it | Gives an IndentationError (expected an indented block) |
| if inside an if gets 8 spaces | Each level adds 4 more spaces |
| if, elif and else line up together | They're all at the same level |

If statements

| if condition:  | checked 1st  |
| :---- | :---- |
| elif other\_condition:  | checked only if the 1st was False  |
| else:  | runs if everything above was False  |
| is\_raining \= True if is\_raining:     print("Bring an umbrella") | Will run |
| is\_raining \= False if is\_raining:     print("Bring an umbrella") | Won't run |
| is\_raining \= False if is\_raining:     print("Bring an umbrella")    print("Have a good day") | If statement is skipped because false print("Have a good day") will always run because not indented |

Elif statements

| elif score \>= 80: | elif means "else if" and adds another condition |
| :---- | :---- |
| elif score \>= 70: | elif needs a condition |
| Comes after if, before else | Can't start with elif |
| As many elifs as you want | Each one is checked in order |
| Checked top to bottom | Stops at the first True and skips the rest |
| Highest score checked first | Put the most specific condition first |
| elif lines up with if | Same level, not indented |
| No else and no match | Nothing runs |
| score \= 85 if score \>= 90:     print("A") elif score \>= 80:     print("B")        elif score \>= 70:     print("C")      else:     print("F") | Elif adds more conditions to check order. It will run until a condition is true so here it will run until it hits B which  is true |
| score \= 95 if score \>= 90:          print("A") elif score \>= 70:     print("C") |  If statement would be true here |

Else statements

| else: | Runs when everything above is False |
| :---- | :---- |
| else: (never else x \> 5:) | else never has a condition |
| Always last | Nothing comes after it in the same chain |
| Only one else | You can't have two |
| else lines up with if | Same level, not indented |
| Needs an if above it | Otherwise you get a SyntaxError |
| Optional | Leave it out if doing nothing is fine |
| With else | One block always runs |
| is\_raining \= False if is\_raining:     print("Bring an umbrella") else:     print("Wear sunglasses") | Will run else because if is false |
| is\_raining \= True if is\_raining:     print("Bring an umbrella")  else:     print("Wear sunglasses") | Will run if because if is true |

Complex Decisions (and/or/not)

| age \>= 18 and has\_ticket | and: both sides must be True |
| :---- | :---- |
| day \== "Sat" or day \== "Sun" | or: at least one side must be True |
| not is\_raining | not: flips True and False |
| day \== "Sat" or day \== "Sun" | Write the full comparison on each side of or |
| and, or, not are lowercase | Like all keywords |
| x \> 5 and x \< 10 | You can chain as many as you need |
| age \= 20 has\_ticket \= True if age \>= 18 and has\_ticket:     print("Enter") | Both age and has\_ticket is true so it will print enter |
| age \= 20 has\_ticket \= False if age \>= 18 and has\_ticket:     print("Enter") | Has\_ticket is false so it wont print |
| day \= "Sun" if day \== "Sat" or day \== "Sun":     print("Weekend") | It will print because day has the value of “Sun”. The if state says or “Sun”. Print “weekend” |
| is\_raining \= False if not is\_raining:     print("Go outside") | Will print because If not is looking for a false statement which is\_raining \= false. |
| player \= "rock" computer \= "scissors" if player \== computer:     print("Tie") elif (player \== "rock" and computer \== "scissors") or \\      (player \== "paper" and computer \== "rock") or \\      (player \== "scissors" and computer \== "paper"):     print("You win") else:     print("You lose") | Rock, Paper, scissors game used to show how all these statements work together.  The if condition shows a tie, elif condition shows a win and else condition shows a loss.  |

Self assigning operators

| x \+= 5 | Same as x \= x \+ 5 (adds) |
| :---- | :---- |
| x \-= 5 | Same as x \= x \- 5 (subtracts) |
| x \*= 2 | Same as x \= x \* 2 (multiplies) |
| x /= 2 | Same as x \= x / 2 (always gives a decimal) |
| x //= 2 | Same as x \= x // 2 (drops the decimal) |
| x %= 3 | Same as x \= x % 3 (keeps the remainder) |
| name \+= "\!" | \+= also joins text |

While loops

| while count \< 5: | Repeats the code below as long as the condition is True |
| :---- | :---- |
| Ends with : | Same as if |
| Code inside is indented 4 spaces | Indented lines are what repeats |
| Checks the condition before every round | When it's False, the loop stops |
| count \+= 1 inside the loop | Change something each round, or it never ends |
| No change inside the loop | Infinite loop: it runs forever (in Colab, press ■ stop) |
| Code after the loop (not indented) | Runs once, after the loop finishes |
| count \= 1 while count \<= 3:     print(count)     count \+= 1 | It counts to 3 and stops at 4 because 4\<=3 is false |
| lives \= 3 while lives \> 0:     print("Playing...")     lives \-= 1 print("Game over") | Prints Playing… 3 times because that is the number of lives and lives-=1 removes a life each loop. When the loop is over it prints “game over” |
| count \= 10 while count \< 5:     print(count) | Prints nothing because 10 is greater than 5 |
| count \= 1 while count \<= 3:     print(count) | It prints 1 because it meets the condition but there is no way to end the condition so it creates an infinite loop of 1s |

Stopping Loops

| break | Stops the loop immediately, even if the condition is still True |
| :---- | :---- |
| break goes inside an if | So the loop stops only when something happens |
| while True: | Loops forever until a break stops it |
| Code after break in the loop | Skipped |
| Code after the loop (not indented) | Runs after the break |
| break is lowercase, with no () | It's a keyword, not a function |
| count \= 1 while count \<= 10:     if count \== 4:         break     print(count)     count \+= 1 | This is a loop with a break. It supposed to keep going until 10 but stops because of a break at 4 |
| while True:     answer \= input("Type quit to stop: ")     if answer \== "quit":         break print("Bye") | This creates an input box that will run open on a loop until you type quit then it will print bye |
| balance \= 100 while True:     balance \-= 30     print(balance)     if balance \< 0:         break | Starts with a balance of 100 and takes \-30 each loop and breaks when balance is less than 0 |

Controlling Loops

| continue | Skips the rest of this round and jumps back to the top of the loop |
| :---- | :---- |
| break vs continue | break ends the whole loop; continue only skips one round |
| continue goes inside an if | So only certain rounds get skipped |
| Update the counter before continue | Otherwise it skips the update and loops forever |
| continue is lowercase, with no () | It's a keyword |
| count \= 0 while count \< 5:     count \+= 1     if count \== 3:         continue     print(count) | Counts 1, 2, (Skips 3 with continue), ,4 ,5 |
| count \= 0 while count \< 6:     count \+= 1     if count % 2 \== 0:         continue     print(count) | Starts counting from 0 but skips when divided by 2 and the remainder is 0\. Essentially skipping all even numbers.  |
| count \= 0 while count \< 5:     if count \== 3:         continue     print(count)     count \+= 1 | Counts until 3 and skips but only prints first 3 and continues counting in background forever. |
| count \= 0 while count \< 5:     count \+= 1     if count \== 3:         break     print(count) | Counts until 5 but breaks at 3 ending the loop |

For Loops

| for i in range(5): | Repeats a set number of times |
| :---- | :---- |
| range(5) → 0, 1, 2, 3, 4 | Starts at 0 and stops before 5 |
| range(1, 6\) → 1 to 5 | Start number included, end number not |
| range(0, 10, 2\) → 0, 2, 4, 6, 8 | The third number is the step size |
| for letter in "Hi": | Loops through each character of text |
| i is a variable you name | It holds the current value each round |
| Range rules | (starting \#, ending \#, count by \#) |
| Ends with :, and the code inside is indented | Same as while and if |
| No \+= 1 needed | for moves forward on its own, so it can't loop forever by accident |
| break and continue work here too | Same as in while loops |
| for i in range(3):     print(i) | Counts 3 time but starts at 0\. 0,1,2 |
| for i in range(1, 4):     print(i) | Counts from 1 to 4 and starts at 1 but doesnt include 4\. 1,2,3 |
| for i in range(0, 10, 3):     print(i) | Counts to 10 by 3 0,3,6,9 |
| for letter in "cat":     print(letter) | Counts letters in cat c,a,t |
| total \= 0 for i in range(1, 4):     total \+= i print(total) | Counts from 1 to 4 and starts at 1 but doesnt include 4\. Adds that number to total each time so  0 \+ 1 \=1 1 \+ 2 \= 3 3 \+ 3 \= 6                   6 is your answer  |

Rock paper Scissors part 2

| while True: | Keeps the game going |
| :---- | :---- |
| input("...") | Asks the player each round |
| if player \== "quit": break | Lets the player stop the game |
| import random | Loads Python's random tool |
| random.choice(\["rock", "paper", "scissors"\]) | The computer picks one at random |
| wins \+= 1 | Keeps score across rounds |
| import random wins \= 0 while True:     player \= input("rock, paper, scissors (or quit): ")     if player \== "quit":         break     computer \= random.choice(\["rock", "paper", "scissors"\])     print("Computer chose", computer)     if player \== computer:         print("Tie")     elif (player \== "rock" and computer \== "scissors") or \\          (player \== "paper" and computer \== "rock") or \\          (player \== "scissors" and computer \== "paper"):         print("You win")         wins \+= 1     else:         print("You lose") print("Total wins:", wins) | This imports a random generator and list the choices as rock paper and scissors.  While true starts the loop Input gives choices Set quit as a written choice to end game Describes the computers choices Describes the rules Prints total number of wins after quit |

Section 3: Lists

Grouping Data in Lists

| fruits \= \["apple", "banana", "cherry"\] | A list stores many values in one variable |
| :---- | :---- |
| \[ \] with commas between items | That's how you write a list |
| fruits\[0\] → "apple" | Positions (indexes) start at 0 |
| fruits\[-1\] → "cherry" | \-1 is the last item |
| len(fruits) → 3 | Counts the items |
| \[1, "hi", True\] | A list can mix types |
| \[\] | An empty list |
| fruits\[5\] | IndexError: that position doesn't exist |
| scores \= \[90, 85, 70\] print(scores\[0\]) | Prints 90 because 0 is the starting position |
| names \= \["Ana", "Raj", "Andre"\] print(names\[-1\]) | Prints Andre because it is the last position |
| colors \= \["red", "blue"\] print(len(colors)) | Counts the number of different colors and prints 2 |
| colors \= \["red", "blue"\] print(colors\[2\]) | Indexerror \- Its looking for the value in the third position but there isn't one. |

Changing Data in lists

| fruits\[0\] \= "mango" | Replaces the item at that position |
| :---- | :---- |
| list\[position\] \= new value | The same format as assigning a variable |
| Lists can be changed | Unlike text, where you can't change a single letter |
| fruits\[-1\] \= "kiwi" | Changes the last item |
| fruits\[5\] \= "kiwi" | IndexError: you can only change positions that exist |
| fruits \= \["apple", "banana", "cherry"\] fruits\[0\] \= "mango" print(fruits) | Replaces the first value in the list with mango and prints the whole list |
| scores \= \[90, 85, 70\] scores\[1\] \+= 5 print(scores) | Adds 5 to the value in the second position in the list and prints the whole list |
| word \= "cat" word\[0\] \= "b" | Typeerror \- Text cant be changed one letter at a time on lists can |

Updating Lists

| fruits.append("kiwi") | Adds an item to the end |
| :---- | :---- |
| fruits.insert(1, "kiwi") | Adds an item at a position |
| fruits.remove("apple") | Removes an item by its value (the first match) |
| fruits.pop() | Removes the last item |
| fruits.pop(0) | Removes the item at that position |
| del fruits\[0\] | Also removes by position |
| .remove("grape") when it's not in the list | ValueError |
| Methods use a dot: list.method() | They change the list itself |
| fruits \= \["apple", "banana"\] fruits.append("cherry") print(fruits) | Adds cherry to the end of the list |
| fruits \= \["apple", "cherry"\] fruits.insert(1, "banana") print(fruits) | Add banana to the second position in the list |
| fruits \= \["apple", "banana", "cherry"\] fruits.remove("banana") print(fruits) | Removes banana from the list |
| fruits \= \["apple", "banana", "cherry"\] fruits.pop() print(fruits) | Removes the last item from list |
| fruits \= \["apple", "banana", "cherry"\] fruits.pop(0) print(fruits) | Removes value in the first position in the list |

Looping over lists

| for fruit in fruits: | Goes through each item, one at a time |
| :---- | :---- |
| fruit is a name you choose | It holds the current item each round |
| Use a singular name for a plural list | for name in names, for score in scores |
| for i in range(len(fruits)): | Loops through positions instead of items |
| fruits\[i\] | Gets the item at position i |
| Ends with :, and the code inside is indented | Same as every loop |
| fruits \= \["apple", "banana", "cherry"\] for fruit in fruits:     print(fruit) | Goes through the list and prints each value separately  |
| scores \= \[90, 85, 70\] total \= 0 for score in scores:     total \+= score print(total) | Score is a new variable the loop creates and holds one item at a time.  Round 1: score \= 90 → total \= 0 \+ 90 \= 90 Round 2: score \= 85 → total \= 90 \+ 85 \= 175 Round 3: score \= 70 → total \= 175 \+ 70 \= 245 |
| names \= \["Ana", "Raj"\] for name in names:     print(f"Hi {name}") | Round 1: name \= "Ana" → Hi Ana Round 2: name \= "Raj" → Hi Raj |
| fruits \= \["apple", "banana"\] for i in range(len(fruits)):     print(i, fruits\[i\]) | len(fruits) \= 2, so range(2) gives 0, 1\. Round 1: i \= 0 → fruits\[0\] \= "apple" → prints 0 apple Round 2: i \= 1 → fruits\[1\] \= "banana" → prints 1 banana |

Deciding with lists

| "apple" in fruits | True if the item is in the list |
| :---- | :---- |
| "grape" not in fruits | True if the item is not in the list |
| if "apple" in fruits: | Use in as a condition |
| An if inside a for loop | Checks each item one by one |
| in is case-sensitive | "Apple" and "apple" are different |
| fruits \= \["apple", "banana"\] print("apple" in fruits) | It asks for a true/false statement. In this case it is true because the app is in the list. |
| fruits \= \["apple", "banana"\] if "grape" not in fruits:     print("No grapes") | The if statement checks if grape is in the list. It is not so it prints No grapes |
| scores \= \[90, 55, 70\] for score in scores:     if score \>= 60:         print(score, "pass")     else:         print(score, "fail") | Round 1: score \= 90 → is 90 \>= 60?  Yes → 90 pass Round 2: score \= 55 → is 55 \>= 60?  No → else → 55 fail Round 3: score \= 70 → is 70 \>= 60?  Yes → 70 pass The if/else is indented inside the loop, so it runs once per score. |
| guests \= \["Ana", "Raj"\] name \= "Andre" if name in guests:     print("Welcome") else:     print("Not on the list") | name holds "Andre". in asks: "Is "Andre" in guests?"  It checks "Ana": no. "Raj": no. That's False, so the if is skipped, the else runs, and it prints Not on the list. |

To DO list

| tasks \= \[\] | Start with an empty list |
| :---- | :---- |
| tasks.append(task) | Add each new task to the end |
| while True: \+ break | Keep asking until the user is done |
| input("...") | Get the task from the user |
| for task in tasks: | Show every task at the end |
| tasks \= \[\] while True:     task \= input("Add a task (or done): ")     if task \== "done":         break     tasks.append(task) print("Your tasks:") for task in tasks:     print("-", task) | tasks \= \[\] creates an empty list to hold everything. while True: keeps asking for tasks over and over. Say you type buy milk. It's not "done", so it's appended and tasks \= \["buy milk"\]. You type study python, which is appended too, so tasks \= \["buy milk", "study python"\]. You type done. The if is True, so break ends the loop. print("Your tasks:") isn't indented, so it runs once after the loop. The for loop goes through each task and prints it with a dash: |

Finding Extreme Data

| max(scores) | The largest item |
| :---- | :---- |
| min(scores) | The smallest item |
| max(\["apple", "zebra"\]) → "zebra" | On text, it goes by alphabetical order |
| max(\[\]) | ValueError: an empty list has no max |
| A loop with if score \> highest: | The manual way, so you can see how max works |
| scores \= \[70, 95, 82\] print(max(scores)) | Max looks through every item and keeps the biggest one. |
| scores \= \[70, 95, 82\] print(min(scores)) | min keeps the smallest one |
| words \= \["cat", "apple", "dog"\] print(min(words)) | In text it turn the list alphabetical  |
| scores \= \[70, 95, 82\] highest \= scores\[0\] for score in scores:     if score \> highest:         highest \= score print(highest) | Finds max via for loop Round 1: 70 \> 70? No → stays 70 Round 2: 95 \> 70? Yes → highest \= 95 Round 3: 82 \> 95? No → stays 95 |

Sorting Data

| scores.sort() | Sorts the list itself, smallest to largest |
| :---- | :---- |
| scores.sort(reverse=True) | Sorts largest to smallest |
| sorted(scores) | Gives back a new sorted list; the original stays the same |
| sorted(scores, reverse=True) | A new list, largest first |
| Text sorts alphabetically | Capital letters come before lowercase |
| print(scores.sort()) → None | .sort() gives nothing back, so sort first, then print |
| scores \= \[70, 95, 82\] scores.sort() print(scores) | Sorts smallest to largest |
| scores \= \[70, 95, 82\] scores.sort(reverse=True) print(scores) | Flips the order |
| scores \= \[70, 95, 82\] ranked \= sorted(scores) print(ranked) print(scores) | Prints and makes new list rank and prints old scores |
| names \= \["Raj", "ana", "Andre"\] names.sort() print(names) | Texts sorts alphabetically but puts capitals first |

Summing Data

| sum(scores) | Adds up every number in the list |
| :---- | :---- |
| sum(scores) / len(scores) | The average (total ÷ how many) |
| round(x, 1\) | Rounds to 1 decimal place |
| sum(\[\]) → 0 | An empty list adds up to 0 |
| sum(\["a", "b"\]) | TypeError: sum only works on numbers |
| A loop with total \+= score | The manual way, so you can see how sum works |
| scores \= \[70, 95, 82\] print(sum(scores)) | adds each item: 70 \+ 95 \+ 82 → prints 247 |
| scores \= \[70, 95, 82\] average \= sum(scores) / len(scores) print(average) | sum(scores) \= 247 len(scores) \= 3 247 / 3 → prints 82.33333333333333 |
| scores \= \[70, 95, 82\] average \= sum(scores) / len(scores) print(round(average, 1)) | Same average, but round(..., 1\) keeps 1 decimal → 82.3 |
| scores \= \[70, 95, 82\] total \= 0 for score in scores:     total \+= score print(total) | total starts at 0 Round 1: 0 \+ 70 \= 70 Round 2: 70 \+ 95 \= 165 Round 3: 165 \+ 82 \= 247 Prints 247\. This is what sum() does behind the scenes. |

Joining Lists

| list1 \+ list2 | Makes a new list with both lists joined |
| :---- | :---- |
| list1.extend(list2) | Adds list2 onto the end of list1 itself |
| list1 \+= list2 | Same as extend |
| append vs extend | append adds one item; extend adds each item from another list |
| ", ".join(words) | Joins a list of text into one string |
| a \= \[1, 2\] b \= \[3, 4\] c \= a \+ b print(c) | \+ puts b after a in a new list → \[1, 2, 3, 4\] a and b don't change. |
| a \= \[1, 2\] b \= \[3, 4\] a.extend(b) print(a) | extend adds each item from b onto a → a is now \[1, 2, 3, 4\] |
| a \= \[1, 2\] b \= \[3, 4\] a.extend(b) print(a) | append adds the whole list as one item → \[1, 2, \[3, 4\]\] That's usually not what you want, so use extend instead. |
| words \= \["buy", "milk", "today"\] print(" ".join(words)) | join sticks the words together with a space between each → buy milk today |

Counting Elements

| len(fruits) | How many items are in the list in total |
| :---- | :---- |
| fruits.count("apple") | How many times one item shows up |
| .count("grape") when it's not in the list → 0 | No error, just 0 |
| A loop with if \+ count \+= 1 | Counts items that match a condition |
| .count() is case-sensitive | "Apple" and "apple" are different |
| fruits \= \["apple", "banana", "apple"\] print(len(fruits)) | len counts every item: apple, banana, apple → 3 |
| fruits \= \["apple", "banana", "apple"\] print(fruits.count("apple")) | .count only counts matches: apple ✓, banana ✗, apple ✓ → 2 |
| fruits \= \["apple", "banana"\] print(fruits.count("grape")) | "grape" never shows up → 0 |
| scores \= \[90, 55, 70, 40\] passed \= 0 for score in scores:     if score \>= 60:         passed \+= 1 print(passed) | passed starts at 0 90 ≥ 60? Yes → 1 55 ≥ 60? No → stays 1 70 ≥ 60? Yes → 2 40 ≥ 60? No → stays 2 Prints 2\. Use this when you're counting by a condition, not one exact value. |

To do list part 2

| A menu inside while True: | Shows options every round |
| :---- | :---- |
| if / elif / else on the choice | Runs the option the user picked |
| tasks.append(task) | Adds a task |
| tasks.remove(task) | Deletes a task by name |
| if task in tasks: before removing | Avoids a ValueError if it isn't there |
| break on "quit" | Ends the program |
| tasks \= \[\] while True:     choice \= input("add, view, delete, or quit: ")     if choice \== "add":         task \= input("Task: ")         tasks.append(task)     elif choice \== "view":         for task in tasks:             print("-", task)     elif choice \== "delete":         task \= input("Task to delete: ")         if task in tasks:             tasks.remove(task)         else:             print("Not found")     elif choice \== "quit":         break     else:         print("Invalid choice") | tasks \= \[\] starts the list empty. while True: shows the menu again after every action. add: asks for a task and appends it to the list. view: loops through the list and prints each task with a dash. delete: asks which task. If it's in the list, it's removed; if not, it prints Not found instead of crashing. quit: break ends the loop. anything else: the else catches typos and prints Invalid choice. |

Section 4: Functions

Reusing code with functions

| def greet( ): | def creates (defines) a function |
| :---- | :---- |
| A name, then ( ), then : | Every function needs all three |
| Code inside is indented 4 spaces | That's what the function does |
| greet() | Calls (runs) the function |
| Defining it doesn't run it | It only runs when you call it |
| Define it before calling it | Otherwise you get a NameError |
| Name it like a variable | Lowercase, with underscores: say\_hello |
| def greet():     print("Hello\!") greet() | Def greet (): defines the function print("Hello\!") tells it what to do  Greet() runs the defined function |
| def greet():     print("Hello\!") greet() greet() greet() greet() greet() | This just shows that greet is now its own defined function so everytime you run greet() it will print hello\! |
| def show\_menu():     print("1. Add")     print("2. View")     print("3. Quit") show\_menu() | Prints all 3 lines  |
| greet() def greet():     print("Hello\!") | Greet cant go before the defined function |

Creating Parameters

| def greet(name): | name is a parameter, a placeholder for a value |
| :---- | :---- |
| greet("Andre") | "Andre" is the argument, the actual value you pass in |
| A parameter works like a variable inside the function | It only exists inside the function |
| A different argument each call | Same code, different result |
| greet() when it needs a parameter | TypeError: missing argument |
| def greet(name):     print(f"Hello {name}\!") greet("Andre") | Shows that you can write into a function |
| def greet(name):     print(f"Hello {name}\!") greet("Ana") greet("Raj") | Even with different names  |
| def double(number):     print(number \* 2\) double(5) | Also works with math |
| def greet(name):     print(f"Hello {name}\!") greet() | Function wont work and will give type error because nothing is greet() |
| def square(number):   print(number \* number) square(4) | Answer is 16  |

Returning Values

| return x | Sends a value back to whoever called the function |
| :---- | :---- |
| result \= add(2, 3\) | Store the returned value in a variable |
| return vs print | print only shows it; return hands it back so you can use it |
| return ends the function | Code after it inside the function doesn't run |
| No return | The function gives back None |
| def double(number):     return number \* 2 result \= double(5) print(result) | Return sends the answer out of the function, so you can save it to a variable and use it later.  Double (5) works out 5 x 2 \= 10 Return  |
| def double(number):     return number \* 2 total \= double(5) \+ double(3) print(total) | 10 \+ 6 \= 16 |
| def double(number):     print(number \* 2\) result \= double(5) print(result) | It prints 10 then none Its prints the first print(number \* 2\) but there isnt a return to save the answer in result so the second print(result) shows none. |
| def check(age):     return "Adult"     print("Hi") | Return ends function so print hi never runs |
| def check(age):     return "Adult" print("Hi") | Prints hi because its not on the same line |

Using Multiple parameters

| def add(a, b): | Separate parameters with commas |
| :---- | :---- |
| add(2, 3\) | Arguments go in the same order as the parameters |
| a gets 2, b gets 3 | First to first, second to second |
| add(2) | TypeError: missing an argument |
| def greet(name, greeting="Hi"): | A default value is used if you leave that argument out |
| def add(a, b):     return a \+ b result \= add(2, 3\) print(result) | a \= 2, b \= 3 2 \+ 3 \= 5 → result \= 5 → prints 5 |
| def introduce(name, age):     print(f"{name} is {age}") introduce("Andre", 30\) | name \= "Andre", age \= 30 → prints Andre is 30 |
| introduce(30, "Andre") | The order is flipped, so name \= 30 and age \= "Andre" → prints 30 is Andre |
| def greet(name, greeting="Hi"):     print(f"{greeting} {name}") greet("Andre") greet("Andre", "Hey") | 1st call: no greeting given, so it uses the default → Hi Andre 2nd call: "Hey" replaces the default → Hey Andre |
| def multi(a,b):   return a \* b result \= multi(4,5) print(result) | 20 |

Understanding Functions 

| print(), len(), max() | Built-in functions that Python already made |
| :---- | :---- |
| def double(): | Your own functions, which work the same way |
| double(add(2, 3)) | A function's answer can go straight into another function |
| A function can call another function | Build big things out of small pieces |
| if is\_even(4): | A returned True/False can be used as a condition |
| One function \= one job | Keeps code clear and easy to reuse |
| def add(a, b):     return a \+ b def double(n):     return n \* 2 result \= double(add(2, 3)) print(result) | add(2,3) \= 5 double(5) \= 10 10 |
| def is\_even(n):     return n % 2 \== 0 if is\_even(4):     print("Even") | Modulo % finds the remainder after dividing a number. 4%2==0 is true Prints even |
| def area(width, height):     return width \* height print(f"Area is {area(3, 4)}") | Does 3 x 4 \= 12 |
| def area(width, height):     return width \* height def describe(width, height):     a \= area(width, height)     print(f"Area is {a}") | Does 3x4 \= 12 in another way showing you can use a def inside a def |

Food Order system  project

| menu \= {"pizza": 12, "pasta": 10} | Not needed yet; we'll use a simple if |
| :---- | :---- |
| One function per job | One to get the price, one to show the order |
| return the price | So other code can use it |
| def get\_price(item):     if item \== "pizza":         return 12     elif item \== "pasta":         return 10     else:         return 0 def show\_order(item):     price \= get\_price(item)     print(f"{item}: \${price}") show\_order("pizza") | show\_order("pizza") asks get\_price("pizza"). get\_price gives back 12\. show\_order prints pizza: \$12.  |

Scope

| A variable made inside a function | Only exists inside that function (local) |
| :---- | :---- |
| A variable made outside a function | Can be read inside it too (global) |
| Using a local variable outside its function | NameError |
| Same name inside and outside | Two separate variables |
| def make\_total():     total \= 50 make\_total() print(total) | NameError. total only lived inside the function. |
| tax \= 0.1 def add\_tax(price):     return price \+ price \* tax print(add\_tax(100)) | 110.0. tax is outside, so the function can read it. |
| x \= 5 def change():     x \= 99 change() print(x) | 5\. The x inside is a different x, so the outside one doesn't change. |

Deciding with functions

| An if inside a function | The function makes a decision |
| :---- | :---- |
| A different return in each branch | Gives back a different answer depending on the input |
| return ends the function right away | So you often don't need else after a return |
| def grade(score):     if score \>= 90:         return "A"     elif score \>= 80:         return "B"     else:         return "C" print(grade(85)) | B. 85 isn't ≥ 90, but it is ≥ 80, so it returns "B" |
| def is\_adult(age):     return age \>= 18 print(is\_adult(20)) | True. 20 \>= 18 is True, so it returns True. |
| def check(number):     if number \> 0:         return "Positive"     return "Not positive" print(check(-3)) | Not positive. \-3 \> 0 is False, so it skips the first return and hits the second one. |

Functions with Lists

| def average(numbers): | A list can be passed in like any value |
| :---- | :---- |
| return sum(numbers) / len(numbers) | Use list tools inside the function |
| A function can return a list | Build it inside, hand it back |
| Changing a list inside a function | Changes the original list too |
| def average(numbers):     return sum(numbers) / len(numbers) print(average(\[80, 90, 100\])) | 80 \+ 90 \+ 100 \= 270 → 270 / 3 \= 90.0 |
| def first\_item(items):     return items\[0\] print(first\_item(\["apple", "banana"\])) | position 0 \= apple  |
| def make\_list():     return \["a", "b", "c"\] letters \= make\_list() print(letters) | the function builds the list and hands it back → \['a', 'b', 'c'\] |
| def add\_task(tasks, task):     tasks.append(task) my\_tasks \= \[\] add\_task(my\_tasks, "study") print(my\_tasks) | def add\_task(tasks, task):     tasks.append(task) my\_tasks \= \[\] add\_task(my\_tasks, "study") print(my\_tasks) |

Functions with Loops 

| A for loop inside a function | Repeats work every time the function is called |
| :---- | :---- |
| Put return after the loop | Not indented under the loop |
| return inside the loop | Stops after the first round |
| Start a total or counter before the loop | Then update it inside the loop |
| def total(numbers):     result \= 0     for n in numbers:         result \+= n     return result print(total(\[5, 10, 15\])) | 0 \+ 5 \= 5 → 5 \+ 10 \= 15 → 15 \+ 15 \= 30  |
| def count\_evens(numbers):     count \= 0     for n in numbers:         if n % 2 \== 0:             count \+= 1     return count print(count\_evens(\[1, 2, 3, 4\])) | 1 ✗, 2 ✓ (count \= 1), 3 ✗, 4 ✓ (count \= 2\) → 2  |
| def countdown(start):     for i in range(start, 0, \-1):         print(i) countdown(3) | 3, 2, 1\. \-1 makes it count down. |
| def total(numbers):     result \= 0     for n in numbers:         result \+= n         return result print(total(\[5, 10, 15\])) | 0 \+ 5 \= 5, then return fires inside the loop → 5 The return is indented one level too far. |

[image1]: <data:image/png;base64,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>