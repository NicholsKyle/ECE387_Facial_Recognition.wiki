### Schematic 
<img align="right" src="https://github.com/NicholsKyle/ECE387_Facial_Recognition/blob/master/Media/schematic.png" width="370" height="320" />  

1. Plug in the [webcam](https://github.com/NicholsKyle/ECE387_Facial_Recognition/wiki/Prerequisites#2-webcam). The webcam plugs directly into the HDMI OUT port on the PYNQ board.    

2. Plug in the [monitor](https://github.com/NicholsKyle/ECE387_Facial_Recognition/wiki/Prerequisites#3-computer-monitor). The monitor gets plugged into the USB HOST port using the HDMI to VGA adapter.

3. The computer you're using to upload programs to the board needs to be connected to the board through the ETHERNET port. If you're using a mac you'll need a [ethernet to thunderbolt adapter](https://github.com/NicholsKyle/ECE387_Facial_Recognition/wiki/Prerequisites#2-ethernet-adapter), and if you're using windows you'll need a [ethernet to USB adapter](https://github.com/NicholsKyle/ECE387_Facial_Recognition/wiki/Prerequisites#2-ethernet-adapter). 

4. Plug in the power supply.

---

### Web Scraping

1. Scraping Facebook
   * A Python script takes the URL for the members page of our private Facebook group, finds every member and saves their name and the link to their profile page. 
   *  It then goes to each profile and locates and downloads the profile picture for the person in question, saving it to our database of faces with the person's name as the file name. 

2. Making the database
   * In order to acquire a database of images for the facial recognition to work off of, a web scraping program was written 

3. Updating the database
   * and scripted via cronTab to run every hour. 
---

### Facial Recognition