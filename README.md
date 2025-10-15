# Ekara-EXPERT_3

![Windows](screenshot/badge.svg)

<a href="https://api.ekara.ip-label.net/"><img src="screenshot/cropped-ekara_by_ip-label_full_2.webp"> 

## Description
This project contains an example of an "Expert" EKARA user journey. This allows you to run a script developed in the language of your choice and executed on a private robot.
The script is developed in Python (https://www.python.org/) and Playwright (https://playwright.dev/). It is divided into two steps that perform actions and checks on a website and display the results on the EKARA console (https://ekara.ip-label.net/).

For more information on creating an "Expert" type user journey, you can consult the documentation on the [EKARA Wiki](https://iplabel.atlassian.net/wiki/spaces/WE/overview)

## Screens
Example of restitution: 

![screen](screenshot/Steps.png)

Information retrieved:

![screen](screenshot/Step_1.png)

![screen](screenshot/Step_2.png)


## Requirements

-|version
--|:--:
Ekara plateform|>=23.12
Private robot|>=1
Python installed on the private robot|x
Playwright installed on the private robot|x

## Download

[github-download]: https://github.com/MrGuyTwo/Ekara-EXPERT_2/releases
 - [`Ekara-EXPERT_2`][github-download]

## The main function
To create this user journey, you must:
- Start by creating the Python/Playwright script
- Add the Ekara commands to the Python/Playwright script for step division, start/stop timing, and error handling
- Create the MANIFEST file
- Add images (if necessary)
- Generate a ZIP file with all these elements

In Ekara, create an "Expert" user journey using the ZIP file 
