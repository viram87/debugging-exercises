# Python debugging exercises: strings

19 short Python functions, each with exactly one bug. Read what it should do and what happens instead, find the line, and fix it. Easy ones first.

Every exercise links to [BugHunt](https://trybughunt.com/?utm_source=github&utm_medium=exercises-repo), where you can edit the code, run the tests in your browser, get more hints and read the explanation once you have fixed it.

## 1. Shout function returns lowercase text

**Easy**

```python
def shout(text):
    text.upper()
    return text
```

**What it should do:** shout(text) returns the text in capital letters. Example: shout("hello") → "HELLO".

**What happens instead:** shout("hello") returns "hello".

<details><summary>Hint</summary>

upper() runs. Where does its result go?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/e1ffabec-e624-44a9-8803-9e699e8e9ccb?utm_source=github&utm_medium=exercises-repo)

## 2. Word count says 3 for "hello  world"

**Easy**

```python
def count_words(text):
    return len(text.split(" "))
```

**What it should do:** count_words(text) counts the words, however many spaces are between them. Example: count_words("hello  world") → 2.

**What happens instead:** count_words("hello  world") returns 3. There are two spaces between the words.

<details><summary>Hint</summary>

Print "hello  world".split(" "). What is in the list?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/9a7ad3b7-3962-4b27-864b-83d827897b59?utm_source=github&utm_medium=exercises-repo)

## 3. Last letter crashes with IndexError

**Easy**

```python
def last_char(text):
    return text[len(text)]
```

**What it should do:** last_char(text) returns the last character. Example: last_char("hello") → "o".

**What happens instead:** last_char("hello") crashes: IndexError: string index out of range.

<details><summary>Hint</summary>

Write the indexes of "hello" under each letter: h is 0. What is o?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/51876dfd-3e2d-44d8-a574-b8fb9f3ef2b3?utm_source=github&utm_medium=exercises-repo)

## 4. AI Attempt: The palindrome checker

**Easy**

```python
def is_palindrome(word):
    word = word.lower()
    return word == word.reverse()
```

**What it should do:** An AI assistant wrote this to check if a word reads the same backwards, ignoring capitals. Example: is_palindrome("Racecar") → True, is_palindrome("hello") → False.

**What happens instead:** is_palindrome("Racecar") crashes: AttributeError: 'str' object has no attribute 'reverse'.

<details><summary>Hint</summary>

Read the error. Which type does not have reverse()?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/b26764f8-9a2c-4d35-aa4e-b36c27a70cc5?utm_source=github&utm_medium=exercises-repo)

## 5. Capitalizing a name crashes with TypeError

**Easy**

```python
def capitalize_name(name):
    name[0] = name[0].upper()
    return name
```

**What it should do:** capitalize_name(name) makes the first letter a capital and leaves the rest. Example: capitalize_name("asha") → "Asha".

**What happens instead:** capitalize_name("asha") crashes: TypeError: 'str' object does not support item assignment.

<details><summary>Hint</summary>

Reading name[0] works. Which part tries to change the string?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/9c1960e3-7026-45dd-b56f-fe468bd7e80f?utm_source=github&utm_medium=exercises-repo)

## 6. AI Attempt: FizzBuzz never says FizzBuzz

**Easy**

```python
def fizzbuzz(n):
    if n % 3 == 0:
        return "Fizz"
    elif n % 5 == 0:
        return "Buzz"
    elif n % 15 == 0:
        return "FizzBuzz"
    return str(n)
```

**What it should do:** An AI assistant wrote this FizzBuzz. fizzbuzz(n) returns "Fizz" for multiples of 3, "Buzz" for multiples of 5, "FizzBuzz" for multiples of both, and otherwise the number as text. Example: fizzbuzz(15) → "FizzBuzz".

**What happens instead:** fizzbuzz(15) returns "Fizz". 3, 5 and 7 are right.

<details><summary>Hint</summary>

