This page will contain summaries of techniques used in each of
the tools in ALPACA's tool portfolio. Will and Mitch will pick
off the tools one by one (claiming dibs in the below headers)
until all TODOs are resolved. 
A good place to start is looking at their SV-COMP
competition contributions published in TACAS.

### CPAchecker
(TODO)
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
### 2LS - Claimed by Mitch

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
### Pinaka - Claimed by Will
(TODO)
### SeaHorn
(TODO)

