_**Please go to [Researchers involved](https://github.com/StructuralGenomicsConsortium/CNP18-DENVRdrp-VirtualScreen/wiki/Researchers-involved) for a list of researchers who contributed to this work**_  
***  

### New hit selection from HTS
**2023-12-13**  
In the first round of this library, only the top 100 compounds in the HTS were considered. However in line with the standard adopted for high-throughput screens in the READDI-AViDD consortia, these results were re-analyzed to include all compounds that fulfil the criteria: > Average inhibition HTS + 3×SD. This produced a cut-off at 64% inhibition giving 870 hits for consideration. These compounds were grouped into 63 clusters based on similarity and one compound was selected from each cluster. Comparing to the original selection, 12 compounds were present in the first. Of the remaining 51, 50 were available from LifeChemicals. 

These 50 compounds were screened through the [STOPLIGHT](https://stoplight.mml.unc.edu/) calculator and checked in an online [PAINs remover program](https://www.cbligand.org/PAINS/login.php). Non of the compounds were caught in the filters and thus were selected for purchasing. A list of the compounds can be found [in this DataWarrior file](https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/blob/9eb6b5d127d952665879aa4a9c279f2c5c6d2314/LifeChem%20raw%20data/LifeChemicals_expansion%20Dec.sdf). 


***

**2024-05-28**  
The selection has been tested in nano-luciferase DENV2 and DENV4 whole cell assays, with 15 compounds showing activity above [50% inhibition](https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/blob/main/LifeChem%20raw%20data/UCL0010_5_28_24_nLuc-SP_Jessica%20Smith.xlsx). EC<sub>50</sub> and whole cell cytotoxicity tests are ongoing. 


***  
**2024-08-08**

Of the 15 compounds that were taken to dose-response, 6 showed promising EC<sub>50</sub> values (<5 μM; RA-20563, -20564, -20572, -20576, -20577, -20592), and 3 compounds with EC<sub>50</sub> just above the cut-off of 5 μM (RA-20588, -20566, -20573). These we all evaluated for EC<sub>90</sub> and toxicity. One compound did not present a good therapeutic window (RA-20564), and only two compounds showed EC<sub>90</sub> <5 μM: RA-20588 and RA-20563 (as summarized [here](https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/blob/main/LifeChem%20raw%20data/UCL0010_7_2_24_EC50EC90Tox_JessicaSmith.xlsx)). Given the consistently poor activity for RA-20566 and RA-20573, these were excluded as well. Aggregation was also investigated for these compounds, which RA-20563 did not pass. Three compounds of interest remain:

![image](https://github.com/user-attachments/assets/2c2e546a-e794-4ca9-8751-65e68664663e)

***  
**2024-12-17**
These compounds have been run in additional assays, including SPR using DENV2 NS5 protein (RdRp + MTase), [solubility](https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/blob/main/LifeChem%20raw%20data/Solubility%20Results_2024-11-11_AViDDUCL-0028_Analiza.xlsx), and the gelbased assay to study inhibition of the RdRp activity on the DENV2 NS5 protein. SPR and RdRp inhibition data only given for compounds with activity and added as appendix below. The results are summarized here:  


![image](https://github.com/user-attachments/assets/2138420a-0c0e-46cf-9de7-9b82261afde5)  


Because of the lack of both inhibition and binding for RA-20576 and RA-20577, we decided to stop pursuing these as hits and to archive these series. The remaining compound, RA-20572 showed binding on SPR but no inhibition of RdRp in the gelbased assay. Further the low solubility was very poor for this compound, and could be the reason the the lack of inhibition in the gelbased assay (low-solubility compounds can perform poorly in this assay). Encouraged by the binding to NS5 on SPR for compound RA-20572 we set out to order a [small SAR library](https://github.com/StructuralGenomicsConsortium/CNP11-DENVRdrp-LifeChem/wiki/Expansion-RA-20572) to investigate if improved solubility could maintain binding and allow inhibition of RdRp.  

APPENDIX - The SPR results for RA-20572 are shown here:  

![image](https://github.com/user-attachments/assets/881f7195-a6b7-4e7e-9331-4b894ac4cb1f)  



In addition to the small expansion, it is also possible that the compound is binding to the MTase part of the NS5 protein that is used in the assays, hence work is ongoing at one of our collaborating labs to generate an assay that can help determine MTase activity. 


***
  





