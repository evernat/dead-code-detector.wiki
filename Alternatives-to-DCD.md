This page lists and compares some free alternatives to DCD (Dead Code Detector).

As said below, static analysis of public, protected or package-private dead code in a java application is the almost unique feature of DCD. Public and protected dead code is a unique feature of DCD in a headless or no-eclipse world.

| Rule or Feature | [DCD](https://github.com/evernat/dead-code-detector/wiki) or [DCD Netbeans plugin](http://plugins.netbeans.org/plugin/50005/dead-code-detector) | [Eclipse](http://www.eclipse.org)/[NetBeans](http://www.netbeans.org) | [Findbugs](http://findbugs.sourceforge.net/) | [Checkstyle](http://checkstyle.sourceforge.net/) | [PMD](https://pmd.github.io/) | [UCDetector](http://www.ucdetector.org/) (eclipse plugin) |
|:----------------|:----|:-----------------|:---------|:-----------|:----|:----------------------------|
| Dead private methods and fields | ![](images/check.gif) | ![](images/check.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/error.gif) |
| Dead package-private methods and fields | ![](images/check.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/check.gif) |
| Dead public or protected methods and fields | ![](images/check.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/check.gif) |
| Dead local variable | ![](images/check.gif) | ![](images/check.gif) | ![](images/check.gif) (DLS) | ![](images/error.gif) | ![](images/check.gif) | ![](images/error.gif) |
| Self assignment | ![](images/check.gif) | ![](images/check.gif) | ![](images/check.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/error.gif) |
| String toString | ![](images/check.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/error.gif) |
| Useless initialization | ![](images/check.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/error.gif) | ![](images/error.gif) |
| Xml report | ![](images/check.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/check.gif) | ![](images/check.gif) | ![](images/error.gif) |
| Maven2 report plugin | ![](images/error.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/check.gif) | ![](images/check.gif) | ![](images/error.gif) |

Legend:
![](images/check.gif) The feature exists
![](images/error.gif) The feature doesn't exist 

If I made an error, please send me an email at evernat at free.fr

Of course, Findbugs, Checkstyle and PMD have a lot of other rules and features, such as IDE or Continuous Integration plugins.
