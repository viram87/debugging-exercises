# Python debugging exercises: lists

16 short Python functions, each with exactly one bug. Read what it should do and what happens instead, find the line, and fix it. Easy ones first.

Every exercise links to [BugHunt](https://trybughunt.com/?utm_source=github&utm_medium=exercises-repo), where you can edit the code, run the tests in your browser, get more hints and read the explanation once you have fixed it.

## 1. Middle item lookup crashes with TypeError

**Easy**

```python
def middle_item(items):
    return items[len(items) // 2]
```

**What it should do:** middle_item(items) returns the item in the middle of the list. Example: middle_item([1, 2, 3]) → 2.

**What happens instead:** middle_item([1, 2, 3]) crashes: TypeError: list indices must be integers or slices, not float.

<details><summary>Hint</summary>

The error mentions float. What is len(items) / 2?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/d51f210a-95e0-4bba-bbb1-96c2db6fe938?utm_source=github&utm_medium=exercises-repo)

## 2. Sorted name list comes back as None

**Easy**

```python
def sorted_names(names):
    names.sort()
    return names
```

**What it should do:** sorted_names(names) returns the names in A to Z order. Example: sorted_names(["b", "a"]) → ["a", "b"].

**What happens instead:** sorted_names(["b", "a"]) returns None.

<details><summary>Hint</summary>

What does names.sort() return?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/c41fdb98-1b65-4096-b660-754261c40778?utm_source=github&utm_medium=exercises-repo)

## 3. Adding a tag makes the whole list disappear

**Easy**

```python
def add_tag(tags, new_tag):
    tags.append(new_tag)
    return tags
```

**What it should do:** add_tag(tags, new_tag) adds a tag to the list and returns the list. Example: add_tag(["python"], "debugging") → ["python", "debugging"].

**What happens instead:** add_tag(["python"], "debugging") returns None.

<details><summary>Hint</summary>

What does tags.append(new_tag) return?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/791eac62-4ab4-4e5e-8807-f98eb95729a0?utm_source=github&utm_medium=exercises-repo)

## 4. Countdown never reaches zero

**Easy**

```python
def countdown(n):
    numbers = []
    for i in range(n, -1, -1):
        numbers.append(i)
    return numbers
```

**What it should do:** countdown(n) returns the numbers from n down to 0. Example: countdown(3) → [3, 2, 1, 0].

**What happens instead:** countdown(3) returns [3, 2, 1].

<details><summary>Hint</summary>

Which number is missing, the first or the last?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/b579f8f5-8889-4cd9-83ef-f4d7d8b559ec?utm_source=github&utm_medium=exercises-repo)

## 5. Countdown never stops

**Medium**

```python
def countdown(n):
    result = []
    while n > 0:
        result.append(n)
        n -=1
    return result
```

**What it should do:** countdown(n) returns a list counting down from n to 1. Example: countdown(3) → [3, 2, 1].

**What happens instead:** countdown(3) never finishes. The test times out.

<details><summary>Hint</summary>

The loop runs while n > 0. Does n ever change inside the loop?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/160a068e-47e7-43a5-ae8e-d257fbcedd24?utm_source=github&utm_medium=exercises-repo)

## 6. Biggest gap between numbers comes out as -1

**Medium**

```python
def largest_gap(nums):
    gaps = []
    for i in range(len(nums) - 1):
        gaps.append(nums[i] - nums[i + 1])
    return max(gaps)
```

**What it should do:** largest_gap(nums) returns the biggest jump between neighbouring numbers in a list that goes up. Example: largest_gap([1, 5, 6]) → 4.

**What happens instead:** largest_gap([1, 5, 6]) returns -1.

<details><summary>Hint</summary>

Work out the first gap by hand: 1 to 5. What does the code calculate?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/769847cb-1e5e-4dc0-8ea1-a62e42f3a2de?utm_source=github&utm_medium=exercises-repo)

## 7. Second list still has the first call's item

**Medium**

```python
def append_to_list(val, lst=[]):
    lst.append(val)
    return lst

def test_append():
    return [append_to_list(1), append_to_list(2)]
```

**What it should do:** append_to_list(val) puts val in a new list when no list is given. test_append() calls it with 1, then with 2. Example: test_append() → [[1], [2]].

**What happens instead:** test_append() returns [[1, 2], [1, 2]].

<details><summary>Hint</summary>

Call it twice in your head. Is lst a new list each time?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/f6ec48a0-daf5-48e0-a157-318c4c43dec0?utm_source=github&utm_medium=exercises-repo)

## 8. AI Attempt: The Two Sum Trap

**Medium**

```python
def has_pair_sum(numbers, target):
    for num in numbers:
        if (target - num) in numbers:
            return True
    return False
```

**What it should do:** An AI assistant wrote this for a classic interview question. has_pair_sum(numbers, target) returns True if two different numbers in the list add up to target. Example: has_pair_sum([1, 2, 3], 5) → True, has_pair_sum([5], 10) → False.

**What happens instead:** has_pair_sum([5], 10) returns True, but there is only one 5.

<details><summary>Hint</summary>

Follow the code for numbers = [5] and target = 10.

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/e75be033-5fd3-45d1-b16e-a90abe840176?utm_source=github&utm_medium=exercises-repo)

## 9. AI Attempt: The runner-up finder

**Medium**

```python
def second_highest(scores):
    ordered = sorted(scores)
    return ordered[-2]
```

