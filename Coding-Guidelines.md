* Generally all variables and methods should be written in camelCase
* Class-variables **must** start with an underscore (static variables aside)
* Class-variables **must** either be final, have getters and setters or have to be able to handle every possible value when they are supposed to be visible to the outside (e.g. the int-coordinate of a position can be public, as null is impossible and every numeric value is valid)
* Don't Repeat Yourself (DRY)
* Code should be self-explanatory. Same goes for parameters, class-variables, method-names etc.... but *fill in the JavaDoc* for each method (for getters, only the @return-part has to be filled in, for setters only the @param part if the setter itself doesn't do fancy stuff or disallow certain values)
* Parameters **should** be final whenever possible
* Warnings **should** be resolved as soon as possible (remove unused imports, initialize variables when needed, remove unused variables)
* Code **should** be structured whenever **feasible**. Don't waste hours to force your code to be structured but try to avoid switch-case-return and such
* Only push code that is working