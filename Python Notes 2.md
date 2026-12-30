Python Notes 2  
MIMO  \- Andre Staubo

Section 5: Tuples, Dictionaries & Sets

Creating Tuples

| point \= (3, 5\) | A tuple uses ( ) instead of \[ \] |
| :---- | :---- |
| point\[0\] → 3 | Positions start at 0, like a list |
| point\[0\] \= 9 | TypeError: a tuple can't be changed |
| len(point) → 2 | Works like a list |
| single \= (5,) | One item needs a comma; (5) is just the number 5 |
| point \= (3, 5\) print(point\[0\]) | position 0 \= 3  |
| colors \= ("red", "blue", "green") print(len(colors)) | 3 items \= 3  |
| point \= (3, 5\) point\[0\] \= 9 | TypeError. Tuples are locked. |
| x, y \= (3, 5\) print(x) print(y) | 3 and 5\. This unpacks the tuple into two variables. |

Tuples and lists

| \[1, 2\] vs (1, 2\) | List \= changeable; tuple \= locked |
| :---- | :---- |
| list((1, 2)) → \[1, 2\] | Converts a tuple to a list |
| tuple(\[1, 2\]) → (1, 2\) | Converts a list to a tuple |
| .append() on a tuple | AttributeError: tuples have no append |
| for x in (1, 2): | You can loop over both the same way |
| 3 in (1, 2, 3\) | in works on both |
| nums \= (1, 2, 3\) nums\_list \= list(nums) nums\_list.append(4) print(nums\_list) | (1, 2, 3\) → \[1, 2, 3\] → append 4 → \[1, 2, 3, 4\]  |
| days \= \["Mon", "Tue"\] locked \= tuple(days) print(locked) | \["Mon", "Tue"\] → ('Mon', 'Tue')  |
| for color in ("red", "blue"):     print(color)  | red, blue  |
| print("Tue" in ("Mon", "Tue")) | "Tue" found → True  |

Returning Tuples

| return a, b | Returns 2 values at once, packed as a tuple |
| :---- | :---- |
| x, y \= func() | Unpacks them into 2 variables |
| The number of variables must match | Otherwise you get a ValueError |
| result \= func() | Or keep them together as one tuple |
| def min\_max(numbers):     return min(numbers), max(numbers) low, high \= min\_max(\[4, 9, 2\]) print(low) print(high) | min \= 2, max \= 9  |
| def divide(a, b):     return a // b, a % b whole, leftover \= divide(7, 2\) print(whole, leftover) | 7 // 2 \= 3, 7 % 2 \= 1 → 3 1  |
| def min\_max(numbers):     return min(numbers), max(numbers) result \= min\_max(\[4, 9, 2\]) print(result) | kept together → (2, 9\)  |

Creating dictionaries

| person \= {"name": "Andre", "age": 30} | A dictionary stores key: value pairs |
| :---- | :---- |
| { } with : between each key and its value | Commas between pairs |
| person\["name"\] → "Andre" | Look up a value by its key, not by position |
| Keys must be unique | A repeated key overwrites the earlier one |
| person\["city"\] when that key doesn't exist | KeyError |
| {} | An empty dictionary |
| person \= {"name": "Andre", "age": 30} print(person\["name"\]) | key "name" → Andre  |
| prices \= {"pizza": 12, "pasta": 10} print(prices\["pasta"\]) | key "pasta" → 10  |
| prices \= {"pizza": 12, "pasta": 10} total \= prices\["pizza"\] \+ prices\["pasta"\] print(total) | 12 \+ 10 \= 22  |
| person \= {"name": "Andre"} print(person\["age"\]) | KeyError. There's no "age" key.  |

Using Dictionaries

