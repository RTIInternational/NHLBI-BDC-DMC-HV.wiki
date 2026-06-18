# Glossary for Semantic Review Curator App
Curator app is a tool for reviewing and correcting which CURIE gets assigned to each variable in the YAML transform files — making sure
  the right ontology concept is mapped to each clinical measurement or condition.


### CURIE 
CURIE stands for Compact URI Expression. It was defined by the W3C (the web standards body) as a way to shorten long URIs into a readable prefix:value
  format. The general pattern is: PREFIX:LocalID
  BioData Catalyst adopted CURIEs as the standard way to reference ontology concepts in the BDCHM (BioData Catalyst Harmonized Model) because they are:
   - Compact — easier to read and write than full URIs like http://purl.obolibrary.org/obo/MONDO_0004979
   - Resolvable — tools like OLS4 (Ontology Lookup Service) and Athena can look them up via REST API given just the CURIE
   - Vocabulary-agnostic — the same format works across MONDO, HPO, OMOP, RxNorm, ATC, LOINC, etc.

