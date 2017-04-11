This module contains the Pep2Gene algorithm for rapid protein and gene assignment from peptide data.  Briefly, Pep2Gene works by compiling a 4-mer -to- protein lookup database along with the gene data associated with each protein.  Using this, the proteins containing a given peptide can be rapidly determined by first using the 4-mer matches to radically narrow down the search space.  Pep2Gene database compilation takes less than half an hour on typical computers, for most mammalian proteomes, and annotation of thousands of peptides can be performed in minutes.

Note that, in order to obtain mapping data for the protein-to-gene step, the database compilation step sends a query to the NCBI Uniprot database; this therefore requires an internet connection.
***

##### `create_fasta_index(fasta_file, outputfile, labelParser = (lambda x: x), distinguish_leucine = True)`  
This generates a Pep2Gene database for the protein sequences in the provided FASTA file.  `labelParser` must be a function which returns a Uniprot protein accession when given a sequence header from the FASTA file.   `distinguish_leucine` determines whether peptides distinguished only by I/L replacement should be considered distinct.

##### `add_gene_ids(target_file, p2g_database, target_sheet = None, outputfile = None, inPlace = False, distinguish_leucine = True)`  
This uses a Pep2Gene database to annotate a provided PSM report with gene and protein assignments.  The `target_file` can be a Multiplierz PSM report in any file format; `p2g_database` must be a file produced by `create_fasta_index`.  For Excel files `target_sheet` can be used to specify which of a multi-sheet file should be annotated.  `distinguish_leucine` must be False if the same parameter was False when generating the database file.