| person\["city"\] \= "NYC" | Adds a new key, or changes it if it already exists |
| :---- | :---- |
| person.get("age") | Safe lookup: gives None instead of a KeyError |
| person.get("age", 0\) | Gives back 0 if the key is missing |
| del person\["city"\] | Removes a key |
| "name" in person | Checks whether a key exists |
| for key, value in person.items(): | Loops through every pair |
| person.keys() / person.values() | Just the keys, or just the values |
| prices \= {"pizza": 12} prices\["pasta"\] \= 10 print(prices) | adds pasta → {'pizza': 12, 'pasta': 10}  |
| prices \= {"pizza": 12} prices\["pizza"\] \= 15 print(prices\["pizza"\]) | 12 is replaced → 15  |
| prices \= {"pizza": 12} print(prices.get("salad", 0)) | no "salad" key → 0 (no error)  |
| prices \= {"pizza": 12, "pasta": 10} for item, price in prices.items():     print(item, price) | pizza 12, pasta 10  |
| prices \= {"pizza": 12, "pasta": 10} print(sum(prices.values())) | 12 \+ 10 \= 22  |

Draw Card project

| ("A", "♠") | Each card is a tuple of (rank, suit) |
| :---- | :---- |
| deck \= \[\] \+ loops | Build every rank/suit combination |
| import random | Loads the random tool |
| random.shuffle(deck) | Mixes up the list in place |
| deck.pop() | Draws (removes) the top card |
| import random ranks \= \["A", "K", "Q", "J"\] suits \= \["♠", "♥"\] deck \= \[\] for suit in suits:     for rank in ranks:         deck.append((rank, suit)) random.shuffle(deck) card \= deck.pop() print(f"You drew {card\[0\]}{card\[1\]}") print(len(deck), "cards left") | 4 ranks × 2 suits \= 8 cards in the deck. shuffle mixes them up. pop() takes 1 card off → 8 − 1 \= 7 cards left. It prints something like You drew Q♥ (random each time). |

Creating sets

| colors \= {"red", "blue"} | A set uses { } with no : |
| :---- | :---- |
| No duplicates | Repeats are removed automatically |
| No order | You can't use \[0\] on a set |
| set() | An empty set ({} makes an empty dictionary) |
| set(\[1, 1, 2\]) → {1, 2} | Converts a list to a set and removes repeats |
| nums \= {1, 2, 2, 3, 3} print(nums) | duplicates removed → {1, 2, 3}  |
| nums \= \[1, 1, 2, 3, 3\] unique \= set(nums) print(len(unique)) | {1, 2, 3} → 3  |
| colors \= {"red", "blue"} print(colors\[0\]) | TypeError. Sets have no positions. |
| empty \= set() print(type(empty)) | \<class 'set'\> |

Using sets

| colors.add("green") | Adds one item |
| :---- | :---- |
| Adding something already there | Nothing happens, and no error |
| colors.remove("red") | Removes an item, but gives a KeyError if it's missing |
| colors.discard("red") | Removes it safely, with no error if it's missing |
| "red" in colors | Checks whether it's in the set |
| len(colors) | Counts the items |
| colors \= {"red", "blue"} colors.add("green") print(len(colors)) | 2 \+ 1 \= 3  |
| colors \= {"red", "blue"} colors.add("red") print(len(colors)) | "red" is already there → still 2  |
| colors \= {"red", "blue"} colors.discard("pink") print(colors) | "pink" isn't there, but there's no error → {'red', 'blue'}  |
| colors \= {"red", "blue"} colors.remove("pink") | KeyError. Use discard if you're not sure it's there. |
| seen \= set() for name in \["Ana", "Raj", "Ana"\]:     seen.add(name) print(seen) | the second "Ana" is ignored → {'Ana', 'Raj'} |

Sets and lists

| set(my\_list) | Converts a list to a set and removes duplicates |
| :---- | :---- |
| list(my\_set) | Converts a set back to a list |
| list(set(my\_list)) | Quick way to remove duplicates from a list |
| Order isn't kept | Sets have no order |
| sorted(set(my\_list)) | Removes duplicates and sorts |
| names \= \["Ana", "Raj", "Ana", "Raj"\] unique \= list(set(names)) print(len(unique)) | 4 names − 2 repeats \= 2 |
| nums \= \[3, 1, 3, 2, 1\] print(sorted(set(nums))) | {1, 2, 3} → sorted → \[1, 2, 3\] |
| votes \= \["yes", "no", "yes", "yes"\] print(len(votes), len(set(votes))) | 4 total votes, 2 different answers → 4 2 |

