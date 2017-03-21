## Contents

1. [How to use callbacks](#minimal-implementation)
2. [Available callbacks](#available-callbacks)
    1. [Before crawler start](#before-crawler-start)
    2. [After crawler finish](#after-crawler-finish)
    3. [Before request start](#before-request-start)
    4. [After request finish](#after-request-finish)

## How to use callbacks

```python
# callbacks_example.py
from nyawc.Options import Options
from nyawc.Crawler import Crawler, CrawlerActions
from nyawc.http.Request import Request

def cb_crawler_before_start():
    print("Started crawling")

def cb_crawler_after_finish(queue):
    print("Finished crawling")

def cb_request_before_start(queue, queue_item):
    print("Making request: {}".format(queue_item.request.url))
    return CrawlerActions.DO_CONTINUE_CRAWLING

def cb_request_after_finish(queue, queue_item, new_queue_items):
    print("Finished request: {}".format(queue_item.request.url))
    return CrawlerActions.DO_CONTINUE_CRAWLING

options = Options()

options.callbacks.crawler_before_start = cb_crawler_before_start
options.callbacks.crawler_after_finish = cb_crawler_after_finish
options.callbacks.request_before_start = cb_request_before_start
options.callbacks.request_after_finish = cb_request_after_finish

crawler = Crawler(options)
crawler.start_with(Request("https://finnwea.com/"))
```

## Available callbacks

### Before crawler start

ToDo

### After crawler finish

ToDo

### Before request start

ToDo

### After request finish