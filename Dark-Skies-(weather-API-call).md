var settings = {
  "async": true,
  "crossDomain": true,
  "url": "https://api.darksky.net/forecast/21641b7b2b96f7eede5a22906c35deb8/39.9658,-75.1811",
  "method": "GET",
  "headers": {
    "cache-control": "no-cache",
    "postman-token": "bbaad40b-a3f1-6490-20d5-fd8ae63d430c"
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});