Welcome to the Cell Painting wiki!

See https://github.com/carpenterlab/2016_bray_natprot/blob/master/README.md for the supplementary website of the paper.

Create a [github account](https://help.github.com/articles/signing-up-for-a-new-github-account/) to edit this page or email your tip to imagingadmin@broadinstitute.org

# Table of Contents
1. [Tips, tricks, and updates to the Cell Painting protocol](#Tip)
   * [Experimental design considerations](#Ex)
     * [Cell type](#Type)
     * [Plate layout and selection of replicates and controls](#Plate)
     * [Perturbations and/or timepoints](#Pert)
     * [Image analysis workflow for morphological feature extraction](#Morph)
2. [Materials](#Mat)
  * [Reagents](#Reg)
    * [Cell culture](#Cell)
    * [Fixation and staining](#Stain)
  * [Reagent Setup](#Set)
  * [Equipment Setup](#Equi)
    * [Microscope selection](#Micro)
    * [Automated image acquisition settings](#Auto)
    * [Image processing software](#Proc)
    * [Computing system](#Comp)
    * [Image data exploration software](#Img)
3. [Image data exploration software](#Pro)
  * [Cell Culture](#Cult)
  * [Staining and Fixation](#Fix)
  * [Automated image acquisition](#Aut)
  * [Morphological image feature extraction from microscopy data](#Feat)
  * [Normalize morphological features across plates](#Norm)
  * [Create per-well profiles](#Cre)
  * [Data analysis](#Dat)


# <a name="Tip">Tips, tricks, and updates to the Cell Painting protocol</a>
## <a name="Ex">Experimental design considerations</a>
### <a name="Type">Cell type</a>
### <a name="Plate">Plate layout and selection of replicates and controls</a>
### <a name="Pert">Perturbations and/or timepoints</a>
### <a name="Morph">Image analysis workflow for morphological feature extraction</a>

# <a name="Mat">Materials</a>
## <a name="Reg">Reagents
### <a name="Cell">Cell Culture</a>
### <a name="Stain">Fixation and staining</a>
## <a name="Set">Reagent Setup</a>
### <>Cell culture</a>
### <>MitoTracker Deep Red stock</a>
### <>Wheat Germ Agglutinin (WGA)/Alexa Fluor 555 conjugate stock</a>
### <>Concanavalin A/Alexa Fluor 488 conjugate stock</a>
### <>Phalloidin/Alexa Fluor 568 conjugate stock</a>
### <>SYTO 14 green fluorescent nucleic acid stain stock</a>
### <>Hoechst 33342 stock</a>
### <>HBSS (1X)</a>
### <>BSA solution in HBSS</a>
### <>Triton X-100 solution in HBSS</a>
### <>Live cell MitoTracker staining solution</a>
### <>Phalloidin, Concanavalin A, Hoechst, WGA, and SYTO 14 staining solution</a>
### <>Compound library</a>
## <a name="Equi">Equipment Setup</a>
### <a name="Micro">Microscope selection</a>
### <a name="Auto">Automated image acquisition settings</a>
### <a name="Proc">Image processing software</a>
### <a name="Comp">Computing system</a>
### <a name="Img">Image data exploration software</a>

# <a name="Pro">Procedure</a>
## <a name="Cult">Cell Culture</a>
## <a name="Fix">Staining and Fixation</a>
## <a name="Aut">Automated image acquisition</a>
## <a name="Feat">Morphological image feature extraction from microscopy data</a>
## <a name="Norm">Normalize morphological features across plates</a>
## <a name="Cre">Create per-well profiles</a>
## <a name="Dat">Data analysis</a>



## Image acquisition
## Microscope filter issues
In one experiment, we saw **illumination gradient effects** occur in the w3 (SYTO) channel (contact us for details - internal reference: 2008_12_04_Imaging_CDRP_for_MLPCN_%28Imaging_Platform%29:_Part_III_%28March-December_2010%29#2010_05_07_Email:_Illumination_correction_in_SYTO_channel) and w5 (Mito) channel (contact us for details - internal reference: 2008_12_04_Imaging_CDRP_for_MLPCN_%28Imaging_Platform%29:_Part_III_%28March-December_2010%29#2010_11_04_Email). In the SYTO case, this was noticed by Sigrun Gustafsdottir while training for a phenotype in which requests for positive cells always returned (i) cells from the same edge of the image, (ii) that appeared to be normal cells. (contact us for details - internal reference: 2008_12_04_Imaging_CDRP_for_MLPCN_%28Imaging_Platform%29:_Part_III_%28March-December_2010%29#2010_05_04_Email). In both cases, the artifact is characterized by an uneven illumination pattern in which one image edge is excessively dark. Usually this is apparent when checking the illumination correction function. All wells' images were affected, but for one channel only.
**Solution:** Filter fix by the vendor. The channel still has a slight gradient, but much reduced and correctable for by a posteriori illumination correction (contact us for details - internal reference: 2008_12_04_Imaging_CDRP_for_MLPCN_%28Imaging_Platform%29:_Part_III_%28March-December_2010%29#2010_05_20_Update_on_SYTO_staining)
