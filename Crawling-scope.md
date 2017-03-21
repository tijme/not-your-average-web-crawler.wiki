## Contents

1. [How to use scope options](#how-to-use-scope-options)
2. [Available scope options](#available-scope-options)

## How to use scope options

```python
# scope_example.py
from nyawc.Options import Options
from nyawc.Crawler import Crawler
from nyawc.http.Request import Request

options = Options()

options.scope.protocol_must_match = False
options.scope.subdomain_must_match = True
options.scope.domain_must_match = True
options.scope.ignore_similar_requests = False
options.scope.max_depth = None 

crawler = Crawler(options)
crawler.start_with(Request("https://finnwea.com/"))
```

## Available scope options

**Protocol must match**

Only crawl pages with the same protocol as the startpoint (e.g. only https) if True. Default is False.

`options.scope.protocol_must_match = False`

**Subdomain must match**

Only crawl pages with the same subdomain as the startpoint if True. If the startpoint is not a subdomain, no subdomains will be crawled. Default is True.

`options.scope.subdomain_must_match = True`

**Domain must match**

Only crawl pages with the same domain as the startpoint (e.g. only finnwea.com) if True. Default is True.

> Please note that if you set this to false, chances are that it never stops crawling.

`options.scope.domain_must_match = True`

**Ignore similar requests**

Ignore similar requests like `?page=1` & `?page=2` or `/page/1` and `/page/2` if True. Default is False.

`options.scope.ignore_similar_requests = False`

**Maximum crawling depth**

The maximum search depth. For example, 2 would be the start point and all the pages found on it. Default is None (unlimited).

`options.scope.max_depth = None`