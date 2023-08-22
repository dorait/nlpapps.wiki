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
5. Create a browser extention to create a summary of the current page.


## More practice problems
- Create a progressive summary using these techniques
With LangChain, it is not difficult to summarize text of any length. To summarize text with a LLM, there are a few strategies.  
  
If the whole text fits in the context window, then you can simply feed the raw data and get the result. LangChain refers to that strategy as the “stuff“ chain type. Often, the number of tokens contained in the text is larger than the LLM's maximum capacity. A typical strategy is to break down the data into multiple chunks, summarize each chunk, and summarize the concatenated summaries in a final "combine" step. LangChain refers to this strategy as “map-reduce“.  
  
Another strategy is to begin the summary with the first chunk and refine it little by little with each of the following chunks. LangChain refers to this as “refine“. For example here is the prompt template used by LangChain for the Refine step:
8/16 - Must be having this stuff around in many places with many names. But this is easy. 