Set operations

| a \| b | Union: everything in either set |
| :---- | :---- |
| a & b | Intersection: only what's in both |
| a \- b | Difference: in a but not in b |
| a ^ b | Symmetric difference: in one set but not both |
| a.union(b), a.intersection(b), a.difference(b) | Same as \| & \- written as methods |
| Order of a \- b matters | a \- b and b \- a give different results |
| a \= {1, 2, 3} b \= {3, 4} print(a \| b) | {1, 2, 3} \+ {3, 4} → 3 only once → {1, 2, 3, 4} |
| a \= {1, 2, 3} b \= {3, 4} print(a & b) | only 3 is in both → {3} |
| a \= {1, 2, 3} b \= {3, 4} print(a \- b) | {1, 2, 3} − {3} → {1, 2} |
| a \= {1, 2, 3} b \= {3, 4} print(a ^ b) | everything except the shared 3 → {1, 2, 4} |
| class\_a \= {"Ana", "Raj"} class\_b \= {"Raj", "Andre"} print(class\_a & class\_b) | Raj is in both classes → {'Raj'} |

Section 6: Modules & Dependencies

Modules

| import math | Loads a module (a file of ready-made code) |
| :---- | :---- |
| math.sqrt(16) | Use it with module.function() |
| from math import sqrt | Imports just one thing, so you can write sqrt(16) |
| import pandas as pd | as gives the module a short nickname |
| Imports go at the top of the file | So they load before you use them |
| import math print(math.sqrt(16)) | √16 \= 4.0 |
| from math import pi print(round(pi, 2)) | 3.14159 rounded → 3.14 |
| import random print(random.randint(1, 6)) | Random number from 1 to 6, like a dice roll |
| print(math.sqrt(9)) | NameError if you forgot import math |

Creating modules

| helpers.py | Any .py file you write is a module |
| :---- | :---- |
| import helpers | Import it by file name, without .py |
| helpers.greet() | Use its functions with filename.function() |
| from helpers import greet | Imports one function directly |
| Both files in the same folder | Otherwise you get a ModuleNotFoundError |
| \# helpers.py def greet(name):     return f"Hi {name}" | A module with one function |
| \# main.py import helpers print(helpers.greet("Andre")) | Hi Andre |
| \# main.py from helpers import greet print(greet("Andre")) | Hi Andre (no helpers. needed) |

Multi-file programs

| main.py | The file you run; it imports the others |
| :---- | :---- |
| One file per job | For example menu.py, prices.py and main.py |
| import prices | main.py can use code from prices.py |
| if \_\_name\_\_ \== "\_\_main\_\_": | Code under it only runs when you run that file directly, not when it's imported |
| \# prices.py MENU \= {"pizza": 12, "pasta": 10} def get\_price(item):     return MENU.get(item, 0\) | Holds the menu and the price lookup |
| \# main.py import prices print(prices.get\_price("pizza")) | 12 |
| \# bottom of prices.py if \_\_name\_\_ \== "\_\_main\_\_":     print(get\_price("pasta")) | Runs only when you run prices.py itself → 10 |

Python packages

| Package | A folder of modules |
| :---- | :---- |
| \_\_init\_\_.py | Marks the folder as a package (it can be empty) |
| import shop.prices | Import a module inside a package with a dot |
| from shop import prices | Same thing, shorter to use |
| Third-party packages | Packages other people wrote, like pandas |
| shop/     \_\_init\_\_.py     prices.py main.py | Folder layout for a package called shop |
| from shop import prices print(prices.get\_price("pizza")) | 12 |
| import pandas as pd print(pd.\_\_version\_\_) | Shows which pandas version you have |

Installing packages

