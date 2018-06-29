## Index of files

* OmniPath Interactions: [omnipath_interactions.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/version1/omnipath_interactions.tsv.gz)

* OmniPath PTMs: [omnipath_ptms.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/version1/omnipath_ptms.tsv.gz)

## OmniPath Interactions
[OmniPath](http://www.omnipathdb.org/) is a comprehensive collection of literature curated human signaling pathways. 

Open Targets present this information on the target profile page to show the interactors of a protein.


Filename: [omnipath_interactions.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/version1/omnipath_interactions.tsv.gz)

| Column name         | Description |
| --------------------|-------------| 
| source | source protein |
| target | target protein |
| is_directed | is the interaction directed |
| is_stimulation | stimulating effect of the interaction |
| is_inhibition | inhibiting effect of the interaction |
| dip_url | link to original [Database of Interacting Proteins](http://dip.doe-mbi.ucla.edu/dip/) when available |
| sources | database sources for this protein-protein interaction |
| references | bibliographic references |

## OmniPath PTMs

Post-translational modifications (PTMs) modulate protein function and contribute to the functional diversity of the proteome. PTMs of proteins are tracked as disease markers. PTMs can be used as molecular targets for developing target-specific therapies. Their characterisation is thus important in early drug development.

Protein phosphorylation is one example of a post-translational modification of proteins whereby a phosphate group is covalently attached to either a serine, threonine or tyrosine residue.
Characterization of post-translational modifications

Filename: [omnipath_ptms.tsv.gz](https://storage.googleapis.com/open-targets-biodatahack2018/version1/omnipath_ptms.tsv.gz)

| Column name         | Description |
| --------------------|-------------| 
| enzyme | source protein |
| substrate | target protein |
| residue_type | is the interaction directed |
| residue_offset | stimulating effect of the interaction |
| modification | type of PTM, e.g. phosphorylation, acetylation, methylation, etc. |
| sources | database sources for the described PTM |
| references | bibliographic references |
