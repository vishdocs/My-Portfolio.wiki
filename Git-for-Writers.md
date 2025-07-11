## 1. Fields
Fields in JQL refer to the issue properties you can query. In this example, Filter, Component, and key are fields.

* Filter: Refers to the saved filter in Jira (in this case, filter ID 54467).
* Component: Refers to the issue component (e.g., Clearing, FX, etc.).
* key: Refers to the issue key (e.g., CAL-490160 or APL-7322).

## 2. Operators
Operators specify the comparison between the field and the value. These are essential in forming conditions.

* =: Equality operator. The left-hand side must equal the right-hand side.
* in: Checks if a field's value is one of the specified options.
* AND: Combines two or more conditions so that both must be true.
* ORDER BY: Used to sort the results.

## 3. Reserved Characters and Words
Certain symbols and words are reserved for specific functionalities in JQL.

* Parentheses (): Used to group values together in conditions. Example: (Clearing, FX, XVA, "FXOptions")
* Quotes "": Used for multi-word terms or special characters. Example: "FXOptions"
* ASC: Sorts results in ascending order.
* DESC: Sorts results in descending order.

## 4. Term Modifiers
Term modifiers refine searches and enhance precision.

* AND: Requires both conditions to be true.
* in: Allows checking if a field contains one or more values from a defined set. Example: Component in (Clearing, FX, XVA)

## 5. Functions
There are no direct functions in this example, but Filter = 54467 implies referencing a saved filter functionally.

## Summary
| **Component**           | **Explanation**                                                                                                                                                      |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Fields**              | \- **Filter**: A predefined search or query saved in Jira.<br>\- **Component**: The area or section within a project.<br>\- **key**: The unique issue identifier.    |
| **Operators**           | \- **\=**: Equality comparison.<br>\- **in**: Checks if a field matches any value from a set.<br>\- **AND**: Combines conditions.<br>\- **ORDER BY**: Sorts results. |
| **Reserved Characters** | \- **()** for grouping.<br>\- **""** for multi-word values.<br>\- **ASC** and **DESC** for sorting orders.                                                           |
| **Term Modifiers**      | \- **AND**: Requires both conditions to be true.<br>\- **in**: Checks for any match from a list of values.                                                           |
| **Functions**           | No explicit functions available in this example.                                                                                                                     |
| **Word Stemming**       | No automatic word stemming is applied.   

| **Indicator**         | **Meaning**                       | **Description**                                                                                                                                                        |
| --------------------- | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Green Tick**        | Valid Query                       | \- The query is syntactically correct.

\- Jira successfully parsed the query and it is ready to be executed.                                                          |
| **Red Error Message** | Invalid Query                     | \- There is a syntax or logical error in the query.

\- Jira cannot process the query until the error is fixed.                                                        |
| **Warning Icon**      | Potential Issue (but still valid) | \- The query is valid but may not return the expected results.

\- It often indicates suboptimal use of the query (e.g., deprecated fields or inefficient conditions). |