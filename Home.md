# Welcome to the Web_ICP4 wiki!

***

# Web Lesson4: JavaScript, jQuery

***
[documents](https://github.com/tdctkz/Web_ICP4/tree/main/documents)

[sources](https://github.com/tdctkz/Web_ICP4/tree/main/sources)


***
## Hover image task
When the user mouse hovers over Image I or Image II, the background of the empty frame should change to include relevant images and text. When the mouse hovers over the first image in Image I, the entire frame should change. By updating the file [hover.js](https://raw.githubusercontent.com/tdctkz/Web_ICP4/main/sources/Hover/hover.js), I have changed the background image to a preview image when the mouse is hovered on, and the text in the empty frame to a description of the preview image. In the preview image, changing the background image to none and changing the text to default are done with the undo function when the mouse is removed from the image.
### Source code
[html](https://github.com/tdctkz/Web_ICP4/blob/main/sources/Hover/hover.html)

[css](https://github.com/tdctkz/Web_ICP4/blob/main/sources/Hover/hover.css)

[Javascript](https://github.com/tdctkz/Web_ICP4/blob/main/sources/Hover/hover.js)

### Output
Here is the screenshot of page after hover on the image 1:

![](https://github.com/tdctkz/Web_ICP4/blob/main/documents/hover1.png)

Here is the screenshot of page after hover on the image 2:

![](https://github.com/tdctkz/Web_ICP4/blob/main/documents/hover2.png)

Here is the screenshot of page after hover on the image 3:

![](https://github.com/tdctkz/Web_ICP4/blob/main/documents/hover.png)

## GitHub User Finder Task
Create an app which makes the call to the GitHub API ([https://api.github.com/](https://api.github.com/)) and displays the following user's account details when any user searched by **username**

-Name of the user

-The ID of the user

-Profile picture

-Link to the user's account

***
* I have added information and profile classes to the [html](https://raw.githubusercontent.com/tdctkz/Web_ICP4/main/sources/GitHubUserFinder/index.html) file using the source code provided in the class. 
* On the [Javascript](https://github.com/tdctkz/Web_ICP4/blob/main/sources/GitHubUserFinder/script.js) file, I created an instance of XMLHttpRequest class and sent a GET request using it on the getGitbubInfo function.
* I used jQuery on showUser function to set the contents of the h2 and the two div elements in the div '#profile' with the user content.
Finally, the noSuchuser function alert to set the elements such that a suitable message is displayed when user enter a unavailable username.

## Source code

[html](https://github.com/tdctkz/Web_ICP4/blob/main/sources/GitHubUserFinder/index.html)

[css](https://github.com/tdctkz/Web_ICP4/blob/main/sources/GitHubUserFinder/style.html)

[Javascript](https://github.com/tdctkz/Web_ICP4/blob/main/sources/GitHubUserFinder/script.html)

[jquery](https://github.com/tdctkz/Web_ICP4/blob/main/sources/GitHubUserFinder/jquery.html)

### Output

Here is the screenshot of home page:

![](https://github.com/tdctkz/Web_ICP4/blob/main/documents/github_finder1.png)

Here is the screenshot of page after entered a valid Github username:

![](https://github.com/tdctkz/Web_ICP4/blob/main/documents/github_finder2.png)

Here is the screenshot of page after entered an invalid Github username:

![](https://github.com/tdctkz/Web_ICP4/blob/main/documents/github_finder3.png)
