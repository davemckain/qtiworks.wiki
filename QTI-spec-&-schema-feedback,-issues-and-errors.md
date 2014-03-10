## Minor Errors

* The `value` class refers to an associated class called `ordinaryStatistic` that appears to have existed in QTI 2.0 but does not feature anywhere in QTI 2.1. This should probably be removed.
* Similarly `mapping` refers to `categorizedStatistic`, which is not mentioned anywhere else.
* Description of `preCondition` says "A preCondition is a simple expression attached to an assessmentSection or assessmentItemRef", but it may also be attached to a `testPart`.

## Corner Cases

* Instances of ``branchRule`` that branch to items or sections are supposed to branch forwards within the current ``testPart``. If the target of the branch is in scope of a ``selection`` or ``ordering``, then it is impossible to guarantee that there will be a viable target to branch to. In QTIWorks, we issue a validation warning to this effect if the branch target is in scope of selection/ordering. At run time, we will attempt to branch to the first matching item/section after the current one within the current testPart. If there is no match, we will issue a runtime warning and effectively skip the branchRule in this case.
* The `float` and `stringInteraction` classes both define different attributes called `base`, which causes a clash.

## Suggested spec alterations

* The content of section 10.2 is now arguably in the wrong place.
* In the definition of `testFeedback` in section 13, it may be worth clarifying that `during` access is effectively useless in simultaneous submission mode. It may also be worth clarifying the sentence "directly following outcome processing (during the test) or at the end of the testPart ..." as both options actually amount to the same thing in simultaneous mode. QTIWorks has chosen to ignore `during` feedback when in simultaneous mode. 

## Other comments

* There is no way to control the formatting of `float` values when substituting in MathML. This is necessary if you want to display numbers or a certain number of figures or want to avoid `float`-related rounding errors. The `printedVariable` element provides a means for doing this outside MathML. It might be useful to have an expression that behaves exactly the same way as `printedVariable` but instead returns a `string` value. This could then be assigned to a variable and substituted inside MathML.
* Authors generally don't understand the intricacies of how `float` is implemented and mistakenly believe that they are exact decimal representations, and are consequently making lots of mistakes because of this. For example, people expect the `roundTo` expression to be a useful way of formatting numbers to a particular precision, but it doesn't work like that at all. All it is doing is picking another `float` satisfying the given criteria; this still has to be formatted before it is shown to the candidate.
* The spec often fails to describe what should happen with the special float numbers NaN, Infinity and -Infinity.
* The `divide` operator explicitly says that NULL should be returned if the division yields the value infinity. Should the other arithmetic operators do the same in the cases of overflow?
* There are a number of number-related conversion & overflow cases that should be clarified or at least mentioned, as many authors will be unaware of these concepts. For example, the range of integer-valued `float`s is larger than the range of `integer`s, and the expressions involving decimal places only work within the range of the `float` type.
* A meta-comment to the above points is that it might have been useful to have an *exact* numeric type.
* The collection of expressions for manipulating `string`s would benefit from being a bit richer. This would make templated _language_ questions (e.g. conjugation of regular weak German verbs) easier to produce.