# Work In Progress: Some of the information might be incorrect.

## Index of files 

* Open Targets gene-disease associations per datatype: [gene_disease_associations_datatypes_with_expression.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_disease_associations_datatypes_with_expression.csv)
* Open Targets gene-disease associations per datasource:  [gene_disease_associations_datasources_with_expression.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_disease_associations_datasources_with_expression.csv)
* Gene information: [gene_info_qtq.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_info_qtq.csv)
* GTEx gene expression and disease relevance: [gene_disease_gtex_tissue_expression.csv.gz](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_disease_gtex_tissue_expression.csv.gz)
* Disease tissue location (EFO to Uberon): [disease_uberon_location.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/disease_uberon_location.csv)

## Combined Open Targets and PharmaProjects gene-indication pairs

Filename: [OpenTargets_Pprojects_drugs_TTlabel.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/OpenTargets_Pprojects_drugs_TTlabel.csv)

Number of rows (including header): **8,183**

This data set is subject to the following terms and conditions. By downloading these data from this site, you agree to these terms.

Informa Business Intelligence, Inc. (Informa) grants you a limited, revocable, non-exclusive, non-transferable right to use the Pharmaprojects data and information being made available for download (Informa Data) solely to the minimum extent necessary for your participation in the BioData West Open Targets Datathon taking place in San Francisco, CA on March 12, 2018. You will not acquire any ownership or intellectual property rights in the Informa Data, all of which belong to Informa. You may not share the Informa Data with any persons other than other participants of the Workshop. The Informa Data is provided “AS IS” without warrant of any kind. Informa is not liable to you or any third party for any adverse consequences arising as a result of the inaccuracy or incompleteness of the Informa Data. Informa will not be liable to you or any third party for any trading, investment, commercial or other decisions based on or made in reliance on the Informa Data. You will, no later than five (5) days after conclusion of the Workshop, permanently delete and destroy all copies of the Informa Data within your possession or control. It is understood and agreed that the Informa Data is being provided to you on a complimentary basis. As such, the total liability of Informa to you with respect to the Informa Data shall not exceed $10.

## PharmaProjects gene-indication pairs

Filename: [Pprojects_drugs_TTlabel.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/Pprojects_drugs_TTlabel.csv)

This data set is subject to the following terms and conditions.  By downloading these data from this site, you agree to these terms.

Informa Business Intelligence, Inc. (Informa) grants you a limited, revocable, non-exclusive, non-transferable right to use the Pharmaprojects data and information being made available for download (Informa Data) solely to the minimum extent necessary for your participation in the BioData West Open Targets Datathon taking place in San Francisco, CA on March 12, 2018.  You will not acquire any ownership or intellectual property rights in the Informa Data, all of which belong to Informa.  You may not share the Informa Data with any persons other than other participants of the Workshop.  The Informa Data is provided “AS IS” without warrant of any kind.  Informa is not liable to you or any third party for any adverse consequences arising as a result of the inaccuracy or incompleteness of the Informa Data.  Informa will not be liable to you or any third party for any trading, investment, commercial or other decisions based on or made in reliance on the Informa Data.  You will, no later than five (5) days after conclusion of the Workshop, permanently delete and destroy all copies of the Informa Data within your possession or control.  It is understood and agreed that the Informa Data is being provided to you on a complimentary basis.  As such, the total liability of Informa to you with respect to the Informa Data shall not exceed $10.

Number of rows (including header): **14,549**
 
**Note this data is interpreted from Pharmaprojects XML output (as of 5Aug2017) and cannot be kept in any form beyond the period of this workshop. Errors in interpretation may have occurred.**

