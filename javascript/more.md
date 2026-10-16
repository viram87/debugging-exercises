# JavaScript debugging exercises: more bugs

17 short JavaScript functions, each with exactly one bug. Read what it should do and what happens instead, find the line, and fix it. Easy ones first.

Every exercise links to [BugHunt](https://trybughunt.com/?utm_source=github&utm_medium=exercises-repo), where you can edit the code, run the tests in your browser, get more hints and read the explanation once you have fixed it.

## 1. Dashboard crashes for a user with no address

**Easy**

```js
function getUserCity(user) {
    return user.address.city;
}
```

**What it should do:** getUserCity(user) returns the user's city, or "Unknown" if the user has no address. Example: getUserCity({}) → "Unknown".

**What happens instead:** getUserCity({}) throws TypeError: Cannot read properties of undefined (reading 'city').

<details><summary>Hint</summary>

What is user.address when the user object is empty?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/28bd9e12-d686-4f84-bb89-0bfc6effb9df?utm_source=github&utm_medium=exercises-repo)

## 2. isEven says 4 is not even

**Easy**

```js
function isEven(n) {
    return n % 2 === 1;
}
```

**What it should do:** isEven(n) returns true when n is even and false when it is odd. Example: isEven(4) → true, isEven(3) → false.

**What happens instead:** isEven(4) returns false, and isEven(3) returns true.

<details><summary>Hint</summary>

Work out 4 % 2 and 3 % 2 by hand.

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/5b9dd686-3f38-42ee-a819-8f2975383925?utm_source=github&utm_medium=exercises-repo)

## 3. Free shipping not given at exactly 50

**Easy**

```js
function qualifiesForFreeShipping(total) {
    return total > 50;
}
```

**What it should do:** qualifiesForFreeShipping(total) returns true when the order is 50 or more. Example: qualifiesForFreeShipping(50) → true, qualifiesForFreeShipping(49.99) → false.

**What happens instead:** qualifiesForFreeShipping(50) returns false.

<details><summary>Hint</summary>

Try exactly 50. Is 50 > 50?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/58ccc708-6641-4e67-9e31-8dc0f16ddc96?utm_source=github&utm_medium=exercises-repo)

## 4. Playlist shows undefined as the last song

**Easy**

```js
function lastSong(playlist) {
  return playlist[playlist.length];
}
```

**What it should do:** lastSong(playlist) returns the last song. Example: lastSong(["Intro", "Hook", "Outro"]) → "Outro".

**What happens instead:** lastSong(["Intro", "Hook", "Outro"]) returns undefined.

<details><summary>Hint</summary>

There are 3 songs. What is the index of the last one?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/3a44f487-ab7a-43e3-80ff-68e46fe198e4?utm_source=github&utm_medium=exercises-repo)

## 5. Member discount crashes with ReferenceError

**Medium**

```js
function finalPrice(price, isMember) {
    if (isMember) {
        const discounted = price * 0.9;
    } else {
        const discounted = price;
    }
    return discounted;
}
```

**What it should do:** finalPrice(price, isMember) gives members 10% off and returns the price to pay. Example: finalPrice(100, true) → 90, finalPrice(100, false) → 100.

**What happens instead:** finalPrice(100, true) throws ReferenceError: discounted is not defined.

<details><summary>Hint</summary>

Where is discounted created, and where is it used?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/8776d50c-7643-49f1-b8d9-2097758baeb3?utm_source=github&utm_medium=exercises-repo)

## 6. 0.1 + 0.2 gives 0.30000000000000004

**Medium**

```js
function addPrices(a, b) {
    return a + b;
}
```

**What it should do:** addPrices(a, b) adds two prices and returns a result correct to the cent. Example: addPrices(0.1, 0.2) → 0.3.

**What happens instead:** addPrices(0.1, 0.2) returns 0.30000000000000004.

<details><summary>Hint</summary>

How far off is the result? It is tiny.

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/97c7c073-7082-4511-98ca-6239202dd225?utm_source=github&utm_medium=exercises-repo)

## 7. Doubling after a delay returns undefined

**Medium**

```js
function doubleLater(value) {
    setTimeout(() => {
        return value * 2;
    }, 1);
}
```

**What it should do:** doubleLater(value) waits a moment, then gives back value × 2. Example: await doubleLater(4) → 8.

**What happens instead:** await doubleLater(4) gives undefined.

<details><summary>Hint</summary>

Which function does that return belong to?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/99f845c3-8bbe-4cdc-a981-3e46804f30a8?utm_source=github&utm_medium=exercises-repo)

## 8. Adding a fee crashes before the fee exists

**Medium**

```js
function priceWithFee(base) {
    const total = base + fee;
    const fee = 5;
    return total;
}
```

**What it should do:** priceWithFee(base) adds a fee of 5 to the price. Example: priceWithFee(10) → 15.

**What happens instead:** priceWithFee(10) throws ReferenceError: Cannot access 'fee' before initialization.

<details><summary>Hint</summary>

Read the lines in the order they run. Is fee set when it is used?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/7cdf9d9e-297e-4d8e-9674-91fc53a7188a?utm_source=github&utm_medium=exercises-repo)

## 9. Setting retries to 0 turns them back on

**Medium**

```js
function retriesFor(settings) {
    return settings.retries || 3;
}
```

**What it should do:** retriesFor(settings) returns settings.retries if it is set, or 3 if it is missing. 0 means "don't retry". Example: retriesFor({ retries: 0 }) → 0, retriesFor({}) → 3.

