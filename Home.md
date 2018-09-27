# Nway: The versatile catalogue matching tool
## Why Nway?

In astrophysics, a common task is to assemble multi-wavelength
information about individual sources. This is done by taking the
detections of sources in the sky (positions, errors, and
fluxes/magnitudes) from a catalogue of one wavelength and matching it to
another from another wavelength, or multiple such catalogues. Care has
to be taken to consider all possible matches and also the possibility
that the source does not have a counterpart in a catalogue of a given
depth. For many classes of sources, the Spectral Energy Distribution
(SED) provides additional hints, which associations are likely real. For
instance, the color distribution of stars in the WISE bands is different
than that of quasars or galaxies.

Nway  is a generic solution to these tasks:

1. Matching of N catalogues simultaneously.
2. Consideration of all combinatorically possible matches.
3. Consideration of partial matches across catalogues, i.e. the absence of counterparts in some catalogues.
4. Taking into account the positional uncertainty.
5. Computation of a probability for each possible match.
6. Computation of a probability that there is no match.
7. Incorporating magnitude, color or other information about the sources of interest, refining the match probabilities.

### Contributors

* Mara Salvato – idea and leading the science case.
* Tamás Budavári – shared basic implementation of his formulae.
* Sotiria Fotopoulou – initial implementation for matching three catalogues.
* •Johannes Buchner – complete code rewrite for the general case, documentation, manual and adding features.

The code is the results of many discussion among colleagues and friends.
We thank in particular: Tamás Budavári, Sotiria Fotopoulou, Fabrizia Guglielmetti, Arne Rau, Tom Dwelly, Andrea Merloni and Kirpal Nandra.

## How to read this manual

This manual walks you through the installation and usage. It is best to
try out the examples as you read, because they illustrate how Nway 
works.

(TODO: this does not make sense here yet) Yellow boxes indicate text about the illustrative examples and their explanations. Useful explanation for users on how to prepare files or how to run Nway are found in blue boxes. Blue boxes indicate examples you can run yourself to learn Nway.

Sometimes there are commands you can copy-paste.

