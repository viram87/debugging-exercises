# JavaScript debugging exercises: strings

14 short JavaScript functions, each with exactly one bug. Read what it should do and what happens instead, find the line, and fix it. Easy ones first.

Every exercise links to [BugHunt](https://trybughunt.com/?utm_source=github&utm_medium=exercises-repo), where you can edit the code, run the tests in your browser, get more hints and read the explanation once you have fixed it.

## 1. Cart total shows "01020" instead of 30

**Easy**

```js
function calculateTotal(items) {
    let total = 0;
    for (const item of items) {
        total += item.price;
    }
    return total;
}
```

**What it should do:** calculateTotal(items) adds up item.price for every item. The prices arrive as text, like "10". Example: prices "10" and "20" → 30.

**What happens instead:** calculateTotal([{ price: "10" }, { price: "20" }]) returns "01020".

<details><summary>Hint</summary>

Is item.price a number or text?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/f81819a1-743f-4313-b16e-c2d18c629a54?utm_source=github&utm_medium=exercises-repo)

## 2. Capitalize turns "debug" into "Ddebug"

**Easy**

```js
function capitalize(word) {
    return word.charAt(0).toUpperCase() + word.slice(0);
}
```

**What it should do:** capitalize(word) makes the first letter a capital. Example: capitalize("debug") → "Debug".

**What happens instead:** capitalize("debug") returns "Ddebug".

<details><summary>Hint</summary>

Which letter appears twice?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/c7a034b8-44ba-4e81-a4cf-8b25372a94e8?utm_source=github&utm_medium=exercises-repo)

## 3. Reversing a word never finishes

**Medium**

```js
function reverseString(text) {
    let out = "";
    let i = text.length - 1;
    while (i >= 0) {
        out += text[i];
    }
    return out;
}
```

**What it should do:** reverseString(text) returns the text backwards. Example: reverseString("abc") → "cba".

**What happens instead:** reverseString("abc") never finishes. The test times out.

<details><summary>Hint</summary>

The loop runs while i >= 0. Where does i change?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/f15c1ecb-2f5e-4656-8184-bfb1b97c5caf?utm_source=github&utm_medium=exercises-repo)

## 4. Vote total shows "034" instead of 7

**Medium**

```js
function countVotes(entries) {
    let total = 0;
    for (const entry of entries) {
        total += entry.votes;
    }
    return total;
}
```

**What it should do:** countVotes(entries) adds up the votes of every entry. The votes arrive as text, like "3". Example: votes "3" and "4" → 7.

**What happens instead:** countVotes([{ votes: "3" }, { votes: "4" }]) returns "034".

<details><summary>Hint</summary>

Look at the test data. Is entry.votes a number or text?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/c01c2646-7566-4965-aced-dd4ceb770c53?utm_source=github&utm_medium=exercises-repo)

## 5. Word lengths come back as promises, not numbers

**Medium**

```js
async function wordLengths(words) {
    return words.map(async (word) => word.length);
}
```

**What it should do:** wordLengths(words) returns the length of each word. Example: await wordLengths(["abc", "defg"]) → [3, 4].

**What happens instead:** await wordLengths(["abc", "defg"]) gives [Promise, Promise].

<details><summary>Hint</summary>

The list has 2 items, but they are not numbers. What are they?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/001804b0-a37d-4b65-ad16-c5edd86e0e0d?utm_source=github&utm_medium=exercises-repo)

## 6. Grouping words keeps only one per group

**Medium**

```js
function groupByLength(words) {
    const groups = {};
    for (const word of words) {
        groups[word.length] = [word];
    }
    return groups;
}
```

**What it should do:** groupByLength(words) groups words by their length. Example: groupByLength(["ab", "cd", "x"]) → { 1: ["x"], 2: ["ab", "cd"] }.

**What happens instead:** groupByLength(["ab", "cd", "x"]) returns { 1: ["x"], 2: ["cd"] }. "ab" is lost.

<details><summary>Hint</summary>

Each group has one word. Is it the first or the last one?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/fc9232be-2c79-4d59-b9cf-03af9549aab0?utm_source=github&utm_medium=exercises-repo)

## 7. Names list is full of promises, not text

**Medium**

```js
const fetchName = async (id) => "user" + id;

async function collectNames(ids) {
    const names = ids.map((id) => fetchName(id));
    return names.length + "-" + typeof names[0];
}
```

**What it should do:** collectNames(ids) loads every name, then reports how many there are and the type of the first one. Example: await collectNames([1, 2]) → "2-string".

**What happens instead:** await collectNames([1, 2]) gives "2-object".

