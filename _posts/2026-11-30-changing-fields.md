---
layout: post
title: vp!=vnp, lower and upper bounds for matmul
subtitle: ramblings on complexity theory (pt 2)
tags: [complexity theory]
fav: y
---
Recently, in very surprising news, an internal model from Anthropic seems to have resolved the VP vs VNP, the algebraic version of the P vs. NP question, and a major open question[^1].

The proof circumvented the original program (geometric complexity theory) for resolving this question, and it was believed that it would be ages before this problem would be resolved. 

Scott Aaronson in his [blog post](https://scottaaronson.blog/?p=10379) says, "I now feel in my bones, for the first time ever, that a proof of P ≠ NP is not far."

In that same week, another major result dropped, following up from OpenAI's earlier result, showing a *lower bound*!!! for matrix multiplication[^2]. In particular, they showed that matmul exponent is exactly 9/4. This is indeed huge and beautiful news. For one, it's probably the first major lower bound for a problem that we care about (matmuls). Second, using OpenAI's earlier result that matmuls *can* be done with an exponent of 9/4, we get that the complexity of matrix multiplication is **exactly** 9/4, which in some sense, is the type of result that is the holy grail of complexity theory. 

And yet, the reason why I'm writing this blog post in the first place, is that I feel as though there's something really extraordinary about this result that could be easy to miss: why does the matrix multiplication hardness exponent look so.. "pretty"? 

I don't have an answer for this. But the thing I'm trying to shine a spotlight at, is that there's something truly beautiful about this field of complexity theory and the language of mathematics that allows us to prove results such as this one that suggests that the language we've chosen for mathematics is "correct" in some sense.

Even more stronger: if you believe (as I do) that the language of mathematics is agnostic of mathematical truth, then perhaps results such as this one should convince you that mathematics has *inherent* beauty, regardless of the language constructed to view it. 

Indeed, although mathematics has no need to conform to humanity's aesthetic criterions, every once in a while (or perhaps almost always), we get results such as this one that reminds us that things are inherently beautiful[^3]. 

[^3]: Of course, one could argue that humans 'created' the language of mathematics and created the study of mathematics, so therefore we've somehow biased ourselves into strictly creating beautiful objects. But I don't really buy into this. For one, if this were the case, then there wouldn't really be a need for proofs... just go by your aesthetic criterion and conclude your favorite conjecture. Second, matrix multiplication and complexity theory in general are very "natural" problems, in the sense that any intelligent civilization in our universe would almost surely come up with similar if not the exact same constructions as us (and on this matter, probably every universe of the multiverse?), so the better question than "why should math conform to humanity's aesthetic criterion", is probably "why did humanity's aesthetic criterion evolve to conform to math's aesthetic criterion?"

Anyways, with humanity on the onset of the singularity, I am so curious and excited to see what surprises are in store for us in the future! Go read some complexity theory! 

[^1]: Were you expecting something else? :)

[^2]: You weren't expecting something else, were you? =D