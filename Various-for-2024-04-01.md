smacofNM

smacofNM (for non-metric) differs from smacofRR in the input phase of the frontend and in the second phase of the engine. It handles different forms of non-metric input. These are

-- paired comparisons (of dissimilarities, i.e. pick 1/2 data)
-- three versions of the method of triads
   a. rank 3/3:what is the largest similarity of the three stimulus pairs and what is the smallest
   b. pick 1/3:what is the largest similarity of the three pairs
   c. pick 1/2:which if i and j is more similar to k (the hub stimulus)
-- conditional rank orders, rank n/n
-- full rank order, rank m/m with m = n(n-1)/2

For each of these input forms there is a data generating function and a specialized monotone regression
function. The data generating functions for paired comparisons and triads are interactive and graphical,
i.e. the alternatives are shown as triangles with lines or pairs of lines and the program waits for
the response of the subject. Two versions: either all combinations are shown or a random sample of
triads or pairs is shown. Presentations of stimuli are randomized both between and within presentations.
Triads can be replicated within subjects and different subjects can be combined to a single dataset.
For conditional of full rank orders we do a straightforward monotone regression (with the three
options for ties). This is all very old school, of course, and I do not know if there are still
people around collecting similarity judgments from subjects.

The results of the monotone regressions are combined to single dhat matrix of disparities, which
is then passed to the Guttman transforms. And then we construct a new dhat, and so on.

For now all code will be in R (with the engine to be replaced by C code later) and the target is
always a single symmetric matrix of distances.