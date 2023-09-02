 ## 1. App Description

An Amiibo is an interactive figure or card that could be used in the Nintendo videogames from the the Nintendo Switch, Nintendo 3DS or Wii U consoles and unlocks new functionalities within the game.

Amiibo network is an app made with Flutter launched on 28th June, 2019 and updated to the latest version (2.1.61) on 18th August, 2023, which core functionalities are the management (add or delete an Amiibo) of the list of the Amiibos that the user has and the creation and management of a Wishlist which includes these Nintendo accessories. There are more functionalities such as searching by name, game series and categories, creating custom categories, saving and sharing the collection and states of the user, customizing the colors and themes of the app, seeing the detailed info of an amiibo and the user stats regarding Amiibos, reset the collection and import/export the collection data. Also, it is valuable to add that this application access to the media files, to the storage and to the network functions.

On the other hand, their revenue model is donations because in the settings there is a button that says Donations, which redirects to a Ko-Fi page to donate to the team that created the app called Dart Bot. Also, the number of downloads of this app is more than 50k in the Play Store, which probably attracts many donators to keep the app available. It is important to mention although this app is not on the App Store, it can be deployed in a device with iOS.

We find interesting this app firstly because it fits with the requirements for the app. However, we also find interesting that there are similarities of this app with a marketplace because of the Wishlist and the Owned items. For us is important, this because the app we will develop is a marketplace. Finally, it is an interesting app because of the complexity and robustness in its code although the UI and functions seem very simple.

## 2. Repository Description

## 3. Bussiness Questions

3.1  BQs Type 2

*  What are the sections of the application that users access the most?

A possible data source for this BQ is the stats and analysis from the user interacting with the different views in the app.

The three most used screens are: the main screen where all the amiibos are located, the acquired view which is accessed through a sidebar and the wanted view which is also accessed through the sidebar.

<img src="https://github.com/ISIS3510-202320-Team24/ISIS-3510-FLUTTER/blob/main/Img%20Amiibo/WhatsApp%20Image%202023-08-31%20at%206.12.58%20PM.jpeg" width="200px" />

<img src="https://github.com/ISIS3510-202320-Team24/ISIS-3510-FLUTTER/blob/main/Img%20Amiibo/WhatsApp%20Image%202023-08-31%20at%206.12.58%20PM%20(1).jpeg" width="200px" />

<img src="https://github.com/ISIS3510-202320-Team24/ISIS-3510-FLUTTER/blob/main/Img%20Amiibo/WhatsApp%20Image%202023-08-31%20at%206.12.59%20PM.jpeg" width="200px" />

*  Are the different themes used in the application user friendly?

A possible data source for this BQ is the stats and analysis from the user interacting with the view that allows to change the themes of the app.

The application has the following themes:

![imagen](https://github.com/ISIS3510-202320-Team24/ISIS-3510-FLUTTER/assets/69648390/ad8d444a-c916-4491-b1a7-d1c6f51eb724)

3.2 BQ Type 4

- What are the amiibos preferred by users?

A possible source of data for this BQ could be a column in the database where the Amiibos are listed containing the total number of purchases for each item.

This information could benefit the application in different ways, for example, by giving a small cost to the most purchased amiibos or generating more complicated challenges for them so that users use the application for a longer time and earn money through advertisements.
