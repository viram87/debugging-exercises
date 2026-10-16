# Python debugging exercises: dictionaries

7 short Python functions, each with exactly one bug. Read what it should do and what happens instead, find the line, and fix it. Easy ones first.

Every exercise links to [BugHunt](https://trybughunt.com/?utm_source=github&utm_medium=exercises-repo), where you can edit the code, run the tests in your browser, get more hints and read the explanation once you have fixed it.

## 1. Full name crashes when there is no middle name

**Medium**

```python
def full_name(user):
    return user["first"] + " " + user["middle"] + " " + user["last"]
```

**What it should do:** full_name(user) joins first, middle and last name with single spaces, and skips the middle name when there is none. Example: {"first": "Alan", "last": "Turing"} → "Alan Turing".

**What happens instead:** A user with no "middle" key crashes with KeyError: 'middle'. A user whose middle is None crashes with TypeError.

<details><summary>Hint</summary>

Try two users: one with no middle key, and one with middle set to None.

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/6405a8a8-f3dc-4cd5-8dbe-ba7282561eca?utm_source=github&utm_medium=exercises-repo)

## 2. Merging settings changes the defaults

**Medium**

```python
def merge_settings(defaults, overrides):
    defaults.update(overrides)
    return defaults


# Test harness: reports the merged result and the original defaults.
def check_merge(defaults, overrides):
    merged = merge_settings(defaults, overrides)
    return [merged.get("mode"), len(merged), defaults.get("mode"), len(defaults)]
```

**What it should do:** merge_settings(defaults, overrides) returns a new dict with the overrides on top, and leaves defaults unchanged so it can be reused. check_merge only reports [merged mode, merged size, defaults mode, defaults size]. Fix merge_settings. Example: check_merge({"mode": "light"}, {"size": "big"}) → ["light", 2, "light", 1].

**What happens instead:** check_merge({"mode": "light"}, {"mode": "dark", "size": "big"}) returns ["dark", 2, "dark", 2]. The defaults changed too.

<details><summary>Hint</summary>

The merged result is right. Did the defaults you passed in stay the same?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/faabfa49-da7a-4be1-a7ba-b70ddc1961c9?utm_source=github&utm_medium=exercises-repo)

## 3. Setting retries to 0 gives 3 retries

**Medium**

```python
def retries_for(config):
    return config.get("retries") or 3
```

**What it should do:** retries_for(config) returns config["retries"] if it is set, or 3 if it is missing. 0 means "don't retry". Example: retries_for({"retries": 0}) → 0, retries_for({}) → 3.

**What happens instead:** retries_for({"retries": 0}) returns 3.

<details><summary>Hint</summary>

5 works and 0 does not. What does or do with 0?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/786da376-2b2f-4f9c-b7ee-0edce4ffc27a?utm_source=github&utm_medium=exercises-repo)

## 4. Total score crashes on a player with no score

**Medium**

```python
def total_score(scores, names):
    return sum(scores.get(n) for n in names)
```

**What it should do:** total_score(scores, names) adds up the scores of the named players. A player with no score counts as 0. Example: total_score({"a": 5}, ["a", "b"]) → 5.

**What happens instead:** total_score({"a": 5}, ["a", "b"]) crashes: TypeError: unsupported operand type(s) for +: 'int' and 'NoneType'.

<details><summary>Hint</summary>

The error mentions NoneType. Where does None come from?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/cd72b7f8-48e0-4499-ba6a-9aac8be50201?utm_source=github&utm_medium=exercises-repo)

## 5. Adding up a dict's values crashes

**Medium**

```python
def total_values(data):
    return sum(data)
```

**What it should do:** total_values(data) adds up the values in a dictionary. Example: total_values({"a": 1, "b": 2}) → 3.

**What happens instead:** total_values({"a": 1, "b": 2}) crashes: TypeError: unsupported operand type(s) for +: 'int' and 'str'.

<details><summary>Hint</summary>

The error mentions str. Where does text come from?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/c764bf62-7901-482f-8d16-bc99d87c3f1e?utm_source=github&utm_medium=exercises-repo)

## 6. Changing the copy also changes the original

**Hard**

```python
def with_theme(settings, theme):
    updated = settings.copy()
    updated["display"]["theme"] = theme
    return updated["display"]["theme"] + "|" + settings["display"]["theme"]
```

**What it should do:** with_theme(settings, theme) changes the theme in a copy and keeps the original as it was. It returns "new theme|original theme" so you can see both. Example: with_theme({"display": {"theme": "light"}}, "dark") → "dark|light".

**What happens instead:** with_theme({"display": {"theme": "light"}}, "dark") returns "dark|dark".

<details><summary>Hint</summary>

The original changed too. Does .copy() copy the dict inside the dict?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/2a0816dc-f687-4b1f-b68e-7d78373a05f4?utm_source=github&utm_medium=exercises-repo)

## 7. A reading of 0 degrees counts as missing

**Hard**

```python
def describe_temp(readings, station):
    reading = readings.get(station)
    if reading:
        return "recorded"
    return "missing"
```

**What it should do:** describe_temp(readings, station) returns "recorded" when the station sent any reading, including 0 degrees, and "missing" when it sent none. Example: describe_temp({"north": 0}, "north") → "recorded".

**What happens instead:** describe_temp({"north": 0}, "north") returns "missing".

<details><summary>Hint</summary>

12 works and 0 does not. Does 0 count as true or false?

</details>

▶ [Fix it in your browser and run the tests](https://trybughunt.com/challenges/40b072fb-16e3-4304-a6d5-44570306a994?utm_source=github&utm_medium=exercises-repo)

---

[← All exercises](../README.md)
