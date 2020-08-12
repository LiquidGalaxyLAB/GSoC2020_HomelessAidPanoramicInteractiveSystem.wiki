First, you have to go to master at `/var/www/html/kml/` and here you have a .kml file for each slave. You only have to change the content in this .kml file with your .kml content.

Next, if you can’t see any changes you have to go to the slave and select View -> Sidebar. Here, the .kml file for the slave appears on “Solo KML”. You have to select this, right click and go to Properties. Here, replace on “Link”,  lg1 with the master IP. For example, `http://master_ip:81/kml/slave/slave_[slave_number].kml` .

If you can’t see the changes immediately make sure the in Refresh tab you have selected: 
Time-Based Refresh and select ‘When” : Periodically and select the time you want to refresh the slave kmls.

Next, you can see some screenshots

![WhatsApp Image 2020-08-12 at 10 42 55 (1)](https://user-images.githubusercontent.com/36296848/89995151-6c127280-dc89-11ea-900d-08cfff49abd2.jpeg)
![WhatsApp Image 2020-08-12 at 10 42 55 (2)](https://user-images.githubusercontent.com/36296848/89995148-6b79dc00-dc89-11ea-815d-9ee6b02b9afc.jpeg)