| pip install requests | Installs a package from the internet (in a terminal) |
| :---- | :---- |
| \!pip install requests | In Colab, start the line with \! |
| pip list | Shows the packages you have installed |
| pip uninstall requests | Removes a package |
| Install once, import every time | The import still goes at the top of each file |
| ModuleNotFoundError | Usually means the package isn't installed |
| \!pip install emoji import emoji print(emoji.emojize(":thumbs\_up:")) | Installs, imports, then prints a thumbs-up emoji |
| import requests | ModuleNotFoundError if it isn't installed → run pip install requests |

Managing package versions

| pip install pandas==2.1.0 | Installs an exact version |
| :---- | :---- |
| pip install \--upgrade pandas | Updates to the newest version |
| pip show pandas | Shows the installed version |
| requirements.txt | A list of the packages and versions a project needs |
| pip freeze \> requirements.txt | Saves your installed packages to that file |
| pip install \-r requirements.txt | Installs everything in the file |
| Why versions matter | A newer version can change how code works, so pinning keeps it the same |
| \# requirements.txt pandas==2.1.0 requests==2.31.0 | One package per line, with \==version |
| import pandas as pd print(pd.\_\_version\_\_) | 2.1.0 |

Damage calculator (project)

| import random import math | A program can use more than one module |
| :---- | :---- |
| random.randint(1, 6\) | Random whole number from 1 to 6 |
| math.floor(x) | Rounds down to a whole number |
| def calculate\_damage(attack, defense): | Put the math in a function and return the result |
| import random import math def calculate\_damage(attack, defense):     roll \= random.randint(1, 6\)     damage \= (attack \- defense) \* roll / 2     return math.floor(damage) print(calculate\_damage(10, 4)) | (10 − 4\) × roll / 2, rounded down. If roll \= 5: 6 × 5 \= 30 → 30 / 2 \= 15 |

Section 7: Errors & Exception Handling

Errors and exceptions

| SyntaxError | The code is written wrong, so it won't run at all |
| :---- | :---- |
| Exception | The code is written right but fails while running |
| try: | Put the code that might fail here |
| except: | Runs only if the try code fails |
| The program keeps going | Instead of crashing |
| try:     print(10 / 0\) except:     print("Can't divide by zero") | 10 / 0 fails → Can't divide by zero |
| try:     print(10 / 2\) except:     print("Error") | 10 / 2 \= 5.0, no error, so except is skipped |
| print(int("abc")) | ValueError → the program crashes because there's no try |

Raising exceptions

| raise ValueError("message") | Creates your own error on purpose |
| :---- | :---- |
| Use it to stop bad input | For example a negative age |
| raise stops the function | Nothing after it runs |
| def set\_age(age):     if age \< 0:         raise ValueError("Age can't be negative")     return age set\_age(-5) | \-5 \< 0 → ValueError: Age can't be negative |
| try:     set\_age(-5) except ValueError:     print("Bad age") | The raised error gets caught → Bad age |

Multiple exceptions

| except ValueError: | Catches only that type of error |
| :---- | :---- |
| Several except blocks | Each one handles a different error |
| except (ValueError, TypeError): | One block for more than one type |
| Checked top to bottom | The first matching except runs |
| Common types | ValueError, TypeError, ZeroDivisionError, KeyError, IndexError |
| try:     num \= int(input("Number: "))     print(10 / num) except ValueError:     print("Not a number") except ZeroDivisionError:     print("Can't use 0") | Type abc → Not a number Type 0 → Can't use 0 Type 2 → 10 / 2 \= 5.0 |

Exception messages

| except ValueError as e: | e holds the error |
| :---- | :---- |
| print(e) | Shows Python's message for the error |
| type(e).\_\_name\_\_ | Shows the error's type name |
| try:     int("abc") except ValueError as e:     print(e) | invalid literal for int() with base 10: 'abc' |
| try:     \[1, 2\]\[5\] except IndexError as e:     print("Error:", e) | Error: list index out of range |

Best practices

