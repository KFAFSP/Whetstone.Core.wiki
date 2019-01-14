# Ensure
As the counterpart to `Require`, `Ensure` provides some static methods to perform `Debug.Assert` assertions in a similar fashion.

Since assertions shall have no side effects, these methods do not return the value passed in should it match.

## Methods

Method      | Check
---         | ---
`NotNull`   | param != `null`
`That`      | param == `true`