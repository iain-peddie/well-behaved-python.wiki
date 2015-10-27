# ArrayExpectations

Array expectations add some expectations targetted at the numpy ndarray type. The methods available are:

## toEqual(expected)

This provides exact numeric equality between the two arrays. The usual caveat that doing exact equality tests on floating point numbers being risky holds, but this can be useful if you are doing fixed precision arithmetic.

## toBeCloseTo(expected, absoluteTolerance = None, relativeTolerance = None)

This provides the ability to expect two arrays to have each element be equal within either a relative or an absolute tolerance. Either way, the closeness is measured using the numpy funcion isclose.

## toBeReal()

This indicates that the array is expected to be real, which means that each element is expected to be real.



