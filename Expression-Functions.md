# Strings

## `pluralize(string, count)`

| **Type** | **Parameter** | **Description** |
|---|---|---|
| String | `string` | The string to pluralize. |
| Integer | `count` | Provided quantity. Pluralizes if not equal to `1`. |

```
pluralize("post", 2)               // returns "posts"
pluralize("octopus", 2)            // returns "octopi"
pluralize("sheep", 2)              // returns "sheep"
pluralize("words", 2)              // returns "words"
pluralize("the blue mailman", 2)   // returns "the blue mailmen"
pluralize("CamelOctopus", 2)       // returns "CamelOctopi"
```

## `singularize(string)`

| **Type** | **Parameter** | **Description** |
|---|---|---|
| String | `string` | The string to singularize. |

```
singularize("posts")             // returns "post"
singularize("octopi")            // returns "octopus"
singularize("sheep")             // returns "sheep"
singularize("words")             // returns "word"
singularize("the blue mailmen")  // returns "the blue mailman"
singularize("CamelOctopi")       // returns "CamelOctopus"
```

## `pluralizeOrSingularize(string)`

> Pluralizes or singularizes a string based on the count provided.

| **Type** | **Parameter** | **Description** |
|---|---|---|
| String | `string` | The string to change. |
| Integer | `count` | Provided quantity. |

```
pluralizeOrSingularize("post", 1) // returns "post"
pluralizeOrSingularize("posts", 1) // returns "post"

pluralizeOrSingularize("post", 2) // returns "posts"
pluralizeOrSingularize("posts", 2) // returns "posts"
```

# RegEx

## `regexExtract(string, pattern)`

> Extracts the first capture group of a RegEx pattern from a string.

| **Type** | **Parameter** | **Description** |
|---|---|---|
| String | `string` | The string to extract from. |
| String | `pattern` | The pattern to use. |

```
regexExtract("testing", "(.*)ing") // returns "test"
```

## `regexReplace(string, pattern, replacement)`

> Replaces by RegEx.

| **Type** | **Parameter** | **Description** |
|---|---|---|
| String | `string` | The string to extract from. |
| String | `pattern` | The pattern to use. |
| String | `replacement` | The string replace with. Supports capture groups. |

```
regexReplace("123", "\\d", "4") // returns "444"
regexReplace("testing", "(.*)ing", "$1er") // returns "tester"
```