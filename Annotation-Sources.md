The annotation sources are made up of the following onotologies: DO, PW, and MP. Each ontology and annotation has its own source, (e.g. - rgd-do-ont and rgd-do-annot for RGD Disease Ontology and RGD Disease Ontology Annotation, respectively.)

The ontology sources loads the DAG, and must be run before the annotation source. The files conform to the standards published by the GO Consortium. 

The annotation sources do not use the configuration file found in "main/resources". Instead each source is coded to respond to the type column in the GAF file. The if-else if statements begin around line 398 and end around line 444 in the source files of each annotation loader. Currently Gene, Protein, and QTLs are the only Bioentities are being handled. Simply add a new else-if block to add a new type. 