Check fizzbuzz(15) line by line. Which condition is true first?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/9f85d157-a3c8-4c55-9f52-0055692553b3?utm_source=github&utm_medium=exercises-repo)

## 7. Age next year crashes on form input

**Easy**

```python
def age_next_year(age_text):
    return age_text + 1
```

**What it should do:** age_next_year(age_text) gets an age typed into a form, as text, and returns next year's age as a number. Example: age_next_year("20") → 21.

**What happens instead:** age_next_year("20") crashes: TypeError: can only concatenate str (not "int") to str.

<details><summary>Hint</summary>

Look at the quotes around "20". What type is age_text?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/2a049aee-0187-4d46-8bea-f92a2617ebcb?utm_source=github&utm_medium=exercises-repo)

## 8. Vowel counter skips capital letters

**Easy**

```python
def count_vowels(text):
    count = 0
    for ch in text:
        if ch in "aeiou":
            count += 1
    return count
```

**What it should do:** count_vowels(text) counts the vowels, capital or small. Example: count_vowels("Apple") → 2.

**What happens instead:** count_vowels("Apple") returns 1.

<details><summary>Hint</summary>

Which vowel in "Apple" is not counted?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/90badc40-7bae-4a28-a9fa-77254940e205?utm_source=github&utm_medium=exercises-repo)

## 9. Price parser rejects prices with cents

**Easy**

```python
def parse_price(text):
    return int(text)
```

**What it should do:** parse_price(text) turns a typed price into a number. Example: parse_price("3.50") → 3.5, parse_price("12") → 12.

**What happens instead:** parse_price("3.50") crashes: ValueError: invalid literal for int() with base 10: '3.50'.

<details><summary>Hint</summary>

Whole prices work. What does "3.50" have that "12" doesn't?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/4ce83810-31f1-400a-b8b1-6846d5a3b69e?utm_source=github&utm_medium=exercises-repo)

## 10. Letter counter crashes on the first letter

**Easy**

```python
def most_common_letter(word):
    counts = {}
    for ch in word:
        counts[ch] += 1
    return max(counts, key=counts.get)
```

**What it should do:** most_common_letter(word) returns the letter that appears most often. Example: most_common_letter("banana") → "a".

**What happens instead:** most_common_letter("banana") crashes: KeyError: 'b'.

<details><summary>Hint</summary>

counts[ch] += 1 reads the old count first. What is the old count for "b"?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/fcf14de9-3c87-49e9-ba6f-1de42053dc85?utm_source=github&utm_medium=exercises-repo)

## 11. Last 3 letters comes back with 4

**Medium**

```python
def last_n_chars(text, n):
    return text[len(text) - n - 1:]
```

**What it should do:** last_n_chars(text, n) returns the last n characters of text. Example: last_n_chars("debugging", 3) → "ing".

**What happens instead:** last_n_chars("debugging", 3) returns "ging".

<details><summary>Hint</summary>

"debugging" has 9 letters. At which index should the last 3 start?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/846d0088-fce8-4c0f-8189-a7041fd4d846?utm_source=github&utm_medium=exercises-repo)

## 12. Removing double spaces freezes

**Medium**

```python
def squash_spaces(text):
    while "  " in text:
        text.replace("  ", " ")
    return text
```

**What it should do:** squash_spaces(text) turns any run of spaces into one space. Example: squash_spaces("a  b") → "a b".

**What happens instead:** squash_spaces("a  b") never finishes. squash_spaces("a b") works.

<details><summary>Hint</summary>

The loop runs while text has a double space. Does text ever change?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/36d54430-e302-4fe3-a43c-be9c8857b13c?utm_source=github&utm_medium=exercises-repo)

## 13. Comparing form values to a number crashes

**Medium**

```python
def count_above(values, threshold):
    return len([v for v in values if v > threshold])
```

**What it should do:** count_above(values, threshold) counts the values bigger than threshold. The values arrive from a form as text. Example: count_above(["1", "5", "10"], 3) → 2.