**What it should do:** An AI assistant wrote this to find the second-best score in a quiz. second_highest(scores) returns the second-highest different score. Example: second_highest([70, 90, 80]) → 80, second_highest([90, 90, 80]) → 80.

**What happens instead:** second_highest([90, 90, 80]) returns 90.

<details><summary>Hint</summary>

It works when all scores are different. Try a tie for first place.

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/e12dc04c-afdc-46d0-8832-cc5caff354da?utm_source=github&utm_medium=exercises-repo)

## 10. Binary search can't find the last item

**Hard**

```python
def binary_search(nums, target):
    low = 0
    high = len(nums) - 1
    while low < high:
        mid = (low + high) // 2
        if nums[mid] == target:
            return mid
        if nums[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1
```

**What it should do:** binary_search(nums, target) returns the index of target in a sorted list, or -1 if it is not there. Example: binary_search([1, 3, 5, 7, 9], 9) → 4.

**What happens instead:** binary_search([1, 3, 5, 7, 9], 9) returns -1, but 9 is in the list.

<details><summary>Hint</summary>

Follow low and high by hand for target 9. What are they when the loop stops?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/5e9cf736-38bf-4812-a45f-0b9a8e6acf31?utm_source=github&utm_medium=exercises-repo)

## 11. Two shoppers end up with the same basket

**Hard**

```python
def add_item(item, basket=[]):
    basket.append(item)
    return basket

def make_baskets(first, second):
    return [add_item(first), add_item(second)]
```

**What it should do:** make_baskets(first, second) puts each item in its own new basket. Example: make_baskets("apple", "bread") → [["apple"], ["bread"]].

**What happens instead:** make_baskets("apple", "bread") returns [["apple", "bread"], ["apple", "bread"]].

<details><summary>Hint</summary>

Both baskets hold both items. Are they really two different lists?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/f79feba2-db86-4edb-8c64-648ba2a2a3fc?utm_source=github&utm_medium=exercises-repo)

## 12. Removing even numbers leaves one behind

**Hard**

```python
def remove_evens(nums):
    for n in nums:
        if n % 2 == 0:
            nums.remove(n)
    return nums
```

**What it should do:** remove_evens(nums) returns the list without even numbers. Example: remove_evens([2, 4, 6, 1]) → [1].

**What happens instead:** remove_evens([2, 4, 6, 1]) returns [4, 1].

<details><summary>Hint</summary>

4 survived. Where was it right after 2 was removed?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/b309ba54-522d-4670-aa53-4891f1a842a6?utm_source=github&utm_medium=exercises-repo)

## 13. New basket already has the first basket's item

**Hard**

```python
class Basket:
    items = []

    def add(self, item):
        self.items.append(item)


def two_baskets(first, second):
    a = Basket()
    a.add(first)
    b = Basket()
    b.add(second)
    return len(b.items)
```

**What it should do:** Each Basket should have its own list of items. two_baskets(first, second) adds one item to each of two baskets and returns how many items the second has. Example: two_baskets("x", "y") → 1.

**What happens instead:** two_baskets("x", "y") returns 2.

<details><summary>Hint</summary>

Print b.items. Where did the extra item come from?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/f2e9bb9b-9f1b-4314-a5ab-2aab32c2a862?utm_source=github&utm_medium=exercises-repo)

## 14. Best window of 2 misses the last pair

**Hard**

```python
def max_window_sum(nums, k):
    best = 0
    for i in range(len(nums) - k):
        best = max(best, sum(nums[i:i + k]))
    return best
```

**What it should do:** max_window_sum(nums, k) returns the biggest sum of k numbers in a row. Example: max_window_sum([1, 2, 3, 10], 2) → 13 (3 + 10).

**What happens instead:** max_window_sum([1, 2, 3, 10], 2) returns 5.

<details><summary>Hint</summary>

How many pairs in a row are in a list of 4 numbers? How many does the loop check?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/b970f37e-1a93-4e23-9255-89a172e8a520?utm_source=github&utm_medium=exercises-repo)

## 15. Splitting into groups loses the last group

**Hard**

```python
def chunk(items, size):
    out = []
    for i in range(0, len(items) - size, size):
        out.append(items[i:i + size])
    return out
```

**What it should do:** chunk(items, size) splits a list into groups of size, and keeps a shorter last group. Example: chunk([1, 2, 3, 4, 5], 2) → [[1, 2], [3, 4], [5]].

**What happens instead:** chunk([1, 2, 3, 4, 5], 2) returns [[1, 2], [3, 4]].

<details><summary>Hint</summary>

Which values of i does range(0, len(items) - size, size) give for this list?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/535ebf8a-52bb-411a-8d27-4bd08725b59d?utm_source=github&utm_medium=exercises-repo)

## 16. Editing a copied grid changes the original

**Hard**

```python
def original_after_edit(grid):
    copy = grid[:]
    copy[0][0] = 99
    return grid[0][0]
```

**What it should do:** original_after_edit(grid) copies a grid, changes the copy, and returns the original's first cell, which should not change. Example: original_after_edit([[1, 2], [3, 4]]) → 1.

**What happens instead:** original_after_edit([[1, 2], [3, 4]]) returns 99.

<details><summary>Hint</summary>

Only the copy was changed. Why did the original change too?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/b05f8775-6c90-421e-88ac-eed1f353da9f?utm_source=github&utm_medium=exercises-repo)

---

[← All exercises](../README.md)
