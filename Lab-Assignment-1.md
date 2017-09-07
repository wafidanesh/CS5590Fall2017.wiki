# **Task 1**: 
Read a file which includes at least two paragraphs. Calculate the word frequency for each word in the file. the steps to do so:
1. Split the words in the file
2. Use a loop to iterate over the words.
3. Add the first word to the file, put the value 1
4. Add the second word to the file, put the value 1.
5. If you faced with a word that you have already added to the file, just update the value
6. Finally, you will have a file which includes all the words with their counts, ex:
{“Is”: 5, “politics”:3, “country”:1, …}    

**Text file read**
```
After 1765, growing philosophical and political differences strained the relationship between Britain and its colonies. Following the Stamp Act, Patriot protests against taxation without representation escalated into boycotts, which culminated in the Sons of Liberty destroying a shipment of tea in Boston Harbor. Britain responded by closing Boston Harbor and passing a series of punitive measures against Massachusetts colony. Massachusetts colonists responded with the Suffolk Resolves, and they established a shadow government which wrested control of the countryside from the Crown. Twelve colonies formed a Continental Congress to coordinate their resistance, establishing committees and conventions that effectively seized power.

British attempts to disarm the Massachusetts militia at Concord in April 1775 led to open combat. Militia forces then besieged Boston, forcing a British evacuation in March 1776, and Congress appointed George Washington to command the Continental Army. Concurrently, an American attempt to invade Quebec and raise rebellion against the British decisively failed. On July 2, 1776, the Continental Congress voted for independence, issuing its declaration on July 4. Sir William Howe launched a British counter-offensive, capturing New York City and leaving American morale at a low ebb. However, victories at Trenton and Princeton restored American confidence. In 1777, the British launched an invasion from Quebec under John Burgoyne, intending to isolate New England. Instead of assisting this effort, Howe took his army on a separate campaign against Philadelphia, and Burgoyne was decisively defeated at Saratoga in October 1777.
```
**Code**
```
# Task 1
text_file = open('Prob1.txt','r')  # Opening the text file

data = text_file.read()  # Reading the text file
print(data)

total_words = data.split()  # Determining the word count

count = {}  # Setting up the dictionary

for i in total_words:
    count[i] = total_words.count(i)

print(count)
```
**Code Output:**
```
After 1765, growing philosophical and political differences strained the relationship between Britain and its colonies. Following the Stamp Act, Patriot protests against taxation without representation escalated into boycotts, which culminated in the Sons of Liberty destroying a shipment of tea in Boston Harbor. Britain responded by closing Boston Harbor and passing a series of punitive measures against Massachusetts colony. Massachusetts colonists responded with the Suffolk Resolves, and they established a shadow government which wrested control of the countryside from the Crown. Twelve colonies formed a Continental Congress to coordinate their resistance, establishing committees and conventions that effectively seized power.

British attempts to disarm the Massachusetts militia at Concord in April 1775 led to open combat. Militia forces then besieged Boston, forcing a British evacuation in March 1776, and Congress appointed George Washington to command the Continental Army. Concurrently, an American attempt to invade Quebec and raise rebellion against the British decisively failed. On July 2, 1776, the Continental Congress voted for independence, issuing its declaration on July 4. Sir William Howe launched a British counter-offensive, capturing New York City and leaving American morale at a low ebb. However, victories at Trenton and Princeton restored American confidence. In 1777, the British launched an invasion from Quebec under John Burgoyne, intending to isolate New England. Instead of assisting this effort, Howe took his army on a separate campaign against Philadelphia, and Burgoyne was decisively defeated at Saratoga in October 1777.

{'took': 1, '1777.': 1, 'political': 1, 'launched': 2, 'campaign': 1, 'leaving': 1, 'invasion': 1, 'restored': 1, 'Boston,': 1, 'defeated': 1, 'Britain': 2, 'his': 1, 'attempts': 1, 'City': 1, 'differences': 1, 'colonists': 1, 'which': 2, 'Continental': 3, 'conventions': 1, 'Harbor': 1, 'was': 1, 'low': 1, 'seized': 1, 'colonies.': 1, 'New': 2, 'July': 2, 'protests': 1, 'closing': 1, 'After': 1, 'an': 2, 'Army.': 1, 'Resolves,': 1, 'a': 8, 'they': 1, 'army': 1, 'passing': 1, 'wrested': 1, 'led': 1, 'Harbor.': 1, 'April': 1, 'responded': 2, 'coordinate': 1, 'its': 2, 'separate': 1, 'assisting': 1, 'decisively': 2, 'counter-offensive,': 1, 'escalated': 1, 'with': 1, 'Saratoga': 1, 'resistance,': 1, 'Following': 1, 'Instead': 1, 'Crown.': 1, 'for': 1, 'ebb.': 1, 'evacuation': 1, 'at': 4, 'forcing': 1, 'declaration': 1, 'government': 1, 'Congress': 3, 'tea': 1, 'Act,': 1, 'this': 1, 'victories': 1, 'under': 1, 'without': 1, 'Concord': 1, 'Washington': 1, 'disarm': 1, 'to': 6, 'formed': 1, 'John': 1, 'Burgoyne': 1, 'established': 1, 'taxation': 1, 'in': 5, 'Philadelphia,': 1, 'against': 4, '1777,': 1, 'power.': 1, 'control': 1, 'besieged': 1, 'rebellion': 1, 'confidence.': 1, 'issuing': 1, 'shadow': 1, 'On': 1, 'independence,': 1, 'failed.': 1, 'boycotts,': 1, 'colony.': 1, 'Liberty': 1, 'relationship': 1, 'open': 1, 'York': 1, 'Burgoyne,': 1, 'and': 10, 'colonies': 1, 'growing': 1, 'intending': 1, '4.': 1, 'militia': 1, 'Sir': 1, 'destroying': 1, '1765,': 1, 'Massachusetts': 3, 'attempt': 1, 'countryside': 1, 'shipment': 1, 'However,': 1, 'that': 1, 'George': 1, 'committees': 1, 'William': 1, 'of': 5, 'strained': 1, 'American': 3, 'the': 11, 'from': 2, 'effectively': 1, '2,': 1, 'their': 1, 'between': 1, 'combat.': 1, 'isolate': 1, 'Twelve': 1, 'England.': 1, 'series': 1, 'into': 1, 'October': 1, '1775': 1, 'Concurrently,': 1, 'appointed': 1, 'Stamp': 1, 'morale': 1, 'then': 1, 'effort,': 1, 'culminated': 1, 'philosophical': 1, 'Howe': 2, 'capturing': 1, 'Princeton': 1, 'punitive': 1, 'Patriot': 1, 'measures': 1, 'command': 1, 'Suffolk': 1, 'voted': 1, 'raise': 1, 'March': 1, 'invade': 1, 'by': 1, 'Quebec': 2, 'Militia': 1, 'representation': 1, '1776,': 2, 'British': 5, 'establishing': 1, 'In': 1, 'Sons': 1, 'on': 2, 'forces': 1, 'Boston': 2, 'Trenton': 1}

Process finished with exit code 0
```
# **Task 2**:
Write a Python program to check if a string contains all letters of the alphabet

