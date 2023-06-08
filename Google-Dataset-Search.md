[https://datasetsearch.research.google.com/](https://datasetsearch.research.google.com/)

What is Dataset Search?
Dataset Search is a search engine for datasets.

Using a simple keyword search, users can discover datasets hosted in thousands of repositories across the Web.

In addition to making datasets universally accessible and useful, Dataset Search's mission is to:

Foster a data sharing ecosystem that will encourage data publishers to follow best practices for data storage and publication
Give scientists a way to show the impact of their work through citation of datasets that they have produced
As more dataset repositories use schema.org and similar standards to describe their datasets, the variety and coverage of datasets that users find in Dataset Search will continue to grow.


[https://developers.google.com/search/docs/appearance/structured-data/dataset](https://developers.google.com/search/docs/appearance/structured-data/dataset)

Here are some examples of what can qualify as a dataset:

* A table or a CSV file with some data
* An organized collection of tables
* A file in a proprietary format that contains data
* A collection of files that together constitute some meaningful dataset
* A structured object with data in some other format that you might want to load into a special tool for processing
* Images capturing data
* Files relating to machine learning, such as trained parameters or neural network structure definitions
* How to add structured data 
* Structured data is a standardized format for providing information about a page and classifying the page content. If you're new to structured data, you can learn more about [how structured data works](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data).

## Here's an overview of how to build, test, and release structured data. For a step-by-step guide on how to add structured data to a web page, check out the [structured data codelab](https://codelabs.developers.google.com/codelabs/structured-data/index.html).  

## Add the [required properties](https://developers.google.com/search/docs/appearance/structured-data/dataset#structured-data-type-definitions).  

Based on the format you're using, learn where to [insert structured data on the page](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data#format-placement).
Using a CMS? It may be easier to use a plugin that's integrated into your CMS.
Using JavaScript? Learn how to [generate structured data with JavaScript](https://developers.google.com/search/docs/appearance/structured-data/generate-structured-data-with-javascript).  


Follow the [guidelines](https://developers.google.com/search/docs/appearance/structured-data/dataset#guidelines).
Validate your code using the [Rich Results Test](https://search.google.com/test/rich-results) and fix any critical errors. Consider also fixing any non-critical issues that may be flagged in the tool, as they can help improve the quality of your structured data (however, this isn't necessary to be eligible for rich results).  

Deploy a few pages that include your structured data and use the [URL Inspection tool](https://support.google.com/webmasters/answer/9012289) to test how Google sees the page. Be sure that your page is accessible to Google and not blocked by a robots.txt file, the noindex tag, or login requirements. If the page looks okay, you can [ask Google to recrawl your URLs](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl).  

Note: Allow time for re-crawling and re-indexing. Remember that it may take several days after publishing a page for Google to find and crawl it.  

To keep Google informed of future changes, we recommend that you [submit a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap). You can automate this with the [Search Console Sitemap API](https://developers.google.com/webmaster-tools/v1/sitemaps).

## Deleting a dataset from Dataset Search results
If you don't want a dataset to show up in Dataset Search results, [use the robots meta tag](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag#structureddata) to control how your dataset is indexed. Keep in mind that it might take some time (days or weeks, depending on the crawl schedule) for the changes to be reflected on Dataset Search.