| Catch specific errors | except ValueError: is better than a bare except: |
| :---- | :---- |
| Keep try blocks small | Only wrap the line that can fail |
| else: | Runs only if there was no error |
| finally: | Always runs, error or not |
| Don't hide errors | An empty except with pass makes bugs hard to find |
| try:     num \= int("5") except ValueError:     print("Bad") else:     print(num \* 2\) finally:     print("Done") | No error → else runs: 5 × 2 \= 10, then Done |
| try:     num \= int("x") except ValueError:     print("Bad") finally:     print("Done") | Error → Bad, then Done (finally always runs) |

Section 8: Working With APIs

Calling an API

| API | A way for your code to ask another program or website for data |
| :---- | :---- |
| URL (endpoint) | The web address you send the request to |
| Request → response | You ask, and the server answers, usually in JSON |
| JSON | Data that looks like a Python dictionary or list |
| GET | The request type for reading data |
| import requests response \= requests.get("https\://api.example.com/users") print(response.json()) | Sends a GET request and prints the data as Python lists and dictionaries |

Intro to requests

| import requests | The package for calling APIs (pip install requests) |
| :---- | :---- |
| requests.get(url) | Sends a GET request |
| response.json() | Turns the JSON answer into Python data |
| response.text | The answer as plain text |
| response.status\_code | A number that says whether it worked (200 \= OK) |
| response \= requests.get("https\://api.example.com/users/1") user \= response.json() print(user\["name"\]) | JSON becomes a dictionary → get the value by its key |
| data \= response.json() print(len(data)) | If the answer is a list of 10 users → 10 |

Query parameters

| ?key=value | Extra info added to the end of the URL |
| :---- | :---- |
| & | Joins more than one parameter |
| url?city=Boston\&limit=5 | Two parameters: city and limit |
| Used for searching and filtering | The server only sends back what matches |
| requests.get("https\://api.example.com/users?city=Boston\&limit=5") | Asks for up to 5 users in Boston |

Filters dictionary

| params \= {"city": "Boston"} | Put the query parameters in a dictionary |
| :---- | :---- |
| requests.get(url, params=params) | requests adds ?city=Boston to the URL for you |
| Easier to read and change | No typing ? and & by hand |
| params \= {"city": my\_city} | Values can be variables |
| params \= {"city": "Boston", "limit": 5} response \= requests.get("https\://api.example.com/users", params=params) print(response.url) | https\://api.example.com/users?city=Boston\&limit=5 |

Route parameters

| /users/42 | A value that is part of the URL path |
| :---- | :---- |
| Gets one specific item | 42 is the user's ID |
| f"{base}/users/{user\_id}" | Build the URL with an f-string |
| Route vs query | Route picks which item (/users/42); query filters or sets options (?limit=5) |
| user\_id \= 42 url \= f"https\://api.example.com/users/{user\_id}" response \= requests.get(url) | url \= https\://api.example.com/users/42 → gets user 42 |

Checking the status

| response.status\_code | A number that tells you how the request went |
| :---- | :---- |
| 200 | OK, it worked |
| 404 | Not found (wrong URL or ID) |
| 500 | Server error (a problem on their end) |
| response.ok | True for any code under 400 |
| Check before using .json() | A failed response may not have the data you expect |
| response \= requests.get(url) if response.status\_code \== 200:     print(response.json()) else:     print("Error:", response.status\_code) | 200 → prints the data 404 → Error: 404 |

Section 9: Strings & List Operations

Splitting strings

| "a,b,c".split(",") | Splits text into a list at each comma → \['a', 'b', 'c'\] |
| :---- | :---- |
| "hi there".split() | No argument splits on spaces → \['hi', 'there'\] |
| " ".join(words) | Joins a list back into one string |
| text.strip() | Removes spaces from the start and end |
| split() returns a list | You can loop over it or use \[ \] on it |
| date \= "2026-12-03" parts \= date.split("-") print(parts\[0\]) | \['2026', '12', '03'\] → position 0 → 2026 |
| sentence \= "I love Python" print(len(sentence.split())) | 3 words → 3 |

Updating strings