| Column name         | Description |
| --------------------|-------------| 
| target_indication | Target indication pair |
| ensembl_gene_id | target identifier (ENSEMBL) |
| disease_id | disease identifier (EFO) |
| entrez_id | target identifier (EntrezGene) |
| MeSH_ID | disease identifier (Medical Subject Heading) |
| Disease Type | Neoplasm (cancer) or Non-Neoplasm |
| Clinical Label_PP (Succeeded; Clinical Failure; In Progress Clinical) | Indicates the best reported outcome for any asset for this target-indication pair |
| Furthest Phase | Indicates the furthest reported phase for any asset for this target-indication pair. This includes assets reported as In Progress Clinical |
| Therapeutic Direction (Activator; Inhibitor; Mixed/Unknown) | Indicates the collective nature of the assets if >90% are in the same direction |
| Indication with First Clinical Outcome of Target (Y;N) | Indicates whether the indication was the first one with a reported clinical outcome for the indicated target |
| Types of Assets (Selective; Non-Selective) | Indicated whether the assets are reported by Pharamaprojects to be against a single target or multiple targets |
| Suggested Dataset Utility (Training; Test; Neither) | For those TIP pairs reported as First Clinical Outcomes, we have chosen ~80% of these as "Training" and 20% as "Test", doing our best to balance the indications attempted by each.  Note that outcome data is very highly correlated (similar diseases are subsequently attempted with assets against a successfully treated disease), and so typical cross-validation schemes are not useful |
	
## Open Targets gene-disease associations per datatype 

Filename:  [gene_disease_associations_datatypes_with_expression.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_disease_associations_datatypes_with_expression.csv)

Number of rows x columns: **2,304,670 rows x 20 columns**

This file is a dump of the Open Targets database summarising all the gene-disease associations per type of evidence (genetics, somatic mutations, transcriptomic studies, clinical trials, affected pathways, disease relevant animal model, text-mining).

For convenience, we have added the GTEx specific expression when known.

| Column name         | Description |
| --------------------|-------------|
| target_indication   | target-disease pair |
| entrez_id           | Entrez gene identifier |
| ensembl_gene_id     | Ensembl gene identifier |
| symbol              | gene symbol |
| disease_id          | disease identifier |
| disease_label       | disease/GWAS trait/phenotype name |
| therapeutic_area    | therapeutic area for this disease/trait/phenotype, e.g., metabolic disease; genetic disorder |
| is_direct  | Is the association drawn from a direct evidence or propagated based on the disease classification? |
| overall_score       | overall score of the association (aggregate the others) |
| genetic_association   | genetic association score
| somatic_mutation | somatic mutation score (from all somatic datasources)|
| known_drug | Clinical trial score based on ChEMBL evidence |
| rna_expression | mRNA differential expression score |
| affected_pathway | Affected pathways score (combines Reactome and SlapEnrich) |
| animal_model | Animal model score based on Phenodigm |
| literature | Europe PMC score |
| tissue_label| Relevant tissue name when known |
| source| GTEx v6 |
| max_fold_change| gene expression fold change (if mRNA expression in the indicated tissue for this gene is at least 5-fold above the median tissue and within 5-fold of the highest expression tissue) |
| expression_score | normalised gene expression score for max_fold_change | 

