For the authentication of the users, Firebase Authentication has been used with the authentication method through email and password. At first I wanted to also include authentication through the Google account, but when implementing it I realized that it would not be possible, since I have two different types of users and if they authenticate through Google they could not choose what type of user they want to be.

 I have used **_Cloud Storage_** for two cases:
* Due to the privacy policy, I have chosen to include a template in which the person in need signs after having read the conditions and terms to create their profile and use their personal information. In this case, the signature will be saved in Cloud Storage with the name and surname of the person who has signed, contrary to all the information that will be displayed with a username. This decision I have made thinking that the signatures will only be necessary in the case of complaints or legal measures.

![image](https://user-images.githubusercontent.com/36296848/87558151-0e562f00-c6b9-11ea-9ae0-1dff4e437fa9.png)

* Due to the privacy policy, I have chosen to include a template in which the person in need signs after having read the conditions and terms to create their profile and use their personal information. In this case, the signature will be saved in Cloud Storage with the name and surname of the person who has signed, contrary to all the information that will be displayed with a username. This decision I have made thinking that the signatures will only be necessary in the case of complaints or legal measures.

![image](https://user-images.githubusercontent.com/36296848/87558270-347bcf00-c6b9-11ea-9039-a91f5ca36b5d.png)


***


To save the data I have used _**Cloud Firestore**_. I have created 7 collections that I will describe below:
 
* _**homeless**_: This collection will store the data of the people in need whose profiles the volunteer creates. The name of the document is the username of the person in need and the fields are: the username, date of birth, city, country, telephone number, address, life history, most important need, the email of the volunteer who created their account , the longitude and latitude to be able to create a marker on the map and the link to download the profile photo that has been used in the application to take the photo from Firebase Storage with Glide.

![image](https://user-images.githubusercontent.com/36296848/87558459-6c831200-c6b9-11ea-8400-748f4541b28b.png)


* _**donors**_: In this collection the data of the donor type profiles are saved. The document is saved with the donor's email and has as fields: the email, the first and last name, the phone number, address, coordinates, city, country and the donor's username.

![image](https://user-images.githubusercontent.com/36296848/87558754-bf5cc980-c6b9-11ea-8390-9789b00c15fe.png)

* _**volunteers**_: In this collection the data of the voluntary type profiles are saved. The document is saved with the volunteer's email and has the following fields: email, first and last name, telephone number, address, coordinates, city, country and username of the volunteer.

![image](https://user-images.githubusercontent.com/36296848/87558835-d8fe1100-c6b9-11ea-9105-df982fdb29ea.png)

* _**contactForm**_: This collection I have created to save the messages that the user sends through the contact form of the application. The documents are kept with the user's email, followed by the subject of the form. As fields it contains the subject and the message.

![image](https://user-images.githubusercontent.com/36296848/87559006-08148280-c6ba-11ea-8013-dac41902dd0a.png)

* _**personallyDonations**_: This collection stores the data regarding the donations that the donor wants to make personally. The name of the document is made up of the donor's email, the username of the person in need and the type of help they offer. In this way, the same donor can donate different types of help to the same person in need without the data being overwritten. As fields it contains the user of the person in need and the type of help offered. This collection is used to create statistics for the application.

![image](https://user-images.githubusercontent.com/36296848/87559140-32fed680-c6ba-11ea-910f-e5b70fb47bce.png)

* _**throughVolunteerDonations**_: This collection stores the data in relation to the donations that the donor wants to make through a volunteer. Unlike the previous collection, this collection also contains the address, the date and the time when the donor would be available to leave the donation to the volunteer. It also contains the donor's contact information, mail and the phone number if the donor has provided it.It also contains the donor's contact information, mail and the phone number if the donor has provided it. Besides, it contains a delivered field of type boolean that changes if the donation has already been delivered by the volunteer.

![image](https://user-images.githubusercontent.com/36296848/87570326-c212eb00-c6c8-11ea-8c15-45debff02e3f.png)