**Code**
```
# Task 2
alphabet = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z']  # The alphabets

str_example = 'abccddefghijklmmmnnopqrstuvwxyz'  # Example string
print(str_example)

# Element checking
for i in str_example:
    if i not in alphabet:
        print('All elements not in string')
```
**Code output:**
```
abccddefghijklmmmnnopqrstuvwxyz

Process finished with exit code 0
```
# **Task 3**:
Write a Python program to find those numbers which are divisible by 5 and multiple of 2, between 700 and 1700.

**Code**
```
# Task 3
ROI = list(range(700,1701))  # The range of integers

numbers = []  # Numbers that fulfill conditions

# Checking for condition fulfilment
for i in ROI:
    if ((i%5==0) & (i%2==0)):
        numbers.append(i)

print(numbers)
```
**Code output:**
```
[700, 710, 720, 730, 740, 750, 760, 770, 780, 790, 800, 810, 820, 830, 840, 850, 860, 870, 880, 890, 900, 910, 920, 930, 940, 950, 960, 970, 980, 990, 1000, 1010, 1020, 1030, 1040, 1050, 1060, 1070, 1080, 1090, 1100, 1110, 1120, 1130, 1140, 1150, 1160, 1170, 1180, 1190, 1200, 1210, 1220, 1230, 1240, 1250, 1260, 1270, 1280, 1290, 1300, 1310, 1320, 1330, 1340, 1350, 1360, 1370, 1380, 1390, 1400, 1410, 1420, 1430, 1440, 1450, 1460, 1470, 1480, 1490, 1500, 1510, 1520, 1530, 1540, 1550, 1560, 1570, 1580, 1590, 1600, 1610, 1620, 1630, 1640, 1650, 1660, 1670, 1680, 1690, 1700]

Process finished with exit code 0
```