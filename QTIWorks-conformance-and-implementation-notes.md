## 4. Items

The `assessmentItem` class is fairly well implemented in QTIWorks right up to the level of rendering and delivery.

The `itemSessionControl` class is partly implemented in the base `qtiworks-jqtiplus` module, but needs refactored. This is only really used for delivering items within tests.

QTIWorks supports the delivery of single `assessmentItem`s, using the notion of an _item delivery_ to configure aspects of the process, which features some concepts from the `itemSessionControl` class (normally only used in test delivery) as well as a number of other options.

## 5. Item Variables

* QTIWorks supports all three classes of Item Variables.
* All combinations of `baseType` and `cardinality` are implemented. 
   * The base `qtiworks-jqtiplus` module implements the` file` type quite sparsely and fills in the details within the `qtiworks-engine` code module. If you are using JQTI+ for your own projects then you will need to do a bit of work to fill in these details to suit yourself.)

### 5.1. Response Variables

This is all fully implemented. Note that `correctResponse` may not be useful in some types of questions.

#### 5.1.1. Built-in Response Variables

These are all supported.

However note that the management of duration is currently not fully implemented in the QTIWorks engine.

### 5.2. Outcome Variables

Fully implemented with the following caveats and clarifications:

* The `interpretation` and `longInterpretation` attributes are implemented but never used.
* The word _positive_ in the context of `normalMaximum` is assumed to be strictly greater than zero, including the legal float value +0.

## 6. Content Model

This is fully implemented, subject to the following notes and clarifications:

* The `base` attribute on the `flow` abstract class is supported but not used. This property is renamed as `baseUri` in the `qtiworks-jqtiplus` code module in order to avoid a clash with a property of the same name in the `stringInteraction` abstract class. Reading and writing of this property from XML prefixes this element to put it in the XML namespace.
* The expansion of template variables in `param` is not currently implemented.

### 6.3. MathML

MathML is supported subject to the following notes:

* The only validation performed on MathML is schema validation.
* Rendering of content MathML is not currently supported. We will most likely use the simplest implementation, which is to perform a Content MathML to Presentation MathML transform. This works OK but provides no control over notations used. The results should be acceptable in UK contexts.

### 6.4. Variable Content

This is supported subject to the following notes:

* the `view` attribute is not currently used in item delivery.
* the `use` attribute on `rubricBlock` is not presently supported.
* the current implementation of `printedVariable` is deficient and needs updated to support all format types and the new attributes added since draft 2.

### 6.5. Formatting Items With Stylesheets

The `stylesheet` class is implemented but only supported at item level as far as rendering goes. There are currently no plans to support it within a `rubricBlock`.

## 7. Interactions

All interactions are supported, though a few are not implemented (as far as delivery and rendering goes) and many of the graphic ones have rather dated implementations. Further details:

* The `orientation` attribute is not implemented anywhere yet.
* The `placeholderText` attribute of `stringInteraction` is never used in rendering.
* The `textFormat` atribute of `extendedTextInteraction` is never used in rendering.
* Various `min` attributes are fully supported but never form part of the candidate's interactions with the resulting entry widget while interacting: `associationInteraction`, `hotspotInteraction`, `matchInteraction`, `selectPointInteraction`.
* The new `minAssociates` attribute of `graphicAssocationInteraction` is not currently implemented at all.
* Neither `mediaInteraction` and `drawingInteraction` are supported at the rendering & deliver layer (i.e. within the `qtiworks-engine` code module) and there are currently no plans to implement these. Volunteers for adding functionality for these are welcome!
* The following interactions are rendered using rather old-fashioned Java applets, which could all do with replacement:
 * `associateInteraction`
 * `graphicAssociateInteraction`
 * `graphicGapMatchInteraction`
 * `graphicOrderInteraction`
 * `hostspotInteraction`
 * `positionObjectInteraction`
 * `selectPointInteraction`
* The following interactions have rather dated rendering and could do with updating:
 * `matchInteraction`
 * `gapMatchInteraction`
