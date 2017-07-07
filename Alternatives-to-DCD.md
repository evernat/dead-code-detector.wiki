This page lists and compares some free alternatives to DCD (Dead Code Detector).
As said below, static analysis of public, protected or package-private dead code in a java application is the almost unique feature of DCD.
Public and protected dead code is a unique feature of DCD in a headless or no-eclipse world.

| Rule or Feature | DCD | Eclipse/NetBeans | Findbugs | Checkstyle | PMD | UCDetector (eclipse plugin) |
|:----------------|:----|:-----------------|:---------|:-----------|:----|:----------------------------|
| Dead private methods and fields | ![](images/check.gif) | ![](images/check.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/error.gif) |
| Dead package-private methods and fields | ![](images/check.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/check.gif) |
| Dead public or protected methods and fields | ![](images/check.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/check.gif) |
| Dead local variable | ![](images/check.gif) | ![](images/check.gif) | ![](images/check.gif) | (DLS) ![](images/error.gif) | ![](images/check.gif) | ![](images/error.gif) |
| Self assignment | ![](images/check.gif) | ![](images/check.gif) | ![](images/check.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/error.gif) |
| String toString | ![](images/check.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/error.gif) |
| Useless initialization | ![](images/check.gif) | ![](images/error.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/error.gif) | ![](images/error.gif) |
| Xml report | ![](images/check.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/check.gif) | ![](images/check.gif) | ![](images/error.gif) |
| Maven2 report plugin | ![](images/error.gif) | ![](images/error.gif) | ![](images/check.gif) | ![](images/check.gif) | ![](images/check.gif) | ![](images/error.gif) |

Legend:
![](images/check.gif) The feature exists
![](images/error.gif) The feature doesn't exist 