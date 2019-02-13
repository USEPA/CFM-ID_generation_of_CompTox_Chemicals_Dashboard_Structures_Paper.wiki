Welcome to the CFM-ID_generation_of_CompTox_Chemicals_Dashboard_Structures_Paper wiki!

All files are located here:  L:\Lab\NCCT_Richard\CFM-ID Spectra\For Paper  

Overview Title for GitHub:  CFM-ID generation of CompTox Chemicals Dashboard Structures 

Overview description for GitHub:  Scripts detailing the generation of predicted spectra and queries for the database of predicted spectra of CompTox Chemicals Dashboard structures  

File:  setup_cfm_runs_production.py Descriptions:  setup_cfm_runs_production.py is a Python script which reads information including SMILES and chemical identifiers from a tab-delimited text file and creates a set of shell scripts to execute the CFM-ID software for the prediction of fragmentation spectra.  The parameter ncpb (set to 200) can be used to adjust how many CFM-ID runs are created per shell script.  A sample output file is provided [see: run_EI-MS_001019.sh].    

File:  run_EI-MS_001019.sh run_EI-MS_001019.sh is a Linux bash shell script [created by a Python script setup_cfm_runs_production.py ] to submit a series of jobs to a batch queue for processing on an HPC system.  The script starts by establishing necessary environment variables.  Then, each of the 200 jobs is initiated.  Each job provides meta data to be parsed from its output file using echo statements.  It then executes the cfm-predict code with appropriate chemical structure information in the form of a SMILES string.  Parameters and settings are also referenced in the execute command.  

File:  CFMID_main_v1_7.py Description:  This file provides the necessary scripts to query the “Database of Predicted Spectra of CompTox Chemicals Dashboard Structures” (https://doi.org/10.23645/epacomptox.7660961.v1).  Queries return spectra from all structures matching defined criteria.  Once returned, the spectra are parsed into mass-intensity pairs for calculation of cosine dot product between input spectra and all returned predicted spectra.  SQL database access credentials in the code need to be updated by users to align with local copies of the prediction database.  

File: CosineDotProduct_v24.py Title for GitHub:  Cosine Dot Product Calculation Description:  Once predicted spectra have been returned from the prediction database (https://doi.org/10.23645/epacomptox.7660961.v1) using the appropriate queries, this script calculates the cosine dot product between input spectra and all spectra returned from the database query.  If pairing with CFMID_main_v1_7.py, cosine dot product values can be returned and assembled for output.
