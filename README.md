[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.on008959-blue)](https://doi.org/10.82901/nemar.on008959)

# MetaMosquito

Porte, P., Robin, A., Boscher, F., Dezier, C., Goueytes, D., Mahdian, S., Hoffmann, D., Kahane, P., Minotti, L., Pereira, M., Caron-Guyon, J., Goupil, L., and Faivre, N. 
Supramodal Coding of Detection and Confidence in the Human Cortex

## Overview

The goal of this project is to investigate whether detection and confidence processes rely on shared or separate neural markers across sensory modalities.

To this end, in a **preregistered experiment** (https://osf.io/cfdvq/overview), patients with drug-resistant focal epilepsy performed an **audiovisual detection task at unimodal near-threshold intensity** where they needed to indicate if a stimulus was present or absent, irrespective of the modality of presentation, before reporting their confidence. 

All analysis scripts are available here: https://gitlab.com/nfaivre/bimodal_confidence_seeg_public

## Description of the dataset

This dataset contains the high-gamma activity of the patients while performing the main task. Data are sampled at 512Hz and segmented into epochs: locked on the onset of the stimulus (files ending with epochs_visual_stim_AV_stim_audio_stim_catch_trials_final) and locked on the detection answer (files ending with epochs_response_final)
Data were preprocessed to remove channels and trials with artefacts.