| Strings can't be changed in place | Methods give back a new string |
| :---- | :---- |
| text.replace("a", "b") | Swaps every a for b |
| text.upper() / text.lower() | All caps / all lowercase |
| text.title() | Capitalizes Each Word |
| text \= text.upper() | Save the result back to keep the change |
| name \= "andre" name \= name.title() print(name) | andre → Andre |
| msg \= "I like cats" print(msg.replace("cats", "dogs")) | I like dogs |

List comprehensions

| \[x \* 2 for x in nums\] | Builds a new list in one line |
| :---- | :---- |
| \[expression for item in list\] | The pattern: what to make, then the loop |
| Same as a for loop \+ append | Just shorter |
| Makes a new list | The original list doesn't change |
| nums \= \[1, 2, 3\] doubled \= \[n \* 2 for n in nums\] print(doubled) | 1 × 2, 2 × 2, 3 × 2 → \[2, 4, 6\] |
| names \= \["ana", "raj"\] print(\[n.upper() for n in names\]) | \['ANA', 'RAJ'\] |

Functions as expressions

| \[len(w) for w in words\] | Call a function on every item |
| :---- | :---- |
| \[round(p) for p in prices\] | Any function works inside a comprehension |
| lambda x: x \* 2 | A tiny one-line function with no name |
| words \= \["hi", "hello"\] print(\[len(w) for w in words\]) | len("hi") \= 2, len("hello") \= 5 → \[2, 5\] |
| double \= lambda x: x \* 2 print(double(4)) | 4 × 2 \= 8 |

Filtering with if

| \[x for x in nums if x \> 2\] | Only keeps items where the if is True |
| :---- | :---- |
| The if goes at the end | After the for part |
| \[x \* 2 for x in nums if x \> 2\] | You can change and filter at the same time |
| nums \= \[1, 2, 3, 4\] print(\[n for n in nums if n % 2 \== 0\]) | Keeps the evens → \[2, 4\] |
| prices \= \[5, 20, 50\] print(\[p for p in prices if p \> 10\]) | 20 and 50 are over 10 → \[20, 50\] |

Transaction analyzer (project, part 1\)

| transactions \= \[-20, 100, \-5\] | Negative \= money out, positive \= money in |
| :---- | :---- |
| \[t for t in transactions if t \< 0\] | Filters out the spending |
| sum(...) | Adds them up |
| transactions \= \[-20, 100, \-5, 50\] spent \= \[t for t in transactions if t \< 0\] earned \= \[t for t in transactions if t \> 0\] print(sum(spent), sum(earned)) | \-20 \+ \-5 \= \-25 and 100 \+ 50 \= 150 → \-25 150 |

Indexing & deleting

| items\[0\] | First item |
| :---- | :---- |
| items\[-1\] | Last item |
| items.index("b") | Finds the position of a value |
| del items\[0\] | Deletes the item at that position |
| items.pop(1) | Removes the item at position 1 and gives it back |
| letters \= \["a", "b", "c"\] print(letters.index("c")) | c is at position 2 → 2 |
| letters \= \["a", "b", "c"\] del letters\[0\] print(letters) | \['b', 'c'\] |

Slice notation

| items\[1:3\] | From position 1 up to (not including) 3 |
| :---- | :---- |
| items\[:2\] | From the start up to position 2 |
| items\[2:\] | From position 2 to the end |
| items\[::-1\] | Reversed |
| "Python"\[0:2\] → "Py" | Works on strings too |
| nums \= \[10, 20, 30, 40\] print(nums\[1:3\]) | Positions 1 and 2 → \[20, 30\] |
| word \= "Python" print(word\[::-1\]) | nohtyP |

Transaction analyzer (project, part 2\)

| transactions\[-3:\] | The last 3 transactions |
| :---- | :---- |
| min(...) / max(...) | Biggest spend / biggest deposit |
| transactions \= \[-20, 100, \-5, 50, \-60\] recent \= transactions\[-3:\] print(recent) print(min(transactions)) | Last 3 → \[-5, 50, \-60\] Biggest spend → \-60 |

Section 10: Object-Oriented Programming

Using classes

