## Index of files 

* Open Targets gene-disease associations per datatype: [gene_disease_associations_datatypes_with_expression.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_disease_associations_datatypes_with_expression.csv)
* Open Targets gene-disease associations per datasource:  [gene_disease_associations_datasources_with_expression.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_disease_associations_datasources_with_expression.csv)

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
