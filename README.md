[Reviews Text Nlp Analyzer](https://apify.com/geneea-analytics/reviews-text-nlp-analyzer?fpr=data)

The analyzer performs a textual analysis of Google Reviews scraped from Google Maps.

This text analysis tool processes text reviews extracted by
[Google Maps Reviews Scraper](https://apify.com/compass/google-maps-reviews-scraper).
To use the text analyzer, instruct the Google Maps Reviews Scraper to

- **extract reviews** and
- **translate them to English**, either by setting the language
to English and “Reviews translation” to ”Original & translated” or
by setting the language to English and “Reviews translation” to ”Only translated”.

### Results

The resulting dataset contains all the data from the input dataset plus a new field `nlp`,
which has the following information

- Attributes
- Sentiment
- Tags

The results are organized as **one review per line**, regardless of what you choose in Google Maps Reviews Scraper
(where you can set the option “One review per row” to be either true or false).

### How to use the analyzer

To understand how to configure the analyzer, you can watch a short video tutorial here:

[Video](https://www.youtube.com/embed/cMOGGTTHMBg?enablejsapi=1&rel=0)

Or follow our step-by-step guide bellow.

First, you need to run the [Google Maps Reviews Scraper](https://apify.com/compass/google-maps-reviews-scraper) or [Google Maps Scraper](https://apify.com/compass/crawler-google-places), setting it up according to the type of reviews you want to use.

For [Google Maps Reviews Scraper](https://apify.com/compass/google-maps-reviews-scraper), you can start with your selected Google Place URL.

![](https://images.apifyusercontent.com/v7o9yRkCo3RFC75c_hZQ-0f-A7xltkZ-D7_086rqIQs/w:1800/cb:1/aHR0cHM6Ly93d3cuZ2VuZWVhLmNvbS9hc3NldHMvaW1hZ2VzL2dvb2dsZS1yZXZpZXdzLW5scC1hY3Rvci8xLnBuZw.webp)

Then, for the “Reviews translation” field, you can choose Original, Original & translated, or Only translated, depending on whether you want to use automatic translations. Either way, you must set the “Language” option to English.

![](https://images.apifyusercontent.com/ouJ-l_I-v07G3Y_llCIfad8zO0MPyHU-aq3jLNhbuqo/w:1800/cb:1/aHR0cHM6Ly93d3cuZ2VuZWVhLmNvbS9hc3NldHMvaW1hZ2VzL2dvb2dsZS1yZXZpZXdzLW5scC1hY3Rvci8yLnBuZw.webp)

To set up [Google Maps Scraper](https://apify.com/compass/crawler-google-places), you can use search terms like you would type them in Google Maps Search. The only difference is adding the location to a separate “Location” field.

![](https://images.apifyusercontent.com/xBaAL3RsRTUCCXBrpKGL-LTOSFtwUVMGj5J2ExxYMd4/w:1800/cb:1/aHR0cHM6Ly93d3cuZ2VuZWVhLmNvbS9hc3NldHMvaW1hZ2VzL2dvb2dsZS1yZXZpZXdzLW5scC1hY3Rvci8zLnBuZw.webp)

Or you can opt for the URL.

![](https://images.apifyusercontent.com/313xpXw6Ot74noOyXovkfZltXcvw8Anjs-7V-KjumvA/w:1800/cb:1/aHR0cHM6Ly93d3cuZ2VuZWVhLmNvbS9hc3NldHMvaW1hZ2VzL2dvb2dsZS1yZXZpZXdzLW5scC1hY3Rvci80LnBuZw.webp)

In both cases, you must set the “Language” to English.

![](https://images.apifyusercontent.com/vIwZghFs8jRa5syw75isoSpowUjPpcqfs8t14-40uVc/w:1800/cb:1/aHR0cHM6Ly93d3cuZ2VuZWVhLmNvbS9hc3NldHMvaW1hZ2VzL2dvb2dsZS1yZXZpZXdzLW5scC1hY3Rvci81LnBuZw.webp)

Lastly, in the “Do you want to extract reviews” section, check the option “One review per row” and specify other details about the reviews.

![](https://images.apifyusercontent.com/ahbhgmt59vE2QVDOw2uT0dc4lDhtP3Hvwarg3p5Bf3Q/w:1800/cb:1/aHR0cHM6Ly93d3cuZ2VuZWVhLmNvbS9hc3NldHMvaW1hZ2VzL2dvb2dsZS1yZXZpZXdzLW5scC1hY3Rvci82LnBuZw.webp)

If you're unsure about setting up the scraper, this [guide](https://blog.apify.com/step-by-step-guide-to-scraping-google-maps/) might help.

Once you have scraped the reviews, go to Storage and copy the dataset ID of the scraped results you want to analyze. Then, pass it to the field “Source dataset” ID in the analyzer’s input. Please note that the only acceptable input value is the dataset ID, not a URL of the reviews on Google.

![](https://images.apifyusercontent.com/ntW4tDK-JUPyUelsNfTeg4odqMcV5YMPHxyp2RblZog/w:1800/cb:1/aHR0cHM6Ly93d3cuZ2VuZWVhLmNvbS9hc3NldHMvaW1hZ2VzL2dvb2dsZS1yZXZpZXdzLW5scC1hY3Rvci83LnBuZw.webp)

![](https://images.apifyusercontent.com/rTgQcrAmj9EpyBQ1qeDd9mWmeGiTBnnmCSleNmOU_tg/w:1800/cb:1/aHR0cHM6Ly93d3cuZ2VuZWVhLmNvbS9hc3NldHMvaW1hZ2VzL2dvb2dsZS1yZXZpZXdzLW5scC1hY3Rvci84LnBuZw.webp)

We recommend modifying the optional field “Industry” to give you better results using models specifically targeted to the industry businesses. You can choose between General, Banking, and Hospitality options.

![](https://images.apifyusercontent.com/tttAs5BvdkXXdZ9J-W1u8QVhcmJbTGy7ePu4lsjNiM8/w:1800/cb:1/aHR0cHM6Ly93d3cuZ2VuZWVhLmNvbS9hc3NldHMvaW1hZ2VzL2dvb2dsZS1yZXZpZXdzLW5scC1hY3Rvci85LnBuZw.webp)

There is also an option to skip reviews with no text, meaning they will not appear in the results. You can also limit the number of reviews to be analyzed.

![](https://images.apifyusercontent.com/kVu4HEdHJ6eavKj4zBW1mRlseP3pg9uvp5k2XRm0xrg/w:1800/cb:1/aHR0cHM6Ly93d3cuZ2VuZWVhLmNvbS9hc3NldHMvaW1hZ2VzL2dvb2dsZS1yZXZpZXdzLW5scC1hY3Rvci8xMC5wbmc.webp)

### How much does it cost

Our pricing model is on a pay-per-result basis, with a rate of $5 per 1000 results obtained. You can control the cost either by limiting the number of analyzed reviews or skipping reviews that do not contain text.

### Example usages

Let's say we want to analyze restaurant reviews in a chosen area of the city. We configure the [Google Maps Reviews Scraper](https://apify.com/compass/google-maps-reviews-scraper), remembering to set the language to English.

Next, we take the extracted reviews and copy the dataset ID from Storage to the field “Source dataset ID” in the analyzer's input. Because we are analyzing restaurant reviews, we select the Hospitality Industry, and we can skip the reviews without text.

Or you want to keep up with the reviews your biggest competitors in finance are getting. Again, we set up the [Google Maps Reviews Scraper](https://apify.com/compass/google-maps-reviews-scraper) to extract the reviews. Once we have the data, we use the dataset ID to configure the analyzer's input. We recommend selecting the Banking option in the “Industry” field.

### Visualizations

The resulting dataset can be used in any visualization tool to your preference. Here is an example of dashboards in our web app for comprehensive visualization of text analysis.

![](https://images.apifyusercontent.com/sPI2oHNnLqMiETtL5e1SG2r_M7-CgTV_nj6fI9ZKAUk/w:1800/cb:1/aHR0cHM6Ly93d3cuZ2VuZWVhLmNvbS9hc3NldHMvaW1hZ2VzL2dvb2dsZS1yZXZpZXdzLW5scC1hY3Rvci8xMS5wbmc.webp)

If you need a more detailed overview of the results or would like to do some fine-tuning, please get in touch with us at  [info@geneea.com](mailto:info@geneea.com).