| class Dog: | Creates a class, a blueprint for objects |
| :---- | :---- |
| Class names use CapitalWords | Dog, BankAccount |
| Object (instance) | One thing made from the class |
| Attributes | Data an object holds, like name or age |
| class Dog:     sound \= "Woof" print(Dog.sound) | Woof |

Creating instances

| my\_dog \= Dog() | Makes a new object from the class |
| :---- | :---- |
| my\_dog.name \= "Rex" | Sets an attribute with a dot |
| Each instance is separate | Changing one doesn't change the others |
| class Dog:     pass a \= Dog() b \= Dog() a.name \= "Rex" b.name \= "Max" print(a.name, b.name) | Rex Max |

Classes with methods

| def bark(self): | A method is a function inside a class |
| :---- | :---- |
| self | Means this object; always the first parameter |
| my\_dog.bark() | Call it with a dot; don't pass self |
| class Dog:     def bark(self):         print("Woof\!") rex \= Dog() rex.bark() | Woof\! |

Constructors

| def \_\_init\_\_(self, name): | Runs automatically when you create an object |
| :---- | :---- |
| self.name \= name | Saves the value on the object |
| Dog("Rex") | The arguments go to \_\_init\_\_ |
| Two underscores on each side | \_\_init\_\_, not \_init\_ |
| class Dog:     def \_\_init\_\_(self, name, age):         self.name \= name         self.age \= age rex \= Dog("Rex", 3\) print(rex.name, rex.age) | Rex 3 |

Intro to classes

| Class \= blueprint, object \= the thing | Dog is the class, rex is the object |
| :---- | :---- |
| Attributes \= data, methods \= actions | self.name vs def bark(self) |
| self.attribute inside methods | Lets a method use the object's data |
| class Account:     def \_\_init\_\_(self, balance):         self.balance \= balance     def deposit(self, amount):         self.balance \+= amount acc \= Account(100) acc.deposit(50) print(acc.balance) | 100 \+ 50 \= 150 |

Library (project)

| class Book: | Holds a title and an author |
| :---- | :---- |
| A list of Book objects | Your bookshelf |
| class Book:     def \_\_init\_\_(self, title, author):         self.title \= title         self.author \= author shelf \= \[Book("Dune", "Herbert"), Book("Emma", "Austen")\] for book in shelf:     print(f"{book.title} by {book.author}") | Dune by Herbert Emma by Austen |

Encapsulating objects

| self.\_balance | One underscore \= private by habit; don't touch it from outside |
| :---- | :---- |
| self.\_\_balance | Two underscores \= harder to reach from outside |
| def get\_balance(self): | Use a method to read the data safely |
| def deposit(self, amount): | Use a method to change the data, with checks |
| class Account:     def \_\_init\_\_(self):         self.\_balance \= 0     def deposit(self, amount):         if amount \> 0:             self.\_balance \+= amount     def get\_balance(self):         return self.\_balance acc \= Account() acc.deposit(50) acc.deposit(-10) print(acc.get\_balance()) | 50 is added, \-10 is blocked by the check → 50 |

Applying inheritance

| class Puppy(Dog): | Puppy inherits everything from Dog |
| :---- | :---- |
| Parent / child | Dog is the parent, Puppy is the child |
| A child can add new methods | And it keeps the parent's methods |
| super().\_\_init\_\_(name) | Runs the parent's \_\_init\_\_ |
| class Animal:     def \_\_init\_\_(self, name):         self.name \= name class Dog(Animal):     def bark(self):         print(f"{self.name} says Woof") rex \= Dog("Rex") rex.bark() | Dog gets name from Animal → Rex says Woof |

Abstracting objects

| from abc import ABC, abstractmethod | The tools for abstract classes |
| :---- | :---- |
| class Shape(ABC): | An abstract class is a template you don't create directly |
| @abstractmethod | Every child class must write this method |
| Shape() | TypeError: you can't create an abstract class |
| from abc import ABC, abstractmethod class Shape(ABC):     @abstractmethod     def area(self):         pass class Square(Shape):     def \_\_init\_\_(self, side):         self.side \= side     def area(self):         return self.side \* self.side print(Square(3).area()) | 3 × 3 \= 9 |

