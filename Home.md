# Introduction

<img src="https://lh5.googleusercontent.com/eiWsgr-7O_ycUYzGXz1qTbCa5vMYrjbzNXwbqhqed-YmNsH5i6t-m0oV6riXNTFuxp_8v9zRLoDT9LbYKAg6u0u9QgeG93R60Jfv5sphUv_2rIc19qqnvYPtDScCIrU00bDnKQ1J" width="100">

Gallica is an android reader made for one of the popular forum: HKGalden. It is the first and the only project I have ever done at the moment, which providing a user-friendly interface to interact with the forum, comes with some additional functions to improve user experience. It is a continuing project.
 
Update 2016: 
Unfortunately, Gallica has been suspended from PlayStore due to some sexually explicit user generated content on the forum that was out of my control. Meanwhile I cannot spare time to maintain it anymore, so it is no longer available on the PlayStore.

# Functionality

<img src="https://lh4.googleusercontent.com/fyuvc_4eCLeMRjN-tPXvM2J8Q3-8eLDg2qtjA83Y_rDrDwFm2Qt8FLHkt0XCsF7hv4OjdNpEHNkqkYsfaxMQvGjBH4kLb4xJEAUfjvFibOkr3k76BHgNvPAoEuFEvhYfvIpTmG91" width="250">

In the main screen, it provide a navigation drawer on the left, list out the sub-forum list. The list will dynamically update when the app startup.

<img src="https://lh3.googleusercontent.com/H2Ebey0OhbROUbANP9rOhx0QlMaPTlGyqQFv3TQkyydRbyuTuwB1jqhW6riV4e1RD9HvIe37q2OXespuN4-ysajf0javk6v808j0D6nLKbbYx8_pAz05HgOGoE5C0VufHWrU9OxT" width="250">

By selecting a sub-forum, the colour theme will change based on the colour code obtained while starting up the app. Using list view widget to display the threads.

<img src="https://lh3.googleusercontent.com/h1agmfS3SKPiCzE8k5TsBBdTqN3Ra_NwFcU9R4qdb0whymHRKkP0jegNE3KO-YrreTEeA1CfV-MqekkWa_Jlq58j_jrcby_SYb3oEulhqrd5D01ADF0So1f68qHUM87HCtt2IWkI" width="250">

In the thread view, web view is used to display formatted HTML content converted from JSON data. Web view is a heavy widget and it is not the best way to display content, due to the content contains many GIF images which is hard to display animated, it is remain unfixed.

<img src="https://lh5.googleusercontent.com/XuoQvbKSw9gq2SDZo9uunVqaMPH0Ena1nkUfhBjkpVh4akof25Y-k3A6h6Bfe7VfTBlxkeNJ13gtRDPMq9CSPlpEWGfbgoYQ99LbaKIKhfSoFuyf6Brqh-WiDOwEreqbS_RVlTHg" width="250">

In the submit reply or new thread screen, the app provided ability to insert different themed icons into the content as well. Icon themes are able to update without update the app by storing the zipped icon package and spreadsheet on Google Drive.