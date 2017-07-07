This page lists and compares some free alternatives to DCD (Dead Code Detector).
As said below, static analysis of public, protected or package-private dead code in a java application is the almost unique feature of DCD.
Public and protected dead code is a unique feature of DCD in a headless or no-eclipse world.

| Rule or Feature | DCD | Eclipse/NetBeans | Findbugs | Checkstyle | PMD | UCDetector (eclipse plugin) |
|:----------------|:----|:-----------------|:---------|:-----------|:----|:----------------------------|
| Dead private methods and fields | ![](../images/check.gif) | exists | doesn't exist | doesn't exist | exists | doesn't exist |
| Dead package-private methods and fields | exists | doesn't exist | doesn't exist | doesn't exist | doesn't exist | exists |
| Dead public or protected methods and fields | exists | doesn't exist | doesn't exist | doesn't exist | doesn't exist | exists |
| Dead local variable | exists | exists | exists | (DLS) doesn't exist | exists | doesn't exist |
| Self assignment | exists | exists | exists | doesn't exist | exists | doesn't exist |
| String toString | exists | doesn't exist | exists | doesn't exist | exists | doesn't exist |
| Useless initialization | exists | doesn't exist | doesn't exist | exists | doesn't exist | doesn't exist |
| Xml report | exists | doesn't exist | exists | exists | exists | doesn't exist |
| Maven2 report plugin | doesn't exist | doesn't exist | exists | exists | exists | doesn't exist |

Legend:
exists The feature exists
doesn't exist The feature doesn't exist 