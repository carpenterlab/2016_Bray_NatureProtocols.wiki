Welcome to the Cell Painting wiki! This page is intended for the scientific community to add their tips and tricks about running the assay. 

It is intended to be read alongside the paper ([final Nature Protocols version](http://www.nature.com/nprot/journal/v11/n9/full/nprot.2016.105.html); [BioRxiv pre-print version](http://biorxiv.org/content/early/2016/04/25/049817)) and to provide material that supplements that. Please be careful not to add content that is redundant relative to that paper.

See https://github.com/carpenterlab/2016_bray_natprot/blob/master/README.md for the supplementary website of the paper.

Create a [github account](https://help.github.com/articles/signing-up-for-a-new-github-account/) to edit this page or email your tip to imagingadmin@broadinstitute.org

Table of Contents
=================

   * [Table of Contents](#table-of-contents)
   * [<a name="user-content-Tip">Tips, tricks, and updates to the Cell Painting protocol</a>](#tips-tricks-and-updates-to-the-cell-painting-protocol)
      * [<a name="user-content-Ex">Experimental design considerations</a>](#experimental-design-considerations)
         * [<a name="user-content-Type">Cell type</a>](#cell-type)
         * [<a name="user-content-Plate">Plate layout and selection of replicates and controls</a>](#plate-layout-and-selection-of-replicates-and-controls)
         * [<a name="user-content-Pert">Perturbations and/or timepoints</a>](#perturbations-andor-timepoints)
         * [<a name="user-content-Stains">Alternate stains</a>](#alternate-stains)
         * [<a name="user-content-Morph">Image analysis workflow for morphological feature extraction</a>](#image-analysis-workflow-for-morphological-feature-extraction)
   * [<a name="user-content-Mat">Materials</a>](#materials)
      * [<a name="user-content-Reg">Reagents and Reagent Setup</a>](#reagents-and-reagent-setup)
         * [<a name="user-content-Cell">Cell Culture</a>](#cell-culture)
         * [<a name="user-content-Stain">Fixation and staining</a>](#fixation-and-staining)
      * [<a name="user-content-Equi">Equipment Setup</a>](#equipment-setup)
         * [<a name="user-content-Micro">Microscope selection</a>](#microscope-selection)
         * [<a name="user-content-Auto">Automated image acquisition settings</a>](#automated-image-acquisition-settings)
         * [<a name="user-content-Proc">Image processing software</a>](#image-processing-software)
         * [<a name="user-content-Comp">Computing system</a>](#computing-system)
         * [<a name="user-content-Img">Image data exploration software</a>](#image-data-exploration-software)
   * [<a name="user-content-Pro">Procedure</a>](#procedure)
      * [<a name="user-content-Cult">Cell Culture</a>](#cell-culture-1)
      * [<a name="user-content-Fix">Staining and Fixation</a>](#staining-and-fixation)
      * [<a name="user-content-Aut">Automated image acquisition</a>](#automated-image-acquisition)
         * [Microscope filter issues](#microscope-filter-issues)
         * [Image acquisition order](#image-acquisition-order)
      * [<a name="user-content-Feat">Morphological image feature extraction from microscopy data</a>](#morphological-image-feature-extraction-from-microscopy-data)
      * [<a name="user-content-Norm">Normalize morphological features across plates</a>](#normalize-morphological-features-across-plates)
      * [<a name="user-content-Cre">Create per-well profiles</a>](#create-per-well-profiles)
      * [<a name="user-content-Dat">Data analysis</a>](#data-analysis)
   * [<a name="user-content-Publications">Cell Painting datasets and publications</a>](#cell-painting-datasets-and-publications)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc)

# <a name="Tip">Tips, tricks, and updates to the Cell Painting protocol</a>
## <a name="Ex">Experimental design considerations</a>
### <a name="Type">Cell type</a>
### <a name="Plate">Plate layout and selection of replicates and controls</a>
### <a name="Pert">Perturbations and/or timepoints</a>
The Carpenter lab tested 24 vs 48 hours incubation with compound in a very informal experiment years ago; evaluation was challenging due to the lack of ground truth for the compounds tested. We saw more compounds distinguishable from neg controls at the longer timepoint. I don't believe we ever tested even longer timepoints; our anxiety has been that at very long timepoints one would begin to see major nonspecific toxicity that would begin to make distinct compounds look similar, but we have no experimental evidence of this. I think it is worth testing longer timepoints.
### <a name="Stains">Alternate stains</a>
The dyes chosen for Cell Painting were carefully selected to be inexpensive and compatible with each other in terms of wash steps and fluorescence response. All the stains that we ended up using worked beautifully in other wavelengths too, so if you are adapting the staining procedure switching the fluorophore should be pretty safe. Here are some notes on dyes we ended up avoiding in our creation of the original Cell Painting assay: 
* Celltrace - bound to too many structures in the cell
* Lysotracker - staining was not compatible with the fixation step in our protocol. 
* For the Syto stains, of the 6 or 7 options, we chose the one with the highest affinity for RNA, for the best visualization of nucleoli.

This Excel file contains our notes during the development of the assay that might be helpful if you are trying to adapt it: [Stains.xlsx](https://github.com/carpenterlab/2016_bray_natprot/files/603863/Stains.xlsx)

Someone asked whether there is a reason we use the more expensive ConA-alexa fluor reagent instead of the similar-spectra ConA-fluorescein. The Carpenter lab does not know the answer, but it could be that fluorescein must be used in higher concentration. The company might be able to confirm whether this guess is true.

If you consider swapping out one of the regular Cell Painting stains, this [fluorophore spectrum viewer](https://www.thermofisher.com/us/en/home/life-science/cell-analysis/labeling-chemistry/fluorescence-spectraviewer.html) could be helpful, from Thermo.

### <a name="Morph">Image analysis workflow for morphological feature extraction</a>

# <a name="Mat">Materials</a>
## <a name="Reg">Reagents and Reagent Setup
### <a name="Cell">Cell Culture</a>
At Broad, Xiaodong Lu suggested the following seeding densities based on his visual examination under a microscope. 

|      | 6h    | 24h   | 48h   |
|------|-------|-------|-------|
| A549 | 2,900 | 1,900 | 900   |
| MCF7 | 1,900 | 1,200 | 600   |
| U2OS | 2,900 | 1,900 | 1,000 |

### <a name="Stain">Fixation and staining</a>
## <a name="Equi">Equipment Setup</a>
Per Kate Hartland at the Broad: "The key automated components are the pin tool (for transferring the test compounds into assay plates - we use a CyBio pin tool), the liquid dispenser for dispensing stains and PFA (we use a Thermo combi, but a Biomek would work too), and a plate washer (rather ancient Biotek but it does the job) for removing liquid and washing the cells (a Biomek may work but is probably a lot slower). We have only run Cell Painting in walk-up mode (myself as robotic arm). This is because I can be faster than a robot, if less precise in terms of timing. We used an ImageXpress for the early Cell Painting efforts (this is what Sigrun worked with) before upgrading to the PE Phenix. The files are huge though and can create issues around storage and transfer. We have fully automated robotics systems which can do all of the functions and move plates around at exactly specified time points. However, this process requires that plates be spaced enough apart at the inception of the process that everything can get done in the correct time frame without one plate waiting on another. And robots are slower than people. So overall the throughput declines significantly."

### <a name="Micro">Microscope selection</a>
### <a name="Auto">Automated image acquisition settings</a>
### <a name="Proc">Image processing software</a>
### <a name="Comp">Computing system</a>
### <a name="Img">Image data exploration software</a>

# <a name="Pro">Procedure</a>
## <a name="Cult">Cell Culture</a>
## <a name="Fix">Staining and Fixation</a>
According to Sigrun Gustafsdottir, the fixation needs to be at least 15 minutes, 20 minutes was even better, to avoid cells lifting off the plate and to avoid compromising the signal/background ratio. 

We suspect that after fixation, plates can be stored for a period prior to imaging (in HBSS at 4degC, wrapped in foil to protect from light, and be careful about bugs growing, especially if the plates are at room temp for a significant period during imaging). But we are not certain whether there is any information loss by waiting prior to imaging. Collaborators report images looking good after plates were stored for a month, but did not quantitatively test whether or not they're as good as when freshly made: we estimate a roughly 2-fold loss of intensity. We welcome input on this issue, whether qualitative experience or quantitative testing.

The [Nature Protocols paper](http://www.nature.com/nprot/journal/v11/n9/full/nprot.2016.105.html) specifies that staining with WGA should be done after fixation. This is a change from our previous version of the protocol: in [Gustafsdottir 2013](journals.plos.org/plosone/article?id=10.1371/journal.pone.0080999), staining with WGA was done before fixation, during the live cell staining step, which was chosen because it resolved distorted WGA signals seen when permeabilization step was too long, as often necessary when processing a large number of plates). The Nature Protocols switch to using WGA post-fixation was a result of our experiments where we found that if we optimized WGA staining appropriately on fixed cells, the required concentration goes down significantly (40-fold, from 60 µg/mL to 1.5 μg/ml).


## <a name="Aut">Automated image acquisition</a>
### Microscope filter issues
In one experiment, we saw **illumination gradient effects** occur in the w3 (SYTO) channel (contact us for details - internal reference: 2008_12_04_Imaging_CDRP_for_MLPCN_%28Imaging_Platform%29:_Part_III_%28March-December_2010%29#2010_05_07_Email:_Illumination_correction_in_SYTO_channel) and w5 (Mito) channel (contact us for details - internal reference: 2008_12_04_Imaging_CDRP_for_MLPCN_%28Imaging_Platform%29:_Part_III_%28March-December_2010%29#2010_11_04_Email). In the SYTO case, this was noticed by Sigrun Gustafsdottir while training for a phenotype in which requests for positive cells always returned (i) cells from the same edge of the image, (ii) that appeared to be normal cells. (contact us for details - internal reference: 2008_12_04_Imaging_CDRP_for_MLPCN_%28Imaging_Platform%29:_Part_III_%28March-December_2010%29#2010_05_04_Email). In both cases, the artifact is characterized by an uneven illumination pattern in which one image edge is excessively dark. Usually this is apparent when checking the illumination correction function. All wells' images were affected, but for one channel only.

**Solution:** Filter fix by the vendor. The channel still has a slight gradient, but much reduced and correctable for by a posteriori illumination correction (contact us for details - internal reference: 2008_12_04_Imaging_CDRP_for_MLPCN_%28Imaging_Platform%29:_Part_III_%28March-December_2010%29#2010_05_20_Update_on_SYTO_staining)

### Image acquisition order
Be consistent in the order images are acquired; it's possible that some channels bleach a bit when imaging other channels. We advise imaging from red to blue, so that the emission of one fluorophore doesn't excite a fluorophore with overlapping emission/excitation wavelengths before the image for that channel is captured.

## <a name="Feat">Morphological image feature extraction from microscopy data</a>
## <a name="Norm">Normalize morphological features across plates</a>
## <a name="Cre">Create per-well profiles</a>
## <a name="Dat">Data analysis</a>

# <a name="Publications">Cell Painting datasets and publications</a>

This [spreadsheet](https://docs.google.com/spreadsheets/d/1iNzLmISGxXmDlmZk_Edw5Pp4WBp3pUsmcp8iR7NUFv4/edit#gid=1180021327
) lists publicly available Cell Painting datasets and related publications
