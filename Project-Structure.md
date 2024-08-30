## Overview

The Tibetan Singing Bowl Simulations project is organized into several directories and files that work together to simulate and process audio files. Below is a detailed breakdown of the main components of the project and their purposes.

## Directory and File Breakdown

1. `strofinati/`
* **Purpose:** Likely serves as the output directory where processed audio files and recordings are stored.
* **Contents:**
  * README.md: Documentation specific to this directory, explaining its role and contents.
2. `simulazioniCsound/`
* **Purpose:** Houses various configurations and scripts for processing audio with Csound and FAUST.
* **Contents:**
  * csound_accelerando/ and csound_ritardando/: Directories that likely contain different configurations for accelerating or decelerating the audio processing using Csound.
  * Makefile: The central Makefile for this directory, which automates tasks related to Csound and FAUST processing.
  * simulazioniFaust/: Directory dedicated to simulations involving FAUST, including its own Makefile.
  * REAPER/: This directory may contain projects or files related to the REAPER digital audio workstation, used for further editing or processing.
3. `rec/`
* **Purpose:** Likely serves as the output directory where processed audio files and recordings are stored.
* **Contents:**
  * README.md: Documentation specific to this directory, explaining its role and contents.

## Key Makefiles

The project relies on several Makefiles to automate various aspects of the audio processing workflow:

* [Main Makefile](https://github.com/DMGiulioRomano/tibetan-singing-bowl-simulations/blob/main/simulazioniCsound/Makefile) (simulazioniCsound/Makefile): Coordinates the execution of other Makefiles, handling tasks such as Csound processing and FAUST audio processing.
* [Csound Processing Makefile](https://github.com/DMGiulioRomano/tibetan-singing-bowl-simulations/blob/main/simulazioniCsound/csound_accelerando/Makefile) (simulazioniCsound/csound_accelerando/Makefile): Manages the processing of .sco files using Csound, including file generation and cleanup.
* [FAUST Processing Makefile](https://github.com/DMGiulioRomano/tibetan-singing-bowl-simulations/blob/main/simulazioniCsound/simulazioniFaust/Makefile) (simulazioniCsound/simulazioniFaust/Makefile): Handles the processing of .wav files using FAUST, applying specific audio effects.
* [FAUST Generation Makefile](https://github.com/DMGiulioRomano/tibetan-singing-bowl-simulations/blob/main/simulazioniCsound/simulazioniFaust/faustDSP/Makefile) (simulazioniCsound/simulazioniFaust/faustDSP/Makefile): Compiles FAUST .dsp files into executables used for processing audio.

## Conclusion

The project is structured to separate concerns and streamline the workflow, with dedicated directories for different stages of the audio simulation and processing pipeline. Understanding the role of each directory and file will help you navigate the project and extend or modify its functionality as needed.





