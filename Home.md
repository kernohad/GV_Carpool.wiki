# Introduction
GVCarpool is an app for Grand Valley students to seek and offer rides around the Grand Rapids area and beyond!
# Requirements
Below is a list of the requirements for the project and explanations of how our app meets them.
### Innovation
Of course, there are standard ride sharing apps already, but we wanted something that was specific to those affiliated with GVSU.  GVCarpool offers more of a message board style approach, where students/faculty can offer or request rides at a specific time and place.  Because of this different approach and focus on the Grand Valley community, we believe our app meets innovation requirements.
### Base Requirements
Our app meets the base requirements.  It has a fully functional UI that doesn't crash, it persists data through Firebase, consists of multiple fragments and screens of which data is passed along, and one screen has a scroll-able list of items via RecyclerView.
### Mobile Backend Integration
GVCarpool utilizes both Firebase Database and Firebase Storage to persist user data in the cloud as well as to authenticate users.
### Network Integration
We use both Google's Maps and Places API to meet network requirements of using at least one API.  The user can press the floating action button to search a place and select it, where a marker will be placed on the map and the camera will pan to it.  Upon selecting the marker, a prompt will appear in the bottom right corner that will switch to the Google Maps app and automatically pull up directions.
### Advanced Platform Integration
We meet the advanced platform requirements with the integration of the interactive map as described above in the Network Integration section.  The map also requests location permission and displays the user's current location on startup. In addition, while not using the devices camera, we do pull up the device's on-board storage to select and upload a user's profile picture.
### Third-Party Libraries
We also used a couple third-party libraries for a little less work, and cleaner look. One of them was for a Date/Time picker for the "When:" field in the New Ride Form. [This](https://github.com/Kunzisoft/Android-SwitchDateTimePicker) library gave us a super clean, easy to use Date/Time GUI.

Another library we used was [Picasso](http://square.github.io/picasso/), an Image downloading and caching library for Android.  With Picasso, we were able to pull user's profile pictures down from Firebase and load them into an ImageView with a single line of code.
# Deployment
### Active users
![Active users](https://i.imgur.com/BewYytN.png)
### User engagement
![User engagement](https://i.imgur.com/roTG5x5.png)
### Feedback
Feedback from friends and family whose devices we forced our app upon
> "It feels like an actual, usable app"
> "Pretty sweet"
# Contributor Graph
![Contributor Graph](https://i.imgur.com/CDRqffm.png)
# Conclusion
We learned a lot while working on this project. Kotlin has been a joy to write in, and Firebase made the back-end very simple. Like any project, the more we worked the more we realized we missed during the design phase. 

Due to learning many new tool sets, and limited time during this short, semester project we were unable to finish a few features we think the app should have. 

First, we wanted to add a dashboard screen as one of the main screens in the navigation menu. This dashboard would show the user which rides they have accepted and when their next ride is. 

Second, we would have liked a method of filtering on the main Home screen. Currently we just pull every ride in order that they appear in the Firebase database. The more users this app gets, the more of a mess that main list will become. 

Lastly, we would have liked to add more to the radar screen. Such as the ability to show rides as pins on the map or even for the user to track commutes they often make and then suggest rides they could accept to help them. 