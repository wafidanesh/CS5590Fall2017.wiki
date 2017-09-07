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
text_file = open('Prob1.txt','r')  # Opening the text file

data = text_file.read()  # Reading the text file
print(data)

total_words = data.split()  # Determining the word count

count = {}  # Setting up the dictionary

for i in total_words:
    count[i] = total_words.count(i)

print(count)
```


