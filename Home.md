Welcome to the MarineroK wiki!

# Application design 
Application is designed following MVVM design principle. 

# UI design
UI design choices regarding colors and fonts are made following Material Design guids
* colors: Material design tools
https://material.io/resources/color/#!/?view.left=0&view.right=0&secondary.color=29B6F6&primary.color=BBDEFB&primary.text.color=000000&secondary.text.color=000000
* fonts: recomeded by developer.android.com, Google fonts (Pacifico and Montserrat)

# Local Data Storage
Marinero stores all of the information regarding towns in Room local database. 
Settings are saved by Shared Preferences 

# Realtime Data Storage 
Reviews being made by users are saved using Firebase database provided by Google services 

# Networking 
Api is reached using Retrofit, Glide is used in order to presesnt the images from internet
* https://sunrise-sunset.org/api (https://api.sunrise-sunset.org/json?lat=36.7201600&lng=-4.4203400&date=today)

# Testing 
Espresso is being used for UI testing 


# YouTube
https://youtu.be/RusP30cTu88
