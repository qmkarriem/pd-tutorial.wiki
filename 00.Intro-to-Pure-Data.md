# Overview
This is an overview of fundamental sound synthesis techniques. The platform we'll use to explore these techniques is a free and open source software package called Pure Data (called PD for short). PD is a graphical, data flow based programming language used by electronic musicians, audio software developers and multimedia artists across the world and is particularly useful for live and real-time audio applications. In PD, you'll create 'patches' by linking 'boxes' together. PD is closely related to Max, which is a commercial software package with similar capabilities.

***
# What is Pd Capable Of?
Pd is an open source, graphical scripting language for signal processing and generation that allows users to create a variety of highly customized audio and musical applications, including:

* Synthesizers
* Samplers/Drum Machines
* Effects Processors
* Sound Engines for Games and Apps
* Sequencers & Scheduled Events
* Algorithmic and Stochastic Patterns
* MIDI, OSC and Serial control interfaces

Because Pd is open source, anyone can access the project's source code, and contribute new functionality. A recent article in Create Digital Music surveys many of the more widely-used projects.

[http://cdm.link/2017/01/whats-new-world-free-sound-powerhouse-pd/](http://cdm.link/2017/01/whats-new-world-free-sound-powerhouse-pd/)

***
# The PD Window, Creating Patch Windows and Edit Mode
The first time you open PD, you’ll see a window called the PD window. This window is used for messages from PD and from your own patches, but you can’t create audio programs here. Instead you’ll need to create patch windows. Patches are the files you’ll create and save in PD. To create a new patch window, you can either click File > New in the PD program menu, or press Command + N.

[https://youtu.be/Di_M2zSfOPk](https://youtu.be/Di_M2zSfOPk)

A new patch window starts in Edit Mode. In edit mode, you can make changes to the way your patch is built. You can tell when your patch is in edit mode by the way the mouse cursor looks when you hover over it. If it looks like a hand with the index finger extended, your patch is in edit mode. Outside edit mode, you can use your patch to do whatever it is you designed it to do. If edit mode is off, your mouse cursor looks like a regular pointer arrow when you hover over the window. You turn edit mode on and off by pressing Command + E.

[https://youtu.be/Xngc6lB4XMk](https://youtu.be/Xngc6lB4XMk)

In short, you build and edit patches in edit mode, and you use them (like you’d use any other program) when you’re not in edit mode.

***

# Box Types in Pure Data
When working with a Pure Data patch in edit mode, you’ll be mostly creating different kinds of “boxes” and connecting them with virtual cables. This is a type of programming that is visual in nature, simpler than a text-based programming language, and extremely useful for visualizing audio signal flow.

Here are the box types you’ll need to get started:
* Object Boxes take data into one or more inlets, make some changes to it, and send the changed data out of one or more outlets. Some objects change instantaneous data, and others change continuous digital signals. Object boxes do most of the “work” in your patches. There are many different object boxes that perform different tasks. You determine what kind of object box to use by typing the name of it into the box. You’ll learn about several object boxes. You can create new object boxes by pressing **Command + 1** or clicking **Put > Object** in the PD program menu.

* Message Boxes allow us to store and send specially formatted data. A message box might contain numbers, text, or “lists” that include some combination of the two. We can type anything into a message box and send it to other boxes. Most often, we use message boxes to send predefined commands to object boxes to affect the functions of that object box, so the messages we create depend on the object we plan to send it to, and what that particular object “understands”. You can create new object boxes by pressing **Command + 2** or clicking **Put > Message** in the PD program menu.

![Message Box](https://github.com/qmkarriem/pd-tutorial/blob/master/images/messageBox.png?raw=true)

* Number Boxes are used to display and modify integer and decimal number values. If numerical data is received into the inlet of a number box, it will display that number. This is helpful for monitoring changes in patches that happen in real time. Number boxes also send data out of an outlet when changed. This means that we can change the displayed value manually (when our patch is not in edit mode - otherwise clicking and dragging just moves the box onscreen) by typing a number and pressing enter, or by clicking and dragging the number box to change it gradually. If we press and hold the Shift button while clicking and dragging on a number box, we can make fine adjustments to the value. You can create new number boxes by pressing **Command + 3** or clicking **Put > Number** in the PD program menu.

![Number Box](https://github.com/qmkarriem/pd-tutorial/blob/master/images/numberBox.png?raw=true)

* Comment Boxes simply allow us to display text and numbers in our patches. Comments don’t have any effect on the function of the patch, but are critical for understanding the intent and function of the patches we create. You should use comments with the idea that they will help other people (and potentially yourself at a later time) understand what your patch does, or is supposed to do. You can create a comment box by pressing **Command + 5** or clicking **Put > Comment** in the PD program menu.

[https://youtu.be/XFx2HvOfS9o](https://youtu.be/XFx2HvOfS9o)
***
# Connecting Boxes with Patchcords
Once you’ve created some box types, you’ll be able to connect them to one another. Most boxes have one or more inlets and outlets. 
* An inlet is where data enters a box. If a box has inlets, they will be positioned on the top of the box.
* An outlet is where data exits a box. If a box has outlets, they will be positioned on the bottom of the box.

![Inlet, Outlet](https://github.com/qmkarriem/pd-tutorial/blob/master/images/inletoutlet(1).png?raw=true)

If you hover over the outlet on any box, your mouse cursor will turn into a circle. Once you see this circle, you can click and drag to create a patch cord. Drag the end of the patch cord to the inlet of another box, and you’ll have connected those two boxes. Any data that comes from the outlet of the first box will go into the inlet of the second box.

To try this out, create a number box. Then create an object box. Type the word ‘print’ into the object box and press Enter. You’ve now created a [print] object. Connect the outlet of the number box to the inlet of the print object. Now leave edit mode and drag the number box to change its values. If you open your PD window, you should see that the numbers you dragged appeared there.

***
# User Interface Elements

Number boxes, as you’ve seen, can be used to either display or edit data values. There are other types of elements that can be used for this purpose, and may be preferable to number boxes in many cases.

Sliders display a relative value range that you can specify. Instead of doing so with numerical data, a slider displays position from bottom to top or from left to right. Sliders take numerical values as input and produce numerical values as output. You can use a slider anywhere you might use a number box, but some common usage examples include volume faders, panning controllers and audio playback position indicators. You can create horizontal sliders (where sliding toward the right means higher numbers) by pressing **Shift + Command + H** or clicking **Put > HSlider** in the PD program menu. You can create vertical sliders (where sliding upward means higher numbers) by pressing **Shift + Command + V** or clicking **Put > VSilder** in the PD program menu.

![Sliders](https://github.com/qmkarriem/pd-tutorial/blob/master/images/sliders.png?raw=true)

Radio buttons display or select one option out of several. Like sliders, they take a number as input, and produce a number as output. The main difference is that radio buttons are used to indicate or select one out of a handful of distinct options, and only deal with integer values, while sliders are more continuous. As an example, options 1, 2, 3  and 4 might represent a series of presets you’ve created for your patch, and you could use a set of radio buttons to switch between presets quickly. You can create horizontal sets of radio buttons by pressing **Shift + Command + D** or clicking **Put > HRadio** in the PD program menu. You can create vertical sets of radio buttons by pressing **Shift + Command + I** or clicking **Put > VRadio** in the PD program menu.

![Radio Buttons](https://github.com/qmkarriem/pd-tutorial/blob/master/images/radioButtons(1).png?raw=true)

Toggles can used as on/off switches, or to indicate an on or off state. Like the other UI elements listed here, a toggle can take a number as an input, and outputs a number. The difference is that a toggle always outputs a 1 or 0. Clicking on a toggle when outside edit mode changes the state: if it is on, clicking it turns it off, and vice-versa. Toggles can take any input — if a toggle receives a zero, it’ll appear as an empty box, and output a zero. If it receives a 1 (or any value other than zero), it’ll appear as a box with an “X” inside, and output a 1 (even if the value it received wasn’t a 1 — if the toggle receives anything other than a 0, it will output a 1). You can create a toggle by pressing **Shift + Command + T** or by clicking **Put > Toggle** in the PD program menu.

![Toggles](https://github.com/qmkarriem/pd-tutorial/blob/master/images/toggles.png?raw=true)

***
# The Properties Window
When we create boxes and UI elements in PD, we have the ability to make certain changes to them. For number boxes, sliders, radio buttons and toggles, we can change the size, shape and color of each. This can help us organize our patches in ways that makes sense when we go to use them later — making some elements larger or otherwise more prominent can be helpful.

The most important properties we can manage for our UI elements and number boxes are the upper and lower limits. We use these to set maximum and minimum values to ensure that the numerical values we’re dealing with are appropriate to our purposes. Some common ranges we’ll deal with are 0 to 1 (for amplitude/volume), 0 to 127 (for MIDI values) and 20 to 20000 (for frequency/pitch). You’ll want to make sure you’re using ranges intentionally and with understanding of the context you’re using them in.

To open the properties window, you can right click or control + click on a number box or UI element. You’ll see a sub-menu where “Properties” is the first option. When you’ve opened the properties menu, you’ll see a number of options depending on which type of box you opened the properties window for. 

Most often, you’ll see:
*Size or Width: how large or wide the box appears in the patch window
*Label: some text that you can type to remind you what you’re using that box for. You can usually control the font and font size of the label and where it is positioned in relation to the box.
*Background, Front, Label Color
*Upper and Lower Limits

[https://youtu.be/uOaZaQ1N7WY](https://youtu.be/uOaZaQ1N7WY)

***
# Using Sends and Receives
You may have noticed that using patch cables to connect boxes can get pretty complex when lots of them are in the patch window. You can use the [send] and [receive] objects together to send data from one object to another without using a patch cable.

To try it, create a number box, then create a new object box and type ‘send myNumber’ into it. Connect the outlet of the number box to the inlet of the [send] object. Note that the [send] object doesn’t have an outlet, so this is the only way you can connect the two boxes.

Then create another new object box and type 'receive myNumber' into it. Create another number box and connect the outlet of the [receive] object to the inlet of the second number box. Note that the [receive] object doesn’t have an inlet, so this is the only way you can connect the two.

If you’ve done this correctly, the value of the second number box (the one connected to the receive) should change when you change the value of the first one (the one connected to the send).

In this example, we used a matching identifier (‘myNumber’) to determine where the data from the send should go. If we changed the identifier on the [send] object, but not on the [receive], the two would no longer be connected. We can also transmit data from a single [send] object to multiple receives by using the same identifier on the [send] and each of the [receives] where we want the data transmitted. Note that you can abbreviate the names of the [send] and [receive] objects as [s] and [r].

[https://youtu.be/2YieNHzMmU8](https://youtu.be/2YieNHzMmU8)