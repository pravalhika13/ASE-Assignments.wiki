**IN CLASS PROGRAMMING 4**

**NAME: PRAVALHIKA KAMPALLY**

**CLASS ID: 22**

**TEAM NO: 2**

> ### `OBJEECTIVE:`
***
1.Change the login username and password validation to your name and password.

2.Change the Translate activity so that the user will be able to select any two of the available languages one as his source and the other as the target language to be translated to.

3.Create a logout button in translate page to take back the user to login page.

> ### `CODE:`
***

**This is the code for changing username and password to our name and password.**

![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP4/Documentation/code1.PNG)


**In the translate activity English is given as the source and other languages are given in the switch case. All these can be used as the target languages for which we want to translate.**

![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP4/Documentation/code2.PNG)
![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP4/Documentation/code3.PNG)
![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP4/Documentation/code4.PNG)

**This is the code for translate activity.**
![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP4/Documentation/code5.PNG)

**This is the code for logout button in translate activity.**
![](https://github.com/pravalhika13/ASE-Assignments/blob/master/ICP4/Documentation/code6.PNG)

**Differentiate Liner/Framed/Relative and Constrained layout:**
**LinearLayout**: means you can align views one by one (vertically/ horizontally).

**RelativeLayout **:means based on relation of views from its parents and other views.

**ConstraintLayout** :is similar to a RelativeLayout in that it uses relations to position and size widgets, but has additional flexibility and is easier to use in the Layout Editor.

**FrameLayout**: to load child one above another, like cards inside a frame, we can place one above another or anywhere inside the frame

**Differentiate - implicit and explicit intent**
Implicit activity call
Implicit Intents have not specified a component Example: Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse("http://www.example.com")); startActivity(intent);

Explicit activity call
We can make a call that indicates exactly which activity class to use: Example: Intent intent = new Intent(this, ActivityABC.class); startActivity(intent);

3.Do android apps have main():
In core Java programs we need a main() method, because while executing the byte code the JVM will search for the main() method in the class and start executing there.

In the case of Android, the Dalvik Virtual Machine is designed to find a class which is a subclass of Activity and which is set as a LAUNCHER to start the execution of the application from its onCreate() method, so there is no need of a main() method.




