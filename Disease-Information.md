## Index of files

* Disease information (EFO): [disease_data.json](https://storage.googleapis.com/open-targets-biodatahack2018/version1/disease_data.json) or [disease_data.tsv](https://storage.googleapis.com/open-targets-biodatahack2018/version1/disease_data.tsv)

* Disease tissue location (EFO to Uberon): [disease_uberon_location.csv](https://storage.googleapis.com/open-targets-biodatahack2018/version1/disease_uberon_location.csv)

## Disease information (EFO)

Open Targets represent rare and common diseases, phenotypes, measurements using the Experimental Factor Ontology (EFO).
The following files contains basic information about the diseases (label, subclass relationships and associated phenotypes from HPO).

| Column name         | Description |
| --------------------|-------------|
| disease_id | disease identifier |
| disease_label | preferred name for the disease |
| path_to_root | parent-child relationship defining the classification. There can be several paths |
| phenotypes | list of phenotypes associated to the disease when available |

## Disease tissue location (EFO to Uberon)

Filename: [disease_uberon_location.csv](https://storage.googleapis.com/open-targets-biodatahack2018/version1/disease_uberon_location.csv)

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

You can use the anatomical location feature in your drug repurposing prediction method. 
