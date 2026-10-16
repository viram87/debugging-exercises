# Python debugging exercises: more bugs

15 short Python functions, each with exactly one bug. Read what it should do and what happens instead, find the line, and fix it. Easy ones first.

Every exercise links to [BugHunt](https://trybughunt.com/?utm_source=github&utm_medium=exercises-repo), where you can edit the code, run the tests in your browser, get more hints and read the explanation once you have fixed it.

## 1. Checkout works without a valid payment

**Easy**

```python
def can_checkout(cart_total, has_valid_payment):
    return cart_total > 0 or has_valid_payment
```

**What it should do:** can_checkout(cart_total, has_valid_payment) returns True only when the cart is not empty and the payment is valid. Example: can_checkout(50, True) → True, can_checkout(50, False) → False.

**What happens instead:** can_checkout(50, False) returns True.

<details><summary>Hint</summary>

Should a full cart with no valid payment be allowed?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/2396121a-491e-4a74-93f1-5d0ada68a3cb?utm_source=github&utm_medium=exercises-repo)

## 2. Price label crashes on a number

**Easy**

```python
def format_price(amount):
    return "$" + amount
```

**What it should do:** format_price(amount) returns the amount with a dollar sign. Example: format_price(5) → "$5".

**What happens instead:** format_price(5) crashes: TypeError: can only concatenate str (not "int") to str.

<details><summary>Hint</summary>

What type is "$", and what type is amount?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/19b979ce-f7c8-4ddc-9da6-e59f870567e2?utm_source=github&utm_medium=exercises-repo)

## 3. Settings lookup crashes on a missing key

**Easy**

```python
def get_setting(config, key):
    return config[key]
```

**What it should do:** get_setting(config, key) returns the value for key, or "default" if the key is not there. Example: get_setting({"theme": "dark"}, "font") → "default".

**What happens instead:** get_setting({"theme": "dark"}, "font") crashes: KeyError: 'font'.

<details><summary>Hint</summary>

What happens when you use config[key] and the key is not in the dictionary?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/be5cd073-d8d1-425c-a7a2-5cc500aceb7d?utm_source=github&utm_medium=exercises-repo)

## 4. Average of 1 and 2 comes out as 1

**Easy**

```python
def average(nums):
    return sum(nums) // len(nums)
```

**What it should do:** average(nums) returns the average of the numbers, including any decimal part. Example: average([1, 2]) → 1.5.

**What happens instead:** average([1, 2]) returns 1.

<details><summary>Hint</summary>

Python has two ways to divide: / and //. Which one is used?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/1a4c9f2b-9305-419a-9361-3ecdbc7bae86?utm_source=github&utm_medium=exercises-repo)

## 5. Factorial crashes with RecursionError

**Medium**

```python
def factorial(n):
    return n * factorial(n - 1)
```

**What it should do:** factorial(n) returns n × (n - 1) × … × 1. Example: factorial(5) → 120. factorial(0) and factorial(1) are both 1.

**What happens instead:** factorial(5) crashes: RecursionError: maximum recursion depth exceeded.

<details><summary>Hint</summary>

When does this function stop calling itself?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/d21dc405-6007-4bae-a985-c51f4cab9230?utm_source=github&utm_medium=exercises-repo)

## 6. Leap year check says 2000 was not a leap year

**Medium**

```python
def is_leap_year(year):
    return year % 4 == 0 and year % 100 != 0
```

**What it should do:** is_leap_year(year) returns True for leap years. The rule: divisible by 4, but not by 100, unless also divisible by 400. Example: 2024 → True, 1900 → False, 2000 → True.

**What happens instead:** is_leap_year(2000) returns False.

<details><summary>Hint</summary>

The rule has three parts. How many does the code check?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/957b0da0-b9db-467a-a3bf-209e0cbee822?utm_source=github&utm_medium=exercises-repo)

## 7. A score of 95 gets a D

**Medium**

```python
def grade(score):
    if score >= 60:
        return "D"
    elif score >= 70:
        return "C"
    elif score >= 80:
        return "B"
    elif score >= 90:
        return "A"
    return "F"
```

**What it should do:** grade(score) returns "A" for 90 and above, "B" for 80–89, "C" for 70–79, "D" for 60–69 and "F" below 60. Example: grade(95) → "A".

**What happens instead:** grade(95) returns "D".

<details><summary>Hint</summary>

Check the conditions in order for 95. Which one is true first?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/78d6989c-8d56-429d-ae68-e176e6775039?utm_source=github&utm_medium=exercises-repo)

## 8. Range count skips the lowest value

**Medium**

```python
def count_in_range(nums, low, high):
    return len([n for n in nums if low < n <= high])
```

