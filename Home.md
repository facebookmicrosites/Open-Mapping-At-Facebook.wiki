# Self service Training Document for Partners

# TLDR

Facebook's iD (online editor for OpenStreetMap geodata) provides a powerful set of tools for importing our Machine Learned roads. If you have used the public version of iD it will be familiar but we have made some changes that you will want to be aware of. 
By default, our links will hide feature types that are unrelated to roads, these can be turned back on if needed in the map data side panel. The road styles are all different to allow for Machine Learned roads to be differentiated from pre existing ways which we will elaborate below. A validation panel has been added with checks, some of which will block submission until resolved. 

### Table of Contents
- [TLDR](#tldr)
- [Editing](#editing)
	- [Tasks - before and after](#tasks-before-and-after)
	- [Editing Workflow](#editing-workflow)
	- [Editing in iD](#editing-in-id)
	- [Styling](#styling)
	- [Lints](#lints)
	- [Validation](#validation)
	- [Fixes Requiring Human Judgement](#fixes-requiring-human-judgement)
		- [Incorrect junction configuration](#incorrect-junction-configuration)
		- [False connections](#false-connections)
		- [False positives](#false-positives)
	- [Submitting Data](#submitting-data)
	- [Resolving Conflicts](#resolving-conflicts)
- [Other special features on Facebook iD](#other-special-features-on-facebook-id)
	- [Read-only mode](#read-only-mode)
	- [Focus-on-road mode](#focus-on-road-mode)
	- [Customizable OSM API server](#customizable-osm-api-server)
	- [Remove import=true tag](#remove-importtrue-tag)
	- [Disabled restoration](#disabled-restoration)
	- [Glossary](#glossary)
- [Additional Resources](#additional-resources)


# Editing
## Tasks - before and after

At Facebook, we use our ML (machine learned) data as a starting point but then completely re-edit, fill in the gaps, and correct errors with human editing. Machine learning can do amazing things, but even the best predicted area will always have issues that need a human to fix. 

*A task before editing...*
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/task_before_editing.png?raw=true)
* ...As you can see, the untouched data will have disconnected ways, gaps in the network, road type inconsistencies, and geometry issues.  The machine has added lints (more on these in a later section) to the pink ways, to serve as errors/warnings to the editor.  The job of human editors is to check the lints and make corrections where required, and to use this ML data as a base and build fully fleshed out, high quality data.*

![test](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/before_and_after.gif?raw=true)
*A task after editing...*
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/task_after_editing.png?raw=true)
* ...The completed file will fill out any gaps in the generated data, have a logical hierarchy, and consistent road classifications.  The lints have been resolved, so the pink ways (errors/warnings) are now green verified/corrected). *

## Editing Workflow

1. Tasking Manager - Projects are set up  https://tm.nsosm.com/
2. User logs into Tasking Manager with their official OSM accounts to choose a project:
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/tm_screenshot.png?raw=true)
3. User selects a task by clicking Edit task at random:
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/tm_project.png?raw=true)
4. User selects choice of editor (JOSM, iD etc), then clicks Start mapping:
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/tm_edit_with.png?raw=true)


If you would like to Pull FB Roads (Machine Learned roads) for the whole task, you can do so here:
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/tm_pull_fb_roads_link.png?raw=true)

## Editing in iD

After clicking Start mapping, iD will automatically open the task in a new tab.  You are now ready to edit!

There are two methods to Pull FB Roads:
Method A: To pull roads for the entire task: Click the Map Data tab on the right hand panel, and click Pull all FB Roads 
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_pull_fb_roads.gif?raw=true)Method B: To pull roads in a selected area:  Click Pull FB Roads button on the top toolbar.  The button will turn blue.  Then select your area by holding shift, and lassoing the desired area with the mouse simultaneously.

Machine learned ways that are available will display immediately:

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_loaded_ml_roads.png?raw=true)If available, you will now have pink and green machine learning ways in your task, ready for human editing! 
Click the **Undo** button if you want to return to the state before doing “Pull FB Roads”.

A map editor will typically start in one quadrant and work their way through each square in their task, going through ML roads one by one. They will check the generated highway types for correctness and change as necessary, improve the geometry or connections of the way, and, of course, evaluate if the road is even worth keeping. 
Marginal tracks are often discarded due to low impact for the amount of work needed to complete them.

**The basic editing workflow: **

* Identify the high priority road network 
    * Look for important roads connecting settlements

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_high_priority_road_network.gif?raw=true)

* Ensure there are no unnecessary breaks in the network, something like this is ideal (although not always possible!):

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_road_classification.png?raw=true)

* Adjust road classifications - ensure the tagging structure follows a logical hierarchy:

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_road_classification.png?raw=true)

* Extend and connect valuable ways, adjust geometry so that it is representative of imagery. 

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_Editing_Geometry.gif?raw=true)

* Consider deleting junk roads that are low value and time consuming to correct.  Ways can be deleted individually or using the lasso tool for mass deletion (hold control key while selecting area, then hit 4 to delete).  Don't forget to manually delete the white balloons after removing ways with split points. 

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_Delete_Junk_Ways.gif?raw=true)


* Split and merge ways using rainbow roads (hotkey 0):

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_rainbow_roads.gif?raw=true)


* Check validations, and resolve where necessary:

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_validation_panel.png?raw=true)

* Click Publish to OSM in iD to submit your edits to live OSM:

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_publish_to_osm.png?raw=true)

* Return to Tasking Manager - Mark task as done:

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/tm_mark_as_done.png?raw=true)



## Styling

In our iD we display all of our ML roads in green, or pink if there is a lint tag. We restyled most road types from default iD to make them distinct in various ways since color alone was no longer an option.

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_ml_style_sheet.png?raw=true)*The style sheet for ML data.*



![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_style_sheet.png?raw=true)*The style sheet for pre existing data.*



Additionally, we developed two style toggles to aid our editing process. The first will turn roads bright blue if they have been touched by an editor. This helps the editor track their progress as they work through their task.
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/Blue_editied_roads_style.gif?raw=true)*Example of “edited roads” style.*



The second will randomly color our roads in order to show ways that could be better merged or split. Affectionally known as rainbow roads.
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/rainbow_roads.gif?raw=true)**Example of random color or 'rainbow roads' styles.**


Also in the realm of styling, we created a grid overlay to break the task down into smaller pieces to also aid in editing. This can be set in whatever size is most comfortable for the user or particular task.  The additional squares are particularly useful for dense tasks.
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/Various_grid_options.gif?raw=true)*Showcase of the various grid options.*


