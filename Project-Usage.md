## Overview

This section provides step-by-step instructions on how to run the Tibetan Singing Bowl Simulations project, utilizing the provided Makefiles. The project involves two main phases: Csound Processing and FAUST Processing. Each phase can be customized based on specific parameters and preferences.

## Initial Setup

Before running any processes, ensure that all dependencies are installed as per the [Installation Guide](https://github.com/DMGiulioRomano/tibetan-singing-bowl-simulations/wiki/Installation-Guide).

## Csound Processing

### Customizing `.sco` Files

The .sco files in the csound_accelerando and csound_ritardando directories define the musical scores used in the simulation. These files can be customized to alter the number of iterations of the counter or the metronome tempo (BPM).

* Iterating the Counter: Modify the number of iterations to control how many times certain sections of the score are repeated.

* Changing the BPM: Adjust the BPM value in the .sco file to speed up or slow down the tempo of the simulation.

### Running Csound Processing

* Navigate to the simulazioniCsound/ directory:

   ```
   cd simulazioniCsound/
   ```


* Choose the processing type by setting the CS variable to either accelerando or ritardando in the main Makefile.

* Run the Csound processing by executing the following command:

  ```
  make csound_process
  ```

  This will:

  * Process the .sco files using Csound according to the chosen configuration.
  * Generate the corresponding .wav files in the output directory.

* Optional: If you need to modify the .sco files and reprocess them, you can do so and then re-run the make csound_process command.

## FAUST Processing

### Customizing FAUST

The FAUST processing phase uses a .dsp file to generate an executable that will process the .wav files produced by Csound. You can customize the .dsp file to define different audio effects or transformations.

* Editing the .dsp File: Modify the .dsp file in the faustDSP directory to change how the FAUST executable processes the audio files.

### Running FAUST Processing

* Ensure the Csound processing phase has been completed and the .wav files are available.

* If you have modified the .dsp file, you will need to recompile the FAUST executable:
  
  ```
  cd simulazioniFaust/faustDSP/
  ```

  ```
  make all
  ```


* Navigate back to the simulazioniFaust/ directory:

  ```
  cd ..
  ```

* Run the FAUST processing using the following command:
  
  ```
  make all
  ```

  This will process the Csound output files (.wav files) using the FAUST executable, applying the effects defined in the .dsp file.

* If needed, you can choose which FAUST executable to use by setting the MONDO variable in the Makefile:
  
  ```
  make MONDO=<desired_executable> all
  ```

## Customizing the Main Makefile

The main Makefile in the simulazioniCsound/ directory allows you to control the overall workflow:

* Choosing Between Accelerando and Ritardando:
  
  * Set the CS variable in the Makefile to accelerando or ritardando depending on the desired Csound processing type.

* Running the Entire Workflow:

  * To execute both the Csound and FAUST processes in sequence, simply run:

    ```
    make all
    ```


## Cleaning Up

* To remove temporary files generated during processing, run:

  ```
  make clean
  ```


* To remove all output files, including those in the rec directory, run:

  ```
  make cleanAll
  ```


## Conclusion

By following these instructions, you can run the Tibetan Singing Bowl Simulations project, customize its parameters, and process audio files according to your needs. The modular Makefiles allow for flexibility, enabling you to rerun specific phases or adjust configurations as needed.

