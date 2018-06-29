# Work In Progress: Some of the information might be incorrect.

## Index of datasets 

* [Open Targets gene-disease associations](https://github.com/opentargets/BioDataHack_2018/wiki/Gene-Disease-Associations)

* [Gene information](https://github.com/opentargets/BioDataHack_2018/wiki/Gene-Information)

* Disease tissue location (EFO to Uberon): [disease_uberon_location.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/disease_uberon_location.csv)
* Open Targets similar diseases (based on targets in common) [relation-shared-target.json.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-target.json.gz) [relation-shared-target.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/relation-shared-target.tsv.gz)
* Similar targets (based on diseases in common)
	

# Supplementary files for prediction methods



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
