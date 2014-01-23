SPARC program:
```prolog
sorts
 #region = {tx, ok, co}.
 #color = {red, blue, green}.

predicates
 neighbor(#region, #region).
 has(#region, #color). 

rules
 % define neighbor relation
 neighbor(tx,ok).
 neighbor(ok,co).
 neighbor(co,tx).
 neighbor(X,Y) :- neighbor(Y,X).

 % select colors
 1{has(X,C)}1:- #region(X).
 :- neighbor(X,Y), has(X,C), has(Y,C).

```

Answer sets can be computed as follows:
```java
iensen@iensen-OptiPlex-755:~/sparc_project$ java -jar sparc.jar -solver clingo regions.sp
SPARC  V2.36
program translated
?- ^Z
[2]+  Stopped                 java -jar sparc.jar -solver clingo regions.sp
iensen@iensen-OptiPlex-755:~/sparc_project$ java -jar sparc.jar -solver clingo regions.sp -A
SPARC  V2.36
program translated
clingo version 4.2.1
Solving...
Answer: 1
neighbor(tx,ok) neighbor(ok,co) neighbor(co,tx) region(tx) region(co) region(ok) color(red) color(blue) color(green) neighbor(ok,tx) neighbor(co,ok) neighbor(tx,co) has(co,red) has(tx,blue) has(ok,green)
Answer: 2
neighbor(tx,ok) neighbor(ok,co) neighbor(co,tx) region(tx) region(co) region(ok) color(red) color(blue) color(green) neighbor(ok,tx) neighbor(co,ok) neighbor(tx,co) has(co,red) has(tx,green) has(ok,blue)
Answer: 3
neighbor(tx,ok) neighbor(ok,co) neighbor(co,tx) region(tx) region(co) region(ok) color(red) color(blue) color(green) neighbor(ok,tx) neighbor(co,ok) neighbor(tx,co) has(tx,red) has(co,blue) has(ok,green)
Answer: 4
neighbor(tx,ok) neighbor(ok,co) neighbor(co,tx) region(tx) region(co) region(ok) color(red) color(blue) color(green) neighbor(ok,tx) neighbor(co,ok) neighbor(tx,co) has(tx,red) has(co,green) has(ok,blue)
Answer: 5
neighbor(tx,ok) neighbor(ok,co) neighbor(co,tx) region(tx) region(co) region(ok) color(red) color(blue) color(green) neighbor(ok,tx) neighbor(co,ok) neighbor(tx,co) has(co,blue) has(tx,green) has(ok,red)
Answer: 6
neighbor(tx,ok) neighbor(ok,co) neighbor(co,tx) region(tx) region(co) region(ok) color(red) color(blue) color(green) neighbor(ok,tx) neighbor(co,ok) neighbor(tx,co) has(tx,blue) has(co,green) has(ok,red)
SATISFIABLE

Models       : 6     
Calls        : 1
Time         : 0.002s (Solving: 0.00s 1st Model: 0.00s Unsat: 0.00s)
CPU Time     : 0.000s
```
There are 6 possible colorings satisfying the conditions.