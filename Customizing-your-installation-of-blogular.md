Customizing your installation is very important as not doing it means having problems with it communicating with your backend.

## First things first
Go in frontend/src/ and modify index.html changing `<title>Blogular</title>` to `<title>[Insert your blog's name here]</title>` so it will display the correct title. To modify the favicon change the frontend/src/favicon.png to whatever image you like as long it's a PNG and the filename is favicon.png (case sensitive). Done this modify app.compontent.ts changing APIUrl to whatever URL is your backend using.

## Customizing the topbar
Go in frontend/src/app/ and modify app.component.html to customize it. You can either change the <span> to make it say something else, change the image to not be my GitHub pfp and change the <a> to not being my GitHub account page or make a new toolbar from scratch.

## Customizing the color scheme
Go in frontend/src/app and modify app.component.css to change the look of your blog.