**What happens instead:** count_above(["1", "5", "10"], 3) crashes: TypeError: '>' not supported between instances of 'str' and 'int'.

<details><summary>Hint</summary>

Read the error. Which two types can't be compared?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/b434f32c-5501-4de5-9aac-67d28bce3769?utm_source=github&utm_medium=exercises-repo)

## 14. Highest score picks "9" over "10"

**Medium**

```python
def highest(values):
    return max(values)
```

**What it should do:** highest(values) returns the biggest number from a list of numbers written as text. Example: highest(["9", "10", "2"]) → "10".

**What happens instead:** highest(["9", "10", "2"]) returns "9".

<details><summary>Hint</summary>

Is "9" bigger than "10" when they are text?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/1aee76bd-6cf8-4da6-9d0d-a80d17b392de?utm_source=github&utm_medium=exercises-repo)

## 15. Spam filter removes only the first "spam"

**Medium**

```python
def remove_word(words, target):
    if target in words:
        words.remove(target)
    return words
```

**What it should do:** remove_word(words, target) removes every copy of target. Example: remove_word(["spam", "eggs", "spam"], "spam") → ["eggs"].

**What happens instead:** remove_word(["spam", "eggs", "spam"], "spam") returns ["eggs", "spam"].

<details><summary>Hint</summary>

It works when the word appears once. What about twice?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/b81f5d70-05ac-4da5-afd6-bdc62176bdfb?utm_source=github&utm_medium=exercises-repo)

## 16. Adding up "4,5,6" crashes

**Medium**

```python
def csv_total(line):
    values = line.split(",")
    return sum(values)
```

**What it should do:** csv_total(line) adds up numbers separated by commas. Example: csv_total("4,5,6") → 15.

**What happens instead:** csv_total("4,5,6") crashes: TypeError: unsupported operand type(s) for +: 'int' and 'str'.

<details><summary>Hint</summary>

Print values. What type is each item?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/3505b842-5412-49a2-8d97-41090ca63935?utm_source=github&utm_medium=exercises-repo)

## 17. Admin check rejects the admin

**Medium**

```python
def is_admin(role):
    return role.lower() is "admin"
```

**What it should do:** is_admin(role) returns True for "admin" in any mix of capitals. Example: is_admin("Admin") → True, is_admin("user") → False.

**What happens instead:** is_admin("Admin") returns False.

<details><summary>Hint</summary>

The letters match. What does is compare?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/f839a07c-b287-4914-b956-79cdbea453f6?utm_source=github&utm_medium=exercises-repo)

## 18. AI Attempt: The anagram checker

**Medium**

```python
def is_anagram(a, b):
    return set(a) == set(b)
```

**What it should do:** An AI assistant wrote this for a classic interview question. is_anagram(a, b) returns True when both words use the same letters, the same number of times. Example: is_anagram("listen", "silent") → True, is_anagram("aab", "abb") → False.

**What happens instead:** is_anagram("aab", "abb") returns True.

<details><summary>Hint</summary>

What is set("aab")? And set("abb")?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/c0339c6f-5f11-4b3f-a31c-9d34ed6a2e8c?utm_source=github&utm_medium=exercises-repo)

## 19. Lookup says KeyError: 1, but 1 is right there

**Hard**

```python
def total_for_ids(counts, ids):
    return sum(counts[i] for i in ids)
```

**What it should do:** total_for_ids(counts, ids) adds up the counts for the given ids. counts comes from JSON, so its keys are text, like {"1": 10}. The ids are numbers. Example: total_for_ids({"1": 10, "2": 20}, [1, 2]) → 30.

**What happens instead:** total_for_ids({"1": 10, "2": 20}, [1, 2]) crashes: KeyError: 1.

<details><summary>Hint</summary>

Is the key the number 1 or the text "1"?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/76553949-5d34-4e95-9958-e5ebe625a5c3?utm_source=github&utm_medium=exercises-repo)

---

[← All exercises](../README.md)
