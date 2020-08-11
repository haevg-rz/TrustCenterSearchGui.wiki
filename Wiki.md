# Welcome to the TrustCenterSearchGui wiki!

This project allows you to search and filter in a trust center´s certificate store.


<img src="https://user-images.githubusercontent.com/62097375/89410429-ff94f200-d723-11ea-94ea-0fb920cde010.png" width="50%" height="50%">

## Getting started!
First start the program. You will not see any certificates when running the program for the first time. To get started, you will have to download the certificates you want to browse by adding a new trust center.

## Add a new trust center
To add a new trust center, simply fill the two field on the left. 

<img src="https://user-images.githubusercontent.com/62097375/89411397-a1690e80-d725-11ea-99e3-8999aded1daa.png" width="50%" height="50%">

Name: The "name" field should contain a short custom name that describes your trust center. Chose anything you like :) You will be able to identify your certificates once the certificates have been added with this name.

URL: The "URL" field should contain a url linking to the certificates you want to browse.

by pressing the download button the trust center will be downloaded and saved on your system locally, so you do not have to download them the next time you are starting this program. You can also use this program offline.

## Searching:

Once a trust center has been added, you can browse these using the search bar! You can search for any of the certificates properties visible. Only the matching results will be displayed, and the matching properties will be highlighted in red.

<img src="https://user-images.githubusercontent.com/62097375/89411972-94005400-d726-11ea-8d56-fa7184484977.png" width="50%" height="50%">

#### Copy to Clipboard:

Click on the copy to clipboard button on the left side of a certificate, to copy the chosen certificate in JSON format to clipboard.

<img src="https://user-images.githubusercontent.com/62097375/89411625-06bcff80-d726-11ea-8f07-282159dfa5a6.png" width="50%" height="50%">

## Trust Center History

The trust center history displays your downloaded trust centers. You can select or deselect them to have the certificates from this trust center shown in the search results.

#### Delete a trust Center
by pressing the delete icon, the trust center will be removed from the system and from the current search results

#### Reload a trust Center
by pressing the reload button, the trust center will be downloaded again. This can be useful if data might have changed.

#### Get more info about a trust center
by pressing the info button you will get some more information on the origin of the trust center and the last time it was updated.

<img src="https://user-images.githubusercontent.com/62097375/89412381-459f8500-d727-11ea-858f-b386fd7f7d31.png" width="50%" height="50%">

## Collapse/ Show Menu

to collapse or show the menu on the left, click the Collapse / Show button. You can find the collapse button on the top right of the menu and the show button in the middle of the left side of the program. This does not influence the search results.

<img src="https://user-images.githubusercontent.com/62097375/89412720-d5453380-d727-11ea-8d95-526089c91049.png" width="50%" height="50%"><img src="https://user-images.githubusercontent.com/62097375/89412715-d37b7000-d727-11ea-9c62-9d952c4cd669.png" width="50%" height="50%">

## Config

The Config button can be used by more advanced users for example to add already downloaded trust centers to the program manually. For more information, please see our [ReadMe](https://github.com/haevg-rz/TrustCenterSearchGui#manually-adding-certificates).