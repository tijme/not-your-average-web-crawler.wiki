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
options.scope.subdomain_must_match = False
options.scope.domain_must_match = True
options.scope.ignore_similar_requests = True
options.scope.max_depth = None 

crawler = Crawler(options)
crawler.start_with(Request("https://finnwea.com/"))
```

## Available scope options