Our ML prediction layer is also available as a toggle-able overlay. This can be handy while reviewing to ensure that the editor did not trim out any data we consider high value. You might also notice that we can fully turn off the data layer, rather than just wireframes. Another really handy feature to get a full view of the imagery beneath the ways.

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/ML_layer.gif?raw=true)*Example showing the ML layer.*

## Lints

Fresh out of the oven, our ML XMLs will typically contain several automatically applied validation checks that must be resolved and removed before our version of iD will even allow the file to uploaded. This sort of automated error flagging is called linting in software development.

Let's go into excruciating detail!

**lint_disconnected** When a road or cluster of roads does not connect to the greater road network they will get tagged with this lint. Once one of these roads is connected to the network, the tag is automatically removed from all the ways. Our policy is to either connect or delete as we don't want to create a bunch of roads divorced from the rest of the map.

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/lint_disconnected.gif?raw=true)*A small lint_disconnected was missed in the initial editing, but immediately obvious with the lint*


**lint_connectExtend** This lint is essentially the "Way end node near other highway" check in JOSM. If one of our generated roads ends near another highway the machine will generate this to let our editors know that a connection might be possible here. These missed connections are often caused by obscuring trees or buildings and are typically confirmable with alternate imagery. Of course, some times the lack of connection is appropriate and in these instances, the way is evaluated and the tag deleted.
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/lint_connectextend.gif?raw=true)*A typical lint_connectExtend*