**What it should do:** count_in_range(nums, low, high) counts the values from low to high, including both ends. Example: count_in_range([1, 2, 3], 1, 3) → 3.

**What happens instead:** count_in_range([1, 2, 3], 1, 3) returns 2.

<details><summary>Hint</summary>

Which end is counted, low or high?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/b4d8b9bf-5f2d-4a99-93a3-5ecee1384c5b?utm_source=github&utm_medium=exercises-repo)

## 9. "All positive" check accepts a negative number

**Medium**

```python
def all_positive(nums):
    return any(n > 0 for n in nums)
```

**What it should do:** all_positive(nums) returns True only when every number is above zero. Example: all_positive([1, -2]) → False.

**What happens instead:** all_positive([1, -2]) returns True.

<details><summary>Hint</summary>

Does the code need every number to pass, or just one?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/515e0069-89fe-470b-9c3c-fcde09785aba?utm_source=github&utm_medium=exercises-repo)

## 10. Login says a registered user doesn't exist

**Medium**

```python
def is_registered(users, name):
    return name in users
```

**What it should do:** is_registered(users, name) checks if a username exists. users maps IDs to names, like {"u1": "asha", "u2": "ravi"}. Example: is_registered(users, "asha") → True.

**What happens instead:** is_registered({"u1": "asha", "u2": "ravi"}, "asha") returns False.

<details><summary>Hint</summary>

Try is_registered(users, "u1"). Why would that be True?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/6145d390-95f3-4ae3-ada2-7192bcac9dcd?utm_source=github&utm_medium=exercises-repo)

## 11. 2.5 rounds down to 2 instead of up to 3

**Medium**

```python
def round_mark(mark):
    return round(mark)
```

**What it should do:** round_mark(mark) rounds an exam mark the school way: .5 always goes up. Example: round_mark(2.5) → 3, round_mark(2.4) → 2.

**What happens instead:** round_mark(2.5) returns 2. round_mark(3.5) correctly returns 4.

<details><summary>Hint</summary>

2.5 goes down but 3.5 goes up. What do 2 and 4 have in common?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/f3bca78e-e9b8-4e28-9d71-4a354d325795?utm_source=github&utm_medium=exercises-repo)

## 12. All multipliers use the last number

**Hard**

```python
def make_multipliers(factors):
    return [lambda x: x * f for f in factors]

def apply_first(factors, value):
    return make_multipliers(factors)[0](value)
```

**What it should do:** make_multipliers(factors) makes one multiplier function per factor. apply_first uses the first one. Example: apply_first([2, 3, 4], 10) → 20.

**What happens instead:** apply_first([2, 3, 4], 10) returns 40.

<details><summary>Hint</summary>

40 is 10 × 4. Which factor does every lambda use?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/3078b247-6104-485b-b54b-19b9119317cb?utm_source=github&utm_medium=exercises-repo)

## 13. First match crashes with StopIteration

**Hard**

```python
def first_match(items, target):
    return next(i for i in items if i == target)
```

**What it should do:** first_match(items, target) returns the first item equal to target, or -1 if there is none. Example: first_match([1, 2, 3], 5) → -1.

**What happens instead:** first_match([1, 2, 3], 5) crashes with StopIteration.

<details><summary>Hint</summary>

What does next() do when there is nothing to give back?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/5d2011af-f10a-4386-afb0-2c9a8fffc608?utm_source=github&utm_medium=exercises-repo)

## 14. Divide-by-zero check comes too late

**Hard**

```python
def safe_ratio(a, b):
    if a / b > 1 and b != 0:
        return True
    return False
```

**What it should do:** safe_ratio(a, b) returns True when a / b is more than 1. If b is 0 it returns False instead of crashing. Example: safe_ratio(4, 2) → True, safe_ratio(1, 0) → False.

**What happens instead:** safe_ratio(1, 0) crashes: ZeroDivisionError: division by zero.

<details><summary>Hint</summary>

The code does check b != 0. Has that check run when the crash happens?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/8efd3755-772d-46cf-bc46-609f5744957e?utm_source=github&utm_medium=exercises-repo)

## 15. Three multipliers all multiply by 2

**Hard**

```python
def make_multipliers():
    return [lambda x: i * x for i in range(3)]

def test_multipliers():
    return [f(10) for f in make_multipliers()]
```

**What it should do:** make_multipliers() returns 3 functions that multiply by 0, 1 and 2. test_multipliers() calls each with 10. Example: test_multipliers() → [0, 10, 20].

**What happens instead:** test_multipliers() returns [20, 20, 20].

<details><summary>Hint</summary>

When does each lambda look up i: when it is made, or when it is called?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/439e59a2-e5c8-4ded-ab77-9f9a093caa0e?utm_source=github&utm_medium=exercises-repo)

---

[← All exercises](../README.md)
