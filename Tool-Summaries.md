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
(TODO)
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
(TODO)
### CBMC
(TODO)
### UltimateKojak
(TODO)
### UltimateTaipan
(TODO)
### Pinaka
(TODO)
### SeaHorn
(TODO)

