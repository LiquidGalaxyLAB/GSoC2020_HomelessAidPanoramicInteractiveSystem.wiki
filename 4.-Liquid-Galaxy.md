Liquid Galaxy is an open source project created by Google employee Jason Holt in 2008. This system allows Google Earth to be viewed on panoramic screens, creating a unique experience.
A Liquid Galaxy installation is a cluster of computers where each node manages a screen. One of the nodes, generally the one that manages the central screen, has the role of master and is responsible for receiving all the information and replicating it to the other nodes using SSH message passing, allowing the screens to behave in a synchronized manner.

In the following image you can see a Liquid Galaxy system with 7 screens:

![lg](https://user-images.githubusercontent.com/36296848/85467360-695da000-b5ab-11ea-8097-8a346e94bfb1.jpg)

