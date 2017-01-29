# Introduction to Software Design and Engineering Final Project 
Welcome to the introsde-FinalProject-getAPI-adapterService wiki!

Student name: Muhamad Hisyam bin Saimin

Email: muhamad.binsaimin@studenti.unitn.it

Adaptors layer link the application to the outside world in terms of data. <br />
These services fetch data from external APIs and for this project the external API used are Foresmatic API and Quoteondesign API. <br />
It fetches a random quote one from each of the APIs and used in the client layer to give motivation to the user to keep on hitting his goals. <br />

Deployed heroku link : 
>> https://sdeadapter.herokuapp.com

## This layer uses RESTful service and below are the endpoint for the service  :

1. GET /introsde/adapter/getQuote
Fetch random quote from Quoteondesign API.
>> https://sdeadapter.herokuapp.com/introsde/adapter/getQuote

Fetch random quote from Quoteondesign API.

**Example Response**	
>>{
>>  "quote": "Computer design is quite often merely bad design done on a computer.  ",
>>  "author": "Mike Hicks",
>>  "id": 940,
>>  "permalink": "http://quotesondesign.com/?p=940"
>>}


2. GET /introsde/adapter/getQuote2
Fetch random quote from Foresmatic API.
>> https://sdeadapter.herokuapp.com/introsde/adapter/getQuote2

**Example Response**	
>>{
>>  "quoteLink": "http://forismatic.com/en/d361f5a0fd/",
>>  "quoteText": "Never say there is nothing beautiful in the world any more. There is always something to make you wonder >> in the shape of a tree, the trembling of a leaf.",
>>  "senderName": "",
>>  "quoteAuthor": "Albert Schweitzer",
>>  "senderLink": ""
>>}

