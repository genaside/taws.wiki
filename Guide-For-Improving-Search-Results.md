(work in progress)
## Introduction

I've notice during testing a user searched for 'linux news', I wanted to see what type of results he had gotten. I search 'linux news' in taws, and I've gotten somewhat bad results( I wan't the best of result ). 
There is a way to get better results and thats by mapping the search string that the user puts in to the url( query -> url ).

## Mapping Search Query to Site/URL

Mapping query and url is pretty easy. Lets map 'linux news' to www.linuxtoday.com, and lxer.com

1. Go [here](http://www.genaside.net/taws/mapping.html) and fill out the form. In query put 'linux news'( without quotes), and we put http://lxer.com/ for the url. Make sure the url is complete with scheme, so just putting lxer.com wont work.
2. Click submit and thats it for this mapping
3. Do the same thing for www.linuxtoday.com. Query is linux news, and URL is http://www.linuxtoday.com/
4. Submit, and your done, we just got to wait for the server to check and insert it into the database.

After the server is done with it's schedule jobs, the server will upload new results. Check 'linux news' again, see we got some better results.

### Warning
Mapping wail fail if one of the following occurs
* URL is not already in database.
* The domain has been red flagged.
* The domain is volatile.

## Make a Mapping Popular
...