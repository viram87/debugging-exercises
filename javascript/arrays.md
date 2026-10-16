# JavaScript debugging exercises: arrays

26 short JavaScript functions, each with exactly one bug. Read what it should do and what happens instead, find the line, and fix it. Easy ones first.

Every exercise links to [BugHunt](https://trybughunt.com/?utm_source=github&utm_medium=exercises-repo), where you can edit the code, run the tests in your browser, get more hints and read the explanation once you have fixed it.

## 1. First 3 items comes back with only 2

**Easy**

```js
function firstChunk(arr, size) {
    return arr.slice(0, size - 1);
}
```

**What it should do:** firstChunk(arr, size) returns the first size items of the array. Example: firstChunk([1, 2, 3, 4, 5], 3) → [1, 2, 3].

**What happens instead:** firstChunk([1, 2, 3, 4, 5], 3) returns [1, 2].

<details><summary>Hint</summary>

How many items does slice(0, 2) return?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/373006f4-1691-4550-9f77-d15bcbf8cb90?utm_source=github&utm_medium=exercises-repo)

## 2. First item name crashes on an empty list

**Easy**

```js
function firstItemName(items) {
    return items[0].name;
}
```

**What it should do:** firstItemName(items) returns the name of the first item, or "None" when the list is empty. Example: firstItemName([]) → "None".

**What happens instead:** firstItemName([]) throws TypeError: Cannot read properties of undefined (reading 'name').

<details><summary>Hint</summary>

What is items[0] when the array is empty?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/b0d2d393-6527-420e-9d3f-e134525873e8?utm_source=github&utm_medium=exercises-repo)

## 3. Adding up [1, 2, 3] gives NaN

**Easy**

```js
function sumAll(nums) {
    let total = 0;
    for (let i = 0; i <= nums.length; i++) {
        total = total + nums[i];
    }
    return total;
}
```

**What it should do:** sumAll(nums) adds up every number in the array. Example: sumAll([1, 2, 3]) → 6.

**What happens instead:** sumAll([1, 2, 3]) returns NaN.

<details><summary>Hint</summary>

A 3-item array has indexes 0, 1 and 2. What is the last i the loop uses?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/0b445906-b97f-4997-9506-6443245dde23?utm_source=github&utm_medium=exercises-repo)

## 4. Number sort puts 10 before 2

**Easy**

```js
function sortNumbers(arr) {
    return arr.sort();
}
```

**What it should do:** sortNumbers(arr) sorts numbers from smallest to largest. Example: sortNumbers([10, 2, 30]) → [2, 10, 30].

**What happens instead:** sortNumbers([10, 2, 30]) returns [10, 2, 30].

<details><summary>Hint</summary>

10 before 2 looks like dictionary order. What is sort() comparing?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/2e920ac1-8b6e-4fd0-9311-b700408c6a86?utm_source=github&utm_medium=exercises-repo)

## 5. Adding shipping gives a list of undefined

**Easy**

```js
function withShipping(prices) {
  return prices.map((price) => {
    price + 5;
  });
}
```

**What it should do:** withShipping(prices) adds 5 for shipping to every price. Example: withShipping([10, 20]) → [15, 25].

**What happens instead:** withShipping([10, 20]) returns [undefined, undefined].

<details><summary>Hint</summary>

The list has the right length. What does the callback give back?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/53eedadc-6f92-459c-8d13-5c1ae37d3980?utm_source=github&utm_medium=exercises-repo)

## 6. Validator never finds the negative number

**Easy**

```js
function hasNegative(nums) {
  nums.forEach((n) => {
    if (n < 0) {
      return true;
    }
  });
  return false;
}
```

**What it should do:** hasNegative(nums) returns true if any number is negative. Example: hasNegative([5, -3, 8]) → true.

**What happens instead:** hasNegative([5, -3, 8]) returns false.

<details><summary>Hint</summary>

return true does run. Which function does it return from?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/38938071-d5a3-4e98-a5ff-66ee58bb332f?utm_source=github&utm_medium=exercises-repo)

## 7. Finding the first negative number crashes

**Medium**

```js
function findFirstNegative(nums) {
    for (let i = 0; i < nums.length; i++) {
        if (nums[i] < 0) {
            let result = nums[i];
        }
    }
    return result;
}
```

**What it should do:** findFirstNegative(nums) returns the first negative number in the array, or null if there is none. Example: findFirstNegative([3, -2, 5]) → -2.

**What happens instead:** findFirstNegative([3, -2, 5]) throws ReferenceError: result is not defined.

<details><summary>Hint</summary>

Where is result created, and where is it used?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/1d787e55-2262-40ad-9f18-a161a3dacfaf?utm_source=github&utm_medium=exercises-repo)

## 8. Last 2 items comes back with 3

**Medium**

