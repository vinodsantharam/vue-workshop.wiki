var express = require('express');
var app = express();
var host = "0.0.0.0";
 
app.use(express.static(__dirname));
 
app.listen('3000', host);
console.log('working on 3000');