If you are interested in the rigorous mathematical details, go to
Chapter [5](#anchor).

# Terminology

### Source

A detection in a certain wavelength significant enough to be recorded in
a catalogue with sky position.

### Counterpart

The corresponding source in another catalogue.

### Association

A specific combination of entries from the various catalogues, i.e. a
tuple of detections associated with each other.

### Match

Same as association, used interchangeably.

### Object

A physical entity in the real universe, emitting radiation.

## User Manual

### 1 Installation

Nway  is a pure Python program. Install Nway  through:

`$ sudo pip install nway`

This will give you the tool nway.py.

Or if you do not have root access:

`$ pip install nway --user`

The tool nway.py is installed for you as \~/.local/bin/nway.py.

If that directory is in your \$PATH, you can run \$ nway.py --help.

### Development version

To get the latest development version, fetch Nway  from

<https://github.com/JohannesBuchner/nway>

and run in the directory

`$ python setup.py install --user`

You need to install these python packages:

`scipy, astropy, matplotlib, progressbar-latest, argparse, joblib,`
`healpy.`

### Upgrading from older Nway  versions

To upgrade, uninstall the older Nway  version first:

`$ pip uninstall nway`

Repeat until it says that Nway  is not installed. Then follow the
installation instructions above.

### 2 Citing Nway  correctly

Please cite Salvato et al., MNRAS, 2018 (ArXiV:
<https://arxiv.org/abs/1705.10711>, ADS:
<http://adsabs.harvard.edu/abs/2018MNRAS.473.4937S>).

### 3 Development, questions and issues

Please let us know if you have comments about this manual or problems
running/installing Nway.

For reporting bugs or requesting features, Nway’s issue tracker is at
the following location.

<https://github.com/JohannesBuchner/nway>

Nway  is a small but powerful tool. Most questions or apparent issues
arise to understand which information lead to a counterpart being
preferred, and therefore understanding the input data well. This manual
will guide you through the computation and the pieces of information
added together.

### []{#anchor-1}4 Best practice matching

To achieve reliable results, we recommend that you run matching with
increasing amount of information (distance-based first, §[5](#anchor-2),
then adding priors on source properties §[6](#anchor-3)) and understand
how each influences the results.

Typically, the goal is a compilation of “best matches”, i.e. choosing
one reliable counterpart for each source. Whatever method used, there
are always false selection fractions and false non-selection fractions
in play, which should be characterized. To this end, we recommend to
shift the source catalogues by a distance much larger than the
positional errors to simulate the results for chance alignment. This
fake catalogue should not coincide with original positions (tool
nway-create-fake-catalogue.py may help). For the matching run with this
fake catalogue, use Nway  with the same settings and from the output,
choose cut-off limits (p\_any) that correspond to the desired false
selection fraction (tool nway-calibrate-cutoff.py may help). The output
of your first Nway  run advises how to use these tools to characterise
false selection rates and to find an appropriate p\_any threshold.

Then the Nway  output on the real data can be truncated based on this
criterion (p\_any&gt;cutoff), and made into a best match catalogue
(match\_flag==1). It may be worth noting ambiguous cases with multiple
solutions and to store these secondary solutions with similar
probabilities in another catalogue (match\_flag==2).

### []{#anchor-2} Simple distance-based matching

Before exploring the full power of Nway, we consider a simple,
illustrative case. We have three catalogues, provided as FITS files:

 *Input:*

  -------------------- -- --------------- -- ---------------
   Primary Catalogue      2nd Catalogue      3rd Catalogue
   A                      α                  *A*
  B                       β                  *B*
  ...                     ...                ...
                                             
  -------------------- -- --------------- -- ---------------

* *

*Output:*

  -------------------------- --------------------- --------------------- ------------- ------------
   Primary Catalogue Entry   2nd Catalogue Entry   3rd Catalogue Entry   Probability   
   A                         α                     *A*                   ...           9\*A group
  A                          α                     *B*                   ...           
  A                          α                     (none)                ...           
  A                          β                     *A*                   ...           
  A                          β                     *B*                   ...           
  A                          β                     (none)                ...           
  A                          (none)                *A*                   ...           
  A                          (none)                *B*                   ...           
  A                          (none)                (none)                ...           
  B                          ...                   ...                   ...           B group
  -------------------------- --------------------- --------------------- ------------- ------------

In Nway, only the first catalogue (**the primary catalogue**) plays a
special role. For each entry of it, counterparts are sought from the
other catalogues.

#### Example - Preparing input files

Note these points about preparing a catalogue input file:

1. Each catalogue needs to be a FITS file. The second extension should be
the table (first extension is a header). TOPCAT writes files in this
way.

Example catalogues are provided for you in the doc/
directory: **COSMOS\_IRAC.fits, COSMOS\_OPTICAL.fits and
COSMOS\_XMM.fits**. These are the same files as in Appendix B of Salvato
et al. (2018), extracted from Sanders et al. (2007)/McCracken et al.
(2007), Ilbert et al. (2010) and Brusa et al. (2010) respectively.

2. The data table needs to have a extension name and the keyword SKYAREA.
The extension name is used as a prefix as all columns are copied to the
output catalogue. The SKYAREA keyword tells the area on the sky in
**square degrees** covered by the catalogue. This is important for
estimating the chance of random alignments. You can use the tool python
nway-write-header.py mycat.fits mytablename myskyarea to set the fits
header.

Our example files we have a optical, IRAC and XMM catalogue
covering 2 square degrees:

`python nway-write-header.py COSMOS\_OPTICAL.fits OPT 2`

`python nway-write-header.py COSMOS\_IRAC.fits IRAC 2`

`python nway-write-header.py COSMOS\_XMM.fits XMM 2`

3. Each catalogue needs to have a column RA and DEC providing the
coordinates in **degrees**. To make your life easier, Nway  tries to be
a bit fuzzy and detect the columns named RA\_something etc. It will
print out which columns it found and used.

4. The primary catalogue needs to have a ID column. In our example this
is the X-ray catalogue. To make your life easier, Nwaytries to be a bit
fuzzy and detect the columns named ID\_something etc. It will print out
which columns it found and used.

5. Otherwise the file can have arbitrary columns which are copied over to
the output file.

Every possible combination of association is considered. However, in
practice you do not want an extremely large output catalogue with
extremely distant, unlikely to be physically associated. You can set the
largest distance in degrees to consider by setting --radius. This speeds
up the computation. But use a value that is much larger than the largest
positional error.

### 5.2 Example - Matching two catalogues

Lets try the simplest example and match the XMM X-ray catalogue to an
optical catalogue. The XMM catalogue has a pos\_err column with the
positional error in arcseconds. For the optical catalogue we will assume
a fixed error of 0.1 arcseconds.

Run this command in the doc/ folder:

`python ../nway.py COSMOS\_XMM.fits :pos\_err COSMOS\_OPTICAL.fits 0.1`
`--out=example1.fits --radius 15 --prior-completeness 0.9`

Lets understand what we put in:

1. We passed two catalogue files: COSMOS\_XMM.fits and
COSMOS\_OPTICAL.fits. For the first one, we told Nwayto use the column
(“:”) pos\_err in that catalogue for the positional error (**always in
arcsec**). For the second one we specified a fixed error of 0.1 arcsec.

2. We specified where the output should be written (--out).

3. The largest XMM error is 7.3 arcsec, so we adopt a cropping radius of
15 arcsec to speed up the matching (--radius 15). A larger radius
produces a more complete catalogue. For dense catalogues larger radii
can be much slower to compute, as the number of combinations to consider
rises exponentially.

4. The parameter --prior-completeness 0.9 is mentioned below.

Lets understand what Nway  did:

1. It reads the catalogues and looks at their densities.
2. Within 20 seconds it created a cross-match of remotely possible
associations (1,007,283,192 in principle, 22,435 within 15 arcseconds).
3. It found ID, RA, DEC, and positional error columns.
4. It computed the probability of each association.
5. It wrote the output file example1.fits. This file contains all columns
from the input catalogues and the computed probabilities (see below for
their meaning).

So how does Nway  deal with a particular, possible association and
compute its probability?

The probability of a given association is computed by comparing the
probability of a random chance alignment of unrelated sources (prior) to
the likelihood that the source is the same. The gory mathematical
details are laid out in Section [1](#anchor-4), but from a user point of
view the following is important:

1. The chance of a random alignment depends on the source sky density of
the various catalogues. **So each catalogue needs to have a FITS header
entry SKYAREA which tells the area covered by the catalogue in square
degrees.** The source density on the sky is then computed by the number
of entries divided by that area. You can use the tool `python`
`nway-write-header.py mycat.fits mytablename myskyarea` to set the fits
header.

2. Varying depths between the catalogues and different coverage can
further reduce the fraction of expected matches. This can be adjusted by
setting --prior-completeness=0.9, if previous experience is that only
90% of sources have a match with the given inputs.

The outputs catalogue then contains six important new columns along with
all columns of the input catalogues:

1. dist\_bayesfactor: logarithm of ratio between prior and posterior from
distance matching
2. dist\_post: Distance posterior probability comparing this association
vs. no association, as in Budavári & Szalay (2008).
3. p\_single: Same as dist\_post unless additional information was added,
see Section [6](#anchor-3).
4. **p\_any**: For each entry in the primary catalogue (e.g. A) the
probability that no association is the correct one is computed. Because
every catalogue is limited by its depth, it is possible that the true
counterpart has not been found yet. Our testing suggest that the
**threshold for a secure catalogue depends on the application.
**Section [4](#anchor-1) explains how to calibrate a threshold.

p\_any values by themselves do not necessarily mean that
the counterpart is ruled out. It can also mean that there is not enough
evidence/information to declare it a counterpart.

5. **p\_i**: For each possible association for each entry in the primary
catalogue (e.g. A), the relative probability is computed. Our testing
suggest that secure, pure catalogue** should keep only associations
where p\_i>=0.1. Secondary solutions down to 0.1 may be interesting.
These thresholds may depend on the application – please report what your
testing gives.**

6.**match\_flag**: The most probable match is indicated with 1 for each
primary catalogue entry. Secondary, almost as good solutions are marked
with 2. By default, the maximum allowed ratio is at most 0.5, but the
user can modify this threshold via the --acceptable-prob parameter. All
other associations are marked with 0.

Use the last three columns to identify sources with one solution,
possible secondary solutions, and to build final catalogues. Chapter
[1](#anchor-4) explains how these quantities are computed. To filter out
low-probability associations (low p\_i) from the output catalogue, the
--min-prob parameter can be used.

#### 5.3 Example - Output of matching two catalogues

Lets understand the output fits file and the associations found for a
particular X-ray source.

Open the fits file and find XMM\_ID=60388. As you can see from
the p\_i column, this is a ambiguous case, where more than one optical
counterpart is possible.

Below is an illustration of this ambiguous case (produced with `python`
`../nway-explain.py example1.fits 60388`).

Two sources are at a similar distance from the X-ray source (blue, with
error circle). Therefore their association probability (p\_i) is
similar. The slightly higher one is marked as match\_flag=1 (orange),
the other with 2 (yellow).

Section [6](#anchor-3) solves this by adding more information (the
magnitude distribution). But we can also solve this another way. We know
AGN (the X-ray source) emit in the infrared, so you can also match with
an IRAC catalogue. MyGreenMake a three-way match like so:

`python ../nway.py COSMOS\_XMM.fits :pos\_err COSMOS\_OPTICAL.fits 0.1 COSMOS\_IRAC.fits 0.5 --out=example3.fits --radius 15`

However, overall we should note that p\_any is low, indicating that
probably neither of the two candidates is the counterpart.

(TODO: fix images)
![](Pictures/1000020100000BBB00000C4453D6355957F8A978.png){width="12.204cm"
height="12.76cm"}

### []{#anchor-3}6 Matching with additional information

For many classes of sources, the Spectral Energy Distribution (SED)
provides additional hints, which associations are likely real. For
instance, bright X-ray sources have a different color distribution in
the WISE bands than non-X-ray emitting objects. A powerful feature of
Nway  is to take advantage of this additional information to improve the
matching. Section [2](#anchor-5) has the mathematical details and a
comparison to the Likelihood Ratio method.

#### []{#anchor-6} 6.1 Example - Using magnitude information

X-ray sources (which we are looking for in our example) have a different
optical magnitude distribution than non-X-ray emitting objects. Lets
take advantage of this information:

Run this command:

`python ../nway.py COSMOS\_XMM.fits :pos\_err COSMOS\_OPTICAL.fits 0.1 --out=example2.fits --radius 15 --prior-completeness 0.9 --mag OPT:MAG auto --mag-radius 3.5`

The last two parts are new:

`--mag OPT:MAG auto --mag-radius 3.5`

We use the column MAG from the catalogue OPT (FITS table name),
therefore --mag OPT:MAG. After this follows that the magnitude prior
histogram should be generated from the data (mode auto), by comparing
the MAG histogram of sources within 3.5 arcsec of a X-ray source
(--mag-radius) to that of full histogram.

*(example continued below)*

There are three possible ways to specify the prior in Nway: In all cases
you specify `--mag column-name [filename—auto]`. You can use `--mag`
several times.

1. “File-mode”: If we know the magnitude distribution of X-ray detected
AGN we can provide this prior distribution as a table (histogram). This
table contains the color histogram of the sources of interest (X-ray
detected AGN) and a histogram of other, field sources (more details
below par:Providing-prior-file).

2. “Simple auto-mode”: Specifying auto instead of a file name derives the
two distributions from the data, as we did in our example: All sources
inside 3.5 arcseconds (--mag-radius parameter) of a X-ray source are put
into one histogram, and all others into another histogram.

3. “Bayesian auto-mode”: Bayesian distance probabilities (dist\_post)
will be used if you leave out --mag-radius. This is in general safer and
recommended. In small catalogues the histogram may not be sufficiently
filled, in which case Nway  will give a warning (more details below
par:auto-mode).

Lets look at the histograms it computed. Nway  created
OPT\_MAG\_fit.pdf, and also OPT\_MAG\_fit.txt as a histogram file:

(TODO: fix images)
![](Pictures/10000201000006B30000051E333A21DB0859A6C9.png){width="9.728cm"
height="7.43cm"}

They are clearly different: Lower magnitude (bright) sources are more
likely associated to X-ray sources. This will help our matching.

As an example, we show below the ambiguous case from before. The upper
association has been selected because it has a better match by
magnitude, resolving the ambiguity.

(TODO: fix images)
![](Pictures/1000020100000BBB00000C44CD88CB579EC2B9D0.png){width="9.661cm"
height="10.102cm"}

#### Multiple priors

You can specify as many priors as you like, taking advantage of more and
more information. Just repeat --mag.

The following example uses one prior from the optical catalogue
and another prior from the IRAC catalogue. A three-way match is
performed. `python ../nway.py COSMOS\_XMM.fits :pos\_err`
`COSMOS\_OPTICAL.fits 0.1 COSMOS\_IRAC.fits 0.5 --out=example3.fits`
`--radius 20 --prior-completeness 0.9 --mag OPT:MAG auto --mag`
`IRAC:mag\_ch1 auto --mag-radius 3.5`

#### Providing a prior as a file

In the paper we demonstrate the use of a WISE magnitude of X-ray
sources. If such prior information comes from previous studies, the
distributions can be passed to Nway  as a ASCII table histogram. This
table contains the histogram of the sources of interest (X-ray sources)
and a histogram of other sources (non-X-ray sources). The file
OPT\_MAG\_fit.txt is an example of such a input file, and can be used
via --mag OPT:MAG OPT\_MAG\_fit.txt. It contains four columns (lower and
upper bin edge, density of selected and non-selected) and looks like
this (\# indicates comments):

WARNING: Keep in mind that a prior created from a different data set can
only be used if it is applicable to the present data set. For example,
in the introduction of the paper Salvato et al. (2018) we stress that a
prior from a comparable X-ray exposure depth must be used when deriving
color distributions.

#### A general approach

Providing priors is not limited to magnitude distributions, you can use
colors or any other information you want (e.g. morphology, variability,
etc.). The approach is very general, Nway  just looks at the
corresponding bin and reweighs the probabilities. For example, in
Salvato et al. (2018), the counterparts to ROSAT sources where found
using WISE. The prior was build by using the color-magnitude (W1-W2 vs
W2) properties of \~3000 secure counterparts to the 3XMM-Bright survey
cut at the depth reached by ROSAT.

#### Discovering a prior from distance matching[]{#anchor-7}

If you set --mag OPT:MAG auto and do not set --mag-radius, Nway  uses
the Bayesian distance matching for discovering the histogram of OPT:MAG,
as follows:

1. Those with dist\_post&gt;0.9 are considered safe matches and are used
for the “selected” histogram.

2. Those with dist\_post&lt;0.01 are considered safe non-matches and are
used for the “others” histogram.

3. Entries of -99 are always ignored. It is usually better to assign -99
where the magnitude error is large, to get cleaner histograms.

This is in general more cautious, and recommended for large catalogues.
WARNING: However, if you only have a small catalogue you may build a
poorly sampled histogram, potentially leading to biases. Nway  will warn
you when only few sources were selected..

## Program Arguments

1. `python ../nway.py --help` ... display help page
2. `python ../nway.py catalogue1 catalogues` ... ... input catalogues as FITS files.
3. `python ../nway.py --out` ... Output file name (also a FITS file).
4. `python ../nway.py --radius` This radius (in degrees) is used to discard
distant pairs. Always choose a value that is much larger than the
largest positional uncertainty, then this value will not change the
results. Smaller values make the code run faster and use less memory by
reducing the number of combinations to explore.

5. `python ../nway.py --prior-completeness 1` ... set expected matching completeness (default: 1)
6. `python ../nway.py --mag MAGCOLUMN MAGFILE` ... name of
<table>:<column> for magnitude biasing, and file name for
magnitude histogram (use auto for auto-computation within mag-radius).
Example: `--mag OPT:MAG auto --mag IRAC:mag\_irac1 irac\_histogram.txt`

7. `python ../nway.py --mag-radius` ... If set, and a auto prior is
defined, then the selected sources are taken from within this radius of
the primary sources (in arc seconds). If not set (recommended), the
Bayesian posterior from distance matching is used, which incorporates
positional errors.

8. `python ../nway.py --min-prob` ... only retain associations in the
output catalogue exceeding this p\_i value. Recommended: 0.1.

9. `python ../nway.py --acceptable-prob` ... affects the flagging of
secondary solutions (match\_flag column). If the secondary is within
this difference (default: 0.005), it is marked as a secondary solution.

## Input file specifications and units

1. Each catalogue needs to be a FITS file. The second extension should be
the table (first extension is a header).

2. The data table needs to have a extension name.

3. The header of the data table needs the keyword SKYAREA, which
specifies the area covered by the catalogue in **square degrees**.

4. Each catalogue needs to have a column RA and DEC **in degrees**. To
make your life easier, Nway  tries to be a bit fuzzy and detect the
columns named RA\_something etc.

5. The primary catalogue needs to have a ID column. To make your life
easier, Nway  tries to be a bit fuzzy and detect the columns named
ID\_something etc.

6. Positional error columns, if used, need to be **in arcseconds**.

Example catalogues are provided in the doc/ directory:
COSMOS\_IRAC.fits, COSMOS\_OPTICAL.fits and COSMOS\_XMM.fits.

## []{#anchor}5 Mathematical details and Implementation

Please refer to the associated paper, [Salvato et al. (2018)](http://adsabs.harvard.edu/abs/2018MNRAS.473.4937S).

