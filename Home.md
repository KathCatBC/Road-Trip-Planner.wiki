Welcome to the Road-Trip-Planner wiki!

Yelp API call

var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://get/%20https://api.yelp.com/v3/autocomplete?text=del&latitude=37.786882&longitude=-122.399972",
  "method": "GET",
  "headers": {
    "authorization": "hKk9CrdDi49s9_FSq9jO3ji1E6tNEZvr67bF-1PCb46HcDjIhy6iTFemJ45UbEnSuhQ-moIAATWG3yPasHnHYp6Hmg_n2O0E6PxEyQJEO_9MqAJt3sRida8P45BqWHYx",
    "cache-control": "no-cache",
    "postman-token": "95e78ade-de18-963b-2216-ca364a5fb3e2"
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
