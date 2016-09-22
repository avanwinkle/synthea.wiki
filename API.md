## Classes

<dl>
<dt><a href="#SynChannel">SynChannel</a></dt>
<dd></dd>
<dt><a href="#SynSubgroup">SynSubgroup</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#Mixer">Mixer()</a></dt>
<dd><p>Creates an instance of <strong>SynMixer</strong>, which is the Mixer singleton, the
master controller of all Subgroups and Channels in the Project.</p>
<p>The Mixer manages the queuing, fading, and replacing
of cues according to global and cue-specific configs.
For each Subgroup, the Mixer maintains an array of Channels
that handle individual cues. Each Channel can be assigned
only one cue at a time.</p>
</dd>
<dt><a href="#SynProject">SynProject()</a></dt>
<dd><p>A service for handling projects and project-related tasks.</p>
</dd>
</dl>

<a name="SynChannel"></a>

## SynChannel
**Kind**: global class  

* [SynChannel](#SynChannel)
    * [new SynChannel()](#new_SynChannel_new)
    * [~Channel](#SynChannel..Channel)
        * [new Channel(subgroup, opts)](#new_SynChannel..Channel_new)
        * [.getDuration()](#SynChannel..Channel+getDuration) ⇒ <code>number</code>
        * [.getFullVolume()](#SynChannel..Channel+getFullVolume) ⇒ <code>number</code>
        * [.getTime()](#SynChannel..Channel+getTime) ⇒ <code>number</code>
        * [.isAvailable()](#SynChannel..Channel+isAvailable) ⇒ <code>boolean</code>
        * [.loadCue(cue, opts)](#SynChannel..Channel+loadCue) ⇒ <code>promise</code>
        * [.pause()](#SynChannel..Channel+pause)
        * [.play()](#SynChannel..Channel+play)
        * [.repeat([force])](#SynChannel..Channel+repeat)
        * [.setTime(targetTime)](#SynChannel..Channel+setTime)
        * [.stop()](#SynChannel..Channel+stop)

<a name="new_SynChannel_new"></a>

### new SynChannel()
The SynChannel service returns the Channel constructor

<a name="SynChannel..Channel"></a>

### SynChannel~Channel
**Kind**: inner class of <code>[SynChannel](#SynChannel)</code>  

* [~Channel](#SynChannel..Channel)
    * [new Channel(subgroup, opts)](#new_SynChannel..Channel_new)
    * [.getDuration()](#SynChannel..Channel+getDuration) ⇒ <code>number</code>
    * [.getFullVolume()](#SynChannel..Channel+getFullVolume) ⇒ <code>number</code>
    * [.getTime()](#SynChannel..Channel+getTime) ⇒ <code>number</code>
    * [.isAvailable()](#SynChannel..Channel+isAvailable) ⇒ <code>boolean</code>
    * [.loadCue(cue, opts)](#SynChannel..Channel+loadCue) ⇒ <code>promise</code>
    * [.pause()](#SynChannel..Channel+pause)
    * [.play()](#SynChannel..Channel+play)
    * [.repeat([force])](#SynChannel..Channel+repeat)
    * [.setTime(targetTime)](#SynChannel..Channel+setTime)
    * [.stop()](#SynChannel..Channel+stop)

<a name="new_SynChannel..Channel_new"></a>

#### new Channel(subgroup, opts)
The Channel object

The CHANNEL manages the playback of a cue, including queueing,
playing, pausing, stopping, fading in/out, and clearing memory.
There is a 1:1 correlation between Synthea Channel objects and
html `<audio>` elements used to produce audio playback.
Channels are the direct interface to a sound CUE, and the channel's
public methods are used to interact with a cue. Channels are
created and allocated by their parent GROUP, and any given channel
is exclusive to that subgroup.
This is where MOST OF THE MAGIC HAPPENS in Synthea. Have fun!


| Param | Type | Description |
| --- | --- | --- |
| subgroup | <code>Subgroup</code> | the Subgroup that will control this channel |
| opts | <code>object</code> | values for fadeIn, fadeOut, useWebAudio |

<a name="SynChannel..Channel+getDuration"></a>

#### channel.getDuration() ⇒ <code>number</code>
Wrapper method for getting the media duration

**Kind**: instance method of <code>[Channel](#SynChannel..Channel)</code>  
**Returns**: <code>number</code> - Seconds of duration  
<a name="SynChannel..Channel+getFullVolume"></a>

#### channel.getFullVolume() ⇒ <code>number</code>
Method to find the target volume for the channel, based on the global
default "full" volume and the channel media's volume adjustment

**Kind**: instance method of <code>[Channel](#SynChannel..Channel)</code>  
**Returns**: <code>number</code> - Volume level (min 0, max 1)  
<a name="SynChannel..Channel+getTime"></a>

#### channel.getTime() ⇒ <code>number</code>
Wrapper method for getting the current playback position of the media

**Kind**: instance method of <code>[Channel](#SynChannel..Channel)</code>  
**Returns**: <code>number</code> - Seconds elapsed  
<a name="SynChannel..Channel+isAvailable"></a>

#### channel.isAvailable() ⇒ <code>boolean</code>
Convenience method for determining whether this Channel is eligible to
load a new cue. Checks against the player and state.

**Kind**: instance method of <code>[Channel](#SynChannel..Channel)</code>  
**Returns**: <code>boolean</code> - True if this Channel is available, false if not  
<a name="SynChannel..Channel+loadCue"></a>

#### channel.loadCue(cue, opts) ⇒ <code>promise</code>
The big kahuna: create a player object (currently a Howl) for a cue object
and establish various listeners and callbacks based on the cues options.

**Kind**: instance method of <code>[Channel](#SynChannel..Channel)</code>  
**Returns**: <code>promise</code> - A promise resolved when the cue is ready for playback  

| Param | Type | Description |
| --- | --- | --- |
| cue | <code>Cue</code> | The cue object to be loaded |
| opts | <code>object</code> | An optional object with additional configurations |

<a name="SynChannel..Channel+pause"></a>

#### channel.pause()
Begin pausing of the channel, which calls a fade out and then updates
the various states and booleans.

At some point we may want to make a promise to return, but no need yet.

**Kind**: instance method of <code>[Channel](#SynChannel..Channel)</code>  
<a name="SynChannel..Channel+play"></a>

#### channel.play()
Begin playing the channel, with a fade in (if necessary)

**Kind**: instance method of <code>[Channel](#SynChannel..Channel)</code>  
<a name="SynChannel..Channel+repeat"></a>

#### channel.repeat([force])
Toggle the loop state of the media in the channel

**Kind**: instance method of <code>[Channel](#SynChannel..Channel)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [force] | <code>boolean</code> | A true/false value can be passed (rather than toggled) |

<a name="SynChannel..Channel+setTime"></a>

#### channel.setTime(targetTime)
Wrapper method for setting the playback position of the media

**Kind**: instance method of <code>[Channel](#SynChannel..Channel)</code>  

| Param | Type | Description |
| --- | --- | --- |
| targetTime | <code>float</code> | The target timecode to seek |

<a name="SynChannel..Channel+stop"></a>

#### channel.stop()
Stop the playback of the media in this channel and cleanup

**Kind**: instance method of <code>[Channel](#SynChannel..Channel)</code>  
<a name="SynSubgroup"></a>

## SynSubgroup
**Kind**: global class  

* [SynSubgroup](#SynSubgroup)
    * [new SynSubgroup(SynChannel, SynProject)](#new_SynSubgroup_new)
    * [~Subgroup(subgroupname, mixer)](#SynSubgroup..Subgroup)
        * [.addChannel()](#SynSubgroup..Subgroup+addChannel) ⇒ <code>Channel</code>
        * [.findAvailableChannel(cue)](#SynSubgroup..Subgroup+findAvailableChannel) ⇒ <code>Channel</code>
        * [.play(cue, [opts])](#SynSubgroup..Subgroup+play) ⇒ <code>Channel</code>
        * [.queue(cue, [opts])](#SynSubgroup..Subgroup+queue) ⇒ <code>Channel</code>
        * [.stopExcept([cue])](#SynSubgroup..Subgroup+stopExcept)

<a name="new_SynSubgroup_new"></a>

### new SynSubgroup(SynChannel, SynProject)
The SynSubgroup service returns the Subgroup constructor


| Param | Type | Description |
| --- | --- | --- |
| SynChannel | <code>[SynChannel](#SynChannel)</code> | Dependency Injection |
| SynProject | <code>[SynProject](#SynProject)</code> | Dependency Injection |

<a name="SynSubgroup..Subgroup"></a>

### SynSubgroup~Subgroup(subgroupname, mixer)
The Subgroup controls an arbitrary number of Channels and manages any
exclusivity/sequential/parallel playback of cues in that group.

There are three types of Subgroup:

**Solo Subgroups** have two channels but playback is serialized.
These subgroups effectively have one channel, the second exists
only as a buffer to improve performance. Solo Subgroup can
be used to build effects sequences on-the-fly, but are
primarily designed for dialogue assembly.
 -- NOT CURRENTLY IMPLEMENTED --

**Standard Subgroups** have two channels and playback appears
serialized because only one cue can be "active" at a time,
but two channels allow for queues and cross-fades. One
channel holds the currently-playing cue and the other holds
the upcoming cue. The standard Subgroup can be used for dominant
ambient effects (e.g. rain, jungle, machinery) but is most
heavily utilized for music.
 -- Usage: add a 'subgroup' attribute to any cue json --

 The **Common Subgroup** has an arbitrary number of channels and plays
 cues in parallel. If a cue is delivered to the subgroup and
 no channels are available, a new one will be created. Each
 Mixer has one Common Subgroup, and any cue without a
 specified subgroup will be handled by the common subgroup.

**Kind**: inner method of <code>[SynSubgroup](#SynSubgroup)</code>  

| Param | Type | Description |
| --- | --- | --- |
| subgroupname | <code>String</code> | The name of the subgroup |
| mixer | <code>[Mixer](#Mixer)</code> | The master mixer controlling this subgroup |

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The name of this Subgroup |
| channels | <code>array</code> | All of the Channels this Subgroup controls |
| _mixer | <code>[Mixer](#Mixer)</code> | A private reference to the master mixer, for binding channels |
| opts | <code>Object</code> | Configuration options pulled from the project `layout.json` |


* [~Subgroup(subgroupname, mixer)](#SynSubgroup..Subgroup)
    * [.addChannel()](#SynSubgroup..Subgroup+addChannel) ⇒ <code>Channel</code>
    * [.findAvailableChannel(cue)](#SynSubgroup..Subgroup+findAvailableChannel) ⇒ <code>Channel</code>
    * [.play(cue, [opts])](#SynSubgroup..Subgroup+play) ⇒ <code>Channel</code>
    * [.queue(cue, [opts])](#SynSubgroup..Subgroup+queue) ⇒ <code>Channel</code>
    * [.stopExcept([cue])](#SynSubgroup..Subgroup+stopExcept)

<a name="SynSubgroup..Subgroup+addChannel"></a>

#### subgroup.addChannel() ⇒ <code>Channel</code>
Create a new channel in this Subgroup.

**Kind**: instance method of <code>[Subgroup](#SynSubgroup..Subgroup)</code>  
**Returns**: <code>Channel</code> - The newly-created Channel object  
<a name="SynSubgroup..Subgroup+findAvailableChannel"></a>

#### subgroup.findAvailableChannel(cue) ⇒ <code>Channel</code>
Find an available channel in this Subgroup that can play the provided
cue. The cue is passed so that if a channel already has this cue, that
channel is returned. If no channels are available, one is created and
returned.

**Kind**: instance method of <code>[Subgroup](#SynSubgroup..Subgroup)</code>  
**Returns**: <code>Channel</code> - A channel that is available (or has the cue already)  

| Param | Type | Description |
| --- | --- | --- |
| cue | <code>Cue</code> | The cue object for which a channel is sought |

<a name="SynSubgroup..Subgroup+play"></a>

#### subgroup.play(cue, [opts]) ⇒ <code>Channel</code>
Play a cue immediately on this Subgroup. Really, a convenience method
to call `Subgroup.queue()` with forced `opts.autoplay = true`.

**Kind**: instance method of <code>[Subgroup](#SynSubgroup..Subgroup)</code>  
**Returns**: <code>Channel</code> - The Channel on which the cue is being played  

| Param | Type | Description |
| --- | --- | --- |
| cue | <code>Cue</code> | The cue to play on this Subgroup |
| [opts] | <code>Object</code> | A cue playback options object |

<a name="SynSubgroup..Subgroup+queue"></a>

#### subgroup.queue(cue, [opts]) ⇒ <code>Channel</code>
Queue the provided cue in the Subgroup, or handle appropriately if the
cue is already active:
 - Queued: Remove from queue
 - Playing: Stop playback
 - Paused: Resume playback

**Kind**: instance method of <code>[Subgroup](#SynSubgroup..Subgroup)</code>  
**Returns**: <code>Channel</code> - The Channel on which the cue is being played  

| Param | Type | Description |
| --- | --- | --- |
| cue | <code>Cue</code> | The cue to play on this Subgroup |
| [opts] | <code>Object</code> | A cue playback options object |

<a name="SynSubgroup..Subgroup+stopExcept"></a>

#### subgroup.stopExcept([cue])
A sweeping method to stop playback on all cues currently active
in this Subgroup, possibly excepting one.

**Kind**: instance method of <code>[Subgroup](#SynSubgroup..Subgroup)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [cue] | <code>Cue</code> | A cue to allow remaining in the Subgroup |

<a name="Mixer"></a>

## Mixer()
Creates an instance of **SynMixer**, which is the Mixer singleton, the
master controller of all Subgroups and Channels in the Project.

The Mixer manages the queuing, fading, and replacing
of cues according to global and cue-specific configs.
For each Subgroup, the Mixer maintains an array of Channels
that handle individual cues. Each Channel can be assigned
only one cue at a time.

**Kind**: global function  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| channels | <code>array</code> | An array of *every* Channel that   exists in the Mixer |
| fadeInDuration | <code>number</code> | The global default for   fade-in time on new cues (used only when fade-in is active) |
| fadeOutDuration | <code>number</code> | The global default for fade-out   time on new cue (used in all cases of pausing/stopping playback) |
| isCloudProject | <code>boolean</code> | A flag to identify whether   the current Project is stored locally or in the cloud, which   has ramifications on how playback is handled. |
| subgroups | <code>object</code> | A mapping of all   the available Subgroups in the Mixer. This is   populated on-demand as cues are loaded. |


* [Mixer()](#Mixer)
    * _instance_
        * [.stop()](#Mixer+stop)
        * [.toggleLock()](#Mixer+toggleLock)
    * _static_
        * [.play()](#Mixer.play_new) ⇒ <code>Channel</code>
        * [.queue()](#Mixer.queue_new) ⇒ <code>Channel</code>

<a name="Mixer+stop"></a>

### mixer.stop()
Global method to stop playback on ALL Channels.

**Kind**: instance method of <code>[Mixer](#Mixer)</code>  
<a name="Mixer+toggleLock"></a>

### mixer.toggleLock()
Flush the queue and playback all cues that are queued

**Kind**: instance method of <code>[Mixer](#Mixer)</code>  
<a name="Mixer.play_new"></a>

### Mixer.play() ⇒ <code>Channel</code>
Universal method to play a cue, really just a convenience method to call
`Mixer.queue` with `opts.autoplay = true`.

**Kind**: static property of <code>[Mixer](#Mixer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| cue | <code>Cue</code> | the Cue object to be played |
| [opts] | <code>object</code> | options to define playback |

<a name="Mixer.queue_new"></a>

### Mixer.queue() ⇒ <code>Channel</code>
Universal method to queue a cue for playback (which essentially passes
the command down the line to Subgroup to Channel to Player)

**Kind**: static property of <code>[Mixer](#Mixer)</code>  

| Param | Type | Description |
| --- | --- | --- |
| cue | <code>Cue</code> | the Cue object to be queued |
| [opts] | <code>object</code> | options for the cue playback |

<a name="SynProject"></a>

## SynProject()
A service for handling projects and project-related tasks.

**Kind**: global function  

* [SynProject()](#SynProject)
    * [~copyMediaToProject()](#SynProject..copyMediaToProject) ⇒ <code>promise</code>
    * [~load(projectDef, projectLayout)](#SynProject..load) ⇒ <code>promise</code>
    * [~getPage(idx)](#SynProject..getPage) ⇒ <code>SynPage</code>
    * [~getProjectMediaList(detailed)](#SynProject..getProjectMediaList) ⇒ <code>promise</code>

<a name="SynProject..copyMediaToProject"></a>

### SynProject~copyMediaToProject() ⇒ <code>promise</code>
Promise handler for copying media to a project. Other controllers/services
can request a media copy action from this service, which contacts the
main process to handle the OS-level engagement. After the OS dialog is
completed, this service will resolve the promise with the selected media.

**Kind**: inner method of <code>[SynProject](#SynProject)</code>  
**Returns**: <code>promise</code> - A promise, resolved with the list of media copied  
<a name="SynProject..load"></a>

### SynProject~load(projectDef, projectLayout) ⇒ <code>promise</code>
Main method for loading a project into the Synthea application. Accepts
either a layout file or a definition file (if the latter, will fetch the
layout itself).

**Kind**: inner method of <code>[SynProject](#SynProject)</code>  
**Returns**: <code>promise</code> - A promise resolved when the project is fully loaded  

| Param | Type | Description |
| --- | --- | --- |
| projectDef | <code>object</code> | Project definition file |
| projectLayout | <code>object</code> | Project layout file |

<a name="SynProject..getPage"></a>

### SynProject~getPage(idx) ⇒ <code>SynPage</code>
Simple method to select a page of a project

**Kind**: inner method of <code>[SynProject](#SynProject)</code>  
**Returns**: <code>SynPage</code> - The page of the project  

| Param | Type | Description |
| --- | --- | --- |
| idx | <code>integer</code> | Page number to select (default 0) |

<a name="SynProject..getProjectMediaList"></a>

### SynProject~getProjectMediaList(detailed) ⇒ <code>promise</code>
Method to retrieve an array of filenames, listing all of the media files
in the projects `/audio/` folder. This service acts as the handler, while
passing the actual filesystem query to the main process.

**Kind**: inner method of <code>[SynProject](#SynProject)</code>  
**Returns**: <code>promise</code> - A promise resolved with an array of filenames.  

| Param | Type | Description |
| --- | --- | --- |
| detailed | <code>boolean</code> | Whether to include full stats (default: false) |