```shell
head -10 gene_disease_associations_datatypes_with_expression.csv
target_indication,entrez_id,ensembl_gene_id,symbol,disease_id,disease_label,therapeutic_area,is_direct,overall_score,genetic_association,somatic_mutation,known_drug,rna_expression,affected_pathway,animal_model,literature,tissue_label,source,max_fold_change,expression_score
ENSG00000167113-Orphanet_183616,51117.0,ENSG00000167113,COQ4,Orphanet_183616,Genetic neuro-ophthalmological disease,eye disease; genetic disorder,False,1.0,1.0,0.0,0.0,0.0,0.0,0.0,0.0,Unspecified,Unspecified,0.0,0.0
ENSG00000173085-EFO_0000249,27235.0,ENSG00000173085,COQ2,EFO_0000249,Alzheimers disease,nervous system disease,True,0.014184,0.0,0.0,0.0,0.0,0.0,0.0,0.014184,Unspecified,Unspecified,0.0,0.0
ENSG00000198612-EFO_0004512,10920.0,ENSG00000198612,COPS8,EFO_0004512,bone measurement,measurement,False,0.0241172844,0.0241172844,0.0,0.0,0.0,0.0,0.0,0.0,Unspecified,Unspecified,0.0,0.0
ENSG00000181789-Orphanet_101987,22820.0,ENSG00000181789,COPG1,Orphanet_101987,Constitutional neutropenia,immune system disease; genetic disorder,False,0.14474,0.0,0.0,0.0,0.0,0.0,0.14474,0.0,Unspecified,Unspecified,0.0,0.0
ENSG00000119723-Orphanet_50,51004.0,ENSG00000119723,COQ6,Orphanet_50,Aicardi syndrome,eye disease; genetic disorder,True,0.1155,0.0,0.0,0.0,0.0,0.0,0.1155,0.0,Unspecified,Unspecified,0.0,0.0
ENSG00000138663-Orphanet_71862,51138.0,ENSG00000138663,COPS4,Orphanet_71862,Retinal dystrophy,eye disease; genetic disorder,False,0.132368888889,0.0,0.0,0.0,0.0,0.0,0.132368888889,0.0,Unspecified,Unspecified,0.0,0.0
ENSG00000121022-HP_0000118,10987.0,ENSG00000121022,COPS5,HP_0000118,Phenotypic abnormality,phenotype,False,0.0478056991922,0.0,0.0,0.0,0.0,0.0,0.0,0.0478056991922,Unspecified,Unspecified,0.0,0.0
ENSG00000181789-EFO_0000400,22820.0,ENSG00000181789,COPG1,EFO_0000400,diabetes mellitus,metabolic disease,False,0.08116,0.0,0.0,0.0,0.0,0.0,0.08116,0.0,Unspecified,Unspecified,0.0,0.0
ENSG00000138663-Orphanet_217607,51138.0,ENSG00000138663,COPS4,Orphanet_217607,Familial dilated cardiomyopathy,genetic disorder; cardiovascular disease,False,0.09196,0.0,0.0,0.0,0.0,0.0,0.09196,0.0,Unspecified,Unspecified,0.0,0.0
```

## Gene disease associations per datasource

Filename:  [gene_disease_associations_datasources_with_expression.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_disease_associations_datasources_with_expression.csv)

Number of rows x columns: **2,304,670 rows x 30 columns**

| Column name         | Description |
| --------------------|-------------|
| target_indication   | target-disease pair |
| entrez_id           | Entrez gene identifier |
| ensembl_gene_id     | Ensembl gene identifier |
| symbol              | gene symbol |
| disease_id          | disease identifier |
| disease_label       | disease/GWAS trait/phenotype |
| therapeutic_area    | therapeutic area for this disease/trait/phenotype, e.g., metabolic disease; genetic disorder |
| is_direct  | Is the association drawn from a direct evidence or propagated based on the disease classification?|
| overall_score       | overall score of the association (aggregate the others) |
| expression_atlas    | Expression Atlas association score
| uniprot             | UniProt genetic score |
| gwas_catalog        | GWAS Catalog genetic score |
| phewas_catalog      | PheWAS Catalog genetic score |
| eva| EVA (ClinVar) genetic score |
| uniprot_literature| UniProt literature curated genetic score |
| genomics_england| Genomics England PanelApp genetic score |
| gene2phenotype| Gene2Phenotype genetic score |
| reactome| Reactome affected pathways score |
| slapenrich| SlapEnrich cancer affected pathways score |
| phenodigm| Phenodigm (Animal model) score |
| cancer_gene_census| Cancer Gene Census score |
| eva_somatic| EVA (ClinVar) somatic mutations score |
| uniprot_somatic| UniProt somatic mutations score |
| intogen| InToGEN cancer driver gene score |
| chembl| ChEMBL clinical trial score |
| europepmc| EuroPMC literature score |
| tissue_label| Relevant tissue name when known |
| source| GTEx v6 |
| max_fold_change| gene expression fold change (if mRNA expression in the indicated tissue for this gene is at least 5-fold above the median tissue and within 5-fold of the highest expression tissue) |
| expression_score | normalised gene expression score for max_fold_change | 

