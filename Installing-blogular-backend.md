To install blogular backend just download the source code and copy the backend folder to your desired location, then open the index.js file to modify the `uri` const to your MongoDB connection URI. By default the port is 8081, if you want to change it just head on line 119 and modify the number between `(` and `,`.

Once done, type these commands into the terminal:

`$ npm i express`
`$ npm i cors`
`$ npm i mongoose`

Done this you can type `node index.js` and start your blog backend, please note that it should be always on or else it won't work.