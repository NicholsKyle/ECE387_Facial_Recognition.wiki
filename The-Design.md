### Schematic 

<img align="right" src="https://github.com/NicholsKyle/ECE387_Facial_Recognition/blob/master/Media/schematic.png" width="370" height="320" />  

The web scraping code will work with steps 3 and 4. For facial recognition to work, all steps are needed. 
1. Plug in the [webcam](https://github.com/NicholsKyle/ECE387_Facial_Recognition/wiki/Prerequisites#2-webcam). The webcam plugs directly into the HDMI OUT port on the PYNQ board.    

2. Plug in the [monitor](https://github.com/NicholsKyle/ECE387_Facial_Recognition/wiki/Prerequisites#3-computer-monitor). The monitor gets plugged into the USB HOST port using the HDMI to VGA adapter.

3. The computer you're using to upload programs to the board needs to be connected to the board through the ETHERNET port. If your computer does NOT have an ethernet port you will need one of the following: if you're using a mac you'll need a [ethernet to thunderbolt adapter](https://github.com/NicholsKyle/ECE387_Facial_Recognition/wiki/Prerequisites#2-ethernet-adapter), and if you're using windows you'll need a [ethernet to USB adapter](https://github.com/NicholsKyle/ECE387_Facial_Recognition/wiki/Prerequisites#2-ethernet-adapter). 

4. Plug in the power supply.

---

### Web Scraping

1. Making the database
   * In order to acquire a database of images for the facial recognition to work off of, a web scraping program was written to scrape a private Facebook group. 

2. Scraping Facebook
   * The program must first log into Facebook with the group owners email and password.

```
   authentication_url = "https://m.facebook.com/login.php"
   payload = {
       # Our email and password has been removed for privacy reasons,
       # enter your Facebook email and password below to run the code
       'email':"",
       'pass':""
   }
```
   * A Python script takes the URL for each of the members pages of our Facebook group and individually goes into each members page.

```
   url = "https://mbasic.facebook.com/groups/1753839841341777?view=members&status=100007953333548&stype=igcrs&_rdr"
   data = requests.get(url, cookies=cj)
   soup = bs4.BeautifulSoup(data.text, 'html.parser')
```

   *  From a members page, the program finds and saves the name and profile picture of that member. The retrieved data is then saved to our database of faces, each profile picture is saved with the members name as the file name. 

      * HTML to obtaining a profile name. <img src="https://github.com/NicholsKyle/ECE387_Facial_Recognition/blob/master/Media/Profile_Name_HTML.png" width="600" height="200" />   

      * HTML to obtain a profile picture. <img src="https://github.com/NicholsKyle/ECE387_Facial_Recognition/blob/master/Media/Profile_Pic_HTML.png" width="600" height="200" /> 

3. Updating the database of profile pictures/names
   * CronTab was used to run this process every hour. 
   * Three things can happen when updating the database:
      1. There are no new numbers but one or more members have changed their profile picture. The database does not make duplicates, the new profile picture will over write the old one.
      2. There is a new member(s), in which case, the new members name and profile is retrieved and saved.  
      3. A member is removed or leaves the Facebook group, as of right now, their name and picture will remain in our database.
---

### Facial Recognition

1. Globing the folder of images
   * Takes all of the images stored in the file and creates an array.
```
       pathArray=glob.glob("/home/xilinx/pynq/knownPeople/*.jpg")
       known_face_names = []
       known_face_encodings = []
```

2. Reading in the webcam feed and comparing that data to the stored images
   * The facial recognition library does a lot of the work for us in this step.
   * face_locations is used to display the box around a persons face and face_encodings is used save a still image of the video feed. Then using the facial recognition library the face_encoding is compared to the known_face_encodings.
   * If a match is not found, "Unknown" is set to the name of the person. If a match is found, that persons name is attached.  

```
        # Find all the faces and face encodings in the current frame of video
        face_locations = face_recognition.face_locations(rgb_small_frame)
        face_encodings = face_recognition.face_encodings(rgb_small_frame, face_locations)

        face_names = []
        for face_encoding in face_encodings:
            # See if the face is a match for the known face(s)
            matches = face_recognition.compare_faces(known_face_encodings, face_encoding)
            name = "Unknown"

            # If a match was found in known_face_encodings, just use the first one.
            if True in matches:
                first_match_index = matches.index(True)
                name = known_face_names[first_match_index]

            face_names.append(name)
``` 

3. Displaying the results to the monitor
   * Resize the box that will be displayed around the persons face.
   * Draw the name label under the box that reads either "Unknown" or the persons name.

```        
        for (top, right, bottom, left), name in zip(face_locations, face_names):
        # Scale back up face locations since the frame we detected in was scaled to 1/4 size
            top *= 4
            right *= 4
            bottom *= 4
            left *= 4

        # Draw a box around the face
            cv2.rectangle(frame, (left, top), (right, bottom), (0, 0, 255), 2)

        # Draw a label with a name below the face
            cv2.rectangle(frame, (left, bottom - 35), (right, bottom), (0, 0, 255), cv2.FILLED)
            font = cv2.FONT_HERSHEY_DUPLEX
            cv2.putText(frame, name, (left, bottom - 10), font, 1.0, (255, 255, 255), 1)
```

4. Stopping the program
   * Always end the program by pushing the number 0 button. Doing this will always ensure that the system will shut down properly by releasing the variables/ outputs correctly.
 