```shell
head -10 gene_disease_associations_datasources_with_expression.csv
target_indication,entrez_id,ensembl_gene_id,symbol,disease_id,disease_label,therapeutic_area,is_direct,overall_score,expression_atlas,uniprot,gwas_catalog,phewas_catalog,eva,uniprot_literature,genomics_england,gene2phenotype,reactome,slapenrich,phenodigm,cancer_gene_census,eva_somatic,uniprot_somatic,intogen,chembl,europepmc,tissue_label,source,max_fold_change,expression_score
ENSG00000167113-Orphanet_183616,51117.0,ENSG00000167113,COQ4,Orphanet_183616,Genetic neuro-ophthalmological disease,eye disease; genetic disorder,False,1.0,0.0,0.0,0.0,0.0,0.0,0.0,1.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,Unspecified,Unspecified,0.0,0.0
ENSG00000173085-EFO_0000249,27235.0,ENSG00000173085,COQ2,EFO_0000249,Alzheimers disease,nervous system disease,True,0.014184,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.014184,Unspecified,Unspecified,0.0,0.0
ENSG00000198612-EFO_0004512,10920.0,ENSG00000198612,COPS8,EFO_0004512,bone measurement,measurement,False,0.0241172844,0.0,0.0,0.0241172844,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,Unspecified,Unspecified,0.0,0.0
ENSG00000181789-Orphanet_101987,22820.0,ENSG00000181789,COPG1,Orphanet_101987,Constitutional neutropenia,immune system disease; genetic disorder,False,0.14474,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.14474,0.0,0.0,0.0,0.0,0.0,0.0,Unspecified,Unspecified,0.0,0.0
ENSG00000119723-Orphanet_50,51004.0,ENSG00000119723,COQ6,Orphanet_50,Aicardi syndrome,eye disease; genetic disorder,True,0.1155,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.1155,0.0,0.0,0.0,0.0,0.0,0.0,Unspecified,Unspecified,0.0,0.0
ENSG00000138663-Orphanet_71862,51138.0,ENSG00000138663,COPS4,Orphanet_71862,Retinal dystrophy,eye disease; genetic disorder,False,0.132368888889,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.132368888889,0.0,0.0,0.0,0.0,0.0,0.0,Unspecified,Unspecified,0.0,0.0
ENSG00000121022-HP_0000118,10987.0,ENSG00000121022,COPS5,HP_0000118,Phenotypic abnormality,phenotype,False,0.0478056991922,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0478056991922,Unspecified,Unspecified,0.0,0.0
ENSG00000181789-EFO_0000400,22820.0,ENSG00000181789,COPG1,EFO_0000400,diabetes mellitus,metabolic disease,False,0.08116,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.08116,0.0,0.0,0.0,0.0,0.0,0.0,Unspecified,Unspecified,0.0,0.0
ENSG00000138663-Orphanet_217607,51138.0,ENSG00000138663,COPS4,Orphanet_217607,Familial dilated cardiomyopathy,genetic disorder; cardiovascular disease,False,0.09196,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.09196,0.0,0.0,0.0,0.0,0.0,0.0,Unspecified,Unspecified,0.0,0.0
```

# Supplementary files for prediction methods

## Gene information 

Filename: [gene_info_qtq.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_info_qtq.csv)

All the gene features you might need to build your prediction model are stored in this file. 
It contains the symbol, identifiers (gene locus and protein), type (e.g. protein-coding or not), cellular location, protein class) of the genes as well as their Gene Ontology annotations.

| Column name         | Description |
| --------------------|-------------| 
| symbol | gene symbol |
| hgnc_id | HGNC official identifier |
| entrez_id |  Entrez gene identifier |
| ensembl_gene_id | ENSEMBL gene identifier |
| uniprot_id | UniProt protein identifier (note that there can be several proteins for one gene) |
| locus_type | type of this genomic locus |
| locus_group | group classification for this genomic locus |
| go_id | Gene Ontology (GO)  term identifier |
| go_label | Gene Ontology (GO) term name |
|evidence_type | evidence type according to GO (please refer to )|
|reported_count | how many times this type of evidence has been reported (useful for replicability) |
|protein_class | ChEMBL druggable genome classification of the protein |
|target_class | target class |
|topology_type | topology information |
|target_location | Cellular location |
|ExAC_LoF | Resilient to Loss of Function according to ExAC |
|pc_mouse_gene_identity | mouse ortholog |
|GTEX_median_all_tissues | median expression across all GTEx tissues |
|description | gene description |

