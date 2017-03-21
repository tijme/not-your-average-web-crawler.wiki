## Contents

1. [Minimal implementation](#minimal-implementation)
2. [Running the crawler](#running-the-crawler)
    1. [In the foreground](#in-the-foreground)
    2. [In the background](#in-the-background)

## Minimal implementation

```python
# example.py
from nyawc.Options import Options
from nyawc.Crawler import Crawler, CrawlerActions
from nyawc.http.Request import Request

def cb_crawler_before_start():
    print("Crawler started.")

def cb_crawler_after_finish(queue):
    print("Crawler finished, found " + str(queue.get_count()) + " requests.")

def cb_request_before_start(queue, queue_item):
    print("Starting: {}".format(queue_item.request.url))
    return CrawlerActions.DO_CONTINUE_CRAWLING

def cb_request_after_finish(queue, queue_item, new_queue_items):
    print("Finished: {}".format(queue_item.request.url))
    return CrawlerActions.DO_CONTINUE_CRAWLING

crawler = Crawler(Options())
crawler.start_with(Request("https://finnwea.com/"))
```

## Running the crawler

### In the foreground

`python example.py`

### In the background

`python -u example.py > output.log`