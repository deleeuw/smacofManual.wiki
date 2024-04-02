smacofNM (for non-metric) differs from smacofRR in the input phase of the frontend and in the second phase of the engine. It handles
different forms of non-metric input. These are

1. paired comparisons (of dissimilarities, i.e. pick 1/2 data)
2. three versions of the method of triads
   1. rank 3/3:what is the largest similarity of the three stimulus pairs and what is the smallest
   2. pick 1/3:what is the largest similarity of the three pairs
   3. pick 1/2:which if i and j is more similar to k (the hub stimulus)
3. conditional rank orders, rank n/n
4. full rank order, rank m/m with m = n(n-1)/2

For each of these input forms there is a data generating function and a specialized monotone regression
function. The data generating functions for paired comparisons and triads are interactive and graphical,
i.e. the alternatives are shown as triangles with lines or pairs of lines and the program waits for
the response of the subject. Two versions: either all combinations are shown or a random sample of
triads or pairs is shown. Presentations of stimuli are randomized both between and within presentations.
Triads can be replicated within subjects and different subjects can be combined to a single dataset.
Both triads and paired comparison are forced choice. I may add the possibility of "don't know", 
or "equal", or "skip" responses.


Data generation for full rank orders can take a symmetric matrix, a dist structure, or a vector (row-major)
as input. It sorts the data and transforms them to ranks. For conditional rank orders it is a square 
matrix or a vector (row-major), In each iteration we do one or n monotone regressions (with the three
options for ties). 

This is all very old school, of course, and I do not know if there are still people around collecting 
similarity judgments from subjects.

The results of the monotone regressions are combined to single dhat matrix of disparities, which
is then passed to the Guttman transforms. And then we construct a new dhat, and so on.

For now all code will be in R (with the engine to be replaced by C code later) and the target is
always a single symmetric matrix of distances.