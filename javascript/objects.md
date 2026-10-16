# JavaScript debugging exercises: objects

4 short JavaScript functions, each with exactly one bug. Read what it should do and what happens instead, find the line, and fix it. Easy ones first.

Every exercise links to [BugHunt](https://trybughunt.com/?utm_source=github&utm_medium=exercises-repo), where you can edit the code, run the tests in your browser, get more hints and read the explanation once you have fixed it.

## 1. getName gives back undefined

**Easy**

```js
const loadUser = async (id) => ({ id: id, name: "user" + id });

function getName(id) {
    return loadUser(id).then((user) => {
        user.name;
    });
}
```

**What it should do:** getName(id) loads a user and gives back their name. Example: await getName(1) → "user1".

**What happens instead:** await getName(1) gives undefined.

<details><summary>Hint</summary>

Nothing crashes, the value just goes missing. Where?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/1ea160ba-dabe-4b14-b7d7-e65469533fee?utm_source=github&utm_medium=exercises-repo)

## 2. New tracker starts with the old tracker's total

**Hard**

```js
const defaults = { count: 0 };

function makeTracker() {
    const state = defaults;
    return (n) => {
        state.count = state.count + n;
        return state.count;
    };
}

function trackTwice(a, b) {
    const first = makeTracker();
    first(a);
    const second = makeTracker();
    return second(b);
}
```

**What it should do:** Each tracker from makeTracker() starts at 0. trackTwice(a, b) adds a to one tracker and b to a new one, and returns the second total. Example: trackTwice(5, 3) → 3.

**What happens instead:** trackTwice(5, 3) returns 8.

<details><summary>Hint</summary>

8 is 5 + 3. How does the second tracker know about the first?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/c43a4888-7518-418c-bbac-8d7918bbbf78?utm_source=github&utm_medium=exercises-repo)

## 3. Type checker says null is an object

**Hard**

```js
function describeType(value) {
    if (typeof value === "object") {
        return "object";
    }
    return typeof value;
}
```

**What it should do:** describeType(value) names the type of a value. It returns "null" for null and "object" for real objects. Example: describeType(null) → "null".

**What happens instead:** describeType(null) returns "object".

<details><summary>Hint</summary>

What does typeof null give in JavaScript?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/edc35cf2-1107-497b-9ad6-c44048eb3990?utm_source=github&utm_medium=exercises-repo)

## 4. City lookup still crashes with ?.

**Hard**

```js
function cityOf(user) {
    return user?.address.city ?? "unknown";
}
```

**What it should do:** cityOf(user) returns the user's city, or "unknown" if any part is missing. Example: cityOf({}) → "unknown".

**What happens instead:** cityOf({}) throws TypeError: Cannot read properties of undefined (reading 'city'). cityOf(null) works.

<details><summary>Hint</summary>

null works but {} does not. What is user.address for {}?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/f77b19ef-5068-4b49-a0e1-207a9d4b9158?utm_source=github&utm_medium=exercises-repo)

---

[← All exercises](../README.md)
