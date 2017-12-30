Link to [Maintenance Branch](https://github.com/PabloMoragaN/Spotif-G104/tree/Maintenance)

Screenshots provided are stored in our previous repository. [Screenshots Provided](https://github.com/Yulius67/ISO-II/tree/master/Images)

# **MAINTENANCE PLAN**
## **PMD REPORT**
Most of our errors found is the PMD report were based in the existence of unused variables,fields and imports.

**PMD before Maintenance:**

![PMD Report Before Maintenance](https://github.com/Yulius67/ISO-II/blob/master/Images/PMDBefore.PNG)

After fixing these simple errors this is the PMD report.

**PMD after Maintenance:**

![PMD After Maintenace](https://github.com/Yulius67/ISO-II/blob/master/Images/PMDAfter.PNG)


## **CHECKSTYLE REPORT**

In the checkstyle report we found 464 errors. 107 (36'6%) of those errors were **WhitespaceAround** errors, 47 (10%) were **JavaDocMethod** errors, 38 (8%) **DesignForExtension** errors and 27 (5%) **HiddenField** errors to name some of the most common ones we have got.

**Checkstyle Report before Maintenance:**

![Checkstyle Report before maintenance](https://github.com/Yulius67/ISO-II/blob/master/Images/Checkstyle1.PNG)

**Errors Distribution**

![Errors Distribution](https://github.com/Yulius67/ISO-II/blob/master/Images/Checkstyle3.PNG)

The distribution of errors per classes is as follows.

![Checkstyle Report per classes before maintenance](https://github.com/Yulius67/ISO-II/blob/master/Images/Checkstyle2.PNG)


After dealing with the style errors found and in order to deliver the practice on time we managed to lower them to 221 Errors..

**Checkstyle Report after Maintenance:**

![Checkstyle Report After Maintenance](https://github.com/Yulius67/ISO-II/blob/master/Images/CheckStyleAfter.PNG)

## **FINDBUGS REPORT**
 In the findbugs report we found 14 bugs.

**Findbugs report before Maintenance**

![Findbugs before maintenace](https://github.com/Yulius67/ISO-II/blob/master/Images/FindBugsBefore.PNG)

6 of those bugs were High Priority -> Uninitialized fields or simple erros creating the constructor of a class and the remainder 8 were Medium Priority -> Mainly unused or unread fields.
![Findbugs before bugs distributionn](https://github.com/Yulius67/ISO-II/blob/master/Images/FindBugs2Before.PNG)

So after fixing these bugs the report looked like this:

**Findbugs Report after Maintenance**

![Findbugs after Maintenance](https://github.com/Yulius67/ISO-II/blob/master/Images/FindBugsAfter.PNG)