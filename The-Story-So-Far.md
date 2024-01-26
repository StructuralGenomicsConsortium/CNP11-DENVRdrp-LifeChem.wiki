### Current status

This project has reached **step 3** in the [AViDD hit confirmation cascade](https://openlabnotebooks.org/avidd-filters-compound-filtering-sop-for-hit-to-lead/). 

In the [ongoing work section](https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/wiki/The-Story-So-Far#ongoing-work) results pending are listed.  

***
## Library selection and initial hits identification

### Library and high-throughput screening

For this series we ran a high-throughput screen (HTS) on a [Life Chemicals 50K Diversity library](https://lifechemicals.com/screening-libraries/pre-plated-diversity-sets). The assay used was a DENV2 Rdrp [picogreen assay], looking at single-point % inhibition. The top 100 compounds were selected and checked for assay interference (which was minimal). From these top 100 inhibitors, 64 clusters were created and one compound from each was selected and DENV2 Rdrp IC<sub>50</sub> was determined in the picogreen assay. This generated 10 compounds with good or moderate IC<sub>50</sub>.

<p align="left">
  <img width="720" height="400" src="https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/assets/135242493/cda255a3-0319-4c18-b325-8d032ef1446e">
</p>  

The compounds properties and IC<sub>50</sub> are summarized in this table:

<p align="left">
  <img width="455" height="245" src="https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/assets/135242493/2d15eaee-9559-4e1c-afc8-fdbfbe1dfc7e">
</p>  


### Additional testing
From the above compounds, the six compounds with the best IC<sub>50</sub> were moved into further studies: RA-2911, RA-2918, RA-2920, RA-2923, RA-2927, and RA-2956. 

Phenotypic screening on DENV2 and DENV 4 in a [Huh7] cell assay showed none of the compounds (RA-2911, RA-2918, RA-2923, RA-2927, and RA-2956) exerted any effect despite good activity on DENV2 Rdrp. This may relate to an inability to cross the cell membrane and reach the target protein, and ways to overcome this can be explored later if the project moves further.  

A gelbased assay (using similar conditions as described [here](https://doi.org/10.3390/v11040326) showed that RA-2911, RA-2920, RA-2923, RA-2927, and RA-2956 were able to block DENV Rdrp function. Only RA-2923 showed low effect on human mitochondrial RNA production; it's possible RA-2911, RA-2920, RA-2927, and RA-2956 will exhibit toxicity if taken further. Four compounds were submitted to solubility testing (RA-2911, RA-2918, RA-2920, RA-2956) and all exhibited were low or moderate solubility; again, further SAR exploration can focus on overcoming this.  




<p align="left">
  <img width="560" height="245" src="https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/assets/135242493/177b3e57-73fb-46fd-a08e-96ff12b79d12">
</p>  


### Expansion set 1
**2023-11-02**   
Based on the initial results, compound RA-2923 was the focus of our first expansion set; the compound exhibit good DENV2 Rdrp activity, and shows the least interaction with human mitochondrial RNA production. Solubility data is pending. 

For the first expansion set we decided to purchase compounds (via MolPort) that can provide insight on what is important for binding via:

* Truncation: removing separate parts of the molecule
* Scrambled: swapping the molecules moieties around
* Replacement: exchange subunits in the molecule
* Elongation: making the molecule larger (keeping flexibility)
* Conformation: locking part of the molecule through cyclisation, fixating the moieties in a specific orientation 

The 12 compounds selected are outlined below.   

<p align="left">
  <img width="770" height="525" src="https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/assets/135242493/33cef935-6281-4a1f-84b9-fa75bd2fdc26">
</p>  

### New hit selection from HTS
**2023-12-13**  
In the first round of this library, only the top 100 compounds in the HTS were considered. However in line with the standard adopted for high-throughput screens in the READDI-AViDD consortia, these results were re-analyzed to include all compounds that fulfil the criteria: > Average inhibition HTS + 3×SD. This produced a cut-off at 64% inhibition giving 870 hits for consideration. These compounds were grouped into 63 clusters based on similarity and one compound was selected from each cluster. Comparing to the original selection, 12 compounds were present in the first. Of the remaining 51, 50 were available from LifeChemicals. 

These 50 compounds were screened through the [STOPLIGHT](https://stoplight.mml.unc.edu/) calculator and checked in an online [PAINs remover program](https://www.cbligand.org/PAINS/login.php). Non of the compounds were caught in the filters and thus were selected for purchasing. A list of the compounds can be found [in this DataWarrior file](https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/blob/9eb6b5d127d952665879aa4a9c279f2c5c6d2314/LifeChem%20raw%20data/LifeChemicals_expansion%20Dec.sdf). 
 

### Results from RA-2923 expansion
**2024-01-26** 
In early January the 12 compound expansion library based on RA-2923 were tested in the DENV2 picogreen assay. Unfortunately a majority of the compounds were not active. It seems the cyclopropyl is important to binding as replacing this (as in RA-9741) produced an inactive compound. Similarly, truncating the RA-2923 and removing the cyclopropyl-oxadiazole generated an inactive compound (RA-9746). It seems the methoxy-benzene moiety is less important for binding, as removing or replacing it in RA-9742, -9743, -9744 retained some activity (4-6 fold reduction in activity). 


![image](https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/assets/135242493/fb86dc81-f8bc-4b79-b16a-676dbd878c25)




### Ongoing work

* Solubility for RA-2923 is pending.  

* Expansion set 1 has been purchased, delivery pending.   

* Review of the HTS has generated 50 new compounds which have been be ordered. 




