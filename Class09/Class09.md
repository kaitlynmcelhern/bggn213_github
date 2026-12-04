# Class09: Structural Bioinformatics (pt 1)
Kaitlyn McElhern

## Background

The [PDB database](http://www.rcsb.org/) is the main repository of
biomolecular data:

We can “scrape” the PDB statistics data from
https://www.rcsb.org/statistics/summary with the **datapasta** package

``` r
pdb
```

               Molecular.Type X-ray.▼    EM   NMR Integrative Multiple.methods
    1          Protein (only)  184948 25926 12907         365              232
    2 Protein/Oligosaccharide   10729  4048    34           8               11
    3              Protein/NA    9345  7539   288          27                8
    4     Nucleic acid (only)    3222   347  1599           3               15
    5                   Other     178    27    35           4                0
    6  Oligosaccharide (only)      11     1     6           0                1
    7                   Total  208433 37888 14869         407              267
      Neutron Other  Total
    1      86    32 224496
    2       1     0  14831
    3       0     0  17207
    4       3     1   5190
    5       0     0    244
    6       0     4     23
    7      90    37 261991

> Q1: What percentage of structures in the PDB are solved by X-Ray and
> Electron Microscopy.

``` r
total.ind <- pdb$Molecular.Type == "Total"

n.xray <- pdb$`X-ray.▼`[total.ind]
n.electron <- pdb$EM[total.ind]
n.total <- pdb$Total[total.ind]

n.xray / n.total * 100
```

    [1] 79.55731

``` r
n.electron / n.total * 100
```

    [1] 14.46157

79% X-ray and 14.46% Electron Microscopy

> Q2: What proportion of structures in the PDB are protein?

``` r
total.protein <- pdb$Molecular.Type == "Protein (only)"

n.protein <- pdb$Total[total.protein]
n.protein/n.total * 100
```

    [1] 85.68844

> Q3: Type HIV in the PDB website search box on the home page and
> determine how many HIV-1 protease structures are in the current PDB?

``` r
round(224496/149430635 * 100, 2)
```

    [1] 0.15

## Mol-star viewer

An image form Mol-star of HIV-protease (or HIV-PR)

![HIV-PR is a homo-dimer with two chains](1HSG.png) \> Q4: Water
molecules normally have 3 atoms. Why do we see just one atom per water
molecule in this structure?

We only see one atom per water molecule because the PDB structure
usually only shows the oxygen atom of water molecules. The scale of the
hydrogen molecules is so small, the resolution does not capture the
hydrogen atoms.

> Q5: There is a critical “conserved” water molecule in the binding
> site. Can you identify this water molecule? What residue number does
> this water molecule have

The water molecule reside number was 308

> Q6: Generate and save a figure clearly showing the two distinct chains
> of HIV-protease along with the ligand. You might also consider showing
> the catalytic residues ASP 25 in each chain and the critical water (we
> recommend “Ball & Stick” for these side-chains). Add this figure to
> your Quarto document.

![](1HSGH20.png)

![Surface display showing active site cavity](1HSG3.png)

## Reading structural data in R

We can use the **bio3d package** to work with the structural data in R:

``` r
library(bio3d)

hiv <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
hiv
```

     Call:  read.pdb(file = "1hsg")

       Total Models#: 1
         Total Atoms#: 1686,  XYZs#: 5058  Chains#: 2  (values: A B)

         Protein Atoms#: 1514  (residues/Calpha atoms#: 198)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 172  (residues: 128)
         Non-protein/nucleic resid values: [ HOH (127), MK1 (1) ]

       Protein sequence:
          PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYD
          QILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFPQITLWQRPLVTIKIGGQLKE
          ALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPTP
          VNIIGRNLLTQIGCTLNF

    + attr: atom, xyz, seqres, helix, sheet,
            calpha, remark, call

> Q7: How many amino acid residues are there in this pdb object?

There are 198 amino acid residues

> Q8: Name one of the two non-protein residues?

MK1 (1) and HOH (127) are the two non-protein residues

> Q9: How many protein chains are in this structure?

2 protein chains (A and B)

``` r
#library(bio3dview)

#view.pdb(hiv)
```

``` r
library(bio3dview)

asp <- atom.select(hiv, resno = 25)

#view.pdb(hiv, highlight = asp, highlight.style="spacefill", backgroundColor = "pink")
```

## Predict protein dynamics

Let’s predict the internalo dynamic and flexibility of ADK:

``` r
adk <- read.pdb("6s36")
```

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

``` r
m <- nma(adk)
```

     Building Hessian...        Done in 0.01 seconds.
     Diagonalizing Hessian...   Done in 0.194 seconds.

``` r
plot(m)
```

![](Class09_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
mktrj(m, file="adk_dynamics.pdb")
```

``` r
#view.nma(m)
```
