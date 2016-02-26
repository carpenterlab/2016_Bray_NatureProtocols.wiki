Welcome to the Cell Painting wiki!

See https://github.com/carpenterlab/2016_bray_natprot/blob/master/README.md for the supplementary website of the paper.

Create a [github account](https://help.github.com/articles/signing-up-for-a-new-github-account/) to edit this page or email your tip to dlogan@broadinstitute.org

# Table of Contents

# Tips, tricks, and updates to the Cell Painting protocol
## Experimental design considerations

## Image acquisition
## Microscope filter issues
In one experiment, we saw **illumination gradient effects** occur in the w3 (SYTO) channel (contact us for details - internal reference: 2008_12_04_Imaging_CDRP_for_MLPCN_%28Imaging_Platform%29:_Part_III_%28March-December_2010%29#2010_05_07_Email:_Illumination_correction_in_SYTO_channel) and w5 (Mito) channel (contact us for details - internal reference: 2008_12_04_Imaging_CDRP_for_MLPCN_%28Imaging_Platform%29:_Part_III_%28March-December_2010%29#2010_11_04_Email). In the SYTO case, this was noticed by Sigrun Gustafsdottir while training for a phenotype in which requests for positive cells always returned (i) cells from the same edge of the image, (ii) that appeared to be normal cells. (contact us for details - internal reference: 2008_12_04_Imaging_CDRP_for_MLPCN_%28Imaging_Platform%29:_Part_III_%28March-December_2010%29#2010_05_04_Email). In both cases, the artifact is characterized by an uneven illumination pattern in which one image edge is excessively dark. Usually this is apparent when checking the illumination correction function. All wells' images were affected, but for one channel only.
**Solution:** Filter fix by the vendor. The channel still has a slight gradient, but much reduced and correctable for by a posteriori illumination correction (contact us for details - internal reference: 2008_12_04_Imaging_CDRP_for_MLPCN_%28Imaging_Platform%29:_Part_III_%28March-December_2010%29#2010_05_20_Update_on_SYTO_staining)
