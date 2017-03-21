## Contents

1. [How to use identity options](#how-to-use-identity-options)
2. [Available identity options](#available-identity-options)

## How to use identity options

```python
# identity_example.py
from nyawc.Options import Options
from nyawc.Crawler import Crawler
from nyawc.http.Request import Request

options = Options()

options.identity.user_agent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/56.0.2924.87 Safari/537.36"
options.identity.cookies.set(name='tasty_cookie', value='yum', domain='finnwea.com', path='/cookies')
options.identity.cookies.set(name='gross_cookie', value='blech', domain='finnwea.com', path='/elsewhere')

crawler = Crawler(options)
crawler.start_with(Request("https://finnwea.com/"))
```

## Available identity options

**User agent**

Set a custom user agent for the crawler. Default is Chrome 56.0.

`options.identity.user_agent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/56.0.2924.87 Safari/537.36"`

**Cookies**

Set custom cookies for the crawler. Please check [python-requests](http://docs.python-requests.org/en/master/user/quickstart/#cookies) cookie jar for all the cookie options.

`options.identity.cookies.set(name='tasty_cookie', value='yum', domain='finnwea.com', path='/cookies')`