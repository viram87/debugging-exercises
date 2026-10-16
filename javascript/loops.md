# JavaScript debugging exercises: loops

4 short JavaScript functions, each with exactly one bug. Read what it should do and what happens instead, find the line, and fix it. Easy ones first.

Every exercise links to [BugHunt](https://trybughunt.com/?utm_source=github&utm_medium=exercises-repo), where you can edit the code, run the tests in your browser, get more hints and read the explanation once you have fixed it.

## 1. Doubling until past a limit never stops

**Easy**

```js
function stepsToExceed(limit) {
    let value = 1;
    let steps = 0;
    while (value <= limit) {
        steps = steps + 1;
    }
    return steps;
}
```

**What it should do:** stepsToExceed(limit) counts how many times you double 1 before it is bigger than limit. Example: stepsToExceed(8) → 4 (1 → 2 → 4 → 8 → 16).

**What happens instead:** stepsToExceed(8) never finishes. The test times out.

<details><summary>Hint</summary>

The loop checks value. Does value ever change?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/2359f9bb-404b-4a18-99a7-f2db736f0151?utm_source=github&utm_medium=exercises-repo)

## 2. Score total turns into NaN

**Medium**

```js
function sumScores(players) {
    let total = 0;
    for (const player of players) {
        total += player.score;
    }
    return total;
}
```

**What it should do:** sumScores(players) adds up every player's score. A player with no score counts as 0. Example: [{ score: 10 }, {}, { score: 5 }] → 15.

**What happens instead:** sumScores([{ score: 10 }, {}, { score: 5 }]) returns NaN.

<details><summary>Hint</summary>

What is player.score for the player {}?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/8bb7efc3-f614-4843-8823-f0522ba193b3?utm_source=github&utm_medium=exercises-repo)

## 3. Total shows "[object Promise]" instead of 6

**Medium**

```js
function delay(n) {
    return new Promise((resolve) => setTimeout(() => resolve(n), 1));
}

async function sumDelayed(nums) {
    let total = 0;
    for (const n of nums) {
        total += delay(n);
    }
    return total;
}
```

**What it should do:** sumDelayed(nums) adds up numbers that each arrive after a short delay. Example: await sumDelayed([1, 2, 3]) → 6.

**What happens instead:** await sumDelayed([1, 2, 3]) gives "0[object Promise][object Promise][object Promise]".

<details><summary>Hint</summary>

The result contains the words "object Promise". What is being added?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/5dce4882-0d2b-4dd8-9b9f-3aa1f4ebbaea?utm_source=github&utm_medium=exercises-repo)

## 4. Counting odd numbers freezes on an even one

**Medium**

```js
function countOdds(nums) {
    let i = 0;
    let count = 0;
    while (i < nums.length) {
        if (nums[i] % 2 === 0) {
            continue;
        }
        count = count + 1;
        i = i + 1;
    }
    return count;
}
```

**What it should do:** countOdds(nums) counts the odd numbers. Example: countOdds([1, 2, 3]) → 2.

**What happens instead:** countOdds([1, 2, 3]) never finishes. countOdds([1, 3, 5]) works.

<details><summary>Hint</summary>

It only freezes when there is an even number. What does continue skip?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/a835b311-c90a-48e2-ac0c-1ef1ac3ca9f0?utm_source=github&utm_medium=exercises-repo)

---

[← All exercises](../README.md)
