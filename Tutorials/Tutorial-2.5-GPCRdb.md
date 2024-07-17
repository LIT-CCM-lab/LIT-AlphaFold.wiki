## Introduction

In this tutorial you will learn how to set up the *.yaml* filter file which queries GPCRdb to select structures with specific structural annotations.
The filter file below contains all the implemented fields used for template filtering.
The fields *excluded_pdb* and *subset_pdb* are generic and not limited just to GPCRdb queries.
Certain fields accept only specific values, which are indicated in the example if possible.
```
'database': 'GPCRdb_r'
'excluded_pdb': [] # Common filed to all filter files
'subset_pdb': []   # Common filed to all filter files

# list fields

'signalling_protein': ['G protein', 'Arrestin']
'protein':
   - 'cxcr4_human' # All protins have their UniProt name in lowercase letters followed by the species
'excluded_protein':
   - 'ccr5_human' # All protins have their UniProt name in lowercase letters followed by the species
'ligand_function':
   - 'Agonist'
   - 'Agonist (partial)'
   - 'Partial agonist'
   - 'Allosteric agonist'
   - 'Antagonist'
   - 'Allosteric antagonist'
   - 'Inverse agonist'
   - 'Ago-PAM' #Agonist and positive allosteric modulator
   - 'PAM' #Positive allosteric modulator
   - 'NAM' #Negative allosteric modulator
   - 'unknown'
'class': 
   - 'Class A (Rhodopsin)'
   - 'Class B1 (Secretin)'
   - 'Class B2 (Adhesion)'
   - 'Class C (Glutamate)'
   - 'Class D1 (Ste2-like fungal pheromone)'
   - 'Class F (Frizzled)'
   - 'Class T (Taste 2)'
'species':
   - 'Homo sapiens'
   - 'Xenopus laevis' #African clawed frog
   - 'Bos taurus' #Bovine
   - 'Canis lupus familiaris' #Dog
   - 'Cavia porcellus' #Guinea-pig
   - 'Hasarius adansoni'
   - 'Todarodes pacificus' #Japanese flying squid
   - 'Mus musculus' #Mouse
   - 'Oryctolagus cuniculus' #Rabbit
   - 'Rattus norvegicus' #Rat
   - 'Human cytomegalovirus'
   - 'Saccharomyces cerevisiae'
   - 'Epstein-Barr virus'
   - 'Meleagris gallopavo' #Wild turkey
   - 'Danio rerio' #Zebrafish
'state': ['Active', 'Inactive', 'Intermediate', 'Other']
'type': ['Electron microscopy', 'X-ray diffraction']

# boolean fields

'apo': False # True

# single values fields

'publication_date': '2100-01-01' #YYYY-MM-DD
'resolution': 10.0
```

The fields are divided in three categories depending on the accepted datatype:
* *list*, these fields have a list of acceptable values indicated between square brackets *[]* or by bullet points with *-*.
* *boolean*, only the *apo* field, selects apo-protein structures if True or holo-protein structures if False, if not included selects both
* *single value*, used for *publication_date* and *resoultion*, selects entries with a lower value than the specified one.

In the case of CXCR4 we might be interested in removing all templates of CXCR4, and selecting as templates only human receptors, bound to an antagonist, with resolution less than 3.5 and pusblished before 2020-03-08. The filter file in this case will be:
```
'database': 'GPCRdb_r'

# list fields

'excluded_protein':
   - 'cxcr4_human' # All protins have their UniProt name in lowercase letters followed by the species
'ligand_function':
   - 'Antagonist'
'species':
   - 'Homo sapiens'

# single values fields

'publication_date': '2020-03-08'
'resolution': 3.5
```

## Conclusion
In this tutorial you have learned how to setup a query file for filtering template structures using GPCRdb annotations.