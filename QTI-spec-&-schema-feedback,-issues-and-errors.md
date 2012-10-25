## Minor Errors

* The `value` class refers to an associated class called `ordinaryStatistic` that appears to have existed in QTI 2.0 but does not feature anywhere in QTI 2.1. This should probably be removed.
* Similarly `mapping` refers to `categorizedStatistic`, which is not mentioned anywhere else.
* Description of `preCondition` says "A preCondition is a simple expression attached to an assessmentSection or assessmentItemRef", but it may also be attached to a `testPart`.

## Corner Cases

* Section 15.1 of the spec introduces 'dotted' notation to allow tests to refer to variables within items (and particular instances of an item). This notation is possibly ambiguous. For example, `Q01.SCORE` is intended to refer to the `SCORE` variable within item `Q01`, but there is nothing to stop the test itself containing a variable called `Q01.SCORE`. Similarly for `Q01.1.SCORE` (and the specification also doesn't say whether to start counting at 0 or 1 there). Implementations therefore have to make a decision as to what they should do in these cases.
* The result of `branchRule` is supposed to be the identifier of an item, section or part. In a more complex test with selection (and replacement), there could be multiple possible matches for a given identifier (except in the case of test parts). Perhaps a variant of the dotted notation could be used here?
* The `float` and `stringInteraction` classes both define different attributes called `base`, which causes a clash.

## Suggested spec alterations

* The content of section 10.2 is now arguably in the wrong place.

## Other comments

* There is no way to control the formatting of `float` values when substituting in MathML. This is necessary if you need to display numbers or a certain number of figures or want to avoid `float`-related rounding errors. The `printedVariable` element provides a means for doing this elsewhere. It would be useful to have an expression that behaves exactly the same way as `printedVariable` but instead generates a `string` value. This could then be assigned to a variable and substituted inside MathML.
* Authors generally don't understand how `float` is implemented and are making lots of mistakes because of this. For example, some authors have believes the `roundTo` expression is a means of formatting numbers, which it is not. All it is doing is picking another `float` satisfying the given criteria; this still has to be formatted if it's going to be shown to the candidate.
* The spec often fails to describe what should happen with the special float numbers NaN, Infinity and -Infinity.
* The `divide` operator explicitly says that NULL should be returned if the division yields the value infinity. Should the other arithmetic operators do the same in the cases of overflow?
* There are a number of number-related conversion & overflow cases that should be clarified or at least mentioned, as many authors will be unaware of these concepts. For example, the range of integral `float`s is larger than the range of integers, and the expressions involving decimal places only work within the range of the `float` type.
* A meta-comment to the above points is that it might have been useful to have an *exact* numeric type.
* The collection of expressions for manipulating `string`s would benefit from being a bit richer. This would make templated language questions easier to produce.