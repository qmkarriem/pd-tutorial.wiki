# Instantaneous (Control) Data vs. Continuous Data (Signals)

One of the first and most essential things to understand about PD is the difference between a signal, which is a continuous data stream, and instantaneous data, which is often used to control a patch and its objects. There are object boxes that process both. A signal object, as previously discussed, is visually distinct from other kinds of object boxes because they have a tilde (‘\~’) in the object name. Signals can be used for control functions as well (as we’ll see later in the course), but for now we'll use signals as an audio stream that we can connect to the [dac\~] object and hear through our speakers. Think of control data, whether instantaneous or continuous, as the numbers and data we use to change the ways our signals behave.

A really easy way to distinguish data types visually is by the style of patch cord. Note the difference in thickness of the connection between two signal objects and two boxes that work with instantaneous data.

![signal vs. instantaneous data](https://github.com/qmkarriem/pd-tutorial/blob/master/images/sigData.png?raw=true)

Message and number boxes deal exclusively in instantaneous data, rather than signals. What this means is that the data is sent from the outlet of a message or number box only when it changes or is “activated” in some way.

Object boxes, on the other hand, may work with either instantaneous data or signals. While instantaneous data is only sent when some change or ‘event’ happens, signals run continuously, with default PD settings sending 44,100 numbers (samples), one at a time every second when DSP is on, and nothing at all when DSP is off.

***
# Data Types in PD
There are several data types we’ll work with in PD. I’ll cover them briefly below:
* Float - this includes all numbers. Most programming languages treat integers and “floating-point” decimal numbers as separate data types, but in PD they are all the same type. Floats can be instantaneous data, or a single number/sample within a signal. 
* Symbol - symbols in PD are combinations of numbers and letters that can be used as unique identifiers. When we did the assignment with sends and receives, we used a symbol to determine which [send] object should match up with which [receive] objects. There are many objects that allow us to create our own symbols to use as identifiers in this same fashion. When symbols get sent from one box to another, it is always as instantaneous data.
* Bang - bang is a special data type in PD that triggers instantaneous processes and data output for many objects. Bang can be typed as a special symbol in a message box, or created as a clickable UI element. Bang is an instantaneous message. 
* List - lists can contain multiple other kinds of data. We’ll cover them in more detail as the course progresses, but the basic purpose of a list is to keep several data attributes together and send them to the same place at the same time. In PD, the floats, symbols and bangs in a list are each separated by a space.

***
# Number Boxes and Instantaneous Data
If you connect the output of one number box to the input of another, nothing happens in the second number box until you change the value of the first one by clicking and dragging, or by typing a new value and pressing ‘Enter’. If you then created a third number box and connected the outlet of the first one to the inlet of the third one, the values wouldn’t match up - the first number box would display whatever the last value was, and the third one would have an initial value of zero. This is because there has been no data sent to the third number box, even though we’ve connected it to the first one. This demonstrates a very crucial concept - that instantaneous data is only sent at the instant there is a change in value, or when some triggering event occurs. If you were to now click and drag to change the value of the first number box, you’d see that all three of them would change in synchronization with one another.

[https://youtu.be/i8YvGWmHZi4](https://youtu.be/i8YvGWmHZi4)

***
# Message Boxes and Instantaneous Data
If you remember the assignment where you connected a message box to a [print] object, you’ll note that the print object didn’t simply print your name to the PD window immediately as soon as you connected the outlet of the message box to the input of the [print] object. You had to activate the movement of data from the outlet of the message box to the inlet of the [print] object. In that case, you did so by simply clicking on the message box. When you click a message box, the data (text, numbers, lists, etc.) contained inside is sent from the outlet. There are ways to activate a message box automatically (without clicking on it) that we’ll cover later.

There are different kinds of object boxes that deal with the two different kinds of data. The [osc~], [dac~] and [adc~] objects, which we’ve seen, all generate or process signals. The [print] object, on the other hand, processes instantaneous data. Many PD objects will prevent you from connecting signals to inlets meant for instantaneous data, and vice-versa.

Several object boxes (even the ones that process or create signals) can use instantaneous data as a parameter. For example, we can use a number box to change the frequency of an [osc~] object - even though the [osc~] object generates a signal.

***
# Parameters and Inlets for Control Objects
## What is a parameter?
A parameter is any piece of data an object uses to perform its function. We can give an object a default parameter by typing that value into the object box alongside the name of the object. For example with the [print] object we’ve used before, we can use symbols as parameters to distinguish the outputs of different print objects once their values appear in the PD window. As we’ll see, there are ways to override default parameters with new ones in real time.

## Hot and Cold Inlets
Many objects that manage control data have multiple inlets. In this case, the left-most inlet is what we refer to as the "hot" inlet. All the other inlets are considered "cold". Control data sent to a cold inlet can update an object's parameters without triggering that object's function, while control data sent to an object's hot inlet update an object's parameter and trigger its function at the same time. The next several examples will clarify this point.

***
# The Arithmetic Objects
Some of the first objects we'll need to know for managing control data in PD are the arithmetic objects. These object perform basic addition, subtraction, multiplication and division of numeric data.

The [+] object adds two numbers together. Numeric values that come into the hot inlet are added to the object’s parameter, which should be another numeric value. Here’s a quick example that should demonstrate a few principles that are fundamental to all control data operations in PD:

![Hot & Cold 1](https://github.com/qmkarriem/pd-tutorial/blob/master/images/hotCold1.png?raw=true)

1. Any change in instantaneous data that comes into a hot inlet causes an object to perform its function. If we create a new object box and type “+ 5” inside, we’ve made a [+] object and given it a parameter of 5. You should note that the [+] object has two inlets and one outlet. If we connect the outlet of a number box to the left  (“hot”) inlet of the [+] object, and then connect the outlet of the [+] object to the inlet of another number box, we can change the values of the first number box and see instantaneous changes in the value displayed by the second number box. The value that comes into the hot inlet is immediately added to the parameter of the [+] object - any change in instantaneous data that comes into a hot inlet causes an object to perform its function. In this case, the function of the [+] object is to add two numbers together.

![Hot & Cold 2](https://github.com/qmkarriem/pd-tutorial/blob/master/images/hotCold2.png?raw=true)

1. Sending a value to the cold inlet of an instantaneous data object overrides the default parameter(s) of that object. So, what good is a cold inlet? After you’ve changed the value in the cold inlet (let’s say you changed it to 8), change the value in the number box connected to the hot inlet. Note what happens in the number box we’ve connected to the outlet of the [+] object. We’re now adding 8 to any value that comes into the hot inlet instead of 5. Sending a value to the cold inlet of an instantaneous data object updates the parameter of that object. Even though the value inside the object box still reads [+ 5], we’ve overridden that parameter with a new value of 8. In this case, 5 is the default value. If we saved the patch and re-opened it, the default parameter of 5 would apply again.

![Hot & Cold 3](https://github.com/qmkarriem/pd-tutorial/blob/master/images/hotCold3.png?raw=true)

The other arithmetic objects follow this same pattern of operation, and otherwise work the ways you would expect:

![Arithmetic Objects](https://github.com/qmkarriem/pd-tutorial/blob/master/images/arithmetic.png?raw=true)

* The [-] object takes an instantaneous numeric data value into its hot inlet, and subtracts whatever numeric parameter value you specify from it.
* The [*] object takes an instantaneous numeric data value into its hot inlet, and multiplies it by whatever numeric parameter value you specify.
* The [/] object takes an instantaneous numeric data value into its hot inlet, and divides it by whatever numeric parameter value you specify.
* The [%] or [mod] object - called “modulo” might seem a bit strange, but is immensely useful for rhythmic, sequencing & musical applications. It calculates the whole number remainder of a division operation: for example, if you were to divide 11 by 4 using the long division you might have learned in elementary school, you’d get an answer of “two with a remainder of three”. A modulo operation would ignore the “two” and output just the "remainder of three” (3). Like the other arithmetic objects, it takes an instantaneous numeric data value into its hot inlet, and performs the operation by whatever numeric parameter value you specify. You can type ‘mod’ into an object box, or just type the ‘%’ symbol.

For any of these objects, you can type a default parameter in the object box, and update/override that value by connecting a number box (or any box or UI element that outputs numeric data) to the cold inlet. The arithmetic objects are very useful for taking an data range and scaling it to another purpose.

## Hot & Cold Inlets
[https://youtu.be/d4SKd6GgeHk](https://youtu.be/d4SKd6GgeHk)

***
# The Comparison Objects
The next set of data objects to master in PD are the comparison objects. These objects perform comparisons between numeric data types. We can use these objects to perform what we call conditional statements in PD. These objects, and all control data objects, follow the rules of parameters, hot and cold inlets demonstrated in the previous section on the arithmetic objects.

What are conditionals?
In programming terms, a conditional is a statement that evaluates to true or false. Most programming languages have a specific data type to store the result of a conditional - this data type is called a Boolean. Since the only possibilities for a Boolean value are true and false, we only need one bit (1 or 0) to store one. A value of one (1) corresponds to true, while a zero (0) means false. In mathematic terms, we evaluate these using the less than, greater than and equal to operators. For example:

1 > 0 = true
1 < 0 = false 
 
The comparison objects we have in PD are:

![Comparison Objects](https://github.com/qmkarriem/pd-tutorial/blob/master/images/comparison.png?raw=true)

* The [>] object takes an instantaneous float value into its hot inlet and compares it to whatever float parameter you specify. If the value received in the hot inlet is greater than the parameter, it outputs a 1 from its outlet. Otherwise, it outputs a 0.
* The [<] object takes an instantaneous float value into its hot inlet and compares it to whatever float parameter you specify. If the value received in the hot inlet is less than the parameter, it outputs a 1 from its outlet. Otherwise, it outputs a 0.
* The [>=] object takes an instantaneous float value into its hot inlet and compares it to whatever float parameter you specify. If the value received in the hot inlet is greater than or equal to the parameter, it outputs a 1 from its outlet. Otherwise, it outputs a 0.
* The [<=] object takes an instantaneous float value into its hot inlet and compares it to whatever float parameter you specify. If the value received in the hot inlet is less than or equal to the parameter, it outputs a 1 from its outlet. Otherwise, it outputs a 0.
* The [==] object takes an instantaneous float value into its hot inlet and compares it to whatever float parameter you specify. If the value received in the hot inlet is equal to the parameter, it outputs a 1 from its outlet. Otherwise, it outputs a 0.
* The [!=] object takes an instantaneous float value into its hot inlet and compares it to whatever float parameter you specify. If the value received in the hot inlet is not equal to the parameter, it outputs a 1 from its outlet. Otherwise, it outputs a 0.

***
# Bang
As previously noted, “bang” exists as both a special message and as a UI element. We can create the bang message by simply creating a message box and typing ‘bang’ into it. We create the bang UI element by pressing **Shift + Command + B** or selecting **Put > Bang** in the PD program menu. You can think of bang as a trigger for a control object’s process. Let’s go back to our earlier example with the [+] object and it’s hot and cold inlets. From what we’ve learned so far, we’d need a change in data to the hot inlet to trigger an addition operation and send data from the outlet of the [+] object.

![Bang 1](https://github.com/qmkarriem/pd-tutorial/blob/master/images/bang1.png?raw=true)

What if we wanted to trigger a calculation result without changing the value at the hot inlet? We could use a bang to do so, and we could use it similarly for the other objects we’ve learned about in this unit, and many, many others. Think of the bang message as saying to any data object: “do the thing that you do, right now”. 

![Bang 2](https://github.com/qmkarriem/pd-tutorial/blob/master/images/bang2.png?raw=true)