```js
function getLastNItems(arr, n) {
    return arr.slice(arr.length - n - 1);
}
```

**What it should do:** getLastNItems(arr, n) returns the last n items of the array. Example: getLastNItems([1, 2, 3, 4, 5], 2) → [4, 5].

**What happens instead:** getLastNItems([1, 2, 3, 4, 5], 2) returns [3, 4, 5].

<details><summary>Hint</summary>

Work out arr.length - n - 1 for this example. Which index does the slice start at?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/5c1879cc-a725-4f82-8f7f-083b406a3a26?utm_source=github&utm_medium=exercises-repo)

## 9. Sorting puts 9 after 100

**Medium**

```js
function sortNumbers(nums) {
    return nums.sort();
}
```

**What it should do:** sortNumbers(nums) returns the numbers from smallest to largest. Example: sortNumbers([10, 9, 100, 1]) → [1, 9, 10, 100].

**What happens instead:** sortNumbers([10, 9, 100, 1]) returns [1, 10, 100, 9].

<details><summary>Hint</summary>

The order looks like a dictionary order. What is sort() comparing?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/607e38c2-34a7-40fd-9b88-18a34460e75f?utm_source=github&utm_medium=exercises-repo)

## 10. Flattening stops after one level

**Medium**

```js
function flattenDeep(arr) {
    return arr.flat();
}
```

**What it should do:** flattenDeep(arr) removes all nesting, however deep. Example: flattenDeep([1, [2, [3, [4]]]]) → [1, 2, 3, 4].

**What happens instead:** flattenDeep([1, [2, [3, [4]]]]) returns [1, 2, [3, [4]]].

<details><summary>Hint</summary>

How many levels of nesting did flat() remove?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/71dfcd6c-94ee-4890-b3a1-5a56a682559e?utm_source=github&utm_medium=exercises-repo)

## 11. Loading 3 items returns only one

**Medium**

```js
const load = (id) =>
    new Promise((r) => setTimeout(() => r(id * 10), id));

async function loadAll(ids) {
    return await Promise.race(ids.map(load));
}
```

**What it should do:** loadAll(ids) loads every id and returns all the results in order. Example: await loadAll([1, 2, 3]) → [10, 20, 30].

**What happens instead:** await loadAll([1, 2, 3]) gives 10, a single number.

<details><summary>Hint</summary>

You get one result, not a list. Which Promise method returns just one?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/de69ab4a-f2f9-412b-8798-cc370790a595?utm_source=github&utm_medium=exercises-repo)

## 12. Zero counter also counts "" and false

**Medium**

```js
function countZeros(values) {
    return values.filter((v) => v == 0).length;
}
```

**What it should do:** countZeros(values) counts the entries that are the number 0. Example: countZeros([0, "", false, 0]) → 2.

**What happens instead:** countZeros([0, "", false, 0]) returns 4.

<details><summary>Hint</summary>

Which of "" and false does the filter accept?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/00e31749-d3a6-426e-86c9-c11cfa9dd56f?utm_source=github&utm_medium=exercises-repo)

## 13. Price lookup crashes for an unknown item

**Medium**

```js
function priceOf(items, name) {
    return items.find((item) => item.name === name).price;
}
```

**What it should do:** priceOf(items, name) returns the price of the item with that name, or 0 if there is none. Example: priceOf([{ name: "a", price: 5 }], "b") → 0.

**What happens instead:** priceOf([{ name: "a", price: 5 }], "b") throws TypeError: Cannot read properties of undefined (reading 'price').

<details><summary>Hint</summary>

What does find() return when nothing matches?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/a3275058-5b16-4fc9-ab8c-d3f794ac4945?utm_source=github&utm_medium=exercises-repo)

## 14. AI Attempt: Remove all occurrences

**Medium**

```js
function removeAll(arr, item) {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === item) {
            arr.splice(i, 1);
        }
    }
    return arr;
}
```

**What it should do:** An AI assistant wrote this for a classic interview question. removeAll(arr, item) removes every copy of item from the array. Example: removeAll([1, 2, 2, 3], 2) → [1, 3].

**What happens instead:** removeAll([1, 2, 2, 3], 2) returns [1, 2, 3]. One 2 is still there.

<details><summary>Hint</summary>

After splice removes index 1, which item moves into index 1?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/e7ab60fa-0fc9-4d9f-8123-367564b5a496?utm_source=github&utm_medium=exercises-repo)

## 15. Removing duplicates never finishes

**Hard**

```js
function dedupe(arr) {
    const out = [];
    let i = 0;
    while (i < arr.length) {
        if (!out.includes(arr[i])) {
            out.push(arr[i]);
        }
    }
    return out;
}
```

**What it should do:** dedupe(arr) returns the array without duplicates, keeping the first copy of each value. Example: dedupe([1, 2, 2, 3]) → [1, 2, 3].

