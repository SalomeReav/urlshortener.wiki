# URL SHORTENER

Url shortener is an API where the main function is to create a shorter link of a url given by the user.
Furthermore, it includes others functionalities that are explained in the page Functions of this wiki. 


This api have a web interface but also can be used throught a terminal using _curl_, as it's going to be described later. 

First, to run the application opena terminal inside the folder of the project and run the command: 
`./gradlew :app:bootRun`

Now, the shortener srevice is running at port 8080 in this case. 
You can also enter to the web, see the interface and use it. 

![Main page](https://media.discordapp.net/attachments/860162146843492362/931237000487530536/unknown.png?width=1440&height=549)

As you can see in the image, you can write a link in the input and choose the option Generate Qr and the service will return you a shorter link if its possible. 
To get know the cases where the service can`t return an url go to Functions. 

![Shorter url](https://media.discordapp.net/attachments/860162146843492362/931239175242522644/WhatsApp_Image_2022-01-13_at_18.30.29.jpeg?width=1440&height=628)


To use the service throught the terminal you have to use the commando _curl_ as follows: `curl -v -d "url=http://www.unizar.es/" http://localhost:8080/api/link`

First the link to be shorted and then the link to the service, in this case is launched localy. 

The result is the following, returning the shortened url correctly.
![Terminal](https://media.discordapp.net/attachments/860162146843492362/931240813982269470/unknown.png)

