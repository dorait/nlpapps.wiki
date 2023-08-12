Documnent Summarization is another application of NLP. News summarization is a subset of document summarization. In this micro-application, we will get news using RSS feeds and summarize each one news item.

## Learning Goals
- How to import and use transformers for summarization
- How to get data, clean data and prepare it as input for the news summarizer
- How to extract elements of news (semi-structured data) and display them using a web interface


## Libraries Used
We use [hugging face transformers](https://huggingface.co/docs/transformers/index) to do the summarization 

Here are the other libraries used:
- feedparser - to get contents of an RSS feed
- requests - to get the feed url
- BeautifulSoup - for parsing the html and extracting the content
- gradio - for display and UI
- Some imports like readability are left there for practice exercises and may not be used in the sample app. 

## Practice Problems
1. Choose a different news feed (like Google news, Hacker News, your favorite news paper etc.) and try the summarizer. To locate an RSS feed you can normally go to the home page and do CTL/F and type RSS. Locate and copy the URL
2. Try summarizer with a couple of options (we use Hugging Face Transformers library)
3. Check the readability of the original news as well as the summary and disiplay them.
4. Fix any bugs in the sample code


