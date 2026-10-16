# Python debugging exercises: loops

9 short Python functions, each with exactly one bug. Read what it should do and what happens instead, find the line, and fix it. Easy ones first.

Every exercise links to [BugHunt](https://trybughunt.com/?utm_source=github&utm_medium=exercises-repo), where you can edit the code, run the tests in your browser, get more hints and read the explanation once you have fixed it.

## 1. Sum from 1 to n leaves out n

**Easy**

```python
def sum_range(n):
    total = 0
    for i in range(1, n):
        total += i
    return total
```

**What it should do:** sum_range(n) adds up every whole number from 1 to n. Example: sum_range(5) → 15 (1 + 2 + 3 + 4 + 5).

**What happens instead:** sum_range(5) returns 10.

<details><summary>Hint</summary>

Write down the numbers the loop adds when n is 5.

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/0f6dd197-9089-4623-996a-a8ffa986f9ff?utm_source=github&utm_medium=exercises-repo)

## 2. Last even number crashes when there is none

**Easy**

```python
def last_even(nums):
    for n in nums:
        if n % 2 == 0:
            found = n
    return found
```

**What it should do:** last_even(nums) returns the last even number, or -1 if there are none. Example: last_even([1, 2, 3, 4]) → 4, last_even([1, 3]) → -1.

**What happens instead:** last_even([1, 3]) crashes: UnboundLocalError: cannot access local variable 'found' where it is not associated with a value.

<details><summary>Hint</summary>

It only breaks when there is no even number. Which lines run then?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/26b4e91c-59c2-4a08-bacd-0bfe6441c13f?utm_source=github&utm_medium=exercises-repo)

## 3. Retry loop never stops on success

**Easy**

```python
def attempts_until_success(succeed_on):
    tries = 0
    done = False
    while not done:
        tries += 1
        if tries == succeed_on:
            done == True
    return tries
```

**What it should do:** attempts_until_success(n) keeps trying until try number n succeeds, and returns how many tries it took. Example: attempts_until_success(3) → 3.

**What happens instead:** attempts_until_success(3) never finishes. The test times out.

<details><summary>Hint</summary>

The loop stops when done is True. Does done ever become True?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/173b9f23-330f-4a7c-a231-e8660112ccde?utm_source=github&utm_medium=exercises-repo)

## 4. Shopping total crashes at the end of the list

**Easy**

```python
def cart_total(prices):
    total = 0
    i = 0
    while i <= len(prices):
        total += prices[i]
        i += 1
    return total
```

**What it should do:** cart_total(prices) adds up every price. Example: cart_total([10, 20, 30]) → 60.

**What happens instead:** cart_total([10, 20, 30]) crashes: IndexError: list index out of range.

<details><summary>Hint</summary>

What is the last value of i before the loop stops?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/d881cbb1-ce2f-4739-97dd-9cee9ecff420?utm_source=github&utm_medium=exercises-repo)

## 5. Adding up digits never finishes

**Medium**

```python
def sum_digits(n):
    total = 0
    while n > 0:
        total += n % 10
    return total
```

**What it should do:** sum_digits(n) adds up the digits of a number. Example: sum_digits(123) → 6 (1 + 2 + 3).

**What happens instead:** sum_digits(123) never finishes. The test times out.

<details><summary>Hint</summary>

The loop runs while n > 0. Does n ever get smaller?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/91ccc9a1-d5a1-42f7-b8d8-bff1adf9040d?utm_source=github&utm_medium=exercises-repo)

## 6. Adding to total crashes with UnboundLocalError

**Medium**

```python
total = 0

def add_all(nums):
    for n in nums:
        total += n
    return total
```

**What it should do:** add_all(nums) returns the sum of the numbers. Example: add_all([1, 2, 3]) → 6.

**What happens instead:** add_all([1, 2, 3]) crashes: UnboundLocalError: cannot access local variable 'total' where it is not associated with a value.

<details><summary>Hint</summary>

total exists at the top of the file. Why does Python call it local?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/56392f9b-183f-42b3-9af3-339973d277ea?utm_source=github&utm_medium=exercises-repo)

## 7. Collatz steps freeze on odd numbers

**Medium**

```python
def shrink_to_one(n):
    steps = 0
    while n != 1:
        if n % 2 == 0:
            n = n // 2
        steps += 1
    return steps
```

**What it should do:** shrink_to_one(n) counts the steps to reach 1. Each step: halve n if it is even, or make it 3n + 1 if it is odd. Example: shrink_to_one(6) → 8.

**What happens instead:** shrink_to_one(6) never finishes. shrink_to_one(8) correctly returns 3.

<details><summary>Hint</summary>

8 works and 6 does not. What happens when n becomes odd?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/80a1a25d-c14b-4225-aeeb-e48dfd079c02?utm_source=github&utm_medium=exercises-repo)

## 8. Highest temperature reads 0 on a cold day

**Medium**

```python
def highest_temp(readings):
    highest = 0
    for t in readings:
        if t > highest:
            highest = t
    return highest
```

**What it should do:** highest_temp(readings) returns the highest temperature of the day. Example: highest_temp([12, 18, 15]) → 18, highest_temp([-5, -2, -9]) → -2.

**What happens instead:** highest_temp([-5, -2, -9]) returns 0.

<details><summary>Hint</summary>

Warm days work. What happens when every reading is below 0?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/fc7d3d08-a7e7-4e99-a168-45683079b894?utm_source=github&utm_medium=exercises-repo)

## 9. Counting pairs freezes when a pass finds none

**Hard**

```python
def count_pairs(nums, target):
    count = 0
    i = 0
    while i < len(nums):
        j = i + 1
        while j < len(nums):
            if nums[i] + nums[j] == target:
                count += 1
                i += 1
            j += 1
    return count
```

**What it should do:** count_pairs(nums, target) counts the pairs of numbers that add up to target. Example: count_pairs([1, 2, 3], 5) → 1 (2 + 3).

**What happens instead:** count_pairs([1, 2, 3], 5) never finishes.

<details><summary>Hint</summary>

Print i at the start of the outer loop. Does it always go up?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/2339cbce-30d9-484f-8fcb-e27eedb2f908?utm_source=github&utm_medium=exercises-repo)

---

[← All exercises](../README.md)