**lint_crossWaterway** To speed up the editing process, the machine file will automatically split and add a bridge tag when one of our roads crosses a waterway. This lint tag prompts the editor to first check the validity of the water feature as many are poorly digitized or difficult to see in satellite, then to adjust the automatically created bridge segment to the actual size of the bridge in imagery.

Editors should verify:

* Is this a bridge, could it be a dam or a ford?
* Does the bridge provide vehicular or pedestrian access?
* Has the water been digitized correctly?  Is the bridge in the correct place?
* The bridge geometry - the editor usually has to extend so that the way is representative of the imagery.

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/lint_crosswaterway.gif?raw=true)*A typical lint_crossWaterway*


## Validation

Our version of iD has a number of handy enhancements built in to make it a much more powerful tool than the official version. Most useful to the community at large is our built in validator. This has many of the same checks that JOSM uses, such as overlapping ways and duplicate nodes, and helps prevent errors or poor quality data from ever reaching the live map. Like JOSM, we show a list of validation checks categorized into errors and warnings with errors blocking data upload until they are resolved. Our lint checks are also picked up by this validator as errors, and will block submission.

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/id_validation_panel2.png?raw=true)




Once the geometry, tagging, and visible lints are cleaned up, the editor will run through the errors and warnings on the validation panel for anything they might have missed:

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/validation_panel.gif?raw=true)
Finally, the editor will zoom out and take a look at the highway tagging structure. Does it look correct? Does it follow a logical hierarchy? 

When the task is complete, the editor will click Publish to OSM.  The edits will become live data!  Then they will return to the tasking manager and Mark task as done.  
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/tm_mark_as_done2.png?raw=true)
*Marking done on our internal OSM tasking manager*


## Fixes Requiring Human Judgement

Our machine is fantastic at digitizing ways, however certain geometry issues require a human touch.  Here are some things to look out for while editing: 

### Incorrect junction configuration

**Forced cross streets**

Two T-junctions that are very close together, can sometimes be digitized by the machine as a forced cross street.  
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/Forced_cross_streets.gif?raw=true)*As you can see, these are better represented by two separate junctions. *


**Y-shaped junctions**

Sometimes the machine may add a node or two on either side of a T-junction.  These nodes are superfluous, and can create a very slight kink in the way. 
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/y_shaped_intersections.gif?raw=true)*This one requires a quick fix; simply delete the excessive nodes, to create a perfect T-junction. *


**Incorrect digitization of roundabouts:**

The machine usually roughly digitizes around roundabouts.  The editor will need to add the finishing touches:
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/roundabout_configuration.gif?raw=true)
* *Simply detach the roundabout from the surrounding ways.  Combine the roundabout's ways, so that is becomes a self intersecting way*
* *Use the O hotkey to create a perfect circle*
* *Add the tag junction=roundabout*
* *Use the V hotkey to set the directionality for the roundabout.  You will notice tiny arrows will appear and change on the way, as you hit V multiple times*
* *Reattach the surrounding ways to the roundabout*




### False connections

**False connections caused by alternative imagery misalignment or poorly digitized community ways:**

Where a community user maps using a different imagery source to us, the resulting offset may cause a false connection: 
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/false_connection1.png?raw=true)![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/false_connection2.png?raw=true)*The above example shows both poorly digitized community ways and alternative imagery misalignment, contributing to a false connection. *


**False connections on service roads: **

Properties which are blocked by physical boundaries such as a wall, fence or gate.

They are often observed around commercial complexes, temples, schools, hospitals, parks, factories, etc..
Such boundaries are very hard to see on satellite imageries, and the machine sometimes connects these roads by mistake:
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/false_connection_barrier1.png?raw=true)
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/false_connection_barrier2.png?raw=true)
*In these examples, the editor will need to crop the way that is causing the false connection. *


### False positives

False positives can be caused when the machine mistakes waterways or buildings or roads. 
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/false_positive_over_building.png?raw=true)
 *The editor's responsibility is to delete the way, and correct any ways that were connected to it. *



## Submitting Data

