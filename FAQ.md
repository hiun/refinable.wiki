# Common Questions

## Why composing function? What is different then just executing a-b-c and composing a, b, c

Function composition is made of _reuse_, it we don't reuse the function in the mean of more higher level, than you don't have to compose obviously. But refinable function has go further, it has ability to _refine_ composed function just like we refine object. This improves reusability of composed function many, by not only supporting augmentation of individual function but update and delete(shrinking) of function.

## Relationship to Feature-oriented Programming?

Feature-oriented Programming(FOP) is a way of programming in the means of feature. Feature composition, variability management, etc. I believe function refinement can be adaptable for compositing complex feature, however most of FOP technique is implemented in the level of class instead of individual function that why we plan to include aspect in refinable function, check below

## Relationship to Aspect-oriented Programming?

Aspect-oriented Programming(AOP) is a programming technique for reducing code entanglement, scattering of cross-cutting concern in object-oriented software. AOP augment class's method non-invasively, by applying aspect method that contained directional - thus aspected(before and after or around) function that cloud be composed to target class.

Function refinement is means of creating function, after it is realized by series of refinement, function can be part of aspect object to augment classes. AOP's aspect object it self can be inheritable to be contain part of concrete implementation, we plan to support kinds of subaspect as well. 

There are significant previous research on Aspe

## Related Works?