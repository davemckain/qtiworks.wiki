## Minor Errors

* The `value` class refers to an associated class called `ordinaryStatistic` that appears to have existed in QTI 2.0 but does not feature anywhere in QTI 2.1. This should probably be removed.
* Similarly `mapping` refers to `categorizedStatistic`, which is not mentioned anywhere else.
* Description of `preCondition` says "A preCondition is a simple expression attached to an assessmentSection or assessmentItemRef", but it may also be attached to a `testPart`.

## Corner Cases

* The result of `branchRule` is supposed to be the identifier of an item, section or part. In a more complex test with selection (and replacement), there could be zero or multiple possible matches for a given identifier (except in the case of test parts), which makes branching either impossible or ambiguous. Ordering also makes it difficult to ensure that branching will always go forwards.
* The `float` and `stringInteraction` classes both define different attributes called `base`, which causes a clash.

## Suggested spec alterations

* The content of section 10.2 is now arguably in the wrong place.
* In the definition of `testFeedback` in section 13, it may be worth clarifying that `during` access is effectively useless in simultaneous submission mode. It may also be worth clarifying the sentence "directly following outcome processing (during the test) or at the end of the testPart ..." as both options actually amount to the same thing in simultaneous mode. QTIWorks has chosen to ignore `during` feedback when in simultaneous mode. 

## Other comments

* There is no way to control the formatting of `float` values when substituting in MathML. This is necessary if you need to display numbers or a certain number of figures or want to avoid `float`-related rounding errors. The `printedVariable` element provides a means for doing this elsewhere. It would be useful to have an expression that behaves exactly the same way as `printedVariable` but instead generates a `string` value. This could then be assigned to a variable and substituted inside MathML.
* Authors generally don't understand the intricacies of how `float` is implemented and mistakenly believe that they are decimal representations, and are consequently making lots of mistakes because of this. For example, some authors have believes the `roundTo` expression is a means of formatting numbers, which it is not. All it is doing is picking another `float` satisfying the given criteria; this still has to be formatted if it's going to be shown to the candidate.
* The spec often fails to describe what should happen with the special float numbers NaN, Infinity and -Infinity.
* The `divide` operator explicitly says that NULL should be returned if the division yields the value infinity. Should the other arithmetic operators do the same in the cases of overflow?
* There are a number of number-related conversion & overflow cases that should be clarified or at least mentioned, as many authors will be unaware of these concepts. For example, the range of integral `float`s is larger than the range of integers, and the expressions involving decimal places only work within the range of the `float` type.
* A meta-comment to the above points is that it might have been useful to have an *exact* numeric type.
* The collection of expressions for manipulating `string`s would benefit from being a bit richer. This would make templated _language_ questions (e.g. conjugation of regular weak German verbs) easier to produce.