**What happens instead:** dedupe([1, 2, 2, 3]) never finishes. The test times out.

<details><summary>Hint</summary>

Follow i through the first two passes of the loop.

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/fc574e9f-cdc6-475c-9198-62cc9a676e90?utm_source=github&utm_medium=exercises-repo)

## 16. Every callback reports index 3

**Hard**

```js
function collectIndexes(n) {
    const out = [];
    const pending = [];
    for (var i = 0; i < n; i++) {
        pending.push(new Promise((resolve) => {
            setTimeout(() => { out.push(i); resolve(); }, 1);
        }));
    }
    return Promise.all(pending).then(() => out);
}
```

**What it should do:** collectIndexes(n) starts one delayed callback for each index and returns the indexes they report. Example: collectIndexes(3) → [0, 1, 2].

**What happens instead:** collectIndexes(3) gives [3, 3, 3].

<details><summary>Hint</summary>

The callbacks run after the loop has finished. What is i at that moment?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/cacd9a60-aefb-45dc-acd0-26d5d477557e?utm_source=github&utm_medium=exercises-repo)

## 17. Doubling with forEach returns an empty list

**Hard**

```js
function fetchDouble(n) {
    return new Promise((resolve) => setTimeout(() => resolve(n * 2), 5));
}

async function doubleAll(nums) {
    const results = [];
    nums.forEach(async (n) => {
        results.push(await fetchDouble(n));
    });
    return results;
}
```

**What it should do:** doubleAll(nums) doubles every number with fetchDouble, which takes a moment, and returns the results. Example: await doubleAll([1, 2, 3]) → [2, 4, 6].

**What happens instead:** await doubleAll([1, 2, 3]) gives [].

<details><summary>Hint</summary>

The list is empty, not wrong. Had anything been pushed when it was returned?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/4d804a81-0561-4249-b0fb-94a48bf69c4a?utm_source=github&utm_medium=exercises-repo)

## 18. Adding 4 votes at once keeps only the last

**Hard**

```js
const tick = () => new Promise((r) => setTimeout(r, 5));

async function tallyVotes(votes) {
    let total = 0;
    await Promise.all(
        votes.map(async (v) => {
            const current = total;
            await tick();
            total = current + v;
        })
    );
    return total;
}
```

**What it should do:** tallyVotes(votes) adds up every vote. The votes are counted at the same time with Promise.all. Example: await tallyVotes([1, 2, 3, 4]) → 10.

**What happens instead:** await tallyVotes([1, 2, 3, 4]) gives 4.

<details><summary>Hint</summary>

Log current inside the callback. What value does every callback see?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/9fa03583-e3e8-4eae-b261-abc1808ca800?utm_source=github&utm_medium=exercises-repo)

## 19. Async sum gives "[object Promise]3"

**Hard**

```js
const fetchValue = async (n) => n;

async function sumAsync(nums) {
    return nums.reduce(async (acc, n) => acc + (await fetchValue(n)), 0);
}
```

**What it should do:** sumAsync(nums) adds up values that are fetched with an async function. Example: await sumAsync([1, 2, 3]) → 6.

**What happens instead:** await sumAsync([1, 2, 3]) gives "[object Promise]3".

<details><summary>Hint</summary>

The result is text. What is acc on the second pass of reduce?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/6649f74c-968d-4e8c-9dfe-ccb8c86e2c6a?utm_source=github&utm_medium=exercises-repo)

## 20. Names come back in finishing order, not input order

**Hard**

```js
const delay = (ms) => new Promise((r) => setTimeout(r, ms));

async function labelAll(items) {
    const out = [];
    await Promise.all(
        items.map(async (item) => {
            await delay(item.ms);
            out.push(item.name);
        })
    );
    return out;
}
```

**What it should do:** labelAll(items) returns the names in the same order as the input, however long each one takes. Example: await labelAll([{ name: "a", ms: 20 }, { name: "b", ms: 1 }]) → ["a", "b"].

**What happens instead:** await labelAll([{ name: "a", ms: 20 }, { name: "b", ms: 1 }]) gives ["b", "a"].

<details><summary>Hint</summary>

Which item finishes first? Where does it end up?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/5222eae6-b9f8-4966-bd1d-d819a429a72a?utm_source=github&utm_medium=exercises-repo)

## 21. Cached loader runs 3 times instead of once

**Hard**

```js
async function countLoads(callCount) {
    let loads = 0;
    let cache = null;

    const getConfig = async () => {
        if (!cache) {
            loads = loads + 1;
            await new Promise((r) => setTimeout(r, 5));
            cache = { ready: true };
        }
        return cache;
    };

    const calls = [];
    for (let i = 0; i < callCount; i++) calls.push(getConfig());
    await Promise.all(calls);
    return loads;
}
```

**What it should do:** countLoads(n) calls a cached loader n times at once and returns how many times the slow load really ran. It should always be 1. Example: await countLoads(3) → 1.

