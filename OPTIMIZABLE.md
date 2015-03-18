_OPTIMIZABLE_ is a custom-keyword for tasks in eclipse*  introduced for our project. It is already enabled in the eclipse.conf from this repository.

Should be used when you see potential performance-optimization you are not going to implemented now. Just mark it as _OPTIMIZABLE_ by writing a quick comment at the desired part of the code and explain your idea how to improve the code. We can then use the eclipse's Task-View to browse for uses of _OPTIMIZABLE_ when we need to improve performance.

<sub>*) Window -> Preferences -> General -> Editors -> Structured Text Editors -> Task tags, or for Java -> Compiler -> Task tags</sub>