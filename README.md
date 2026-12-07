This repository is for a project aimed to replicate Experiment 2 and (one of the
conditions from) 3a from 'People can use the placement of objects to infer 
communicative goals' by Lopez-Brau & Jara-Ettinger (2023, Cognition) for the 
course, Psychology 201A at UC San Diego.

Links for reference:

Zenodo DOI: https://doi.org/10.5281/zenodo.24333028;
GitHub repository: https://github.com/anlaha/lopez-brau2023; 
Original Paper (PDF): https://github.com/anlaha/lopez-brau2023/tree/main/original_paper;
OSF preregistration: https://osf.io/aqvh5/overview;
Experiment link: https://anlaha.github.io/lopez-brau2023/

The repository contains four folders: 
(i) data: there are three subfolders hosting data from pilot A (non-naive 
participants),pilot B (naive participants from SONA) and alldata (full sample 
collected from SONA - the replication report and script refers to this dataset);
(ii) images: images of the objects used in the stimuli;
(iii) original_paper: hosts a PDF copy of the original paper that contains the 
findings being replicated here;
(iv) writeup: contains a Quarto Markdown file and a rendered PDF file of the 
final written report of this replication project, including main sections of the
preregistration, code for preprocessing, visualizing (and comparing to the 
original graphs), and analyzing the replicated data

The repository also contains an "index.html" file that was coded in JSPsych/Visual
Studio and hosts the experiment as presented to participants.

The full report is rendered as a PDF stored in the writeup folder. To run the 
code, open the "Replication Report.qmd" using RStudio and run all code chunks. 
If you run into any issues with packages not being installed, make sure to 
run "renv::restore()" in your console and/or select "Yes" if prompted to 
install packages (e.g., "Hmisc"). All code chunks have comments and are 
largely structured based on data cleaning, visualizing, and analyzing, to 
help track the actions that each code chunk is meant to carry out. You can
reach out to the original author of this replication project at 
anlaha@ucsd.edu with any further questions.