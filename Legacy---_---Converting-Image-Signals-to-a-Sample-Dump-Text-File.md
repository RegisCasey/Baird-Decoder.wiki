*Be aware that going from v1 and onward, the Baird Decoder now supports reading samples from .wav files directly, rendering this process deprecated. Due to the fact that functionally, getting the samples from the text file and audio file are identical, currently we will not drop the option to use a text file if desired, but we will no longer provide support or add new features to this option. Despite this, we are still leaving the instructions to do this available in case of special use cases.*

*Requires [Audacity](https://www.audacityteam.org/) (not included).*
*Please note that the __exact__ instructions are dependent on your version of Audacity, and what platform you were using. You may have to take different steps than what is shown here*

- Determine the resolution of the video (example 32 x 34)
- Multiply the two numbers (32 x 24 = 1088 for instance). Remember that number.
- Open your TV audio file in Audacity
- (If there are multiple frames,) select a singular frame of the signal, and copy it.

![image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/a7772a08-992a-4efe-8ce7-500bf3fb43f0)

  (Frames look like a repeating pattern in the waveform.)
- Open a new Audacity file and paste the frame in there.
- On the timeline, click on the audio name, and change the
sample rate to the number you got from multiplying the
resolutions (1088hz for example)

![image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/cca056d4-3e58-47c5-87f0-bcba190aac89)
![image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/4ec1fa63-33c7-4db7-9687-f8221409aded)

	Hint: You might need to change the sample rate to a 
	preset before you can put in a custom one.
- Click on the whole audio clip, go to `EFFECT > CHANGE SPEED`, and set the "New Length" to 1 sec.

![image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/563d7c27-4679-4a6c-8406-f4d720ab4c26)

- Once that is done, click on `ANALYZE (or TOOLS) > SAMPLE DATA EXPORT`

![image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/3b7020f9-1609-4ded-8e29-bc07db3f3862)

- Now make sure your settings are as followed:

  	`Limit output to first: (Your multiplied number)`
  
	`Meaurement scale: Linear`

	`File data format: Sample List (txt)` or `Export data to:` (Save as .txt file)

	`Include header information: None`

	`Optional header text: (Leave blank)`

	`Channel layout for stereo: L Channel First`

	`Show messages: None`

	`File name: (Something distinguishable)` 

	`Output folder: (Where you can find it)`

Your text file should look like this:

![image](https://github.com/RegisCasey/Baird-Decoder/assets/138264475/c04036be-59e5-400f-a4c8-f72cb9198638)
