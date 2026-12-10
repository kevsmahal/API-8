# API-8
API 8: Post to verify without email parameter
I tested this API endpoint using Postman to check how the server handles a login request when the email field is left out. I sent a POST request to https://automationexercise.com/api/verifyLogin with only the password parameter included in the form-data body. As expected, the API returned a 400 response code with the error message stating that the email or password parameter is missing. You can see the request setup and the JSON response in my screenshot below
