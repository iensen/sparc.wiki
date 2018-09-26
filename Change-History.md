### Version 2.56
Add option -n that allows to display certain number of answer sets.

### Version 2.54
Add option -print-signature that allows to output the signature of a program in Json Format.

### Version 2.53
Make Cr-rules work with clingo (5+) and make clingo the default solver.

### Version 2.50
Add option --disable-empty-sort-check to disable checking of sorts for emptiness by SPARC.

Add an optimization for grounding of certain programs which have sorts consisting from records. 

### Version 2.47
Add display section

### Version 2.45
Fix incorrect error messages for unrestricted local variables

### Version 2.40
Allow set expressions containing definitions of records.

Fix translation of programs containing sorts starting from an aggregate name.

Fix problems occurred when the argument -A is passed and answer sets are filter with -filter/-pfilter options. 
***

### Version 2.39
Fix the error occurred when predicate and sort name (excluding pound sign) are the same.
***

### Version 2.38
Disallow queries for inconsistent programs.
***

### Version 2.37
Fix issue occurred when passing options "1"(for clingo), n=1(for dlv) to the solver.

Fix incorrect parsing of errors and warnings from clingo 4.2.
***


### Version 2.22
Fix bugs with type errors detection, add [example programs](https://github.com/iensen/sparc_paper/tree/master/test/errors) for each type of type error.

***

### Version 2.23
Add naive ASP-based algorithm to detect warnings for empty rules (rules which do not have a grounding with respect to program sorts).

***

### Version 2.24
Add CLP based algorithm to detect warnings for empty rules.

***


### Version 2.25
Add queries.
***
### Version 2.26
Add exit command. Pass --shift option to clingo by default. Remove support of modules. Fix bug with -solveropts option.

***

### Version 2.27
Add negative queries. Fix bug with queries about records.

***

### Version 2.28
Add restrictions on relational atoms. Automatically add #nat to the body of the rule when necessary.

***

### Version 2.29
Add the support of arithmetic expressions of arbitrary depth (e.g, p(X*X*X*X+1)).
***
### Version 2.32
Fix synchronization issues between stderr and stdout readers.
***
### Version 2.33
Add range check for integer constants inside program rules.
***