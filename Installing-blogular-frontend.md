Installing blogular frontend one of the most easy things to do, first you need to have **Angular** installed, if you don't have it installed on your local machine then go ahead and **[do it](https://angular.io/guide/setup-local)**.

Once Angular is installed you can download the project source code, we'll be setting up the frontend. First drag the "frontend" folder in your desired location, enter in it and then run this command:

`$ npm i axios`
`$ npm i @types/axios`
`$ npm i --save-dev @types/node`

Once npm has finished installing Axios we can proceed by **[customizing our blogular installation](https://github.com/CristianoBarone/blogular/wiki/Customizing-your-installation-of-blogular)** (This is required!). Done this just run `$ ng build` and upload the contents of the new _dist/blog_ folder on your webserver.
