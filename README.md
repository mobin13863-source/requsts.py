"""I wnat to try use Requsts"""

import requests

r = requests.get(
    "https://pypi.org/project/requests/"
)  # for example the pypi in the page (requests)

print(r)  # when I write we see taht Response if numerb is 200 thet means its ok


print(r.url)  # we shoud see that sddres site

print(r.status_code)  # for output like(200) = means  ok
