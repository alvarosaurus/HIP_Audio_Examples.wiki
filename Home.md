## Requirements and assumptions
Research on underwater noises and their effect on marine life is a complex subject. The underlying assumption of this work package is that a visualization of real-time accoustic analysis in combination with a sound playback can convey more information and do so more effectively, than a sound file alone, specially when multiple sound sources are involved [Ferguson, Moere, Cabrera, 2005].

The information platform is meant to reach out to an audience of non-scientists: the funding institution has specifically requested to adress an audience of (young) adults, not of children. Visualizations need to be easy to grasp without assuming previous knowledge of standard scientific audio representations, therefore we should depart from an audio measurement approach, e.g. spectrograms, audiograms, wave patterns, as they assume specialistic technical knowledge. New forms of visualizations need to be researched.

The platform shall enable end users to listen to and interact with recordings of animal sounds and of underwater noises. The visualization needs to include interactive elements that enable to explore the sounds, to combine or overlap selected recordings. A balance needs to be found between interactivity and ease of use, e.g. by clearly demarcating interactive elements from the main visualization area.

The perception of underwater noises by specific sea animals will be visualized. Therefore, sounds as they are heard by animals will be visualized, focusing on animal perception and not on human perception. This change of perspective is made necessary by the message we are trying to convey. Research on bridging barriers in acoustic communication can be brought in: studies on the use of visualizations in speech and music pedagogy, visualizations for the hearing-impaired.

## Literature review
In an attempt to find answers to the questions below, literature on the following fields was reviewed:
* Marine bioacoustics manuals [Au & Hastings, 2008]
* Visualizations for speech pedagogy and the hearing-impaired [Walker, 1987]
* Visualizations for music training [Ferguson et al, 2005]

### What characteristics of underwater sound transmission differ significantly from airbourne sound transmission, and would therefore need to be emphasized?
The main effect of concern here is that sound can propagate further in the ocean than in the atmosphere, due to the reverberation of sound caused by layers of different temperature and salinity within the water column [Au & Hastings, 2008].

### What characteristics of sound perception by marine mammals underwater differ significantly from airbourne sound perception, and would therefore need to be translated for humans senses?
As can be seen in the [Database of Animal Audiograms (test version)](hip-audiogrambase.test.code.naturkundemuseum.berlin/), marine mammals have very diverse hearing thresholds and range underwater. These ranges lie outside of the human hearing range in most cases.

*Tab 1: Exemplary hearing thresholds for some marine mammals, and humans for comparison*

