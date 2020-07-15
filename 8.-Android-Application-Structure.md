The Android application will have 2 main parts:

* a part dedicated to users: volunteers and donors
* a part dedicated to the Liquid Galaxt System


***
Next, we will see each page of the android application:

## Introduction screens

This part only appears when the application is installed for the first time and consists of a ViewPager with 3 screens where a small introduction of the application is presented.

## Login screen

This screen is made up of the following elements:
* two elements of type EditText through which the user can access his account using email and password. For login use the "LOGIN" button
* a TextView through which the user accesses a form to recover their password
* a button to access the registry
* a button to access the part related to the Liquid Galaxy

## Registration screen

It is a screen prior to the registration screen in which the user can view information and choose the type of user: donor or volunteer.

## User registration screen

This screen is made up of different EditText type fields so that the user can complete the necessary information for their profile. There is also a CheckBox to accept the Legal Terms before registration is complete.

## Recover password

On this screen, the registered user who has forgotten his password has to fill in his email and will receive a message in order to recover his password.

## Volunteer Home

All the profiles of people in need that the volunteer has created will appear on this page. The page is made up of a RecyclerView with CardView type elements in which all the profile information of the person in need appears. There is also a NavigationView with different options and a FloatingActionMenu in which the volunteer can create a new profile of a person in need.

## Screen to create the profile of the person in need

This part is created by four fragments in which the volunteer fills in all the information necessary to create a new profile.

## Página principal donante

Profiles of people in need created by all volunteers appear on this page. There is a help button through which the donor can offer help to the person they choose.

## Help page

On this page, the donor chooses the type of help he wants to offer (clothes, food, accommodation, work or personal hygiene products) and how he wants to deliver: personally or through a volunteer.

## Help personally

If the donor chooses to make the donation in person, this screen will show the location and the time at which the donor can visit the person in need to deliver their donation.

## Ayuda a través de un voluntario

If the donor chooses to make the donation through a volunteer, on this screen, you can set a date and a meeting point with the volunteer. But, this screen I plan to change it for a chat between the volunteer and the donor.

## Map

A map with markers for all those in need appears on this screen. When the marker is pressed you can see information about the person in need on the map.

## Maps list

On this screen a list of maps appears with all the profiles of the people in need. Each map fragment has a button through which the user can open a route in the Maps application.

## Navigation View

* This part is common to the two types of user and contains the following elements:
* A header in which the user information appears
* The Donate button through which the user can make a donation through a card payment system or can watch a video of no more than 30 seconds to donate a small amount of money through its display.
* The Configuration button where the user preferences are located.
* The Exit button to return to the Login screen.
* The Contact button that leads to a form where the user can fill in the subject and the message to get in touch.





