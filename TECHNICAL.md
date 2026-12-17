# Technical Project Summary

## Project summary

**A summary documenting your project, appropriate to share with peers**

This is my tool submission for assigment 9, called melody_generator.py. It is a tool used to create customized melodies based on a melody given by the user through algorithmic composition methods like markov chains, which are rendered in an adjustable artificial vocal timbre. Different parameters are available for the user to change, which will influence how similar will the final melody be from the input melody. Temperature will increase or decrease the probabilities of rare events from appearing in the final extract, memory depth will include more or less past events in consideration during the generation of the melody, as well as a scaler for the sharpness of the timbre in the vocal instrument.


## Requirements

**A numbered list with one or two sentences per project-specific requirement, describing how you accomplished each requirement**. See each project description for the list of requirements. Example:

1. Technique: The tool is based on chapter 14 "Statistical Models", more specifically in markov chains and LPC models. The markov chains are the central part of the tool, since the tool is made to be able to customize the generation of the melodies. I had originally planned to implements a vocal model more similar to the LPC model demonstrated in the chapter, but I switched to a fully artificial model, still based on chapter 14.

2. Implementation: The code was implemented using libraries used in previous assigments, with the main library used being pyquist, numpy, and random. An important use of pyquist was the import of pyquist.web.theorytab in the method load_theorytab_melodies, which will import use the class method to extract the metadata from theorytab and format it adequately for its appending into the markov table. The rest was implemented into methods: build_markov_table, sample_with_temperature, and generate_markov_score organize the data and generate the melodies with scaled temperature. Vocal_formant_filter and make_vocal_instrument render the melody into a buzzing sound that is then reshaped into vocal vowels randomly assigned to each new note.

3. Controllable: TEMPERATURE will increase or decrease the probabilities of rare events from appearing in the final extract, CONTEXT_ORDER will include more or less past events in consideration during the generation of the melody, TIMBRE_SHIFT will control the sharpness in the contrast among vowels. Additionally, the user can input any hookpad url for any song they would like the to train the model into. 

5. Composition plan: the tool was used to generate the 4 melody samples displayed in the final composition, each one at different speeds and parameters, overlapping and creating a chaotic counterpoint between them. The final composition will then apply different granulation and distortion techinques into each of them. 

## Code execution instructions

**Basic instructions for executing your code.**

Run `melody_generator.py` which will generate a melody, save it into a file, and play it with the default presets.

Enter and edit the python file to change the parameters and choose a new hookpad link in the main method.


## AI Workflow

**A few sentences describing your human-AI interaction workflow for completing the project**. Mention any LLMs/AI tools you used. If you did not use AI at all, write "Not applicable, completed manually". An acceptable example:

I had partial help in the findind the right values for vowels. For the project I wanted to emulate a vocal quality (based on chapter 14.2), so it also helped me come up with preset vocal values for the format resonators, as opposed to having different audio files (since it was taking too long to process the granulated versions). All vowels are based in a buzzing sound, then reshaped into vowels, which improved the efficiency of the program. It also helped me randomize the selection of a new vowel for each new note. In this case,it helped me organize the logic for the filter and helped me select preset values for each vowels to ensure their contrast even at low scaling values.

## Other tools

**A few sentences describing your usage of any tools _besides_ Python and AI** that you used to produce your demo. Example:

No.

## Citations

**A list of _any_ external resources your project incorporated or referenced**. E.g., audio assets, algorithms, online tutorials. Example:

- Robert Bristow-Johnson's Audio EQ Cookbook: Reference for the 2nd-order IIR biquad filter coefficient formulas (constant-skirt-gain bandpass filtering) used in vocal_formant_filter -- https://www.w3.org/TR/audio-eq-cookbook/
- Get Lucky by Daft Punk: Hookpad/TheoryTab melody preset used to bias the Markov table -- https://hookpad.hooktheory.com/?idOfSong=yvmrQ_pyloO
- Etude in D-sharp minor, Op. 8 No. 12 by Alexander Scriabin: Hookpad/TheoryTab melody preset used to bias the Markov table -- https://hookpad.hooktheory.com/?idOfSong=ZbgOpzMaxnY
- Title Theme (The Legend of Zelda: Ocarina of Time) by Koji Kondo: Hookpad/TheoryTab melody preset used to bias the Markov table -- https://hookpad.hooktheory.com/?idOfSong=yvmrQWQyJoO
- Africa by Toto: Hookpad/TheoryTab melody preset used to bias the Markov table -- https://hookpad.hooktheory.com/?idOfSong=zngRWnWPpxJ

## Additional comments for the instructor or TAs

**Any additional information you would like to share.** No. 

## Sharing

We will select some of the best projects from the course and feature them in class and on our course website. **Include and complete the following survey to specify your preferences for sharing your project**:

I give permission for my _demo video_ to be shared in class or on the course website [Y/n]: Y

I give permission for my _project summary_ to be shared in class or on the course website [Y/n]: Y

I would like my materials to be publicly attributed to the following name (e.g., your real name, an artist moniker, or "Anonymous"): Andres Perez
