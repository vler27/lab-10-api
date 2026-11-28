# Lab 10: Knowledge check

**Take the screenshot for question 1, and answer question 2 below it, in your own words, in one to three sentences.** Replace the `...` below **Your answer:** with your text.

## 1. From the URL to the function

A classmate calls `${API}books/pg74.txt` and gets an error. To help, you need to know which Lambda function answered the request. In the **AWS Console**, open **API Gateway** → **APIs** → `book-analyzer` → **Resources**, click the `GET` method under `/books/{key}`, and look at its **Integration request**: the setting that tells API Gateway where to pass the request.

Take a screenshot that shows the integration request and the Lambda function it names, and save it as `results/api-gateway.png`.

## 2. Which Lambda function answers the request?

Name the Lambda function from your screenshot. Why did Chalice create this function instead of using `book-analyzer-dev-analyze_new_book` from Lab 07?

**Your answer:**

The Lambda function from my screenshot is book-analyzer-dev. Chalice create this funciton instead of using - book-analyzer-dev-analyze_new_book because the two functions have different jobs and different triggers. Analyze_new_book is with the @app.on_s3_event so S3 upload events run it and then writes to MongoDB.HTTP requests from API Gateway run them, so they only read from MongoDB and then finally return them to JSON. Chalice pulls all of these handlers into one new function. So this is why its name has no function name at the end and my Lab07 function stays the same as it was. 
