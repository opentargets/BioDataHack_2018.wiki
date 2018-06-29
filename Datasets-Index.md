# Work In Progress: Some of the information might be incorrect.

## Index of datasets 

* [Open Targets gene-disease associations](https://github.com/opentargets/BioDataHack_2018/wiki/Gene-Disease-Associations)

* Gene information: [gene_info_qtq.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_info_qtq.csv)
* GTEx gene expression and disease relevance: [gene_disease_gtex_tissue_expression.csv.gz](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_disease_gtex_tissue_expression.csv.gz)
* Disease tissue location (EFO to Uberon): [disease_uberon_location.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/disease_uberon_location.csv)
* Open Targets similar diseases (based on targets in common) [relation-shared-target.json.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-target.json.gz) [relation-shared-target.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-target.tsv.gz)
* Similar targets (based on diseases in common)
	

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

You can use the anatomical location feature in your drug repurposing prediction method. 

## Open Targets similar diseases (based on targets in common)

Filename: json format [relation-shared-target.json.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-target.json.gz)

Number of records: **557,122**

Filename: tsv format [relation-shared-target.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-target.tsv.gz)

Number of rows x columns: **557,122 rows x 10 columns**

Open Targets introduced the concept of similarity on diseases based on the number of shared targets.
For instance, if you look at the [Asthma disease profile page](http://www.targetvalidation.org/disease/EFO_0000270), the section "similar diseases (based on targets in common)" displays similar diseases sharing the same target. 
![Similar diseases for Asthma](https://github.com/opentargets/BioDataHack_2018/raw/master/resources/bh_ot_similar_diseases_asthma.GIF)

For instance, clicking on "Chronic Obstructive Pulmonary Disease" will display a list of shared targets.

![Shared targets between Asthma and Chronic Obstructive Pulmonary Disease](https://github.com/opentargets/BioDataHack_2018/raw/master/resources/bh_ot_similar_diseases_asthma_vs_copd.GIF)

The data in [relation-shared-target.json.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-target.json.gz) is a dump of this information and 2 examples of similar diseases are given below: 

```json
{
  "sort": [
    "relation-shared-target#DOID_0050890-EFO_0000584"
  ],
  "_type": "relation-shared-target",
  "_routing": "DOID_0050890",
  "_source": {
    "shared_targets": [
      "ENSG00000164400"
    ],
    "object": {
      "id": "EFO_0000584",
      "links": {
        "targets_count": 18
      },
      "label": "infectious meningitis"
    },
    "scores": {
      "overlap": 0.22265818869331525
    },
    "counts": {
      "shared_count": 1,
      "union_count": 20
    },
    "id": "DOID_0050890-EFO_0000584",
    "subject": {
      "id": "DOID_0050890",
      "links": {
        "targets_count": 3
      },
      "label": "synucleinopathy"
    }
  },
  "_score": null,
  "_index": "18.06_relation-data",
  "_id": "DOID_0050890-EFO_0000584"
}
{
  "sort": [
    "relation-shared-target#DOID_0050890-EFO_0003030"
  ],
  "_type": "relation-shared-target",
  "_routing": "DOID_0050890",
  "_source": {
    "shared_targets": [
      "ENSG00000164400"
    ],
    "object": {
      "id": "EFO_0003030",
      "links": {
        "targets_count": 7
      },
      "label": "abscess"
    },
    "scores": {
      "overlap": 0.33106914536924065
    },
    "counts": {
      "shared_count": 1,
      "union_count": 9
    },
    "id": "DOID_0050890-EFO_0003030",
    "subject": {
      "id": "DOID_0050890",
      "links": {
        "targets_count": 3
      },
      "label": "synucleinopathy"
    }
  },
  "_score": null,
  "_index": "18.06_relation-data",
  "_id": "DOID_0050890-EFO_0003030"
}
```
## Similar targets (based on diseases in common)

Files in json format:
* [relation-shared-disease-0.json.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-0.json.gz)
* [relation-shared-disease-1.json.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-1.json.gz)
* [relation-shared-disease-2.json.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-2.json.gz)
* [relation-shared-disease-3.json.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-3.json.gz)
* [relation-shared-disease-4.json.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-4.json.gz)
* [relation-shared-disease-5.json.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-5.json.gz)
* [relation-shared-disease-6.json.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-6.json.gz)
* [relation-shared-disease-7.json.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-7.json.gz)

Files in tsv format:
* [relation-shared-disease-0.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-0.tsv.gz)
* [relation-shared-disease-1.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-1.tsv.gz)
* [relation-shared-disease-2.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-2.tsv.gz)
* [relation-shared-disease-3.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-3.tsv.gz)
* [relation-shared-disease-4.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-4.tsv.gz)
* [relation-shared-disease-5.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-5.tsv.gz)
* [relation-shared-disease-6.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-6.tsv.gz)
* [relation-shared-disease-7.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-disease-7.tsv.gz)
