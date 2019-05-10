## Zephyr generators explained

###
### Guide

 ![](data:image/*;base64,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)

Table of Contents

1        Pattern        2

1.1        Settings        2

1.1.1        Element dependencies        2

1.1.2        Special functions        2

1.1.3        Metadata injection        2

1.2        Triggers        3

1.3        Outputs        3

2        Visibility        3

2.1        Settings        4

2.2        Triggers        4

2.3        Outputs        4

3        HTTP        4

4        Hook        4

4.1        Settings        5

4.2        Inputs        5

4.3        Outputs        5

5        Appendices        6

5.1        Terms &amp; Abbreviations        6

5.2        Special information        6



1. 1Pattern

| Field | Value | Information |
| --- | --- | --- |
| Generator ID | Automatic | _A unique id for the generator, used internaly to keep track of dependencies between generators._ |
| Generator type | Pattern | _Specifies what kind of generator it is, diffrent types performs diffrent tasks._ |
| Settings |   | _Contains specific settings for the selected generator._See the Settings section. |
| Triggers |   | _Determines which elements that should be used as triggers for the generator._See the Triggers section. |
| Outputs |   | _Determines which elements that should be used as outputs for the generator._See the Outputs section. |
| Active | On | _Determines if the generator is active or not, if its not then the generator wont be triggered even if the specified elements values is changed._ |

1.
  1. 1.1Settings

| Field | Value | Information |
| --- | --- | --- |
| Pattern |   |

_#
[ANNOTATION:

BY &#39;John Aage Andersen&#39;
ON &#39;2019-04-05T16:25:00&#39;JAA
NOTE: &#39;This is not understandable!&#39;]__Respects the rules for element dependencies, special functions and metadata injection._
 |

1.
  1.
    1. 1.1.1Element dependencies

By specifying an element id within curly brackets you will create a element dependency. This will automatically add the element as an input/trigger for the generator and when the generator is triggered the elements value will be injected into the pattern.

In other words you can return advanced patterns such as &#39;{firstname} {lastname}&#39;.

1.
  1.
    1. 1.1.2Special functions

After an generator has generated its value it is possible to apply special functions to the value, ex: uppercase({elementid}).

Available functions:

- uppercase(), upper(), uc()
- lowercase(), lower(), lc()
- trim()

1.
  1.
    1. 1.1.3Metadata injection

Metadata injection is used to retrive info about the logged in user and inject it into the generators result.

Available metadata:

- {user.id}
- {user.name}
- {user.email}
- {user.picture}
- {user.language}

1.
  1. 1.2Triggers

Mark the elements that should be used as triggers for the generator. If an marked elements value is changed then this generator will be triggered as long as the value is valid.

A list of elements from the form is presented as possible triggers.

 ![](data:image/*;base64,183GmgAAAAAAAIoAwgBYAgAAAAABVQEACQAAA4wEAAACAAwEAAAAABQAAAAmBg8AHgD/////BAAUAAAAV29yZA4ATWljcm9zb2Z0IFdvcmQFAAAACwIAAAAABQAAAAwCwgCKAA0AAAD7AgAAAAAAAAAAAAAAAAAAAAAAAQAMBAAAAC0BAAAEAAAAAgEBABUAAAD7Aq3/AAAAAAAAkAEAAAAABEAAElRpbWVzIE5ldyBSb21hbgBo7gQAAAAtAQEABAAAAAIBAQAQAAAAJgYPABYA/////wAA+P////////+FAAAAwwAAAAQAAAAHAQQADAQAAEMPIADMAAAAIwAZAAAAAADCAIsAAAD5/ygAAAAZAAAAIwAAAAEACAAAAAAA1AMAAK0QAACrEAAAAAEAAAABAAAAAAAAMwAAAGYAAACAAAAAmQAAAMwAAAD/AAAAAAAzADMAMwBmADMAmQAzAMwAMwAAAGYAMwBmAGYAZgCZAGYAzABmAP8AZgAAAIAAgACAAAAAmQAzAJkAZgCZAJkAmQDMAJkA/wCZACEApQAAAMwAMwDMAGYAzACZAMwAzADMAP8AzACTANYAAAD/ADMA/wBmAP8AmQD/AMwA/wD/AP8ABAQEAAgICAAMDAwAERERABYWFgAcHBwAIiIiACkpKQAAMwAAMzMAAGYzAACZMwAAzDMAAAAzMwAzMzMAZjMzAJkzMwDMMzMA/zMzAAAzZgAzM2YAZjNmAJkzZgDMM2YA/zNmAAAzmQAzM5kAZjOZAJkzmQDMM5kA/zOZAAAzzAAzM8wAZjPMAJkzzADMM8wA/zPMAAAz/wAzM/8AZjP/AJkz/wDMM/8A/zP/ADk5OQBCQkIATU1NAFBQ/wBVVVUAX19fAABmAAAzZgAAZmYAAJlmAADMZgAA/2YAAABmMwAzZjMAZmYzAJlmMwDMZjMA/2YzAABmZgAzZmYAZmZmAJlmZgDMZmYA/2ZmAABmmQAzZpkAZmaZAJlmmQDMZpkA/2aZAABmzAAzZswAZmbMAJlmzADMZswA/2bMAABm/wAzZv8AZmb/AJlm/wDMZv8A/2b/AHd3dwCAfP8AAIAAAICAAAAAgIAAgICAAIaGhgCWlpYAAJkAADOZAABmmQAAmZkAAMyZAAD/mQAAAJkzADOZMwBmmTMAmZkzAMyZMwD/mTMAAJlmADOZZgBmmWYAmZlmAMyZZgD/mWYAAJmZADOZmQBmmZkAmZmZAMyZmQD/mZkAAJnMADOZzABmmcwAmZnMAMyZzAD/mcwAAJn/ADOZ/wBmmf8AmZn/AMyZ/wD/mf8ApKCgAJCprQCysrIAwMDAAPDKpgDLy8sAAMwAADPMAABmzAAAmcwAAMzMAAD/zAAAAMwzADPMMwBmzDMAmcwzAMzMMwD/zDMAAMxmADPMZgBmzGYAmcxmAMzMZgD/zGYAAMyZADPMmQBmzJkAmcyZAMzMmQD/zJkAAMzMADPMzABmzMwAmczMAMzMzAD/zMwAAMz/ADPM/wBmzP8Amcz/AMzM/wD/zP8AxtbvANfX1wDA3MAA3d3dAOPj4wDW5+cA6urqAP/szADx8fEA+Pj4APD7/wAA/wAAZv8AAJn/AADM/wAA//8AADP/MwBm/zMAmf8zAMz/MwD//zMAAP9mADP/ZgBm/2YAmf9mAMz/ZgD//2YAAP+ZADP/mQBm/5kAmf+ZAMz/mQD//5kAAP/MADP/zABm/8wAmf/MAMz/zAD//8wAAP//ADP//wBm//8Amf//AMz//wD///8A/////////////////////////////////wAwAP///////////////6zL/////////////////////////////////6yDfcv/////////////AAAA/////////////8t9g4ODy////////////zgAAP///////////6yDg1RUfYPL//////////8AAAD//////////8uDgzZXV1SDg6z/////////AAAA/////////6yDgzZXy6xUVIODy////////wAAAP///////6yDgy5ny9bWy1dUg4Os//////8AAAD//////6yDgzZXy9bW1tbLVzaDg8v/////AAAA/////8uDgzZny9tnNjZ91stXVIODrP///2Z/MP///6yDgzZXy9ZnAAAAK33WrFRUg4PL//+0SKX//8uDfTZny8uaZ5qag1QrfdbLV1SDg6z/AYwA/8uDgzZny8vWq6yDVDZnVGfWy8tXVIODywAAAP/WgzZny8vWrINng5p9Zy4umtbLrFdUmtYAAAD//1dXy8vWy5qsrH1XVGd9VFfW1tasVGf/KAAA/2dny8vW1tasZ2dXVFRUVy5n1svW1qxngwAAAP+smsvWy9bWZzY2fausZy4uV9bWy9asV6sAAAD//8uay9bWfVSDq8vW1qysfVSD1tasVKv/AAAA////1prL1jZUrNbb1tvb26wuV9urVKz//zrhAP/////LrINXg8vW2//b29vLfVd9Z6z///8AAAD//////302fcvb29v//9vW28uDK1f/////AAAA//////8ufcvW29vb///b29vWrFRX/////wAAAP/////LfazW29bb///b/9vW28t9Nsv///8AAAD/////msvW29vb29vb29vb29vWrFRX////AAAA/////4PL1tvb2//b29vb29vb26xXVP///wAAAP////+a1tv/////////29vb29bLVFf///8FAAD/////g6zb///////////b29vbrDZX////7////////6ys2//////////b29vb26w2g////wAAAP//////g8v//////////9vb29aaV/////8AAAD//////6us1v///////9vb29vbg33/////AQAA////////q6zW////////29vWfX3//////wAAAP////////+srNbW29vb29bWq8v///////8AAAD//////////6x9rMvWy8urg6z/////////E+EA/////////////8t9g4ODy////////////4DkAP////////////////////////////////////8EAAAABwEBAAgAAAAmBg8ABgD/////AQAEAAAALQEAAAMAAAAAAA==)
 This is one of the reason to give the form elements a good descriptive name.

1.
  1. 1.3Outputs

Mark the elements that should be used as outputs for the generator. When the generator has generated its value these elements will be updated with the generated value.

A list of elements from the form is presented as possible outputs.

 ![](data:image/*;base64,183GmgAAAAAAAIoAwgBYAgAAAAABVQEACQAAA4wEAAACAAwEAAAAABQAAAAmBg8AHgD/////BAAUAAAAV29yZA4ATWljcm9zb2Z0IFdvcmQFAAAACwIAAAAABQAAAAwCwgCKAA0AAAD7AgAAAAAAAAAAAAAAAAAAAAAAAQAMBAAAAC0BAAAEAAAAAgEBABUAAAD7Aq3/AAAAAAAAkAEAAAAABEAAElRpbWVzIE5ldyBSb21hbgBo7gQAAAAtAQEABAAAAAIBAQAQAAAAJgYPABYA/////wAA+P////////+FAAAAwwAAAAQAAAAHAQQADAQAAEMPIADMAAAAIwAZAAAAAADCAIsAAAD5/ygAAAAZAAAAIwAAAAEACAAAAAAA1AMAAK0QAACrEAAAAAEAAAABAAAAAAAAMwAAAGYAAACAAAAAmQAAAMwAAAD/AAAAAAAzADMAMwBmADMAmQAzAMwAMwAAAGYAMwBmAGYAZgCZAGYAzABmAP8AZgAAAIAAgACAAAAAmQAzAJkAZgCZAJkAmQDMAJkA/wCZACEApQAAAMwAMwDMAGYAzACZAMwAzADMAP8AzACTANYAAAD/ADMA/wBmAP8AmQD/AMwA/wD/AP8ABAQEAAgICAAMDAwAERERABYWFgAcHBwAIiIiACkpKQAAMwAAMzMAAGYzAACZMwAAzDMAAAAzMwAzMzMAZjMzAJkzMwDMMzMA/zMzAAAzZgAzM2YAZjNmAJkzZgDMM2YA/zNmAAAzmQAzM5kAZjOZAJkzmQDMM5kA/zOZAAAzzAAzM8wAZjPMAJkzzADMM8wA/zPMAAAz/wAzM/8AZjP/AJkz/wDMM/8A/zP/ADk5OQBCQkIATU1NAFBQ/wBVVVUAX19fAABmAAAzZgAAZmYAAJlmAADMZgAA/2YAAABmMwAzZjMAZmYzAJlmMwDMZjMA/2YzAABmZgAzZmYAZmZmAJlmZgDMZmYA/2ZmAABmmQAzZpkAZmaZAJlmmQDMZpkA/2aZAABmzAAzZswAZmbMAJlmzADMZswA/2bMAABm/wAzZv8AZmb/AJlm/wDMZv8A/2b/AHd3dwCAfP8AAIAAAICAAAAAgIAAgICAAIaGhgCWlpYAAJkAADOZAABmmQAAmZkAAMyZAAD/mQAAAJkzADOZMwBmmTMAmZkzAMyZMwD/mTMAAJlmADOZZgBmmWYAmZlmAMyZZgD/mWYAAJmZADOZmQBmmZkAmZmZAMyZmQD/mZkAAJnMADOZzABmmcwAmZnMAMyZzAD/mcwAAJn/ADOZ/wBmmf8AmZn/AMyZ/wD/mf8ApKCgAJCprQCysrIAwMDAAPDKpgDLy8sAAMwAADPMAABmzAAAmcwAAMzMAAD/zAAAAMwzADPMMwBmzDMAmcwzAMzMMwD/zDMAAMxmADPMZgBmzGYAmcxmAMzMZgD/zGYAAMyZADPMmQBmzJkAmcyZAMzMmQD/zJkAAMzMADPMzABmzMwAmczMAMzMzAD/zMwAAMz/ADPM/wBmzP8Amcz/AMzM/wD/zP8AxtbvANfX1wDA3MAA3d3dAOPj4wDW5+cA6urqAP/szADx8fEA+Pj4APD7/wAA/wAAZv8AAJn/AADM/wAA//8AADP/MwBm/zMAmf8zAMz/MwD//zMAAP9mADP/ZgBm/2YAmf9mAMz/ZgD//2YAAP+ZADP/mQBm/5kAmf+ZAMz/mQD//5kAAP/MADP/zABm/8wAmf/MAMz/zAD//8wAAP//ADP//wBm//8Amf//AMz//wD///8A/////////////////////////////////wAwAP///////////////6zL/////////////////////////////////6yDfcv/////////////AAAA/////////////8t9g4ODy////////////zgAAP///////////6yDg1RUfYPL//////////8AAAD//////////8uDgzZXV1SDg6z/////////AAAA/////////6yDgzZXy6xUVIODy////////wAAAP///////6yDgy5ny9bWy1dUg4Os//////8AAAD//////6yDgzZXy9bW1tbLVzaDg8v/////AAAA/////8uDgzZny9tnNjZ91stXVIODrP///2Z/MP///6yDgzZXy9ZnAAAAK33WrFRUg4PL//+0SKX//8uDfTZny8uaZ5qag1QrfdbLV1SDg6z/AYwA/8uDgzZny8vWq6yDVDZnVGfWy8tXVIODywAAAP/WgzZny8vWrINng5p9Zy4umtbLrFdUmtYAAAD//1dXy8vWy5qsrH1XVGd9VFfW1tasVGf/KAAA/2dny8vW1tasZ2dXVFRUVy5n1svW1qxngwAAAP+smsvWy9bWZzY2fausZy4uV9bWy9asV6sAAAD//8uay9bWfVSDq8vW1qysfVSD1tasVKv/AAAA////1prL1jZUrNbb1tvb26wuV9urVKz//zrhAP/////LrINXg8vW2//b29vLfVd9Z6z///8AAAD//////302fcvb29v//9vW28uDK1f/////AAAA//////8ufcvW29vb///b29vWrFRX/////wAAAP/////LfazW29bb///b/9vW28t9Nsv///8AAAD/////msvW29vb29vb29vb29vWrFRX////AAAA/////4PL1tvb2//b29vb29vb26xXVP///wAAAP////+a1tv/////////29vb29bLVFf///8FAAD/////g6zb///////////b29vbrDZX////7////////6ys2//////////b29vb26w2g////wAAAP//////g8v//////////9vb29aaV/////8AAAD//////6us1v///////9vb29vbg33/////AQAA////////q6zW////////29vWfX3//////wAAAP////////+srNbW29vb29bWq8v///////8AAAD//////////6x9rMvWy8urg6z/////////E+EA/////////////8t9g4ODy////////////4DkAP////////////////////////////////////8EAAAABwEBAAgAAAAmBg8ABgD/////AQAEAAAALQEAAAMAAAAAAA==)
 This is one of the reason to give the form elements a good descriptive name.

1. 2Visibility

| Field | Value | Information |
| --- | --- | --- |
| Generator ID | Automatic | _A unique id for the generator, used internaly to keep track of dependencies between generators._ |
| Generator type | Visibility | _Specifies what kind of generator it is, diffrent types performs diffrent tasks._ |
| Settings |   | _Contains specific settings for the selected generator._See the Settings section. |
| Triggers |   | _Determines which elements that should be used as triggers for the generator._See the Triggers section. |
| Outputs |   | _Determines which elements that should be used as outputs for the generator._See the Outputs section. |
| Active | On | _Determines if the generator is active or not, if its not then the generator wont be triggered even if the specified elements values is changed._ |

1.
  1. 2.1Settings

| Field | Value | Information |
| --- | --- | --- |
| Regular expression | \&lt;value\&gt; | _Specified as an regular expression, respects the rules for element dependencies, special functions and metadata injection. If the regular expression holds for the pattern specified below, the element(s)_ **[Outputs]** _are visible, hidden otherwise._There are implicit flags set already, case insensitive, global scope.No normal regular expression can be used. |
| Pattern | {dropdown} |

_#
[ANNOTATION:

BY &#39;John Aage Andersen&#39;
ON &#39;2019-04-05T16:25:00&#39;JAA
NOTE: &#39;This is not understandable!&#39;]__Respects the rules for element dependencies, special functions and metadata injection._
The pattern will resolve to the value of the {dropdown} element. |

1.
  1. 2.2Triggers

Mark the elements that should be used as triggers for the generator. If an marked elements value is changed then this generator will be triggered as long as the value is valid.

A list of elements from the form is presented as possible triggers.

 ![](data:image/*;base64,183GmgAAAAAAAIoAwgBYAgAAAAABVQEACQAAA4wEAAACAAwEAAAAABQAAAAmBg8AHgD/////BAAUAAAAV29yZA4ATWljcm9zb2Z0IFdvcmQFAAAACwIAAAAABQAAAAwCwgCKAA0AAAD7AgAAAAAAAAAAAAAAAAAAAAAAAQAMBAAAAC0BAAAEAAAAAgEBABUAAAD7Aq3/AAAAAAAAkAEAAAAABEAAElRpbWVzIE5ldyBSb21hbgBo7gQAAAAtAQEABAAAAAIBAQAQAAAAJgYPABYA/////wAA+P////////+FAAAAwwAAAAQAAAAHAQQADAQAAEMPIADMAAAAIwAZAAAAAADCAIsAAAD5/ygAAAAZAAAAIwAAAAEACAAAAAAA1AMAAK0QAACrEAAAAAEAAAABAAAAAAAAMwAAAGYAAACAAAAAmQAAAMwAAAD/AAAAAAAzADMAMwBmADMAmQAzAMwAMwAAAGYAMwBmAGYAZgCZAGYAzABmAP8AZgAAAIAAgACAAAAAmQAzAJkAZgCZAJkAmQDMAJkA/wCZACEApQAAAMwAMwDMAGYAzACZAMwAzADMAP8AzACTANYAAAD/ADMA/wBmAP8AmQD/AMwA/wD/AP8ABAQEAAgICAAMDAwAERERABYWFgAcHBwAIiIiACkpKQAAMwAAMzMAAGYzAACZMwAAzDMAAAAzMwAzMzMAZjMzAJkzMwDMMzMA/zMzAAAzZgAzM2YAZjNmAJkzZgDMM2YA/zNmAAAzmQAzM5kAZjOZAJkzmQDMM5kA/zOZAAAzzAAzM8wAZjPMAJkzzADMM8wA/zPMAAAz/wAzM/8AZjP/AJkz/wDMM/8A/zP/ADk5OQBCQkIATU1NAFBQ/wBVVVUAX19fAABmAAAzZgAAZmYAAJlmAADMZgAA/2YAAABmMwAzZjMAZmYzAJlmMwDMZjMA/2YzAABmZgAzZmYAZmZmAJlmZgDMZmYA/2ZmAABmmQAzZpkAZmaZAJlmmQDMZpkA/2aZAABmzAAzZswAZmbMAJlmzADMZswA/2bMAABm/wAzZv8AZmb/AJlm/wDMZv8A/2b/AHd3dwCAfP8AAIAAAICAAAAAgIAAgICAAIaGhgCWlpYAAJkAADOZAABmmQAAmZkAAMyZAAD/mQAAAJkzADOZMwBmmTMAmZkzAMyZMwD/mTMAAJlmADOZZgBmmWYAmZlmAMyZZgD/mWYAAJmZADOZmQBmmZkAmZmZAMyZmQD/mZkAAJnMADOZzABmmcwAmZnMAMyZzAD/mcwAAJn/ADOZ/wBmmf8AmZn/AMyZ/wD/mf8ApKCgAJCprQCysrIAwMDAAPDKpgDLy8sAAMwAADPMAABmzAAAmcwAAMzMAAD/zAAAAMwzADPMMwBmzDMAmcwzAMzMMwD/zDMAAMxmADPMZgBmzGYAmcxmAMzMZgD/zGYAAMyZADPMmQBmzJkAmcyZAMzMmQD/zJkAAMzMADPMzABmzMwAmczMAMzMzAD/zMwAAMz/ADPM/wBmzP8Amcz/AMzM/wD/zP8AxtbvANfX1wDA3MAA3d3dAOPj4wDW5+cA6urqAP/szADx8fEA+Pj4APD7/wAA/wAAZv8AAJn/AADM/wAA//8AADP/MwBm/zMAmf8zAMz/MwD//zMAAP9mADP/ZgBm/2YAmf9mAMz/ZgD//2YAAP+ZADP/mQBm/5kAmf+ZAMz/mQD//5kAAP/MADP/zABm/8wAmf/MAMz/zAD//8wAAP//ADP//wBm//8Amf//AMz//wD///8A/////////////////////////////////wAwAP///////////////6zL/////////////////////////////////6yDfcv/////////////AAAA/////////////8t9g4ODy////////////zgAAP///////////6yDg1RUfYPL//////////8AAAD//////////8uDgzZXV1SDg6z/////////AAAA/////////6yDgzZXy6xUVIODy////////wAAAP///////6yDgy5ny9bWy1dUg4Os//////8AAAD//////6yDgzZXy9bW1tbLVzaDg8v/////AAAA/////8uDgzZny9tnNjZ91stXVIODrP///2Z/MP///6yDgzZXy9ZnAAAAK33WrFRUg4PL//+0SKX//8uDfTZny8uaZ5qag1QrfdbLV1SDg6z/AYwA/8uDgzZny8vWq6yDVDZnVGfWy8tXVIODywAAAP/WgzZny8vWrINng5p9Zy4umtbLrFdUmtYAAAD//1dXy8vWy5qsrH1XVGd9VFfW1tasVGf/KAAA/2dny8vW1tasZ2dXVFRUVy5n1svW1qxngwAAAP+smsvWy9bWZzY2fausZy4uV9bWy9asV6sAAAD//8uay9bWfVSDq8vW1qysfVSD1tasVKv/AAAA////1prL1jZUrNbb1tvb26wuV9urVKz//zrhAP/////LrINXg8vW2//b29vLfVd9Z6z///8AAAD//////302fcvb29v//9vW28uDK1f/////AAAA//////8ufcvW29vb///b29vWrFRX/////wAAAP/////LfazW29bb///b/9vW28t9Nsv///8AAAD/////msvW29vb29vb29vb29vWrFRX////AAAA/////4PL1tvb2//b29vb29vb26xXVP///wAAAP////+a1tv/////////29vb29bLVFf///8FAAD/////g6zb///////////b29vbrDZX////7////////6ys2//////////b29vb26w2g////wAAAP//////g8v//////////9vb29aaV/////8AAAD//////6us1v///////9vb29vbg33/////AQAA////////q6zW////////29vWfX3//////wAAAP////////+srNbW29vb29bWq8v///////8AAAD//////////6x9rMvWy8urg6z/////////E+EA/////////////8t9g4ODy////////////4DkAP////////////////////////////////////8EAAAABwEBAAgAAAAmBg8ABgD/////AQAEAAAALQEAAAMAAAAAAA==)
 This is one of the reason to give the form elements a good descriptive name.

1.
  1. 2.3Outputs

Mark the elements that should be used as outputs for the generator. When the generator has generated its value these elements will be updated with the generated value.

A list of elements from the form is presented as possible outputs.

 ![](data:image/*;base64,183GmgAAAAAAAIoAwgBYAgAAAAABVQEACQAAA4wEAAACAAwEAAAAABQAAAAmBg8AHgD/////BAAUAAAAV29yZA4ATWljcm9zb2Z0IFdvcmQFAAAACwIAAAAABQAAAAwCwgCKAA0AAAD7AgAAAAAAAAAAAAAAAAAAAAAAAQAMBAAAAC0BAAAEAAAAAgEBABUAAAD7Aq3/AAAAAAAAkAEAAAAABEAAElRpbWVzIE5ldyBSb21hbgBo7gQAAAAtAQEABAAAAAIBAQAQAAAAJgYPABYA/////wAA+P////////+FAAAAwwAAAAQAAAAHAQQADAQAAEMPIADMAAAAIwAZAAAAAADCAIsAAAD5/ygAAAAZAAAAIwAAAAEACAAAAAAA1AMAAK0QAACrEAAAAAEAAAABAAAAAAAAMwAAAGYAAACAAAAAmQAAAMwAAAD/AAAAAAAzADMAMwBmADMAmQAzAMwAMwAAAGYAMwBmAGYAZgCZAGYAzABmAP8AZgAAAIAAgACAAAAAmQAzAJkAZgCZAJkAmQDMAJkA/wCZACEApQAAAMwAMwDMAGYAzACZAMwAzADMAP8AzACTANYAAAD/ADMA/wBmAP8AmQD/AMwA/wD/AP8ABAQEAAgICAAMDAwAERERABYWFgAcHBwAIiIiACkpKQAAMwAAMzMAAGYzAACZMwAAzDMAAAAzMwAzMzMAZjMzAJkzMwDMMzMA/zMzAAAzZgAzM2YAZjNmAJkzZgDMM2YA/zNmAAAzmQAzM5kAZjOZAJkzmQDMM5kA/zOZAAAzzAAzM8wAZjPMAJkzzADMM8wA/zPMAAAz/wAzM/8AZjP/AJkz/wDMM/8A/zP/ADk5OQBCQkIATU1NAFBQ/wBVVVUAX19fAABmAAAzZgAAZmYAAJlmAADMZgAA/2YAAABmMwAzZjMAZmYzAJlmMwDMZjMA/2YzAABmZgAzZmYAZmZmAJlmZgDMZmYA/2ZmAABmmQAzZpkAZmaZAJlmmQDMZpkA/2aZAABmzAAzZswAZmbMAJlmzADMZswA/2bMAABm/wAzZv8AZmb/AJlm/wDMZv8A/2b/AHd3dwCAfP8AAIAAAICAAAAAgIAAgICAAIaGhgCWlpYAAJkAADOZAABmmQAAmZkAAMyZAAD/mQAAAJkzADOZMwBmmTMAmZkzAMyZMwD/mTMAAJlmADOZZgBmmWYAmZlmAMyZZgD/mWYAAJmZADOZmQBmmZkAmZmZAMyZmQD/mZkAAJnMADOZzABmmcwAmZnMAMyZzAD/mcwAAJn/ADOZ/wBmmf8AmZn/AMyZ/wD/mf8ApKCgAJCprQCysrIAwMDAAPDKpgDLy8sAAMwAADPMAABmzAAAmcwAAMzMAAD/zAAAAMwzADPMMwBmzDMAmcwzAMzMMwD/zDMAAMxmADPMZgBmzGYAmcxmAMzMZgD/zGYAAMyZADPMmQBmzJkAmcyZAMzMmQD/zJkAAMzMADPMzABmzMwAmczMAMzMzAD/zMwAAMz/ADPM/wBmzP8Amcz/AMzM/wD/zP8AxtbvANfX1wDA3MAA3d3dAOPj4wDW5+cA6urqAP/szADx8fEA+Pj4APD7/wAA/wAAZv8AAJn/AADM/wAA//8AADP/MwBm/zMAmf8zAMz/MwD//zMAAP9mADP/ZgBm/2YAmf9mAMz/ZgD//2YAAP+ZADP/mQBm/5kAmf+ZAMz/mQD//5kAAP/MADP/zABm/8wAmf/MAMz/zAD//8wAAP//ADP//wBm//8Amf//AMz//wD///8A/////////////////////////////////wAwAP///////////////6zL/////////////////////////////////6yDfcv/////////////AAAA/////////////8t9g4ODy////////////zgAAP///////////6yDg1RUfYPL//////////8AAAD//////////8uDgzZXV1SDg6z/////////AAAA/////////6yDgzZXy6xUVIODy////////wAAAP///////6yDgy5ny9bWy1dUg4Os//////8AAAD//////6yDgzZXy9bW1tbLVzaDg8v/////AAAA/////8uDgzZny9tnNjZ91stXVIODrP///2Z/MP///6yDgzZXy9ZnAAAAK33WrFRUg4PL//+0SKX//8uDfTZny8uaZ5qag1QrfdbLV1SDg6z/AYwA/8uDgzZny8vWq6yDVDZnVGfWy8tXVIODywAAAP/WgzZny8vWrINng5p9Zy4umtbLrFdUmtYAAAD//1dXy8vWy5qsrH1XVGd9VFfW1tasVGf/KAAA/2dny8vW1tasZ2dXVFRUVy5n1svW1qxngwAAAP+smsvWy9bWZzY2fausZy4uV9bWy9asV6sAAAD//8uay9bWfVSDq8vW1qysfVSD1tasVKv/AAAA////1prL1jZUrNbb1tvb26wuV9urVKz//zrhAP/////LrINXg8vW2//b29vLfVd9Z6z///8AAAD//////302fcvb29v//9vW28uDK1f/////AAAA//////8ufcvW29vb///b29vWrFRX/////wAAAP/////LfazW29bb///b/9vW28t9Nsv///8AAAD/////msvW29vb29vb29vb29vWrFRX////AAAA/////4PL1tvb2//b29vb29vb26xXVP///wAAAP////+a1tv/////////29vb29bLVFf///8FAAD/////g6zb///////////b29vbrDZX////7////////6ys2//////////b29vb26w2g////wAAAP//////g8v//////////9vb29aaV/////8AAAD//////6us1v///////9vb29vbg33/////AQAA////////q6zW////////29vWfX3//////wAAAP////////+srNbW29vb29bWq8v///////8AAAD//////////6x9rMvWy8urg6z/////////E+EA/////////////8t9g4ODy////////////4DkAP////////////////////////////////////8EAAAABwEBAAgAAAAmBg8ABgD/////AQAEAAAALQEAAAMAAAAAAA==)
 This is one of the reason to give the form elements a good descriptive name.

1. 3HTTP

1. 4Hook

| Field | Value | Information |
| --- | --- | --- |
| Generator ID | Automatic | _A unique id for the generator, used internaly to keep track of dependencies between generators._ |
| Generator type | Hook | _Specifies what kind of generator it is, diffrent types performs diffrent tasks._ |
| Settings |   | _Contains specific settings for the selected generator._See the Settings section. |
| Inputs |   | _Define the inputs for the hook_See the Inputs section. |
| Outputs |   | _Define the outputs for the hook_See the Outputs section. |
| Active | On | _Determines if the generator is active or not, if its not then the generator wont be triggered even if the specified elements values is changed._ |

1.
  1. 4.1Settings

1.
  1. 4.2Inputs

1.
  1. 4.3Outputs

1. 5Hook example - PowerShell

@{&quot;element1&quot;=@{&quot;hidden&quot;=$True}} | ConvertTo-Json

1. 6Appendices
  1. 6.1Terms &amp; Abbreviations

| Terms &amp; abbreviations | Meaning |
| --- | --- |
|   |   |

1.
  1. 6.2Special information

Important information and special conditions are displayed using these symbols.

| Symbol | Meaning |
| --- | --- |
|
  ![](data:image/*;base64,R0lGODlhIAAgAPf/APnzASkpKeq0Ae3ckfDKGO/iRbaFHPHiePn1AO3bhdi0R+3dUsObRfLnIfvx3Pzz4fLjozY4SfPZnSAkN+zabenQn+zbZKx7JPHihvblwqVxE+/dmePLbHlxNM2iKcSTAvHVUe3dliUoM//cA9m7fPLTSbKkHPfxA+7eSuzaee7do/buCfTnQcefIvDhnvLlKNq+ZOzaaaycGvLjXaR1H8urDO7fQ+3bie3bXS4oFuzbYKaCBP/rFqx7BP7+AJxoCtu8W9SxMvvnAPXqIu/fnKl3DuzbfHNjG/btLPXtDKJwFe/hP//oAdO8AO7cVvLhvfz8AOzacPHhmPfpzu/di6x5Duzaf+zade3cXPDjNvO+ADIyMu/gluzdbvXrETU1OKZzDe3djTk5Pfv4AMWTChQYJ7qGDfz5AO/hOfDjMfPpG/PpF76JBgwQHe7ejuzbg+3ac/LnHuTNe72RLu3dTe3bjqh0E+G4TaR+AObYAOrWkvDgTMOhZL6UDe7kALCHPI6JLMWZDeHHi/XsEOfGdPDjLvHirPbhqvnxDf/yDMSSF92/Uc6jIv77AO/ejfLkVu/bf/fyIi8xPdzECejUfLaYF/DbYezceO7df/HlLP/xAOKqAO/iq7+ODvXrNvngOe3bZ//1APHikP/eG/zMBrB+DM+2AOzakq15EO/haPHiau7TX/XsFEtJQvLlsL2ZV/Tour2NH7aEC7WIAbiGBt7HNP/tGMmWENSpQp2JHt/Bd+rXs+C/av/hHciXAdSxZdq7b+rQav/vAPrryvTqFfTn0Pbq1Pvv0/ru2PToR8eeVPLknv/XALF/FP/YDuXOcKBvGMmhQpFyA9OrUffkLeLFYezcg+zbWhwgNu3cWcOiAPbvG8upNO3ccv/vB/TiMP7cK+zdLdS2De/Xn//9APLiq86gFfLlqfTmquzPg92uAPv3Df/iIf/1CsWXIPfmuPToHvHdsPHfvOO9W/jxEvjyF//yEfz6AKCEFv/5Av/8A+3cj4NxI9CkPf//AP315iH5BAEAAP8ALAAAAAAgACAAAAj/AP8JHEiwoMGDCBMqXLjwAbBYZqI9YUjxnwIPKsoBMZOhokIJZGAZUnEOSD+PCB24k8OJyIYQyzqNQ2mQECNXLwfcoMIhlgOaA4eROUVkQJ0bb4xgaKELqMA7CiCE4AIJDqZL3WLImgL0kC8XXIIJ8PVBS4kuqYJMo/nAQ7UNVDblaFMmgBYnWGbQiocynTkXYVbhaRMggAh84BbsqTXnQcVjtyi5SVBCGuEAkvj1QmEjWR9BFecF4ZIUxI66WyTlYmcDTZZwzZAxfPfB0Q0jVyypq/tFkjhqaNJkQlLjF0Nui9xYuUKhC7MAW8REYJKl0IsG8Lb16JhQTyApb1JE/4kBatQRSWI6eEtzXQ0xepMYJHSg6FmY5RQs4PhUQ1IEE7a8EMcaXiSxgj6zVIAQLx5IYY14MejgxAJMSCfEEAMOssIJAJzhxwWOFZQBG2FQgZ8F1yxABw8mAJJPA2toeAICY5zhjzYkGISLAlIkkAIcETpBhw1L2NPOEGp4sSGNUPjgjw9gcDXQOGwsU0d4UYCCwwIoFECAAAKMwMqSYzTiz5n+NKHMQA/EwgERN5yYjWIEnIZNJUxwOAYUaKLZwy4CkeAOOgMkYASQEtJRACk5BPBFK8IAgMAZPjjZZx5/CDSHHC4UakSWODjRpTNHTCBJB6EAMEalfaL5g0AGbHNAxD4+ZokFl0t8M4IMMmgi6RnktOqqQAzAAEGh4oFyKwpLZPECD4kgcsIY9wh7ZhOvCCRPKTCIgsEBB6gywyPJsOAJEpHUs46Z1kJhCg3FDCQPA6hUYW8VReSrbxF29KuBBkoEDM3ANPBhjFMIJ6wwSgEBADs=)


 | Be special aware of. |
|
  ![](data:image/*;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAAAAABWESUoAAAABGdBTUEAALGIlZj0pgAAAAlwSFlzAAAPPgAAD0gBEaGCoAAAAPFJREFUeJytk8lxxDAMBJuywpCrHAoViiMhNhYHQuaiQMYPHuKxu/54HjowXSRAgE402fQGwOmOeg9ASj1TAKsulWmIJClETYqhfCBJ9Scex3HE3pGcwOpynwBcw+5b50+Sy4Dd2f20BwDRAbQEnoggfeC/nu8A+G/8zr1DzrElCT4n2XRdLLJtjY36DyC9NhOw2RvgDLDxeokE4DT3inYSLoA5dVM1ygXKOeS2PfdzmXJLHqn4dXlH9L19Unz2HJGdVCadECj+MPaPzLjQIgwVGPBQBaxEd3rAOrZobJatFc/dXIil3TOxzoPCH8B4+/kFI42X0FK3Q4MAAAAASUVORK5CYII=)


 | Useful information. |
|
  ![](data:image/*;base64,183GmgAAAAAAAIoAwgBYAgAAAAABVQEACQAAA4wEAAACAAwEAAAAABQAAAAmBg8AHgD/////BAAUAAAAV29yZA4ATWljcm9zb2Z0IFdvcmQFAAAACwIAAAAABQAAAAwCwgCKAA0AAAD7AgAAAAAAAAAAAAAAAAAAAAAAAQAMBAAAAC0BAAAEAAAAAgEBABUAAAD7Aq3/AAAAAAAAkAEAAAAABEAAElRpbWVzIE5ldyBSb21hbgBo7gQAAAAtAQEABAAAAAIBAQAQAAAAJgYPABYA/////wAA+P////////+FAAAAwwAAAAQAAAAHAQQADAQAAEMPIADMAAAAIwAZAAAAAADCAIsAAAD5/ygAAAAZAAAAIwAAAAEACAAAAAAA1AMAAK0QAACrEAAAAAEAAAABAAAAAAAAMwAAAGYAAACAAAAAmQAAAMwAAAD/AAAAAAAzADMAMwBmADMAmQAzAMwAMwAAAGYAMwBmAGYAZgCZAGYAzABmAP8AZgAAAIAAgACAAAAAmQAzAJkAZgCZAJkAmQDMAJkA/wCZACEApQAAAMwAMwDMAGYAzACZAMwAzADMAP8AzACTANYAAAD/ADMA/wBmAP8AmQD/AMwA/wD/AP8ABAQEAAgICAAMDAwAERERABYWFgAcHBwAIiIiACkpKQAAMwAAMzMAAGYzAACZMwAAzDMAAAAzMwAzMzMAZjMzAJkzMwDMMzMA/zMzAAAzZgAzM2YAZjNmAJkzZgDMM2YA/zNmAAAzmQAzM5kAZjOZAJkzmQDMM5kA/zOZAAAzzAAzM8wAZjPMAJkzzADMM8wA/zPMAAAz/wAzM/8AZjP/AJkz/wDMM/8A/zP/ADk5OQBCQkIATU1NAFBQ/wBVVVUAX19fAABmAAAzZgAAZmYAAJlmAADMZgAA/2YAAABmMwAzZjMAZmYzAJlmMwDMZjMA/2YzAABmZgAzZmYAZmZmAJlmZgDMZmYA/2ZmAABmmQAzZpkAZmaZAJlmmQDMZpkA/2aZAABmzAAzZswAZmbMAJlmzADMZswA/2bMAABm/wAzZv8AZmb/AJlm/wDMZv8A/2b/AHd3dwCAfP8AAIAAAICAAAAAgIAAgICAAIaGhgCWlpYAAJkAADOZAABmmQAAmZkAAMyZAAD/mQAAAJkzADOZMwBmmTMAmZkzAMyZMwD/mTMAAJlmADOZZgBmmWYAmZlmAMyZZgD/mWYAAJmZADOZmQBmmZkAmZmZAMyZmQD/mZkAAJnMADOZzABmmcwAmZnMAMyZzAD/mcwAAJn/ADOZ/wBmmf8AmZn/AMyZ/wD/mf8ApKCgAJCprQCysrIAwMDAAPDKpgDLy8sAAMwAADPMAABmzAAAmcwAAMzMAAD/zAAAAMwzADPMMwBmzDMAmcwzAMzMMwD/zDMAAMxmADPMZgBmzGYAmcxmAMzMZgD/zGYAAMyZADPMmQBmzJkAmcyZAMzMmQD/zJkAAMzMADPMzABmzMwAmczMAMzMzAD/zMwAAMz/ADPM/wBmzP8Amcz/AMzM/wD/zP8AxtbvANfX1wDA3MAA3d3dAOPj4wDW5+cA6urqAP/szADx8fEA+Pj4APD7/wAA/wAAZv8AAJn/AADM/wAA//8AADP/MwBm/zMAmf8zAMz/MwD//zMAAP9mADP/ZgBm/2YAmf9mAMz/ZgD//2YAAP+ZADP/mQBm/5kAmf+ZAMz/mQD//5kAAP/MADP/zABm/8wAmf/MAMz/zAD//8wAAP//ADP//wBm//8Amf//AMz//wD///8A/////////////////////////////////wAwAP///////////////6zL/////////////////////////////////6yDfcv/////////////AAAA/////////////8t9g4ODy////////////zgAAP///////////6yDg1RUfYPL//////////8AAAD//////////8uDgzZXV1SDg6z/////////AAAA/////////6yDgzZXy6xUVIODy////////wAAAP///////6yDgy5ny9bWy1dUg4Os//////8AAAD//////6yDgzZXy9bW1tbLVzaDg8v/////AAAA/////8uDgzZny9tnNjZ91stXVIODrP///2Z/MP///6yDgzZXy9ZnAAAAK33WrFRUg4PL//+0SKX//8uDfTZny8uaZ5qag1QrfdbLV1SDg6z/AYwA/8uDgzZny8vWq6yDVDZnVGfWy8tXVIODywAAAP/WgzZny8vWrINng5p9Zy4umtbLrFdUmtYAAAD//1dXy8vWy5qsrH1XVGd9VFfW1tasVGf/KAAA/2dny8vW1tasZ2dXVFRUVy5n1svW1qxngwAAAP+smsvWy9bWZzY2fausZy4uV9bWy9asV6sAAAD//8uay9bWfVSDq8vW1qysfVSD1tasVKv/AAAA////1prL1jZUrNbb1tvb26wuV9urVKz//zrhAP/////LrINXg8vW2//b29vLfVd9Z6z///8AAAD//////302fcvb29v//9vW28uDK1f/////AAAA//////8ufcvW29vb///b29vWrFRX/////wAAAP/////LfazW29bb///b/9vW28t9Nsv///8AAAD/////msvW29vb29vb29vb29vWrFRX////AAAA/////4PL1tvb2//b29vb29vb26xXVP///wAAAP////+a1tv/////////29vb29bLVFf///8FAAD/////g6zb///////////b29vbrDZX////7////////6ys2//////////b29vb26w2g////wAAAP//////g8v//////////9vb29aaV/////8AAAD//////6us1v///////9vb29vbg33/////AQAA////////q6zW////////29vWfX3//////wAAAP////////+srNbW29vb29bWq8v///////8AAAD//////////6x9rMvWy8urg6z/////////E+EA/////////////8t9g4ODy////////////4DkAP////////////////////////////////////8EAAAABwEBAAgAAAAmBg8ABgD/////AQAEAAAALQEAAAMAAAAAAA==)


 | Suggestions. Atea recommends. |