# Overview

There are 3 numpy specific expectations. These are not hooked in to WellBehavedPython by default; neither are they an exhaustive set of useful expectations for numpy. They are intended to demonstrate the fact that the expectations are extendible, and show a way of extending the standard expectatoins.

## Expectations Classes

There are 3 sample expecation classes, ArrayExpectations, SquareMatrixExpectations and ThreeVectorExpectations, described below:

## Hooking the classes in

```python
from WellBehavedPython.Expectations.Numpy.ArrayExpectations import ArrayExpectations
from WellBehavedPython.Expectations.Numpy.SquareMatrixExpectations import SquareMatrixExpectations
from WellBehavedPython.Expectations.Numpy.ThreeVectorExpectations import ThreeVectorExpectations
import numpy as np

expecter = ExpectationsRegistry.createDefaultExpectationsRegistry()
expecter.register(lambda x: isintance(x, np.ndarray), ArrayExpectations)
expecter.register(labmda x: isinstance(x, np.ndarray) and len(x.shape) == 2 and x.shape(0) == x.shape(1), SquareMatrixExpectatoins)
expecter.register(lambda x, isinstance(x, np.ndarray) and x.size == 3, ThreeVectorExpectations)
```
# ArrayExpectations

Array expectations add some expectations targetted at the numpy ndarray type. The methods available are:

## toEqual(expected)

This provides exact numeric equality between the two arrays. The usual caveat that doing exact equality tests on floating point numbers being risky holds, but this can be useful if you are doing fixed precision arithmetic.

## toBeCloseTo(expected, absoluteTolerance = None, relativeTolerance = None)

This provides the ability to expect two arrays to have each element be equal within either a relative or an absolute tolerance. Either way, the closeness is measured using the numpy funcion isclose.

## toBeReal()

This indicates that the array is expected to be real, which means that each element is expected to be real.

# SquareMatrixExpectations(ArrayExpectations)

This provides extra expectations which only make sense for square arrays, which are interpreted as representing square matrices. 

## toBeInvertible()

This indicates that the matrix is expected to be invertible, that is that it's determinant is non-zero

## toBeOrthogonal(absoluteTolernace = None, relativeTolerance = None)

Expects that the matrix is an orthogonal matrix, that is isclose(actual(i,j), actual(i,j)) is true for each element.

The absolute and relative tolerances are passed to isclose with the same conventions as toBeClose() uses

## toBeHermitian(absoluteTolerance = None, relativeTolerance = None)

Expects a matrix to be Hermitian, that is equal to it's hermitian conjugate (where the matrix is transposed and each element is complex conjugated). That is isclose(actual(i,j), actual.conj()(j,i)) holds.

# ThreeVectorExpectations(ArrayExpectations)

This is used for arrays of 3 elements, which are interpreted as being 3 dimensional vectors. The following methods have been implemented:

## toBeCollearWith(expected, tolerance = 1e-5)

This expects the actual vector to be collinear with the expected vector, that is parrallel or antiparallel within the given tolerance. This will pass if and only if:
  * norm(actual) > 0
  * norm(expected) > 0
  * norm(cross(actual, expected))/(norm(actual)*norm(expected)) > tolerance

## toBePerpendicularTo(expected, tolerance = 1e-5)

This expects the actual vector to be perpendicular to the expected vector within the given tolerance. The expectation will pass if and only if:

 * norm(actual) > 0
 * norm(expected) > 0
 * dot(actual, expected) / (norm(actual) * norm(expected)) <= tolerance


