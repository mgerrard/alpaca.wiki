This page will contain summaries of techniques used in each of
the tools in ALPACA's tool portfolio. Will and Mitch will pick
off the tools one by one (claiming dibs in the below headers)
until all TODOs are resolved. 
A good place to start is looking at their SV-COMP
competition contributions published in TACAS.

### CPAchecker - Claimed by Will
CPAchecker stands for Configurable Program Analysis Checker. 

It is an implementation of CPA framework. The CPA framework combines model checking with abstract interpreters. As such, they use concepts
from both to analyze programs. CPA tools can use different "configurable program analysis" frameworks and are combined into a "composite program analysis". The composite analysis defines the transfer function, merge step, and stop step for the configurable analysis.

CPAChecker specifically uses abstract interpretation with the octagon domain, a model checker, CBMC in the inital paper, and an SMT solver
to perform reachability analysis. The CPA tools they use in CPACHecker are OctagonCPA (for octagon domains), ExplicitCPA, and PredicateCPA.

### UltimateAutomizer
(TODO)
### Symbiotic
(TODO)
### ESBMC

ESBMC stands for Efficient SMT-Based Bounded Model Checker

ESBMC builds of CBMC which is a bounded model checker for C programs. CBMC checks that a property holds by unrolling loops
up to a certain k times. ESBMC uses CBMC to convert programs into verifiable conditions (VCs) that SMT solvers can solve.
After building a set of constraints C on a system and a set of properties P that must hold, the SMT checks whether any p in
P can be violated under C.

ESBMC takes the VCs that CBMC produces and converts them using certain background theories that can assist the SMT solvers in their 
process of evaluating the VCs. ESBMC using k-induction to prove correctness. K-induction follows the principles of induction except
instead of taking a single induction step, you take k steps. The idea is it may be easier to prove a properties after k steps instead
of 1. [Here](https://www.ccs.neu.edu/home/wahl/Publications/k-induction.pdf) is a small resource that explains the concept in one page. 

### PeSCo

PeSCo stands for Predicting Sequential Combination of Verifiers.

PeSCo tries to predict the best sequential combination
of verifiers on a given subject, and then launches this
combination on the task.
The underlying verifiers are six different configurations
of CPAchecker.
The prediction is based on machine learning using
support vector machines.
PeSCo learns rankings of verifiers based on the
SV-COMP scoring scheme (see "Evaluation by Scores
and Runtime" [here](https://sv-comp.sosy-lab.org/2021/rules.php)).

PeSCo extracts features of a program by encoding the program as
a control flow automaton extended by data and control
dependencies.
PeSCo uses CPA's `restart` algorithm: if one verifier
fails, it can still pass on its already computed (partial)
results to the next verifier (see "Conditional Model Checking").
The training phase is done on the SV-COMP verification tasks.
The details of PeSCo's feature extraction and ranking procedure
are given in "Predicting rankings
of software verification tools" (FSE 2017).
If there is no prediction in a reasonable amount of time, 
PeSCo defaults back to the CQA-Seq fixed configuration.

### VeriAbs
(TODO)
### 2LS

2LS is apparently pronounced "tools," and is a single tool.

The core of 2LS is an algorithm that combines invariant generation,
incremental bounded model checking, and incremental k-induction
(see [this paper](http://www.kroening.com/papers/sas2015-induction.pdf) 
for details). A C program is converted into a GOTO program (where
control flow statments are translated to guarded goto statements) in 
[SSA form](https://en.wikipedia.org/wiki/Static_single_assignment_form),
and any variables modified in a loop are made nondeterministic at the
loop head -- this overapproximation is refined if needed by computing
invariants.

The SSA equations are translated into CNF formulae, and
[template-based synthesis](http://www.cs.tufts.edu/~jfoster/papers/sttt-synthesis.pdf)
is used to generate invariants. Template-based synthesis is used to
reduce verifying a second-order logical formula (which SAT solvers
can't deal with) to a first-order one. Error paths are obtained through
loop unwinding, i.e., bounded model checking; and unreachability proofs
are obtained by combining invariant generation with k-induction.

### CBMC
(TODO)
### UltimateKojak
(TODO)
### UltimateTaipan
(TODO)
### Pinaka
The origin of the name Pinaka comes from the bow of Shiva in Hinduism. [Here is a good post about it](https://acm-fm-blog.blogspot.com/2020/04/pinaka-symbolic-execution-meets.html)

Pinaka is a single path symbolic execution tool that uses incremental solving. Incremental solving allows SMT solvers to reuse solutions to
save on computation. For example, let A, B, and C be predicates that need to be solved. Now, let's say you need to solve A, A^B and A^B^C. If an assignment doesn't work for A, it won't work for A^B or A^B^C. The same is true for A^B with A^B^C. So, SMT solvers can maintain their internal state between solves to cut down on computations. Now, if you want to instead solve A^B and A^C this is a little different. They use the idea of assume statements denoted as [d] where d is some conditional. So, they feed the following to the SMT solver. A^(d_1->B)^[d_1].
This is equivalent to A^B. Next, they give A^(d_1->B)^(d_2->C)^[!d_1, d2]. They can reuse the statement from before, but the assumption now invalidates B.

Because Pinaka is a single path symbolic execution tool, it only looks for violations one symbolic path at a time. If we have a program like such:\
...\
if(c1){...}\
else{...}\
assert(c2)

Let P be the path the program takes before it reaches the if/else, I be the path through the if statement, and E be the path through the else. Pinaka can first look at the path to the assert that goes through the if statement. It can then solve P^c1^c2. Now, when it looks down the else path, it must solve P^!c1^c2. Here it can reuse the state of P^c1^c2 using this assumption nullification idea, saving some computation. They also check for path infesability to prune the amount of paths they look at.

### SeaHorn

The name SeaHorn comes from the fact that its verification conditions are encoded as Constrained Horn Clauses; the "Sea" may stand for the "C" in Constrained or the "C" language.

SeaHorn is made up of a front-,middle-, and back-end. The front-end translates a C program (or other language for which there is an LLVM front-end) into LLVM bitcode. The middle-end emits verification conditions encoded as Constrained Horn Clauses. A [Horn clause](https://en.wikipedia.org/wiki/Horn_clause) is just a way to say "assume that, if *p* and *q* and ... and *t* all hold, then *u* also holds"; this encoding is natural for describing program semantics, and can be handed off to many automated solvers. 

The back-end employs several SMT-based model checking engines based on [PDR/IC3](https://theory.stanford.edu/~arbrad/papers/Understanding_IC3.pdf), along with [abstract interpretation](https://www.di.ens.fr/~cousot/AI/IntroAbsInt.html) (via IKOS) to supply program invariants. The inferred invariants can help the model checker to prove safety. SeaHorn can be configured to reason about small-step semantics or a large-block encoding, and its abstract domains can also be configured.