<details><summary>Hint</summary>

The count is right but the type is wrong. What is inside the array?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/f01605d4-bb25-48b4-a49d-0817ac88d189?utm_source=github&utm_medium=exercises-repo)

## 8. Counting matches always gives 0

**Medium**

```js
function countMatches(words, target) {
    let count = 0;
    words.forEach(function (word) {
        let count = 0;
        if (word === target) {
            count = count + 1;
        }
    });
    return count;
}
```

**What it should do:** countMatches(words, target) counts how many times target appears. Example: countMatches(["a", "b", "a"], "a") → 2.

**What happens instead:** countMatches(["a", "b", "a"], "a") returns 0.

<details><summary>Hint</summary>

There are two variables called count. Which one does count + 1 change?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/fa94a846-d296-41a6-a5d4-b6244c797fc8?utm_source=github&utm_medium=exercises-repo)

## 9. Counting capitals freezes on a lowercase letter

**Medium**

```js
function countUppercase(text) {
    let i = 0;
    let count = 0;
    while (i < text.length) {
        if (text[i] === text[i].toUpperCase()) {
            count = count + 1;
            i = i + 1;
        }
    }
    return count;
}
```

**What it should do:** countUppercase(text) counts the capital letters. Example: countUppercase("aBc") → 1.

**What happens instead:** countUppercase("aBc") never finishes. countUppercase("ABC") returns 3.

<details><summary>Hint</summary>

What happens to i when the letter is lowercase?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/4fe90d03-616f-42e9-a5fd-98967602bf1c?utm_source=github&utm_medium=exercises-repo)

## 10. 1.5 + 2.5 comes out as 3

**Medium**

```js
function sumPrices(prices) {
    return prices.reduce((sum, p) => sum + parseInt(p), 0);
}
```

**What it should do:** sumPrices(prices) adds up prices that arrive as text. Example: sumPrices(["1.5", "2.5"]) → 4.

**What happens instead:** sumPrices(["1.5", "2.5"]) returns 3.

<details><summary>Hint</summary>

Each price loses something. What does parseInt("1.5") give?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/26d73524-e588-4272-b152-9384d154c2d7?utm_source=github&utm_medium=exercises-repo)

## 11. Joining words leaves a dash at the end

**Medium**

```js
function joinWithDash(words) {
    let out = "";
    for (let i = 0; i < words.length; i++) {
        out = out + words[i] + "-";
    }
    return out;
}
```

**What it should do:** joinWithDash(words) joins the words with a dash between each pair. Example: joinWithDash(["a", "b"]) → "a-b".

**What happens instead:** joinWithDash(["a", "b"]) returns "a-b-".

<details><summary>Hint</summary>

Count the words and count the dashes. 2 words need how many dashes?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/04b67bdc-fbf5-4365-b82a-02adfc3c70da?utm_source=github&utm_medium=exercises-repo)

## 12. Removing dashes removes only the first one

**Medium**

```js
function stripDashes(text) {
    return text.replace("-", "");
}
```

**What it should do:** stripDashes(text) removes every dash. Example: stripDashes("a-b-c") → "abc".

**What happens instead:** stripDashes("a-b-c") returns "ab-c".

<details><summary>Hint</summary>

There were 2 dashes. How many were removed?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/4237b799-2ede-4e5b-8eff-30c7f1263f17?utm_source=github&utm_medium=exercises-repo)

## 13. map(parseInt) turns "10" into NaN and 2

**Medium**

```js
function parseAll(strings) {
    return strings.map(parseInt);
}
```

**What it should do:** parseAll(strings) turns a list of number strings into numbers. Example: parseAll(["10", "10", "10"]) → [10, 10, 10].

**What happens instead:** parseAll(["10", "10", "10"]) returns [10, NaN, 2].

<details><summary>Hint</summary>

map() passes more than one value to its function. What is the second one?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/7464ab65-7be7-4568-845e-8d29e11ff999?utm_source=github&utm_medium=exercises-repo)

## 14. Adding 1 and 2 gives "1.002.00"

**Hard**

```js
function addRounded(a, b) {
    return a.toFixed(2) + b.toFixed(2);
}
```

**What it should do:** addRounded(a, b) adds two numbers and returns the sum rounded to 2 decimal places, as a number. Example: addRounded(1, 2) → 3.

**What happens instead:** addRounded(1, 2) returns the text "1.002.00".

<details><summary>Hint</summary>

The answer is text. What does toFixed() return?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/7acd9272-2495-45b4-9093-8ff7223b5776?utm_source=github&utm_medium=exercises-repo)

---

[← All exercises](../README.md)