**What happens instead:** await countLoads(3) gives 3. await countLoads(1) correctly gives 1.

<details><summary>Hint</summary>

One call works, three at once do not. What is cache when the second call arrives?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/c820f1ae-7487-4bd8-9991-e8ae7388da56?utm_source=github&utm_medium=exercises-repo)

## 22. 3 people book the last seat

**Hard**

```js
async function bookSeats(requests) {
    let seatsLeft = 1;
    let booked = 0;

    const attempts = [];
    for (let i = 0; i < requests; i++) {
        attempts.push(
            (async () => {
                if (seatsLeft > 0) {
                    await new Promise((r) => setTimeout(r, 5));
                    seatsLeft = seatsLeft - 1;
                    booked = booked + 1;
                }
            })()
        );
    }
    await Promise.all(attempts);
    return booked;
}
```

**What it should do:** bookSeats(n) sends n booking requests at the same time for 1 remaining seat, and returns how many bookings succeeded. It should never be more than 1. Example: await bookSeats(3) → 1.

**What happens instead:** await bookSeats(3) gives 3. await bookSeats(1) correctly gives 1.

<details><summary>Hint</summary>

Each request checks seatsLeft, then waits. What is seatsLeft when the others check?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/e1a3241e-d18b-4ca9-a980-a47e43b935da?utm_source=github&utm_medium=exercises-repo)

## 23. Counter method crashes inside forEach

**Hard**

```js
class Counter {
    constructor() {
        this.n = 0;
    }
    inc() {
        this.n = this.n + 1;
    }
}

function countAll(items) {
    const counter = new Counter();
    items.forEach(counter.inc);
    return counter.n;
}
```

**What it should do:** countAll(items) counts the items using a Counter object. Example: countAll([1, 2, 3]) → 3.

**What happens instead:** countAll([1, 2, 3]) throws TypeError: Cannot read properties of undefined (reading 'n').

<details><summary>Hint</summary>

The error says something is undefined. Inside inc(), what is this?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/53a7fe09-4762-49a4-8958-8a3bbe8e5684?utm_source=github&utm_medium=exercises-repo)

## 24. Search freezes when the value is missing

**Hard**

```js
function indexOfValue(sorted, target) {
    let low = 0;
    let high = sorted.length - 1;
    while (low <= high) {
        const mid = Math.floor((low + high) / 2);
        if (sorted[mid] === target) {
            return mid;
        }
        if (sorted[mid] < target) {
            low = mid;
        } else {
            high = mid;
        }
    }
    return -1;
}
```

**What it should do:** indexOfValue(sorted, target) returns the index of target in a sorted array, or -1 if it is not there. Example: indexOfValue([1, 3, 5, 7], 4) → -1.

**What happens instead:** indexOfValue([1, 3, 5, 7], 4) never finishes. Searching for 5 works.

<details><summary>Hint</summary>

Print low, high and mid each time round. Do they stop changing?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/1396986d-563a-45ed-bee2-951f1aabd0f2?utm_source=github&utm_medium=exercises-repo)

## 25. Two identical records counted as different

**Hard**

```js
function countUnique(records) {
    const seen = [];
    for (const record of records) {
        if (!seen.some((s) => s === record)) {
            seen.push(record);
        }
    }
    return seen.length;
}
```

**What it should do:** countUnique(records) counts records with different contents. Two records with the same fields count once. Example: countUnique([{ id: 1 }, { id: 1 }]) → 1.

**What happens instead:** countUnique([{ id: 1 }, { id: 1 }]) returns 2.

<details><summary>Hint</summary>

Does === compare what is inside two objects?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/e06102a6-e961-4599-acd1-a3cdd1eea6eb?utm_source=github&utm_medium=exercises-repo)

## 26. AI Attempt: The English List

**Hard**

```js
function formatNames(names) {
    if (names.length === 0) return "";
    if (names.length === 1) return names[0];
    const last = names.pop();
    return names.join(", ") + " and " + last;
}

function test_format(names) {
    const copy = [...names];
    const result = formatNames(names);
    if (names.length !== copy.length) return "ERROR: mutated input array";
    return result;
}
```

**What it should do:** An AI assistant wrote formatNames(names), which turns a list into English, like ["A", "B", "C"] → "A, B and C". It must not change the list it is given. test_format checks that. Example: test_format(["Alice", "Bob", "Charlie"]) → "Alice, Bob and Charlie".

**What happens instead:** test_format(["Alice", "Bob", "Charlie"]) returns "ERROR: mutated input array". The caller's list lost its last name.

<details><summary>Hint</summary>

Which line changes the names array?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/80d2be7f-1ded-4103-93c6-9041d44de75b?utm_source=github&utm_medium=exercises-repo)

---

[← All exercises](../README.md)
