Dead Code Detector (for Java applications)
==========================================

If you are a developer or a tech lead, Dead Code Detector (DCD) simply finds never used code in your Java/JEE applications.
Deleting [dead code](http://en.wikipedia.org/wiki/Unreachable_code) helps to reduce cost of maintenance and to improve quality of code,
and as a side effect it improves code coverage metrics of tests by deleting code that can't be tested.

![](wiki/images/screenshot.png)

Provide a directory of compiled classes, a jar or a war file in the UI and DCD lists suspects of dead code. Dead code found can be private, package-private and even protected or public.
Unread local variables, self assignments, toString on String and useless initializations are also detected.
Please remember that dead code found by DCD is just suspects. DCD can not detect that reflection or other is used: ask to people who know your application.

You can read the [usage manual](Usage) to launch and use DCD. There are also a [FAQ](FAQ) and a [comparison of alternatives](Alternatives-to-DCD).

The search is very fast (2000 classes/s on warm files) and made by static analysis of compiled classes without running the application or loading classes.
DCD uses the open-source library [ASM](http://asm.ow2.org/) to do the job.

DCD is pronounced "décédé" in French which means "deceased" in English. 
