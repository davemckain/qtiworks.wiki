## 4. Items

The `assessmentItem` class is fairly well implemented in QTIWorks right up to the level of rendering and delivery.

QTIWorks supports the delivery of single `assessmentItem`s, using the notion of an _item delivery_ to configure aspects of the process, which features some concepts from the `itemSessionControl` class (normally only used in test delivery) as well as a number of other options.

## 5. Item Variables

* QTIWorks supports all three classes of Item Variables.
* All combinations of `baseType` and `cardinality` are implemented. 
 * The base `qtiworks-jqtiplus` module implements the` file` type quite sparsely and fills in the details within the `qtiworks-engine` code module. If you are using JQTI+ for your own projects then you will need to do a bit of work to fill in these details to suit yourself.)

### 5.1. Response Variables

This is all fully implemented. Note that `correctResponse` may not be useful in some types of questions.

#### 5.1.1. Built-in Response Variables

These are all supported.

(!) However note that managing duration is currently not full implemented in the QTIWorks engine.

### 5.2. Outcome Variables

Fully implemented with the following caveats:

* The `interpration` and `longInterpretation` attributes are implemented but never used.
* The word _positive_ in the context of `normalMaximum` is assumed to be strictly greater than zero, including the legal float value +0.