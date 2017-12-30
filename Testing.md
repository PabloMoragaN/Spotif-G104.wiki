Link to the [Testing Branch](https://github.com/PabloMoragaN/Spotif-G104/tree/Testing)


Screenshots provided are stored in our previous repository. [Screenshots Provided](https://github.com/Yulius67/ISO-II/tree/master/Images)

This section is all about checking the proper functioning of our application and achieving maximum coverage of some of the application features before making the first release. Below, you can find the four test classes that we have created, as well as the Surfire report and JaCoCo Report

## TestAlbum

The tests of this class cover the function of checking if an album contains a certain song or not. We have developed 5 tests for this class. In the following link you can find the parameters, equivalence classes and test values for this Test Case, as well as the Pairwise, and MC/DC coverage. [TestAlbum](https://docs.google.com/spreadsheets/d/1cqgLG-mepa3TMyhxq8IYX19MbNRLctA5Q4TSySZmfgg/edit?usp=drive_web)

## TestPlaySong

The tests of this class cover the function of playing a song. We have developed 5 tests for this class, where we check different input songs, some with valid values, others with null values or very big duration songs, etc. In the following link you can find the parameters, equivalence classes and test values for this Test Case, as well as the Pairwise, and MC/DC coverage. [TestPlaySong](https://docs.google.com/spreadsheets/d/18ufNRAuo0YQrkk20V177hDaRjw2ENeYBLCK7MWwOuco/edit#gid=0)

## TestUser

The tests of this class cover the function of login into the application as a user. We have developed 3 tests for this class, in which the the email and password attributes receive different values. In the following link you can find the parameters, equivalence classes and test values for this Test Case, as well as the Pairwise, and MC/DC coverage. [TestUser](https://docs.google.com/spreadsheets/d/1wmJkNeXeD2ok5VcPFGZxC_xbM9NX9uUbymH073zrzgo/edit#gid=0)

## TestSendMessage

The tests of this class cover the fucntion of message interchange / message sending between users. We have developed 4 tests for this class, in which we test different kind of messages to be sent as well as null values to see possible mistankes. In the following link you can find the parameters, equivalence classes and test values for this Test Case, as well as the Pairwise, and MC/DC coverage. [TestSendMessage](https://docs.google.com/spreadsheets/d/1M9qFrZdtxieQUqdCVmyowWFACdB52bjH23B1EcQ6_Lg/edit#gid=0)

## SUREFIRE REPORT
![Surefire Report](https://github.com/Yulius67/ISO-II/blob/master/Images/SurefireBefore1.PNG)


## JaCoCo REPORT

Excluding the presentation and persistence package's classes, which are used for the execution of the program, in this report we can observe that we have achieved a high coverage percentage:

![General JaCoCo Report](https://github.com/Yulius67/ISO-II/blob/master/Images/JacoCoverage1.PNG)

![Domain JaCoCo Report](https://github.com/Yulius67/ISO-II/blob/master/Images/JacoCoverage2.PNG)
