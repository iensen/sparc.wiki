SPARC program:
```prolog
#maxint=1000.
sorts
#block=[b][0..7].
#location=#block+{t}.
#fluent=on(#block(X),#location(Y)):X!=Y.
#action=put(#block(X),#location(Y)):X!=Y.
#step=0..2.
predicates
holds(#fluent,#step).
occurs(#action,#step).

rules
%initial:
holds(on(b0,t),0).
holds(on(b3,b0),0).
holds(on(b2,b3),0).
holds(on(b1,t),0).
holds(on(b4,b1),0).
holds(on(b5,t),0).
holds(on(b6,b5),0).
holds(on(b7,b6),0).
%% If block B is not known to be on location L at step 0,
%% then we assume it is not.
-holds(on(B,L),0) :- not holds(on(B,L),0).
holds(on(B,L),I+1) :- occurs(put(B,L),I).
%rule1
-holds(on(B,L2),I) :- holds(on(B,L1),I),L1 != L2.
%% rule 2
%Another useful rule says that no block can support more than one block
%directly on top of it
-holds(on(B2,B),I) :- holds(on(B1,B),I),B1 != B2,#block(B).
%inertia axioms:

holds(F,I+1) :- holds(F,I), not -holds(F,I+1).
 
-holds(F,I+1) :- -holds(F,I), not holds(F,I+1). 

%impossibility:
-occurs(put(B,L),I) :- holds(on(B1,B),I). %% rule 5a
-occurs(put(B1,B),I) :- holds(on(B2,B),I),#block(B). %% rule 5b

%some actions:
occurs(put(b2,t),0).
occurs(put(b7,b2),1).
```

The corresponding translation to ASP can be found [here](https://github.com/iensen/sparc/blob/master/test/programs/blocks.asp)

A sample query session is shown below.
```java
iensen@iensen-OptiPlex-755:~/sparcSCRIPT$ java -jar sparc.jar blocks.sp
SPARC  V2.29.3
program translated
?- holds(on(b2,t),0).
no
?- holds(on(b2,t),1).
yes
?- holds(on(t,t),0).
: argument number 1 of predicate holds/2, "on(t,t)", violates definition of sort "fluent"
```
At step 0 an action put(b2,2) occured. As an effect of the action block b2 turned up to be on table at step 1.
The first two queries check this scenario.
The last query contains a type error: on(t,t) does not belong to the sort "fluent".

See the [book](http://redwood.cs.ttu.edu/~mgelfond/FALL-2012/book.pdf) by Michael Gelfond and Yulia Kahl for a detailed problem description.