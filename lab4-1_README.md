# lab-04-01
Phase 2
I got only 200 status code for all of them except one, example.com and httpbin.rog http and https had no difference
http scanme worked with 200 code, https did not and exited with a NewConnectionError saying: Max retries exceeded with url: / 

Server headers reveled the version, which might lead to potential vulnerabilites, example.com did not show its version it just said N/A

Phase 4
http://httpbin.org timed out sqlmap, Nikto and python-requests agents
scanme.nmap.com and example.com let everything through, server, length and status did not change

when I added "X-Forwarded-For": "1.2.3.4":
scanme and example behaved the same
httpbin did not let through only sqlmap agent this time:{'ua': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64)', 'status': 200, 'server': 'gunicorn/19.9.0', 'length': 9591}
{'ua': 'curl/7.68.0', 'status': 200, 'server': 'gunicorn/19.9.0', 'length': 9591}
{'ua': 'sqlmap/1.5.4', 'error': "HTTPConnectionPool(host='httpbin.org', port=80): Read timed out. (read timeout=5)"}
{'ua': 'Nikto/2.1.6', 'status': 200, 'server': 'gunicorn/19.9.0', 'length': 9591}
{'ua': 'python-requests/2.x', 'status': 200, 'server': 'gunicorn/19.9.0', 'length': 9591}

when I added Referer: http://evil.example/:
scanme and example still the same
httpbin acted randomly, sometimes it cut out sqlmap, curl, python-requests and sometimes Nikto

i did not try this with any other sites that i scraped on before, because they did not have written approval about it


Reflection
I observed several headers, their usefullness depends on what I am planning to do. Server header showed me the server software and its versions which could come in handy when looking for an attack entry point. Some of the versions could be obsolete or not be updated and have vulnerabilities in them. Status is important as well, the code tells the current state of the website. Changing length header could mean there is happening something in the background depending on how I modify the requests. With user agent header attacked can act as they use a different user-agent they in fact do not use. They could try to trick the server into thinking they are someone else.

The websites had their difference. Out of the provided ones only scanme.nmap.org had a form for an user query. I did not find any more forms. Headers and titles typically reflected the purpose of the websites, so they were of course different. Keywords were found in some of them, depending if the website provided any kind of login and user account functions. Jsonplaceholder had five error keywords mentioned and one login.

The defensive use of this information would be removing or genericizing server header as I think that is one of the most crucial information that could potential attacker leverage. There definitely different ways attacker could find out server software and its version but hiding/genericizing it would not just blutantly give it away.

Some of these reconnaissance techniques namely probing are illegal when performed unathorized. Web scraping is not inherently illegal, but it can violate terms of services. Check alway needs to be conducted beforehand so the person conducting the reconnaissance is familiar with what they can and cannot do. 