### New hit selection from HTS
**2023-12-13**  
In the first round of this library, only the top 100 compounds in the HTS were considered. However in line with the standard adopted for high-throughput screens in the READDI-AViDD consortia, these results were re-analyzed to include all compounds that fulfil the criteria: > Average inhibition HTS + 3×SD. This produced a cut-off at 64% inhibition giving 870 hits for consideration. These compounds were grouped into 63 clusters based on similarity and one compound was selected from each cluster. Comparing to the original selection, 12 compounds were present in the first. Of the remaining 51, 50 were available from LifeChemicals. 

These 50 compounds were screened through the [STOPLIGHT](https://stoplight.mml.unc.edu/) calculator and checked in an online [PAINs remover program](https://www.cbligand.org/PAINS/login.php). Non of the compounds were caught in the filters and thus were selected for purchasing. A list of the compounds can be found [in this DataWarrior file](https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/blob/9eb6b5d127d952665879aa4a9c279f2c5c6d2314/LifeChem%20raw%20data/LifeChemicals_expansion%20Dec.sdf). 


***

**2024-05-28**  
The selection has been tested in nano-luciferase DENV2 and DENV4 whole cell assays, with 15 compounds showing activity above [50% inhibition](https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/blob/main/LifeChem%20raw%20data/UCL0010_5_28_24_nLuc-SP_Jessica%20Smith.xlsx). EC<sub>50</sub> and whole cell cytotoxicity tests are ongoing. 