Once the data is ready to get uploaded to OSM, take a last look at the validation panel for any lingering issues. Then zoom out and check the task for completeness and tagging accuracy. When you are ready to proceed press the Publish to OSM button. 
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/publish_to_osm.png?raw=true)

Then leave a changeset comment describing what sort of roads you have added.  On our team we use hashtags to identify our work but it will vary from project to project.
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/changeset_comment.png?raw=true)
**Note:** for quality control purpose, Facebook iD disables further edits after “Publish to OSM”. You need to refresh the window for any additional manual editing and submission.


## Resolving Conflicts

Facebook iD supports a more flexible conflict handler so when conflicts do arise we can handle them in a painless manner. Rather than simply having to choose between my version or theirs; we have the option to keep both sets of edits and intelligently merge the changes.
![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/conflicts.png?raw=true)*The enhanced conflict screen. Keep both is almost always the best choice.*


# Other special features on Facebook iD

## Read-only mode

This is controlled by URL parameter `&read_only=true`. Under the read-only mode, users can only investigate the data; the “Save” and “Publish” buttons will all be disabled. Users can check whether iD is in read-only mode through the Publish button and the red “R” circle at the lower right corner of the window.

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/read_only1.png?raw=true)
*Disabled “Save” and “Publish” buttons.*

![](https://github.com/facebookmicrosites/Open-Mapping-At-Facebook/blob/master/assets/read_only2.png?raw=true)
*Red “R” circle indicating read-only mode.*

## Focus-on-road mode

We support this mode for better performance when mappers focus on editing roads. Under this mode, Facebook iD will only load ways with *highway*, *building*, *railway*, and *waterway* tags from the OSM server. This mode can be turned on through the `&focus_on_roads=true` URL parameter, and is especially helpful when mapping dense areas.

## Customizable OSM API server

To help with testing and mapper training, we support a `&osm_server_id=` URL parameter to point ID to a custom OSM API server for data loading and submission. With the custom OSM API server, mappers can practice the end-to-end mapping workflow without messing up with the official OSM server (and the data on it).

## Remove import=true tag

Our road styles in the **Editing 101 | Styling** section above relies on the *source=digitalglobe *and *import=true* tags on the ML roads, and these tags are also automatically added to manually created roads to keep the styles in effect. However, if your team is not working on an **import** project (e.g. you're only mapping a focused area with the help of “Pull FB Roads” button), you can add `&discard_import_tag=true` to the iD URL, so that roads submitted to OSM will not have the *import=true* tag.

## Disabled restoration

To make iD faster, we disabled the “restoring edits from closed window” functionality in standard iD through `disable_restore=true` in the URL. It is possible to re-enable restoration by removing this URL parameter, but functionalities are not fully tested under that configuration.

## Glossary

**iD Editor** -  A software program that can read and write data into the OpenStreetMap database. iD is a free software online editor for OpenStreetMap geo data created in JavaScript and released in 2013. It is designed to be simple and user friendly and is used as a default editor on main OSM page.

**Tasking Manager** - is a tool that coordinates many people mapping a specific geographic area in OpenStreetMap.

**OSM** - OpenStreetMap is an open source crowdsourced mapping project, with user friendly tools made by the community, to guide mappers to add to the map.

# Additional Resources

[Ming Gao's PowerPoint Presentation](https://www.dropbox.com/s/eya2asgmz5m7otc/FB%20Road%20Service%20Demo%202018-11-09.pptx?dl=0?raw=true)

[So how does the Facebook's AI Assisted Road Import Process work?](https://www.openstreetmap.org/user/Jeff%20Underwood/diary/46903)

[OSM Wiki highway tagging guide](https://wiki.openstreetmap.org/wiki/Key:highway)

[AI-Assisted_Road_Tracing OSM Wiki](https://wiki.openstreetmap.org/wiki/AI-Assisted_Road_Tracing)

[Drishtie Patel speaking at State of the Map, Detroit](https://www.youtube.com/watch?v=Pa05L_vuLZA&index=20&list=PLqjPa29lMiE08hjyWGcyNoCva4Str7XLk&t=0s&app=desktop?raw=true)

