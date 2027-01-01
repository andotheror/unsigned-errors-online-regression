# Learning Smooth Functions from Unsigned Errors

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/unsigned-errors-online-regression.html) | [DOI](https://doi.org/10.5281/zenodo.25753673)

Can a learner predict a smooth function if feedback gives only the size of its error and never its sign?

For online regression on the unit interval, even the dyadic scale of the error suffices to match the full-information minimax rate. The function has derivative of Lᵠ norm at most one, and cumulative loss sums absolute errors raised to a power p between one and two. For absolute loss and fixed q greater than one, the worst-case total grows as √log(eT) over T predictions. A single deterministic strategy adapts to the horizon and both exponents. The proof tracks how monotone functions distribute mass across intervals and quantifies the extra cost of inaccurate reports.

Standard problem: online learning of smooth functions in the mistake-bound model (Kimber and Long) if the learner only sees the absolute error of its prediction and not its sign.

Keywords: online regression, magnitude feedback, absolute error, Sobolev classes, sequential prediction, entropy
