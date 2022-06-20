This project is about experiencing music in virtual environments. Basically, on how the performances can be brought to VE and experienced there. Within the scope of the project, the interaction concept for such performances was created and partly implemented. This page describes in detail how the interaction with music and venue from the Artist's perspective can look like. 
As the concept basis, expressive gesture interaction was taken and embedded in the concept as a way to create an interaction that can add on to the performance itself. 

- [Project context](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#project-context)
- [Expressive Gesture Interaction Concept](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#expressive-gesture-interaction-concept)
- [References](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#references)

# Project context

## Project setup
The whole project is in a distributed virtual environment (distribution done with Photon). Every user is equipped with an Oculus Quest 2 set of headset and controllers.

![Project Setup](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Project%20Setup.png)

## Music
Due to the latency constraints of using real-time music steaming, in this project, we focused on using pre-recorded multi-track audio. For each trach in the scene, a respective visual representation object is set to align audio and visual feedback for the users while using spatial audio. 

![Music representation in the venue](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Music%20objects.png)

Music is stored locally and only playback events are distributed for it.
Visual effects for animation of the object in the venue (music and non-music) are triggered locally and rely on [DSP Events](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Audio-Playback,-DSP-Events-and-Vibe-Gauge#dsp-events) initialized by the music tracks.

## User roles
There are two types of users in the venue: the Artist and the Audience. The Artist has control over both music and venue objects. The Audience is there for experiencing the performance. This concept orients on the Artist's needs to control the music and the performance in the environment described above. Some interaction with the venue can also be possible for the Audience, but it is not covered within this concept.

## Requirements from the artist
To get more insights into the requirements an interview with the artist was done. Eric Schlossberg shared his insight on the Artist's perspective on the interaction and what controls are needed.

### General requirements
The main request from the artist was to allow him to create in the virtual venue the music experience for participants, where they will feel immersed and present while the artist would be able to create a unique experience each time.
Also, the need for more control over the music and the venue for the Artist was stated, while for the audience the options for the control of the environment should be limited by the Artist's decision for the particular performance. But in general, the Artist should have the most control while the Audience can just have a little number of possible controls over the venue (and quite unlikely over the music).

### Music requirements
Due to the audio track being pre-recorded, the main requirements here were to give access to the music parameters of the recoded audio that still can be controlled and to allow them to be used as a data source for animating venue objects. Examples of such are: volume, pitch, and spectrum.

### Venue requirements
For venue objects the main request was to give access to venue objects parameters like location, color, brightness, etc. Also, there was a request for animated objects and for object animation patterns, that can be triggered.

These are the main aspects of the requirements. More details can be found here:
[Details from the interview [Miro Board]](https://miro.com/app/board/uXjVOxBoC1E=/?share_link_id=978454360596)

## Preliminary considerations
Taking into the account the project setup and the artist's requirements, the following considerations are taken as the basis for creating the concept:
1. The controls over music and venue are developed for the Artist solely
2. The controls should enhance the feeling of immersion and presence when the audience experiences the performance and not break the magic of it

These two thoughts led us to researching the concept of gesture interaction because gestures themselves are connected to the music (for example, conductor's gestures or dancing), they do not interfere the performance flow, because they can be naturally embedded in it and they also allow extra input not only through what gesture was performed, but how it was performed ("Expressiveness"). Thus, we went into the exploration of how expressive gesture interaction can be used for this setup.

3. The interaction should be utilizing expressive gesture interaction techniques over button and UI interaction.

## Related concepts from the literature

- **Expressiveness as input**

![Expressiveness](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Expressiveness.png)

In the paper by [Maniatakos et al.](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#1-vassilios-fivos-maniatakos-and-christian-jacquemin-towards-an-affective-gesture-interface-for-expressive-music-performance-nime-08-2008-httpshalarchives-ouvertesfrhal-01161406) the gesture input is split into high-level input, which stands for the Gesture itself, and low-level input, which describes the parameters of the gesture. Basically, low-level input of the gesture is a technical definition of "Expressiveness". And these can be later used for mapping the music parameters controls, such as frequency rate or loudness, to the specific characteristic of gestures like velocity, as it was done in the same paper for facial expression.

- **Parameters of expressiveness**

For the low-level input from expressive gestures the parameters defined in [Laban movement theory](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#2-de-laban-juana--the-phenomenology-of-dancemaxine-sheetsbook-review-theatre-journal-182-1966-184-httpssearchproquestcomopenview80e06c31c0f3bfdf257cd6bd497909e31): **Body**, **Space**, **Effort**, **Shape** and **Phrasing**. Those are used to technically describe what lies under the expressiveness of the movement. Basically, just like the orchestra knows how they should play the piece according to what speed and in which scale the conductor has made his move.

![Laban theory](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Laban%20theory.jpg)

- **Gesture types**

![Gesture types](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Gesture%20types.png)

For the high-level input it is important to understand, which types of gestures are there to use and which suit our setup. In the paper by [Henze et al.](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#5-henze-niels-et-al-free-hand-gestures-for-music-playback-deriving-gestures-with-a-user-centred-process-proceedings-of-the-9th-international-conference-on-mobile-and-ubiquitous-multimedia-2010-httpsdlacmorgdoiabs10114518994751899491) study participants were asked to come up with gestures for music playback actions. There were 3 types of gestures proposed: 
- **Dynamic** - where the trajectory of movement defines the gesture.
- **Static** - where the position of hands/fingers defines the gesture. But mostly finger gestures were used.
- **Hybrid** - where one hand defines dynamic and another static gesture.

In terms of the meaning of gestures, the important systematization was introduced by [Nespoulous](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#4-nespoulous-j-and-a-roch-lecours-gestures-nature-and-function-the-biological-foundations-of-gestures-motor-and-semiotic-aspects-1986-49-62-httpsbooksgooglecombookshlenlridgcebawaaqbajoifndpgpa49dq5bnespoulous19865dotss3y4lgycs-sigtnuooisfuwmljxtlftilge7swsg). It splits the gestures into the categories by which information they help to communicate
- **Mimetic** gestures are the ones we use to describe size or shape. 
- **Deictic** are pointing gestures to define which object or direction the person talks about.
- **Arbitrary** are learned gestures that have a meaning like "thumbs up".




# Expressive Gesture Interaction Concept

The concept is based on using Expressive Gesture interaction in both high- and low-input domains, making use of dynamic gestures (because in our setup, there is no freedom to use static gestures that vastly, because while holding the controller it is impossible to gesture with fingers and the use of controllers is important in other implementations within the project). Plus using mimetic and arbitrary gestures enhances the interface's learnability. Also, the general use of gestures allows controlling the music and the venue without braking the immersiveness.


#### Basic metaphors used:
**Selection tasks:** Object grabbing

**Manipulation tasks:** Direct object manipulation through mimetic gestures

**System controls:** Static proxemity gestures+timespan for the static position


**Quality criteria** is set as expressiveness rather than classical precision due to the need for artistic freedom while carrying out tasks rather than simply doing them fast and accurately, because even the speed of carrying out a gesture can serve as a low-input parameter. However, for precision and system control tasks the expressive aspects are dropped.

## The concept's components
[Music controls](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#music-controls)
- [Playback controls](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#playback-controls)
- [Playback seeker](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#playback-controls)
- [Tempo control](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#tempo-control)
- [Volume Control](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#volume-control)
- [Pitch control](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#pitch-control)

[Venue controls](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#venue-controls)
- [Lightning change](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#lightning-change)
- [Object color](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#lightning-change)
- [Object size](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#object-size)

[Mode switch](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#mode-switch)
- [Mode switch by static gesture](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#mode-switch-by-static-gesture)

[Selection technique](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#object-size)
- [Enhanced Voodoo-Doll technique](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#enhanced-voodoo-doll-technique)


[Presets](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#presets)
- [Presets activation with private floor-pads](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#presets-activation-with-private-floor-pads)



## Music controls
***
### Playback controls
Playback controls were inspired by the conductors gestures. "Play", "Pause" and "Stop" actions are two-handed symmetrical gestures which in their core are arbitrary by meaning. They allow a simple intuitive control and to embody low-level input by request of the artist.

```
Interaction Scenario:

PLAYING/PAUSING/STOPPING ALL TRACKS SIMULTANEOUSLY:
The tracking of the gesture starts with the Artist pressing both grips twice and holding> 
The Artist (and the Audience) see trails as feedback for ongoing gesture input > 
When the grips are released the gesture is being recognized> 
Once the gesture is recognized, the Artist sees the feedback panel stating the recognized gesture >
The action attached to the respective gesture is triggered
```
#### High-level input:
![Playback Gestures](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-code/Code_Picture1.png)

![Playback Gestures Feedback](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-code/Code_Picture3.png)

The using buttons for defining start and end of the gesture allows to eliminate risks of accidental gestures that can interrupt the the experience and break tthe magic of the performance.

_This part is already [implemented](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Gesture-Playback-Control)_

#### Low-level input:
For low-level input the following aspects can be used by the Artist's request:
**Inputs**
 - Width of gesture
 - Speed of finishing the gesture/Velocity 
**Options of usage**
 - Volume of music at the start

#### Corner-cases
- Playback control work in any setting and are available to the Artist at any time. However, if the artist holds sth in the hands, or manipulates object of any kind the playback gestures are not trracked due to them being able to be generated by accidental gesture alike while changing parameters of the object.
- Double press on the grip allows to distinguish playback gesture from any other and to allow to block them from accinetal triggering.

***
### Playback seeker
Playback seek is a precision task, thus for it, it would still be very important to have an interaction technique that will allow accurate task execution but without braking immersion.

For this, once again metaphors from conducting are used: The conductor's baton represents the track length and is hold in one hand thus creating an interaction frame for two-handed manipulation [Guiard](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Expressive-Gesture-Interaction-Concept#3-guiard-yves-asymmetric-division-of-labor-in-human-skilled-bimanual-action-the-kinematic-chain-as-a-model-journal-of-motor-behavior-194-1987-486-517-httpswwwtandfonlinecomdoiabs10108000222895198710735426). Dominant hand is used for selecting a moment of the track on the seeker. 

```
Interaction Scenario

SEEKING FOR A MOMENT IN SONG (ALL TRACKS TOGETHER):
The Artist activates Baton by B button on the controller > 
The Buton appears attached to the non-dominant hand > 
With the dominant hand the Artist selects a moment of a track by grabbing the seeker and moving it to the required position > 
If the music is playing - music changes, if not - just the position of the seeker changes. 
Changes apply for all tracks of the multi-track audio > 
By pressing B again button the Baton can be devisualised
```

#### High-level input:
![Playback Seeker](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Playback%20Seeker.png)

Interaction with Baton is the core of interaction. It is not exactly "gesture interaction", yet it still fits the music metaphors for the interaction methods and invites the artist to move and to carry out the task of seeking the place in the track with whole body movements.

Low-level input is not included for this particular interaction. Because for precision tasks low-level input can be even distracting and confusing.

_Static Baton implementation is documented [HERE]([link](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Gestures-Code-Documentation#features---baton-speedpitch-video))_

#### Corner-cases
- Baton can not be used while objects of any kind are manipulated to avoid visual clutter and mess of commands at the same time.

***
### Tempo control
Again the conductor's gesture is used as inspiration. Plus this is also a precision task. And again the setup for it should be manually activated by a button. Set up includes visual feedback on the current BPM and a block the hits which identifies the tempo to be set. This time, there two ways to manipulate the tempo parameter: through gesture where the tempo of gesture is directly mapped to the tempo of music where the block is hit and through small one-handed gestures to change tempo by a specific preset number. Plus, a reset to normal tempo is done through a static gesture of holding a hand on a tempo controlling block.

```
Interaction Scenario

GESTURE BPM SETTING:
The Artist activates Tempo block by Y button on the controller > 
The Tempo block appears in front of the Artist on the side of the dominant hand attached to a specified length from the avatar's body
+ In the foelf of view the current BPM number is visualised > 
With a dominant hand the Artist hits the Tempo block at least 3 times > 
Tempo of music changes to a new set one + BPM number changes.
Changes of Tempo apply to all tracks of the multi-track audio > 
If the Artist keeps hitting tempto block, after the next 3 times the new tempo is recognized>
And the same way a new Tempo is set >
By pressing Y button Tempo control is turned off


CHANGING CURRENT BPM BY SPECIFIED NUMBER:
The Artist activates Tempo block by Y button on the controller/or already in the Tempo mode > 
The Tempo block appears in front of the Artist on the side of the dominant hand attached to a specified length from the avatar's body
+ In the field of view the current BPM number is visualised > 
With any hand user does a circular movement clockwise with a grip button pressed >
The BPM changes by to the current number plus preliminary specified number >
With any hand user does a circular movement counterclockwise with a grip button pressed >
The BPM changes by to the current number minus the preliminary specified number >
By pressing Y button Tempo control is turned off

SETTING BPM TO ORIGINAL:
The Artist activates Tempo block by Y button on the controller/or already in the Tempo mode > 
The Tempo block appears in front of the Artist on the side of the dominant hand attached to a specified length from the avatar's body
+ In the fielf of view the current BPM number is visualised > 
The Artist holds his hand for 3 seconds on the intersection woth the Tempo block >
The Tempo is set to the original tempo of the song >
By pressing Y button Tempo control is turned off


```

#### High-level input:

![Tempo control](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Tempo.png)

There is direct mapping in both cases, yet it still invites to a lot of body movements.

There is no low-level input for this precision task.

#### **Corner-cases**
- All controls work only in the Tempo mode. It is still a precision task and accidental misfire can cause unpleasant experience.
- The whole mode can be activated only solely.


_Static Tempo block implementation is documented [HERE](https://github.com/Music-Performances-in-VR/knowledge-base/wiki/Gestures-Code-Documentation#features---baton-speedpitch-video)_

***
### Volume Control
A classical metaphor for the volume that is used in speech and casual gesturing is using vertical direction for defining loudness: "up" and "down". The same metaphor is being used here for gesture control of the volume simply with hands.

```
Interaction Scenario

CHANGING VOLUME FOR ALL TRACKS:
The Artist presses grip button on both controllers and moves hands up/down >
The volume changes by the amount of distance between start position and new position, scaled to fit available music volume scale >
When the gesture goes up/down the block representing height appears in front of the Artist visible only for him >
The Artist releases grip buttons + visual feedback disappears

CHANGING VOLUME FOR SELECTED TRACK:
The Artist hold an audio-object to control in one hand >
With other hand the Artist presses the grip button and moves hand up/down >
The volume changes by the amount of distance between start position and new position, scaled to fit available music volume scale >
When the gesture goes up/down the block representing hight appears in front of the Artist visible only for him >
The Artist releases grip buttons + visual feedback disappears
```

#### High-level input:
Two-handed symmetrical gesture for controlling all tracks and two-handed asymmetrical for controlling one track. Gesture is simple and has a direct mapping to how the volume changes

![Volume control](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Volume.png) 

#### Low-level input:
Low-level input can be added on top of high-level input in different variations requested by the artist.
**Inputs**
 - Direction
 - From which height the gesture started
**Options of usage**
 - How the visual effects of audio-objects would be reacting to the volume change 

#### Corner-cases
- If two hands go too much in big difference for changing volume of all tracks, the volume does not change till leveles difference is less than some set number.
- If the volume change is beyond the available scale, the artist gets visual feedback from the volume block by it turning red.

***


### Pitch control
Pitch is basically the wave length. So for it, the scaling of the wave length is taking as a metaphor. Thus, creating a mimectic easy to learn gesture.

```
Interaction Scenario

CHANGING PITCH FOR ALL TRACKS:
The Artist presses grip button on both controllers and moves hands to sides/to the middle >
The volume changes by the amount of distance between hands between start position and new position, scaled to fit available pitch scale >
Floating visual block representing the wave length appears and changes respectively >
The Artist releases grip buttons + visual feedback disappears


CHANGING PITCH FOR SELECTED TRACK:
The Artist hold an audio-object to control in one hand >
With another hand the Artist presses the grip button and moves the hand to the sides or closer together >
The volume changes by the amount of distance between hands between start position and new position, scaled to fit available pitch scale  >
Floating visual block representing the wave length appears and changes respectively >
The Artist releases grip buttons + visual feedback disappears

```
#### High-level input:
On high-level input it is a direct manipulation throght mimetic gesture contrilling the wave length.

![Pitch control](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Pitch.png)

#### Low-level input:
On low-level there is a possibility to use input parameters to encode input for other artistic parameters
**Inputs**
 - Direction
 - From which hight the gesture started
 - Speed with which it was done
**Options of usage**
- How the visual effects of audio-objects would be reacting to the volume change 

#### Corner-cases
- If the pitch change is beyond the available scale, the artist gets visual feedback from the pitch block by it turning red.

***
***

## Venue controls

For venue controls the idea was to use same simple metaphors as for the music control, which are also happen to be mimetic for object manipulation.
***
### Lightning change

For lighting the metaphor of light going up for higher brightness and vice versa. 

```
Interaction Scenario

CHANGING LIGHT INTENSITY OF ALL OBJECTS WITH LIGHTS:
The Artist presses grip button on both controllers and moves hands up/down >
The brightness of all lights changes by the amount of distance between start position and new position, scaled to fit available light brightness scale >
The Artist releases grip buttons + visual feedback disappears


CHANGING LIGHT INTENSITY OF SELECTED OBJECT WITH LIGHTS:
The Artist hold an venue-object to control in one hand >
With other hand the Artist presses the grip button and moves hand up/down >
The brightness of selected objects changes by the amount of distance between start position and new position, scaled to fit available light brightness scale >
The Artist releases grip buttons + visual feedback disappears

```
#### High-level input:
On high-level it is again up/down metaphor.

![Brightness](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Brightness.png)

#### Low-level input:
**Inputs**
 - Direction
 - From which height the gesture started
 - Speed with which it was done
 - Trajectory
**Options of usage**
- Visually how the brightness will change

**Corner-cases**
- If a selected objects has no brightness parameter, the Artist gets vibration instead on the brightness change to identify that there is no such option.
***

### Object color
For a color change there is only one dimension and the user just moves one hand to different sides to do control that

```
Interaction Scenario

CHANGING COLOR OF SELECTED OBJECT:
The Artist hold an venue-object to control in one hand > 
Another hand user presses the grip and moves in a horizontal direction >
Color scale is being visualised in this direction >
The object color changes to the color where the hand is >
The Artist releases grip buttons + visual feedback disappears

```
#### High-level input:
Simply creating a frame by grabbing an object and by another hand manipulating the properly of it.

![Color](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Color.png)

This task is close to precision, and here the low-level might be a bit too extra.

#### Corner-cases
- If the direction changes from horisontal, the colorscale stays set on the place and keeps only track of horisontal pposition
***

### Object size
Direct mimetic gesture of changing the size by "moving the boundaries" of the object is used here.

```
Interaction Scenario

CHANGING SIZE OF SELECTED OBJECT:
The Artist hold an venue-object to control in one hand >
With another hand the Artist presses the grip button with the object intersection and moves hand to the sides or closer together >
The size changes by the amount of distance between hands between start position and new position>
The Artist releases grip buttons 

```

#### High-level input:
The classical gesture of moving hand to the sides or to the center is used here. 

![Size](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Size.png)

#### Low-level input:
**Inputs**
 - Direction
 - From which hight the gesture started
 - Speed with which it was done

**Options of usage**
- How the visual effects of audio-objects would be reacting to the volume change 

***
***
## Mode switch

### Mode switch by static gesture
Having two sets of parameters to control - music and venue - with similar metaphors despite making controls easy. For this the mode switch is needed. It is done through a static gesture of holding hands together.

```
Interaction Scenario

CHANGING MODE FROM MUSIC TO VENUE CONTROL:
The Artist holds hands together for 4 seconds >
Controllers vibrate + representation of hands changes color >
Modes change between music and venue control >
Manupulatable objects for this mode get ambient highlights
```

![Mode switch](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Mode%20switch.png)

***
***

## Selection

### Enhanced Voodoo-Doll technique
For the Selection technique something consistent with all the rest non-UI interaction was needed that won't break the magic of immersion and presence neither for the Artist nor for the Audience and at the same time will allow interacting with a wide scope of objects in the venue close and far. Classical methods do not fulfill this: like all ray selections restrict movements, simple grabbing limits interaction with far away objects, a classical world in miniature creates too much clutter and requires too much effort to find needed objects. The closest to fulfilling the requirements is the [Voodoo Doll technique](), but in the classic one selection process is a bit too long where the object should be specified within an area. Thus, an adaptation of the Vodoo Doll becomes a solution. 

For objects nearby classical grabbing is possible. Area for those is defined by a possible arm reach. For objects far away there is a triange area of ca. 5 meters (should be tested though) within which the minimized copies of selectable objects are siualised within the arm reach of the Artist and available for grabbing and further manipulation as discribed above.
The limit for the reach of the triangle area helps to reduce the number of objects for visualisation and to keep the connection between where the artist is and what he is manipulating for the audience to see. Because if the artist will be able to control anything from any distance, it will be less of a "performance" in terms of the cause and effect connection.

```
Interaction Scenario

SELECTING OBJECT WITHIN ARM REACH:
The Artists intersects the hand visualization with object visualisation and pressed and holds grip button >
The object is selected and available for manipulation >
The Artist releases the grip and object stays in the new position with new parameters

SELECTING OBJECT FAR AWAY:
The Artist presses A button to activate far-away selection >
The sector is visualized in front of the artist and the artist. The sector direction is attached to the direction of the avatar torso, not head >
he copies of the object in it are visualised nearby.
If there are too many objects, the ones that are closer have a priority over the ones further away >
The Artist grabs the object by pressing a grip while intersecting with it and the original objects gets a highlight >
The Artist manipulates the object's copy >
The real object changes accordingly >
The Artist releases the grip >
The objects's copy jumps back to it's place scaled > 
The Artist presses A button and far away selection disappears
```
![Selection off](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Selection%20off.png)
![Selection on](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Selection%20on.png)
![Object selected](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Object%20selected.png)

**Corner-cases**
Selecting multiple objects is not available
If there already is some object itself within reach it does not have a copy.

***
***

## Presets
### Presets activation with private floor-pads
There was a request from the Artist to be able to trigger some preset actions for the venue. For storing those the floor pads that are selected by the position can be used in combination with gestures thus not making the Artist obliged to remember 10 gestures for 10 different presets.

```
Interaction Scenario

ACTIVATING PRESET BY GESTURE:
The artist presses grip buttons and performs the gesture >
The gesture is recognised and artist gets visual feedback on the panel >
The preset is being activated

ACTIVATING PRESET VIA PRIVATE FLOOR PADS:
The artist presses X button and activates floor pads with names of the presets there >
The Artist stands on the need pad >
The artist performs the gesture to activate preset with grips pressed >
The gesture is recognised and artist gets visual feedback on the panel >
The preset is being activated >
The artist presses X button and deactivates floor pads. They disappear.

```
![Presets](https://github.com/Music-Performances-in-VR/knowledge-base/blob/master/Documentation-gestures/Gestures-concept/Presets.png)

**Corner-cases**
- The floor pad can be called upon from any mode. But is not active while the baton or any object is in the hands of the Artist.

_Public pads implementation description can be found [here]()_





## Potential technical implementation outline

For gestures where there is no action upon gesture needed on-the-go  - MiVRy plugin can be used. It tracks the gesture from start to end, then analyses it and also tracks the direction and the size of the gesture, it can be extracted from the Mivry script and used for low-level input.

For gestures with direct on-the-go mapping tracking absolute distances between important points can be a way to go. 

_For already implemented features check [Documentation]_


## Limitations
1. We need to know the size of the person for some of the interaction techniques
2. Some controls might be needed at the same time while they are in the different modes
3. Functionality for multiple object selection is not available
4. Functionality of manipulation with separate tracks is not available



## Open questions
Of course, there is a number of the open questions left within the concept as well as user testing, that can help to get more insight on practical usage of interaction techniques:

1. For selecting multiple objects in this case some extension to the selection technique will be needed
2. Maybe for the Mode switch it will be better to have a button mapping to make it faster
3. Generally, most of the interaction techniques require a lot of movement, which in the end can turn out to be exhausting and inconvenient
4. Another concern is that usually music performance for one track is limited to ca. 5 minutes of time, where all mode switches can occupy too much time




# References
#### [1] Vassilios-Fivos, Maniatakos, and Christian Jacquemin. "Towards an affective gesture interface for expressive music performance." NIME 08. 2008. https://hal.archives-ouvertes.fr/hal-01161406/

#### [2] De Laban, Juana. "" The Phenomenology of Dance"(Maxine Sheets)(Book Review)." Theatre Journal 18.2 (1966): 184. https://search.proquest.com/openview/80e06c31c0f3bfdf257cd6bd497909e3/1

#### [3] Guiard, Yves. "Asymmetric division of labor in human skilled bimanual action: The kinematic chain as a model." Journal of motor behavior 19.4 (1987): 486-517. https://www.tandfonline.com/doi/abs/10.1080/00222895.1987.10735426

#### [4] Nespoulous, J., and A. Roch Lecours. "Gestures: Nature and function." The biological foundations of gestures: Motor and semiotic aspects (1986): 49-62. https://books.google.com/books?hl=en&lr=&id=GCEBAwAAQBAJ&oi=fnd&pg=PA49&dq=%5BNespoulous,+1986%5D&ots=s3Y4lGYCs-&sig=tNuOOiSFUWmLJXTLfTiLGE7swsg

#### [5] Henze, Niels, et al. "Free-hand gestures for music playback: deriving gestures with a user-centred process." Proceedings of the 9th international conference on Mobile and Ubiquitous Multimedia. 2010. https://dl.acm.org/doi/abs/10.1145/1899475.1899491

#### [6] Pierce, Jeffrey S., Brian C. Stearns, and Randy Pausch. "Voodoo dolls: seamless interaction at multiple scales in virtual environments." Proceedings of the 1999 symposium on Interactive 3D graphics. 1999. https://dl.acm.org/doi/pdf/10.1145/300523.300540

***

#### For any questions feel free to reach out to margarita.osipova@uni-weimar.de