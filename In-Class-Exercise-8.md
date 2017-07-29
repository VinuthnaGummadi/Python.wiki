In Class Exercise 8

Below are the inputs received for the user:

1. Boy's names or Girl's names

2. Minimum length of the name

3. Maximum length of the name

4. Markove model order number

5. How many names should be generated

Step 1: After all the inputs are taken, the inputs are validated and generation of the names starts.

Step 2: Build a map for the given markove order and gender.

Step 3: In the build map function, fetch the gender names for the respective files. Read the names for the file and append  the order to the names and store it into a list. Loop through every name in the list  and also loop through all the characters in the name to find their keys and following characters. Check existence of the key and store them in a map.

Step 4: Depending on the number of names the user needs, call the generate character function. Build a list that contains every character based on the keys that we generated before. The number of times they appear in the list depends on number of times they appear after key. Based on the list of characters, get a random index to pick the char. Character with high occurrence will be fetched first.

Step 5: As we got the characters, build up a name and display it to the user.