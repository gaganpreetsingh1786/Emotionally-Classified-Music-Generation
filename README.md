This project uses deep learning to understand and create music based on emotion.
<br>
Emotion is measured on two scales: *Arousal* (how calm or energetic a song feels) and *Valence* (how sad or happy it feels).
<br>
First, I convert music clips from the DEAM dataset into Mel-spectrograms and pair each one with its arousal and valence scores.
<br>
Then I train a CNN classifier that predicts these two scores for any 5-15 second audio clip.
<br>
Next, I build a Conditional VAE that learns from the same data and generates brand-new 5-15 second clips for a chosen mood,
such as high arousal and high valence for an upbeat, happy clip.
<br>
The generated spectrograms are converted into playable .wav audio, and the classifier checks whether each clip really matches the requested mood.
<br>
Finally, everything is wrapped in a simple Gradio demo where you pick a mood and hear the result.
