# Distance - How it's Calculated

Spotify offers the functionality to investigate each of their available tracks' features in a wide variaty of categories via their API. We have carefully reviewed each of the different categoriez it offers, and have decided whether to discard, use or alter each of them. The full list of features, as well as Spotify's description of them, can be found [here](https://github.com/hanss0n/Clustrify.wiki.git) (The link also provides the distribution of the different categories). The order of the features listed below is the same as the order the API returns at the time of writing this

## Up for debate
1. How the rescaling should be done. 
    * For *Loudness*, it should be quite straigt forward (converting decibel between -60 and 0 to 0-1)
    * Similarly *Tempo* could be capped at 250 (looking at Spotify's distribution graph for this attribute, it seems they draw the line at 250)
    * It might also be possible to convert Key to [0, 1], I'm not sure, as I have no idea how music works
    * It is not quite clear what values *Time Signature* can possess as per the [Spotify API reference](https://github.com/hanss0n/Clustrify.wiki.git). One idea is to go though all of the tracks and save min and max values, and converting [min, max] --> [0, 1] (This idea might be applicable to *Tempo* as well). The 'closeness' between two tracks will be affected the *Time Signature* of the other tracks of the list however. I'm not sure that is a problem though?. Other suggestions are welcome. 
2. Should *Duration* be considered?
    * In my opinion it should be discarded, since the 'goal' of our application should be to easily find tracks in a playlist. My assumption is that you would then be looking for a specific sound, not necessarily length, of a track. Maybe I'm missing something though. 
3. Discard/alter *Speechiness*?
    * For the same reason as *Duration*. We are primarily looking at similarities between musical tracks. Keeping it wouldn't hurt that much though, as our target demographic mostly will be songs anyways. 

## TLDR:
Keep:
* Danceability
* Energy
* Mode
* Speechiness
* Acousticness
* Instrumentalness
* Liveness
* Valence

Alter:
* Key - Rescale (How?)
* Loudness - Rescale
* Tempo - Rescale
* Time Signature (How?)

Discard:
* type
* id
* uri
* track_href
* analysis_url
* duration (debatable)

## Danceability
**Decision - Kept** 

Spotify Description:

 	Danceability describes how suitable a track is for dancing based on a combination of musical elements including tempo, rhythm stability, beat strength, and overall regularity. A value of 0.0 is least danceable and 1.0 is most danceable. 

## Energy
**Decision - Kept** 

Spotify Description:

 	Energy is a measure from 0.0 to 1.0 and represents a perceptual measure of intensity and activity. Typically, energetic tracks feel fast, loud, and noisy. For example, death metal has high energy, while a Bach prelude scores low on the scale. Perceptual features contributing to this attribute include dynamic range, perceived loudness, timbre, onset rate, and general entropy. 

## Key
**Decision - Altered** 

Spotify Description:

    The estimated overall key of the track. Integers map to pitches using standard Pitch Class notation . E.g. 0 = C, 1 = C♯/D♭, 2 = D, and so on. If no key was detected, the value is -1. 

**Alteration:** The other categories uses values between 0 and 1, which makes it easy to not have one category being more important than others. The *Key* attribute does have another notation however, which lead to us making the desiscion to alter the notation. At the time of writing, the specifics of our alteration is still undecided.

## Loudness
**Decision - Altered** 

Spotify Description:

 	The overall loudness of a track in decibels (dB). Loudness values are averaged across the entire track and are useful for comparing relative loudness of tracks. Loudness is the quality of a sound that is the primary psychological correlate of physical strength (amplitude). Values typical range between -60 and 0 db.


**Alteration:** Once again we have a category with a deviant notation. We scale this feature to be between [0,1], instead of [-60, 0]

## Mode
**Decision - Kept**

Spotify Description:

    Mode indicates the modality (major or minor) of a track, the type of scale from which its melodic content is derived. Major is represented by 1 and minor is 0.

## Speechiness
**Decision - Kept**

Spotify Description:

 	Speechiness detects the presence of spoken words in a track. The more exclusively speech-like the recording (e.g. talk show, audio book, poetry), the closer to 1.0 the attribute value. Values above 0.66 describe tracks that are probably made entirely of spoken words. Values between 0.33 and 0.66 describe tracks that may contain both music and speech, either in sections or layered, including such cases as rap music. Values below 0.33 most likely represent music and other non-speech-like tracks.

**Note:** Should maybe discard/use this as a filter. Our main objective is music related, as opposed to podcasts/audio books/etc. For now, leave as is, as the notation is [0, 1].

## Acousticness
**Decision - Kept**

Spotify Description:

    A confidence measure from 0.0 to 1.0 of whether the track is acoustic. 1.0 represents high confidence the track is acoustic. 


## Instrumentalness
**Decision - Kept**

Spotify Description:

    Predicts whether a track contains no vocals. “Ooh” and “aah” sounds are treated as instrumental in this context. Rap or spoken word tracks are clearly “vocal”. The closer the instrumentalness value is to 1.0, the greater likelihood the track contains no vocal content. Values above 0.5 are intended to represent instrumental tracks, but confidence is higher as the value approaches 1.0. 

## Liveness
**Decision - Kept**

Spotify Description:

 	Detects the presence of an audience in the recording. Higher liveness values represent an increased probability that the track was performed live. A value above 0.8 provides strong likelihood that the track is live.


## Valence
**Decision - Kept**

Spotify Description:

 	A measure from 0.0 to 1.0 describing the musical positiveness conveyed by a track. Tracks with high valence sound more positive (e.g. happy, cheerful, euphoric), while tracks with low valence sound more negative (e.g. sad, depressed, angry).

## Tempo
**Decision - Altered**

Spotify Description:

    The overall estimated tempo of a track in beats per minute (BPM). In musical terminology, tempo is the speed or pace of a given piece and derives directly from the average beat duration. 

**Alteration:** Once again we have a category with a deviant notation. We scale this feature to be between [0,1], instead of [0, 250] (Obviously there is no cap for BPM, but in the distribution graph made available by Spotify [here](https://github.com/hanss0n/Clustrify.wiki.git), 250 seems to be where they draw the line).    

## Time Signature
**Decision - Altered**

Spotify Description:

 	An estimated overall time signature of a track. The time signature (meter) is a notational convention to specify how many beats are in each bar (or measure).

**Alteration:** Once again we have a category with a deviant notation. We scale this feature to be between [0,1]. (At the time of writing, the exact restructuring has not yet been decided upon)  

## Non-Musical Features
This category serves as a explicit mentioning of the features that are unrelated to music, and therefore doesn't need it's own sections. These are as follows:
* type - This denotes the object type of the request, which in this case is always 'audio_features'
* id - The id of the track
* uri - The uri of the track
* track_href - Link to the Web API endpoint providing the full details for the track
* analysis_url - url to access the full audio analysis
* duration - duration of the track in ms. For now we will discard this feature, as we are looking for similarity in sound, not length. This may be up to debate however. 