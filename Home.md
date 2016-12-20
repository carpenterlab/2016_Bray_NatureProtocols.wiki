Welcome to the Cell Painting wiki! This page is intended for the scientific community to add their tips and tricks about running the assay.

It is intended to be read alongside the paper (\[final Nature Protocols version\](http://www.nature.com/nprot/journal/v11/n9/full/nprot.2016.105.html); \[BioRxiv pre-print version\](http://biorxiv.org/content/early/2016/04/25/049817)) and to provide material that supplements that. Please be careful not to add content that is redundant relative to that paper.

See <https://github.com/carpenterlab/2016_bray_natprot/blob/master/README.md> for the supplementary website of the paper.

Create a \[github account\](https://help.github.com/articles/signing-up-for-a-new-github-account/) to edit this page or email your tip to imagingadmin@broadinstitute.org

1.  Table of Contents

1. \[Tips, tricks, and updates to the Cell Painting protocol\](\#Tip)

`  * [Experimental design considerations](#Ex)`
`    * [Cell type](#Type)`
`    * [Plate layout and selection of replicates and controls](#Plate)`
`    * [Perturbations and/or timepoints](#Pert)`
`    * [Alternate stains](#Stains)`
`    * [Image analysis workflow for morphological feature extraction](#Morph)`

2. \[Materials\](\#Mat)

` * [Reagents](#Reg)`
`   * [Cell culture](#Cell)`
`   * [Fixation and staining](#Stain)`
` * [Reagent Setup](#Set)`
` * [Equipment Setup](#Equi)`
`   * [Microscope selection](#Micro)`
`   * [Automated image acquisition settings](#Auto)`
`   * [Image processing software](#Proc)`
`   * [Computing system](#Comp)`
`   * [Image data exploration software](#Img)`

3. \[Image data exploration software\](\#Pro)

` * [Cell Culture](#Cult)`
` * [Staining and Fixation](#Fix)`
` * [Automated image acquisition](#Aut)`
` * [Morphological image feature extraction from microscopy data](#Feat)`
` * [Normalize morphological features across plates](#Norm)`
` * [Create per-well profiles](#Cre)`
` * [Data analysis](#Dat)`

1.  <a name="Tip">Tips, tricks, and updates to the Cell Painting protocol</a>
    1.  <a name="Ex">Experimental design considerations</a>
        1.  <a name="Type">Cell type</a>
        2.  <a name="Plate">Plate layout and selection of replicates and controls</a>
        3.  <a name="Pert">Perturbations and/or timepoints</a>
        4.  <a name="Stains">Alternate stains</a>

The dyes chosen for Cell Painting were carefully selected to be inexpensive and compatible with each other in terms of wash steps and fluorescence response. All the stains that we ended up using worked beautifully in other wavelengths too, so if you are adapting the staining procedure switching the fluorophore should be pretty safe. Here are some notes on dyes we ended up avoiding in our creation of the original Cell Painting assay:

-   Celltrace - bound to too many structures in the cell
-   Lysotracker - staining was not compatible with the fixation step in our protocol.
-   For the Syto stains, of the 6 or 7 options, we chose the one with the highest affinity for RNA, for the best visualization of nucleoli.

This Excel file contains our notes during the development of the assay that might be helpful if you are trying to adapt it: \[Stains.xlsx\](https://github.com/carpenterlab/2016\_bray\_natprot/files/603863/Stains.xlsx)

1.  1.  <a name="Morph">Image analysis workflow for morphological feature extraction</a>

<!-- -->

1.  <a name="Mat">Materials</a>
    1.  <a name="Reg">Reagents and Reagent Setup
        1.  <a name="Cell">Cell Culture</a>
        2.  <a name="Stain">Fixation and staining</a>
    2.  <a name="Equi">Equipment Setup</a>
        1.  <a name="Micro">Microscope selection</a>
        2.  <a name="Auto">Automated image acquisition settings</a>
        3.  <a name="Proc">Image processing software</a>
        4.  <a name="Comp">Computing system</a>
        5.  <a name="Img">Image data exploration software</a>

<!-- -->

1.  <a name="Pro">Procedure</a>
    1.  <a name="Cult">Cell Culture</a>
    2.  <a name="Fix">Staining and Fixation</a>

We suspect that after fixation, plates can be stored for a period prior to imaging (in HBSS at 4degC, wrapped in foil to protect from light, and be careful about bugs growing, especially if the plates are at room temp for a significant period during imaging). But we are not certain whether there is any information loss by waiting prior to imaging. Collaborators report images looking good after plates were stored for a month, but did not quantitatively test whether or not they're as good as when freshly made. We welcome input on this issue, whether qualitative experience or quantitative testing.

1.  1.  <a name="Aut">Automated image acquisition</a>
        1.  Microscope filter issues

In one experiment, we saw \*\*illumination gradient effects\*\* occur in the w3 (SYTO) channel (contact us for details - internal reference: 2008\_12\_04\_Imaging\_CDRP\_for\_MLPCN\_%28Imaging\_Platform%29:\_Part\_III\_%28March-December\_2010%29\#2010\_05\_07\_Email:\_Illumination\_correction\_in\_SYTO\_channel) and w5 (Mito) channel (contact us for details - internal reference: 2008\_12\_04\_Imaging\_CDRP\_for\_MLPCN\_%28Imaging\_Platform%29:\_Part\_III\_%28March-December\_2010%29\#2010\_11\_04\_Email). In the SYTO case, this was noticed by Sigrun Gustafsdottir while training for a phenotype in which requests for positive cells always returned (i) cells from the same edge of the image, (ii) that appeared to be normal cells. (contact us for details - internal reference: 2008\_12\_04\_Imaging\_CDRP\_for\_MLPCN\_%28Imaging\_Platform%29:\_Part\_III\_%28March-December\_2010%29\#2010\_05\_04\_Email). In both cases, the artifact is characterized by an uneven illumination pattern in which one image edge is excessively dark. Usually this is apparent when checking the illumination correction function. All wells' images were affected, but for one channel only.

-   -   Solution:\*\* Filter fix by the vendor. The channel still has a slight gradient, but much reduced and correctable for by a posteriori illumination correction (contact us for details - internal reference: 2008\_12\_04\_Imaging\_CDRP\_for\_MLPCN\_%28Imaging\_Platform%29:\_Part\_III\_%28March-December\_2010%29\#2010\_05\_20\_Update\_on\_SYTO\_staining)

1.  1.  <a name="Feat">Morphological image feature extraction from microscopy data</a>
    2.  <a name="Norm">Normalize morphological features across plates</a>
    3.  <a name="Cre">Create per-well profiles</a>
    4.  <a name="Dat">Data analysis</a>