**What happens instead:** retriesFor({ retries: 0 }) returns 3.

<details><summary>Hint</summary>

5 works and 0 does not. What does || do with 0?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/77960904-b670-41c4-b67e-ac52840cb95c?utm_source=github&utm_medium=exercises-repo)

## 10. Going from 100 to 150 shows -50%

**Medium**

```js
function percentChange(oldValue, newValue) {
    return ((oldValue - newValue) / oldValue) * 100;
}
```

**What it should do:** percentChange(oldValue, newValue) returns the change as a percentage of the old value. Example: percentChange(100, 150) → 50.

**What happens instead:** percentChange(100, 150) returns -50.

<details><summary>Hint</summary>

The size is right but the sign is wrong.

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/14944673-b517-401b-a941-5c9a390fbaab?utm_source=github&utm_medium=exercises-repo)

## 11. Every date shows last month

**Medium**

```js
function formatDate(isoDate) {
  const d = new Date(isoDate + "T00:00:00Z");
  const day = d.getUTCDate();
  const month = d.getUTCMonth();
  const year = d.getUTCFullYear();
  return day + "/" + month + "/" + year;
}
```

**What it should do:** formatDate(isoDate) turns a date like "2024-03-15" into "15/3/2024". Example: formatDate("2024-03-15") → "15/3/2024".

**What happens instead:** formatDate("2024-03-15") returns "15/2/2024".

<details><summary>Hint</summary>

The day and year are right. Only the month is wrong, by one.

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/7b9610cb-c11d-4f60-9f8a-c23e476ba081?utm_source=github&utm_medium=exercises-repo)

## 12. Delayed double returns undefined

**Hard**

```js
function delayedDouble(n) {
    let result;
    new Promise((resolve) => setTimeout(() => resolve(n * 2), 10)).then((r) => {
        result = r;
    });
    return result;
}
```

**What it should do:** delayedDouble(n) waits a moment, then gives back n doubled. Calling code uses await. Example: await delayedDouble(5) → 10.

**What happens instead:** await delayedDouble(5) gives undefined.

<details><summary>Hint</summary>

Does the return line run before or after the timer finishes?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/f6d53663-9522-42ac-b367-ccec7440737d?utm_source=github&utm_medium=exercises-repo)

## 13. try/catch doesn't catch the divide-by-zero error

**Hard**

```js
const divide = async (a, b) => {
    if (b === 0) throw new Error("divide by zero");
    return a / b;
};

async function safeDivide(a, b) {
    try {
        return divide(a, b);
    } catch (err) {
        return -1;
    }
}
```

**What it should do:** safeDivide(a, b) returns a / b, or -1 if the division fails. Example: await safeDivide(10, 2) → 5, await safeDivide(10, 0) → -1.

**What happens instead:** await safeDivide(10, 0) throws Error: divide by zero instead of returning -1.

<details><summary>Hint</summary>

The catch never runs. Has the error happened yet when the try block ends?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/7dae7d88-329e-4407-8cca-6d1374a46018?utm_source=github&utm_medium=exercises-repo)

## 14. describe(false) can't see the global label

**Hard**

```js
const label = "global";

function describe(useLocal) {
    if (!useLocal) {
        return label;
    }
    var label = "local";
    return label;
}
```

**What it should do:** describe(useLocal) returns "local" when useLocal is true, and the outer label "global" when it is false. Example: describe(false) → "global".

**What happens instead:** describe(false) returns undefined instead of "global".

<details><summary>Hint</summary>

There are two variables named label. Which one does the early return use?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/2bad136e-998b-44d9-ad35-9c1b9dc2ace9?utm_source=github&utm_medium=exercises-repo)

## 15. Greeting says "hi null" instead of "hi guest"

**Hard**

```js
function greet(user) {
    const { name = "guest" } = user;
    return "hi " + name;
}
```

**What it should do:** greet(user) greets the user by name, or as "guest" when there is no name. Example: greet({ name: null }) → "hi guest".

**What happens instead:** greet({ name: null }) returns "hi null". greet({}) works.

<details><summary>Hint</summary>

{} works but { name: null } does not. What is the difference?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/7fa40007-fb5b-4ca3-8228-42fec1317a48?utm_source=github&utm_medium=exercises-repo)

## 16. Page 1 shows the second page of items

**Hard**

```js
function pageItems(items, page, size) {
    return items.slice(page * size, page * size + size);
}
```

**What it should do:** pageItems(items, page, size) returns one page of items. Pages start at 1. Example: pageItems([1, 2, 3, 4, 5, 6], 1, 3) → [1, 2, 3].

**What happens instead:** pageItems([1, 2, 3, 4, 5, 6], 1, 3) returns [4, 5, 6].

<details><summary>Hint</summary>

Which index should page 1 start at?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/6068fbe6-188e-498b-a65c-a5d84c98052f?utm_source=github&utm_medium=exercises-repo)

## 17. Out-of-stock item shows as available

**Hard**

```js
function isAvailable(item) {
    return item.inStock || !item.discontinued;
}
```

**What it should do:** isAvailable(item) is true only when the item is in stock and not discontinued. Example: isAvailable({ inStock: false, discontinued: false }) → false.

**What happens instead:** isAvailable({ inStock: false, discontinued: false }) returns true.

<details><summary>Hint</summary>

The rule says "in stock and not discontinued". What does the code use?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/cdced944-4449-4ce3-9a72-b3fec0333936?utm_source=github&utm_medium=exercises-repo)

---

[← All exercises](../README.md)
