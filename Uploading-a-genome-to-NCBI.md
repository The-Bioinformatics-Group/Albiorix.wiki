# Step 1 - Register on NCBI
Create an account on NCBI [here](https://www.ncbi.nlm.nih.gov/account/register/)

# Step 2 - Register a BioProject
Follow the steps on the [BioProject submission page](https://submit.ncbi.nlm.nih.gov/subs/bioproject/)
* 1 - Submitter
  * Enter your contact details - name, email address and postal address
* 2 - Project Type
  * Specify the project data type (genome sequencing and assembly, metagenome, transcriptome, etc.)
  * Specify the sample scope (monoisolate, multiisolate, multispecies, etc.)
* 3 - Target
  * Specify the organism name and strain details, and give a brief description
* 4 - General Info
  * Specify when you want the project information to be released - immediately or on a specified date
  * Specify the project title and public description
  * State the relevance of the project - agricultural, medical, model organism, etc.
  * State whether the project is part of a larger initiative (uncommon)
  * Give details of any grants related to the project
* 5 - BioSample
  * If BioSamples have already been registered, they can be assigned to this BioProject if relevant
* 6 - Publications
  * Add links to any publications relevant to the project
* 7 - Overview
  * Check details prior to submission

# Step 3 - Register a BioSample
Follow the steps on the [BioSample submission page](https://submit.ncbi.nlm.nih.gov/subs/biosample/)
* 1 - Submitter
  * Enter your contact details - name, email address and postal address
* 2 - General Info
  * Specify when you want the project information to be released - immediately or on a specified date
  * Specify whether you intend to upload batch/multiple BioSamples, or a single BioSample
* 3 - Sample Type
  * Specify the sample type - microbe, model organism, metagenome, human, virus, etc.
* 4 - Attributes
  * Specify the sample name, organism name, strain, etc., and other attributes related to collection, culturing, etc.
* 5 - BioProject
  * If the relevant BioProject has already been registered, this BioSample can be assigned to it now
* 6 - Description
  * Specify the project title and public description
* 7 - Overview
  * Check details prior to submission

# Step 4 - Preparing data for submission
Before anything else, BLAST the genes at the end of each contig, to ensure that the wraparound of the circular replicon hasn't cut any genes in half

## Fasta file preparation
* Separate the files, one contig/replicon per fasta, and suffix them as .fsa
* For chromosomes, use the following definition line format:
 * >SpeGenStr_Chrom [organism=] [strain=] [gcode=11]
* For plasmids, use the following definition line format:
 * >SpeGenStr_pStr-X [organism=] [strain=] [plasmid-name=pStr-X] [completeness=complete] [topology=circular] [gcode=11] [location=plasmid]

**TIDY UP BELOW THIS LINE**

## Annotation file preparation
 * Separate the GenBank files, one contig/replicon per GenBank
 * Ensure that the header is `>Features SpeGenStr_Chrom/pStr-X`
 * Replace the locus tags with the SpeGenStr alternative using grep
 * Changes to implement based on the [Prokaryotic Genome Annotation Guide](https://www.ncbi.nlm.nih.gov/genbank/genomesubmit_annotation/)
  * If the product name contains a molecular weight in kDa, BLASTp the sequence and try to find an alternative, e.g. subunit X
   * Put the original name in a note field
  * Greek letters should be in lower-case, except for Delta "in the context of steroid/fatty acid metabolism nomenclature"
  * Un-capitalise where possible, except with e.g. abbreviations
   * This can be achieved using grep - `sed -i 's/Word/word/g' filename`
* If the product name contains a species name, e.g. 'Agrobacterium tumefaciens protein', BLASTp and replace where possible; if not, label as 'hypothetical protein'
   * Put the original name in a note field
 * Other changes
  * Check for trailing underscores in product names, and remove these
   * Put the original name in a note field
  * Check for names ending with square brackets, and replace these with regular brackets
  * If possible, if two genes have the same name but different products, if this difference is trivial, the rename one to match the other
  * For the sake of tidiness, consider removing '_1', '_2', etc. from the ends of gene names
  * If the GenBank is the result of the GenBank_Consensus.py script, remove any notes stating 'From [filename].gbk'
   * Similarly, remove any inferences stating 'Similar to *.fasta'
    * Try using the following command after checking '.fasta' with `grep`: `sed -i '/.fasta/d' *.tbl`
  * Check the more obscure feature types, like 'ncRNA_class', to ensure they are what they claim to be
 * Once all changes are made, run the files through the GenBank_to_NCBI_tbl.py script, with the identifier GotUniMarDep, and if possible, fix any errors noted
* Once everything is checked, download a submission template and genome structured comment from the [submission portal](https://submit.ncbi.nlm.nih.gov/templates/)
and fill in the relevant details
* Use tbl2asn to check your files
 * path\to\tbl2asn.exe -p path\to\directory -t template_file.sbt -M n -Z discrep -w structured_comment.asm
* Run through the [consistency checker on the NCBI website](https://www.ncbi.nlm.nih.gov/genomes/frameshifts/frameshifts.cgi)