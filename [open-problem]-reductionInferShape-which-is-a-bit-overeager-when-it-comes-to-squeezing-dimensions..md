This discussion is about the [reductionInferShape](https://github.com/gorgonia/gorgonia/blob/2d4605d582ad6f24cd62ee7860e907d828fbe28c/op_reduction.go#L46) function.

The problem has been raised in [issue #384](https://github.com/gorgonia/gorgonia/issues/384)

## Context

When `(1, 64, 1, 64)` gets `Sum`' d over axis 3, there can be multiple interpretations of what this means. For example, you can get `(1, 64, 1, 1)` which is what was expected by `ApplyOp`, you can also get `(1, 64, 1)` which is what numpy's API generate. `reductionInferShape` sees `(1, 64, 1)` and shrinks it to `(64)`, which is a "machine view" of things.
# Some opinions. #

 The "intuitive" notion should be that a `Sum` returns `(1, 64, 1, 1)`. The "correct" notion should be `(1, 64, 1)`. 

It's intuitive that if you reduce along an axis, you get a scalar (i.e. 1 element) back. However, this is solely due to one interpretation of the semantics of shapes. Examples follow.

Consider the 2D case. A "sum" is essentially ![\mathbf{a} \times \mathbf{1}'](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7Ba%7D%20%5Ctimes%20%5Cmathbf%7B1%7D'), where **1** is a vector of 1s of the same shape as **a**. Its results are a scalar (i.e. of shape `()`)

Now consider a 3D case. The 3D case would be a `BatchedMatMul` in Gorgonia's terms. Now imagine a (2, 3, 4) 3-tensor, and we're summing over the 2nd axis. We're left with two batches of (3-rows of scalars). A row of scalars can be written (3) or (3,1).  It depends on your views on linear algebra - is this a subspace we're talking about?

Hence the most generic solution would be to leave it as `(2, 3, 1)`. 

A good argument for numpy style shape inference would be "but you said the sum results in a scalar". Ah, but we haven't yet determined the calculus of shapes did we? What happens if we append a `()` to a `(2, 3)`? What are the rules around this? Do we say that it's `(2,3, ())` and that's equal to `(2,3,1)` or `(2,3)` ? 

I like to think of `()` as "unit". And `_` as void. The question comes down to how we model "unit". Do we treat it as an identity element (alá 0 for additions and 1 for multiplication)? 

# More Opinions! #

I have analysis paralysis. I do not know what choice to make.

`(2,3,1)` is more generic - it doesn't lock people down to one definition of a "vector space". This for example, has been quite useful as I have been doing work in gyrovector spaces for a bit. 

`(2,3)` complies with numpy's API. It makes newcomers to Gorgonia feel more at ease. 

## What We Can Do Now ##

Fix `reductionInferShape`, but be prepared to break it for v0.10.0