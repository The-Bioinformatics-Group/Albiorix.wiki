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
  * `>SpeGenStr_Chrom [organism=] [strain=] [gcode=11]`
* For plasmids, use the following definition line format:
  * `>SpeGenStr_pStr-X [organism=] [strain=] [plasmid-name=pStr-X] [completeness=complete] [topology=circular] [gcode=11] [location=plasmid]`

## Annotation file preparation
* Ensure you are using suitable locus tags, such as the format SpeGenStr; if needed, replace all instances using `sed`
* Based on the [Prokaryotic Genome Annotation Guide](https://www.ncbi.nlm.nih.gov/genbank/genomesubmit_annotation/), tidy up the GenBank file:
  * If the product name contains a molecular weight in kDa, BLASTp the sequence and try to find an alternative name, e.g. subunit X
    * Put the original name in a /note field
  * Greek letters should be in lower-case, except for Delta "in the context of steroid/fatty acid metabolism nomenclature"
  * Un-capitalise product names where possible (there are acceptable exceptions, e.g. abbreviations)
    * This can be achieved using `sed`: `sed -i 's/Word/word/g' filename`
  * If the product name contains a species name, e.g. 'Agrobacterium tumefaciens protein', BLASTp the sequence and try to find an alternative name; if not, label as 'hypothetical protein'
    * Put the original name in a /note field
* Other changes that should be made:
  * Check for trailing underscores in product names, and remove these
    * Put the original name in a /note field
  * Check for names ending with square brackets, and replace these with regular brackets
  * If possible, if two genes have the same name but different products, if this difference is trivial, rename one to match the other
  * For the sake of tidiness, consider removing '_1', '_2', etc. from the ends of gene names
  * If the GenBank was produced using the [GenBank_Consensus.py](https://github.com/MattPinder/MastersProject/blob/master/Scripts/GenBank_Consensus.py) script, remove any /note fields stating 'From [filename].gbk' or 'Both records hypothetical'
    * Similarly, remove any /inference fields stating 'Similar to *.fasta'
      * `sed -i '/.fasta/d' *.tbl` will achieve this, but use `grep ".fasta"` first just in case
  * Check the more obscure feature types, like 'ncRNA_class', to ensure they are what they claim to be
* When all alterations have been made, separate the GenBank file - one contig/replicon per file

## Conversion to .sqn format
* Once all changes are made, run the files through the GenBank_to_NCBI_tbl.py script, with the identifier GotUniMarDep
* Ensure that the header is `>Features SpeGenStr_Chrom` or `>Features SpeGenStr_pStr-X`
* Once everything is checked, complete and download both a [submission template](https://submit.ncbi.nlm.nih.gov/genbank/template/submission) (.sbt file) and [genome structured comment](https://submit.ncbi.nlm.nih.gov/genbank/template/structcomment/genomes/) (.asm file) from the [submission portal](https://submit.ncbi.nlm.nih.gov/templates/)
* Use tbl2asn to check your files for errors or inconsistencies, and fix any problems which are mentioned in the discrep or errorsummary.val files generated; if the steps above have been followed, the errors encountered should be minimal
  * path\to\tbl2asn.exe -p path\to\directory -t template_file.sbt -M n -Z discrep -w structured_comment.asm
  * Any errors noted as FATAL or ERROR **must** be corrected; those labelled as WARNING can be disregarded if necessary
  * One common 'error' noted is when deprecated EC numbers have been used; a .ecn file will be created by tbl2asn listing the EC number changes made to each contig's resultant .sqn file, and these results can be used to correct your .tbl file if you intend to run tbl2asn again after correcting any errors
  * Another common error noted in the errorsummary.val output file is WARNING: SEQ_FEAT.CollidingGeneNames; this occurs when multiple genes share the same name, often as a result of the removal of the suffixes '_1', '_2', etc. recommended above; this can be safely disregarded
* Once a final .sqn file has been generated or each contig, run the .sqn files through the [consistency checker on the NCBI website](https://www.ncbi.nlm.nih.gov/genomes/frameshifts/frameshifts.cgi), which will inform of any problematic sequence overlaps and possible pseudogenes
  * Any issues highlighted by this checker and not addressed will be brought up by NCBI staff when submitting the genome

# Step 5 - Submitting the assembly and annotation
**To be completed**

# Step 6 - Submitting raw reads to SRA
**To be completed**

# Step 7 - Submitting methylation data
**To be completed**
* If there are issues with submitting this data, it can be achieved via Albiorix instead
  * `ssh -X -Y username@albiorix.bioenv.gu.se`
  * `firefox &`
  * This appears to allow upload of the data without issues