Polymorphic objects

| Same method name, different classes | Each class does it its own way |
| :---- | :---- |
| Override | A child rewrites a parent's method |
| Loop over mixed objects | Call the same method on each one |
| class Dog:     def speak(self):         return "Woof" class Cat:     def speak(self):         return "Meow" for pet in \[Dog(), Cat()\]:     print(pet.speak()) | Woof Meow |

Library (project, part 2\)

| class Library: | Holds a list of Book objects |
| :---- | :---- |
| def add\_book(self, book): | Adds a book with append |
| def remove\_book(self, title): | Removes a book by its title |
| class Library:     def \_\_init\_\_(self):         self.books \= \[\]     def add\_book(self, book):         self.books.append(book)     def remove\_book(self, title):         self.books \= \[b for b in self.books if b.title \!= title\] lib \= Library() lib.add\_book(Book("Dune", "Herbert")) lib.add\_book(Book("Emma", "Austen")) lib.remove\_book("Dune") print(len(lib.books)) | 2 books − 1 removed \= 1 |

Section 11: Working With Private APIs

Environment variables

| API key | A secret password that lets you use a private API |
| :---- | :---- |
| Never put keys in your code | Anyone who sees the code can use them |
| import os | Python's tool for reading your computer's settings |
| os.getenv("API\_KEY") | Reads a secret saved as an environment variable |
| os.getenv("API\_KEY") → None | Means the variable isn't set |
| import os api\_key \= os.getenv("API\_KEY") if api\_key is None:     print("No key found") | Gets the key without typing it into the code |
| \# In Colab, save it under Secrets (key icon) from google.colab import userdata api\_key \= userdata.get("API\_KEY") | Colab's safe place for keys |

Customizing API calls

| headers \= {"Authorization": f"Bearer {api\_key}"} | Sends your key with the request |
| :---- | :---- |
| requests.get(url, headers=headers) | Adds the headers to the call |
| params= and headers= together | Filters and your key in one call |
| timeout=10 | Stops waiting after 10 seconds |
| headers \= {"Authorization": f"Bearer {api\_key}"} params \= {"limit": 5} response \= requests.get(url, headers=headers, params=params, timeout=10) | A private call with your key, at most 5 results |

Response handling

| response.status\_code \== 200 | Check that it worked first |
| :---- | :---- |
| 401 | Bad or missing API key |
| 429 | Too many requests; slow down |
| data \= response.json() | Turns the answer into Python data |
| data.get("price", 0\) | Safe lookup in case a key is missing |
| response \= requests.get(url, headers=headers) if response.status\_code \== 200:     data \= response.json()     print(data.get("price")) elif response.status\_code \== 401:     print("Check your API key") else:     print("Error:", response.status\_code) | 200 → prints the price 401 → Check your API key |

Crypto Craze (project, part 1\)

| Get the key, call the API, read the JSON | The 3 steps of a private API program |
| :---- | :---- |
| data\["bitcoin"\]\["usd"\] | Dig into nested dictionaries one key at a time |
| f"\${price:,.2f}" | Shows a price like \$43,250.50 |
| import os, requests api\_key \= os.getenv("API\_KEY") headers \= {"Authorization": f"Bearer {api\_key}"} response \= requests.get(url, headers=headers) data \= response.json() price \= data\["bitcoin"\]\["usd"\] print(f"Bitcoin: \${price:,.2f}") | If price \= 43250.5 → Bitcoin: \$43,250.50 |

Crypto Craze (project, part 2\)

| def get\_price(coin): | Put the API call in a function |
| :---- | :---- |
| for coin in coins: | Loop instead of repeating code |
| Don't repeat yourself | Write it once, use it many times |
| def get\_price(coin):     response \= requests.get(f"{url}/{coin}", headers=headers)     return response.json()\["usd"\] for coin in \["bitcoin", "ethereum"\]:     print(coin, get\_price(coin)) | One function, called once per coin → prints each coin's price |

