# For intra-lab use only:
Dependencies mentioned above have been loaded in an apptainer (written by Patrick Mahon), that can be located at `~/projects/def-rmcintos/data-sets/meg_environment.sif`.

## Raw data
To adhere to the [lab SOP](https://github.com/McIntosh-Lab/Standard-Operating-Procedures), data will need to be copied from the `~/projects/ directory into your ~/scratch`.

There are two directories needed to run the pipeline. The raw MEG data is located in `~/projects/def-rmcintos/Cam-CAN/meg`. This directory contains:

* The raw resting state MEG data for each participant
* * _**"ADD SECTION FOR DIFFERENT RAW DATA FORMATS WHEN NEEDED"**_
* The emptyroom recordings for each participant
* the transformation files

The parcellations created by the FreeSurfer analysis are stored in `~/projects/def-rmcintos/data-sets/Cam-CAN/MEG/freesurfer/`. This contains:

* The MRI parcellations created by the FreeSurfer
* Optionally, the raw T1w data files for each participant are located in `~/projects/def-rmcintos/Cam-CAN/mri/raw/`.

## Setting up the pipeline directory
This data needs to be moved into a `/_Data` directory inside of the pipelines parent directory.

<pre>cd ~/scratch/
git clone <insert https URL>
cd tvb-ccmeg </pre>

Once inside the parent directory of the git repository, ALL of the following instructions are to be run from this directory. As the batch scripts require a specific directory structure

Use the following code block to create the appropriate directory structure and copy the apptainer file, the MEG raw data and the FreeSurfer parcellations:

<pre>cp ~/projects/def-rmcintos/data-sets/meg_environment.sif
sbatch ./batch_scripts/submit_transfer_file_job.sh</pre>

If you want to re-run the FreeSurfer analysis then uncomment line 20 of `./batch_scripts/submit_transfer_file_job.sh` and comment line 25. This will copy the raw MRI data and you will then need to run the FreeSurfer pipeline.

## Running the FreeSurfer pipeline (optional)
To run the FreeSurfer pipeline use the following code blocks:

<pre>sbatch ./freesurfer_scripts/freesurfer_script.sh</pre>

Once this job is completed then run:

<pre>sbatch ./freesurfer_scripts/freesurfer_run_sub-CC320022.sh
sbatch ./freesurfer_scripts/freesurfer_run_sub-CC721704.sh</pre>

## Running the MEG pipeline
There are two booleans in `./tvb-ccmeg/pipeline_rest_beamformer.py` that should be considered prior to running the script that control the use of ICA vs. SSP for motion correction (line 57) and surface mesh vs. volumetric beamformers (line 61). The defaults reflect the settings used to create the processed MEG data stored in _**"UPDATE PATH WHEN KNOWN"**_.

Once the data is loaded, the pipeline can be run using the batch script `./batch_scripts/submit_beamformer_subjects.sh`.

To submit the job ensure that the working directory is the git repository's parent directory and use the following code:

<pre>./batch_scripts/submit_beamformer_subjects.sh meg_environment.sif ./tvb-ccmeg/pipeline_rest_beamformer.py ./batch_scripts/subject_list.txt</pre>

This will create the processed MEG data files in `./_Data/processed_meg/`.