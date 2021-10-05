# gap-package-qdistrnd

The GAP package QDistRnd implements a probabilistic algorithm for finding the distance of a $q$-ary quantum low-density parity-check code linear over a finite field $F=GF(q)$.

While there is no guarantee of the performance of the algorithm (the existing bounds in the case of quantum LDPC codes are weak), an empirical convergence criterion is given to estimate the probability that a minimum weight codeword has been found. Versions for CSS and regular stabilizer codes are given.

In addition, a format for storing matrices associated with $q$-ary quantum codes is introduced and implemented.  The format is based on the well established MaTrix market eXchange (MTX) Coordinate format developed at NIST, and is designed for full backward compatibility with this format. Thus, the files are readable by any software package which supports MTX.