## GTEx gene expression and disease relevance

Filename: [gene_disease_gtex_tissue_expression.csv.gz](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_disease_gtex_tissue_expression.csv.gz)

This compressed file contains the relation between 2 important pieces of information to build the prediction model:
*  A) The relevant tissue for a disease from a systematic mining of the scientific literature (see [this scientific report by Vinod Kumar and colleagues at GSK](https://www.nature.com/articles/srep36205))
* B) The genes specifically expressed in the disease-affected tissue

Hence, it's possible to combine the tissue and expression in your model to assess if successful drug targets are also expressed at the protein-level.

| Column name         | Description |
| --------------------|-------------| 
| entrez_id |  Entrez gene identifier |
| ensembl_gene_id | ENSEMBL gene identifier |
| symbol | gene symbol |
| disease_id | disease identifier |
| disease_label | disease name |
| tissue_label | tissue name as described in GTEx |
| source | GTEx version 6 |
| max_fold_change | gene expression fold change (if mRNA expression in the indicated tissue for this gene is at least 5-fold above the median tissue and within 5-fold of the highest expression tissue) |
| expression_score | normalised gene expression score for max_fold_change | 

In the example below, the gene MUC7 is specifically expressed in the Salivary Gland.
```shell
gunzip -c gene_disease_gtex_tissue_expression.csv.gz | head -5
0,entrez_id,ensembl_gene_id,symbol,disease_id,disease_label,tissue_label,source,max_fold_change,expression_score
0,4589,ENSG00000171195,MUC7,EFO_0007383,Mumps virus infectious disease,Minor Salivary Gland,GTExv6,57385.21,0.99
1,4589,ENSG00000171195,MUC7,EFO_1000384,Mixed Tumor of the Salivary Gland,Minor Salivary Gland,GTExv6,57385.21,0.99
2,4589,ENSG00000171195,MUC7,EFO_0003826,salivary gland neoplasm,Minor Salivary Gland,GTExv6,57385.21,0.99
3,4589,ENSG00000171195,MUC7,EFO_1000344,Major Salivary Gland Carcinoma,Minor Salivary Gland,GTExv6,57385.21,0.99
```
We can double-check that on the [Open Targets portal](http://www.targetvalidation.org/target/ENSG00000171195):

![MUC7 RNA expression](https://github.com/opentargets/biodatawest_hackathon/raw/master/resources/MUC7_RNA_expression.png)

## Disease tissue location (EFO to Uberon)

Filename: [disease_uberon_location.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/disease_uberon_location.csv)

Open Targets integrates disease, phenotype and anatomical information using controlled vocabularies organised in ontologies. The [Experimental Factor Ontology (EFO)](https://www.ebi.ac.uk/efo/) developed and maintained at EMBL-EBI is used extensively in Open Targets to annotate the evidence linking a gene to a disease, GWAS trait or phenotype. EFO contains information about the relevant tissue for a disease too. In this case, tissues are annotated using the [Uberon](http://uberon.github.io/) cross-species ontology which covers anatomical structures. The following file is an index of disease and the 'location' of the disease in a tissue.


| Column name         | Description |
| --------------------|-------------|
| disease_id | disease identifier |
| disease_location_id | UBERON location identifier |
| disease_location_label | UBERON location corresponding name |

For instance, the following rows:
```
41,EFO_0003760,UBERON_0000955,brain
42,EFO_1000310,UBERON_0000160,intestine
```
corresponds to 
* central nervous system cyst (EFO_0003760) located in the brain
* Juvenile Polyp (EFO_1000310) located in the intestine

You can use the anatomical location feature in your prediction method. 