| Species                | Lowest hearing threshold Frequency (kHz, approx.) |
|------------------------|---------------------------------------------------:|
|*[Delphinapterus leucas](http://hip-audiogrambase.test.code.naturkundemuseum.berlin/audiogram?layers=true&ids=16,6,13)* | 10 - 80|
|*[Orcinus orca](http://hip-audiogrambase.test.code.naturkundemuseum.berlin/audiogram?layers=true&ids=166,165,160)* | 10 - 100|
|*[Phocoena phocoena](http://hip-audiogrambase.test.code.naturkundemuseum.berlin/audiogram?layers=true&ids=179,177,174,180,175,176,173,184,238,31,182,178,185,186,187)* | 2 - 110|
|*[Turciops truncatus](http://hip-audiogrambase.test.code.naturkundemuseum.berlin/audiogram?layers=true&ids=51,53,52,55,54)* | 20 - 110|
|Human (in-air) | 0.02 - 15|

### Which acoustic parameters are necessary and sufficient for characterizing underwater sounds?
The more complex the sound, the more "diffuse and arbitrary" the mapping between auditory and visual representation [Walker, 1987]. A digital audio file can be analysed using Fourier transform algorithms to extract relevant parameters [Ferguson, Moere, Cabrera, 2005]: harmonics within the sound, noisiness, pitch and loudness. A simpler approach is favored by Walker [1987]: frequency, waveform, amplitude and duration. 

### How can these parameters be mapped to visual elements, which metaphors are applicable?
Walker [1987] remarks that certain stimuli are amodal, i.e. the concepts of intensity, amplitude and duration can be understood both acoustically or visually, e.g. sound intensity can be translated into light intensity. These stimuli are particularly interesting for cross-modal transfer of information. By contrast, certain stimuli appear to be modal, e.g. pitch. In Ferguson, Moere, Cabrera [2005], harmonics is mapped to spacing, noisiness to random movement, pitch to balance, loudness to size. In Walker [1987], frequency is matched to vertical placement, waveform to shape, duration with horizontal length, amplitude with size. Walker [1987] remarks that the correspondance from frequency to vertical placement is more consistent in subjects with musical training.

### What are the applicable quality control indicators (qualitative and quantitative) that can ensure that the visualization is fit for purpose?

Suggestions on various possible quality tests can be extracted from literature:
* Asking test subjects to describe visual elements in the visualisation in acoustic terms. See Walker [1987] for inspiration.
* Asking test subjects to differentiate between selected "good" and "bad" sound situations, while experimenting with the visualization [Ferguson, Moere, Cabrera, 2005].
* Providing a standard as a baseline for categorizing or comparing specific sound parameters is a typical setup in auditory perception experiments [Walker, 1987]. Test users could be asked to compare a test soundscape with the standard and to judge wether the situation in the soundscape has "more" or "less" of a specific parameter (e.g. is noisier).

Note: Musical training has a significant impact on the choice of visual metaphors for sounds; age is less important than musical training; the impact of culture is indecisive [Walker, 1987].

## Metadata
A necessary step to meet the requirements listed in the first paragraph is to have at our disposition a collection of underwater recordings with sufficiently informative metadata. For this purpose, an ontology for describing biotic and abiotic recordings was developed. 

The ontology was (partially) implemented as controlled vocabularies, input forms and media types, and database views. Perspectively, the ontology will enable the integration of the data into the media repository of MfN. 

Controlled vocabularies:
* License (Lizenz): a list of accepted media licenses (e.g. CC-BY-SA etc.)
* Noise sources (Lärmquelle): an expandable list of various biotic, anthropogenic and abiotic noise sources (e.g. earthquake, sonar).
* Ocean or sea (Ozean oder Meer): A list of world oceans and seas

Input forms and media types:
* Bioacoustic recording: intended for documenting recordings of animal vocalizations (scientific name of the species, German/English name, recordist, date, license, playback speed, etc.)
* Field recording: intended for documenting recordings of abiotic or anthropogic noises (noise source, recordist, data, playback speed, etc)
 
Views:

Two kinds of views allow for playback and visualization of the audio recordings on the information platform: 
* an embedded audio player with recording details
* a media library view for browsing recordings based on the controlled vocabularies described above (fig. 2)

These views use standardized audio diagrams, such as spectrograms and waveform diagrams. This simple visualization allows for browsing, grouping and sorting of the recordings using metadata, thus providing a low-level exploratory access to the audio recordings.

![](https://raw.githubusercontent.com/alvarosaurus/HIP_Audio_Examples/master/images/mediathek.png)

* Fig 2: Results of an audio search for the keyword “Pazifischer Ozean” on the information platform. Note that the search result combines field recordings of biological and non-biological origin.*

## Acoustic concept
The acoustic concept is based on the requirements documented in the project proposal: an adult layperson should be able to experience underwater soundscapes and noise pollution from the perspective of selected marine animals.

Given a collection of good quality recordings, this concept can be realized technically, however, as is shown by the examples below, the environmentalist message is not conveyed with sufficient clarity for a layperson to grasp. Therefore, these audio playback application should be presented in conjunction with visualizations and text.

### Examples
Here is an example of a fictitious encounter between a blue whale and a large ship. The ship passes by from left to right, while the whale stays at the center of the soundscape. Both recordings are infrasonic, so they have been sped up 10x to bring them into the human hearing range.

Please listen to the file: https://github.com/alvarosaurus/HIP_Audio_Examples/blob/master/audio/blue_whale_ship.mp3?raw=true and try to make out the whale and the ship. To an untrained ear, this recording is incomprehensible without extensive explanation, so the mesage will not be cummunicated convincingly.

A spectrogram of the sound is not informative at all (fig 3). The sounds are too low to be told apart visually. Therefore a spectrogram is in this case not a useful visualization for conveying the wanted message.

![](https://raw.githubusercontent.com/alvarosaurus/HIP_Audio_Examples/master/images/blue_whale_ship_spectrogram.png)

*Fig 3: Spectrogram of whale and ship*

An overlay of the waveforms of the ship (in red) and the whale (in white) is perhaps a better visualization. The overlapping parts of the wave (in light blue) can be rendered using logical exclusion functions and it can be seen, if properly explained, that the sound channel used by the whale is saturated by the ship (fig 4), granted, this image needs some prettying up.

![](https://raw.githubusercontent.com/alvarosaurus/HIP_Audio_Examples/master/images/blue_whale_ship_overlay.png)

*Fig 4: Overlay of waveforms of whale and ship.*

Still, the waveform diagram requires some technical knowledge or willingness to open up to acoustic visualizations, which is perhaps too much to ask from a layperson already overwhelmed by information, either on the web or at the museum. There are other possibilities that I wish to explore. 

Ferguson, Moere, Cabrera [2005] have shown that mapping noisiness to random movement is intuitively understandable without previous training. For example, using the rythmical patterns of the noise to shake the text accompanying the sound (fig 5) would be in my opiniion a very effective way of making a lasting impression. 

![](https://raw.githubusercontent.com/alvarosaurus/HIP_Audio_Examples/master/images/shake.gif)

* Fig 5: shaking the text using the rythmical patterns of the ship (simulated)*

(continued)

## Links
## MfN projects
* Inside Tumucumaque: https://www.inside-tumucumaque.com/
* Mediasphere Audio example: http://mfn0006.naturkundemuseum-berlin.de:3200/detail/34549952

### External projects
Das Toximeter Projekt (aus Schweden):
https://toximeter.nrm.se/
https://doi.org/10.1016/j.envpol.2012.07.017

Gapminder
https://www.gapminder.org/

### Visualization libraries
* https://wavesurfer-js.org/
* https://d3js.org/ Beispiele unter:   https://github.com/d3/d3/wiki/Gallery 

## Extended Sources
###  Marine bioacoustics
Au, W.W. and Hastings, M.C., 2008. Principles of marine bioacoustics. New York: Springer.

IOGP, "Seismic Surveys & Marine Mammals". www.iogp.org. Retrieved 18 May 2020.

### Visualizations for speech pedagogy and the hearing-impaired
Azar, J., Saleh, H. A., & Al-Alaoui M (2007) Sound Visualization for the Hearing Impaired
International Journal of Emerging Technologies in Learning (iJET), 2(1).

AbuSamra, A., & Alhabbash, M. (2015). Sound Visualization for Deaf Assistance Using Mobile Computing. Sound Visualization for Deaf Assistance Using Mobile Computing, Volume: 2, Number: 2(Volume: 2, Number: 2).

Ampel, F., 94, T.-A., u.a. (1993). The history of audio and sound measurement. aes.org.

Ho-Ching, F.-l., Mankoff, J., & Landay, J. (2003). Can you see what i hear? Proceedings of the conference on Human factors in computing systems - CHI '03 (S. 161). New York, New York, USA: ACM Press.

Matthews, T., Fong, J., Ho-Ching, F.-L., & Mankoff, J. (2006). Evaluating non-speech sound visualizations for the deaf. Behaviour & Information Technology, 25(4), 333-351.

Monro, G., Journal, J.-C.(1998). Sound visualization using embedding: The art and science of auditory autocorrelation. JSTOR.

Nanayakkara, S., Taylor, E., Wyse, L., SIGCHI, S.-P. (2009). An enhanced musical experience for the deaf: design and evaluation of a music display and a haptic chair. dl.acm.org.

Piper, A., on, J.-P. (2008). Supporting medical conversations between deaf and hearing individuals with tabletop displays. dl.acm.org.

Shen, R., Terada, T., & Tsukamoto, M. (2012). A system for visualizing sound source using augmented reality. Proceedings of the 10th International Conference on Advances in Mobile Computing & Multimedia - MoMM '12 (S. 97). New York, New York, USA: ACM Press.

Tomitsch, M., CVHI, T. (2007). Design Implications for a Ubiquitous Ambient Sound Display for the Deaf. 137.226.34.227.

Walker, R. (1987). The effects of culture, environment, age, and musical training on choices of visual metaphors for sound. Perception & psychophysics, 42(5), 491-502.

### Visualizations for music training
Ferguson, S., Moere and, A., Cabrera, D. (2005). Seeing Sound : Real-time Sound Visualisation in Visual Feedback Loops used for Training Musicians. 
