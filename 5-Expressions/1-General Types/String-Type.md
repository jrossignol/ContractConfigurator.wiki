The string data type represents all textual strings.  This data type is parsed differently than other data types - the expression syntax is limited to a "search and replace" of special identifiers and function calls.  To use strings within functions, using use a "quoted string" or reference the string as an @variable.

**Methods**

| Method Signature | Description |
| :--- | :--- |
| [`string`](String-Type) `ToUpper()` | Uppercase version of the string. |
| [`string`](String-Type) `ToLower()` | Lowercase version of the string. |
| [`string`](String-Type) `FirstCap()` | Returns the string with the first letter capitalized. |
| [`string`](String-Type) `FirstWord()` | Returns the first word in a space-seperate list (ie. pull Jebediah out of Jebediah Kerman). |
| [`bool`](Boolean-Type)` Contains(`[`string`](String-Type)` value)` | Checks if the string contains the given sub-string. |
| [`bool`](Boolean-Type)` StartsWith(`[`string`](String-Type)` value)` | Checks if the string starts with the given sub-string. |
| [`bool`](Boolean-Type)` EndsWith(`[`string`](String-Type)` value)` | Checks if the string ends with the given sub-string. |

**Global Functions**

| Function Signature | Description |
| :--- | :--- |
| [`string`](String-Type) `Format()`[`string`](String-Type)` format, `[`List`](List-Type)`<T> parameters)` | Formats the string using [Lingoona Grammar]( https://lingoona.com/cgi-bin/grammar#l=en ).  Use this for localization of contract packs, so that the localization files don't have parameters in them (which could potentially break if the contract pack changes, or just make maintenance more difficult). |
