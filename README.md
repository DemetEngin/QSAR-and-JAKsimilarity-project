# Predicting Compound Potency from Chemical Structure (`qsar_pIC50.ipynb`)

A QSAR regression workflow built to learn the process, not to beat a benchmark. 

## Data Cleaning and Target Verification

The published dataset I started from, SMILES_Big_Data_Set.csv (16,087 rows), mixes two distinct numeric values in the pIC50 column separated by a wide gap (13,126 rows between 0-1 and 1,911 rows between 4.26-10.97, 1,050 blank or non-numeric rows). 
The second widest gap anywhere in the column is 0.19, so the 3.26 wide gap is structural.

Also, the dataset's stated description ("several target proteins, including thrombin, kinase and protease") does not match the molecules. 
Checking random structures against ChEMBL pointed to JAK-family kinase inhibition (predominantly JAK2) rather than thrombin or proteases:
* **Sample 1 (seed 42, 35 matched molecules):** 33 tested on JAK2 (94%)
* **Sample 2 (seed 7, 25 matched molecules):** 25 tested on JAK2 (100%) 

Filtering pIC50, standardizing structures to canonical SMILES (largest fragment, cleanup, normalization, uncharging), and dropping compounds whose replicate measurements span more than 1.0 log unit (taking the median for the rest) leaves **1,704 compounds**. 
Because 98.1% of these have pIC50 >= 5, the problem is treated as regression rather than threshold classification.

## Modeling and Validation 

Final notebook results (scaffold split), measured once on a test set of 259 compounds:
* **Test MAE:** **0.630** (ECFP6 + RandomForest)
* **Test RMSE:** **0.807**
* **Test R²:** **0.536**
* **Comparison (random split, same model):** **MAE 0.490, R² 0.692**

Splitting the data randomly lets structural relatives be on both sides of the split, so the model is tested on molecules it has already seen. 
A scaffold split separates chemical families and gives a lower, truthful score.

**Where the score comes from**

Every one of the 1,704 compounds is predicted by cross-validation that holds scaffold families together, and the results below cover the 381 compounds in the ten families with 20 or more members.

Across those 381 compounds, 62.8% of the variation is between families rather than inside them, so most of the score is family-level. 
But the model is not simply recalling family averages. It is tested on families it has never seen, and it still scores better than the family-average baseline. Inside an unseen family it orders compounds at a Spearman of 0.40 to 0.45, better than chance, and worse than its ability to tell families apart.

## Cross Kinase Selectivity Check (`jak_similarity.ipynb`)

To test whether a model trained on JAK2 should be expected to say anything about JAK1, JAK3 or TYK2, `jak_similarity.ipynb` aligns the four human sequences:

* **Full-length sequence identity:** 43.9%
* **JH1 kinase domain identity:** 55.3%

* **Full-length sequence similarity:** 61.4%
* **JH1 kinase domain similarity:** 72.0%

The drug-binding domain is the more conserved of the two, as expected.
Similarity also counts identity, which is why the similarity score is higher than the identity score.
55% is moderate, not near-identical, so a model trained on JAK2 data should not be read as a JAK-family model.

## Repository

* qsar_pIC50.ipynb - data cleaning, physicochemical/Lipinski summary, fingerprint/descriptor modeling, scaffold vs. random splits, and scaffold-mean baseline
* jak_similarity.ipynb - pairwise/multiple sequence comparison of JAK1, JAK2, JAK3, and TYK2 (full-length and JH1 domain)
* README.md - project report
* requirements.txt - requirements for running
  
The dataset is not included here, download `SMILES_Big_Data_Set.csv` from its original source and set `CSV_PATH` in the first cell.
`jak_similarity.ipynb` needs four FASTA files from UniProt: P23458 (JAK1), O60674 (JAK2), P52333 (JAK3), P29597 (TYK2).
Set them as PATH_JAK1, PATH_JAK2, PATH_JAK3, PATH_TYK2 in this order.

## References

1. Mongadi IL, Rapulenyane N, Mahlangu WB, Oyourou J-N. Application of machine learning models for predicting pIC50 values of plasticizers against cytochrome P450 aromatase. *Chemistry*. 2026;8(5):68.
   [doi:10.3390/chemistry8050068](https://doi.org/10.3390/chemistry8050068)
2. Dara S, Dhamercherla S, Jadav SS, Babu CM, Ahsan MJ. Machine learning in drug discovery: a review. *Artif Intell Rev*. 2022;55(3):1947-99.
   [doi:10.1007/s10462-021-10058-4](https://doi.org/10.1007/s10462-021-10058-4)
3. Espinoza GZ, Angelo RM, Oliveira PR, Honorio KM. Evaluating deep learning models for predicting ALK-5 inhibition. *PLoS One*. 2021;16(1):e0246126.
   [doi:10.1371/journal.pone.0246126](https://doi.org/10.1371/journal.pone.0246126)

## A note on tooling ##
The ChEMBL lookup script is not included here, it was written with the help of AI.