# PERFORMANCE EVALUATION

We used **Apache Benchmark (AB)** to perform stress test on our application. The purpose of doing stress testing is to ensure that our application does not behave unexpectedly under heavy load.

We created two scenarios for the stress test:

1. **Only 1 user is using the application.** The user repeatedly access a certain page in the application, within a time span of 20 seconds.
2. **3 users are using the application simultaneously.** All 3 users repeatedly access the same page in the application, within a time span of 20 seconds. We chose 3 as the number of users to test as the estimated number of module admins in SoC is 3.

To simulate the scenarios, we use AB to generate multiple requests to our application on Heroku. A typical command used to generate the requests look like the following:

```
ab -t 20 -c <number of users> -k -l -H "Accept-Encoding: gzip, deflate" 
-H "Cookie: user=<user ID>; session_id=<session ID>” <URL>
```

Some notes on the AB command parameters:
* `-t 20` specifies the duration of the stress test as 20 seconds
* `-c <number of users>` specify the number of clients that will be sending requests to the server concurrently. For the 2 scenarios, the number of users will be 1 and 3 respectively.
* `-k` enables the HTTP KeepAlive feature, i.e., perform multiple requests within one HTTP session
* `-l` tells AB to not report errors if the length of the responses is not constant (since our application’s pages are dynamic)
* `-H “Accept-Encoding: gzip, deflate"` is used to compress the HTML output
* `-H “Cookie: user=<user ID>; session_id=<session ID>"` is used for accessing pages beyond login page

## First Stress Test

The results of the first stress test are shown below:

**Scenario 1 (One user)**

| Page URL                | Completed requests | Failed requests | Average time per request (ms) |
| :----------------------:|:------------------:| :--------------:|:-------------------------:|
| /login                  | 19                 | 0               |   1061.199                |
| /                       | 12                 | 0               |   1397.671                |
| /viewModule?code=CS1010 | 12                 | 0               |   1383.443                |
| /modifiedModules        | 10                 | 0               |   1515.737                |
| /modules                | 4                  | 0               |   3973.733                |
| /oversubscribedModules  | 6                  | 0               |   2341.968                |
| /moduleMountingFixed    | 7                  | 0               |   2553.729                |
| /overlappingModules     | 6                  | 0               |   6887.950                |
| /nonOverlappingModules  | 5                  | 0               |   8962.513                |
| /moduleTakenPriorToOthers?aysem=AY+16%2F17+Sem+2  | 3                  | 0               |   4220.589                |
|**Average time per request (Overall):**|      |                 |**3429.853**               |

For Scenario 1, the stress test passed with 0 failed requests. It can be seen that pages that retrieves larger amount of data from the database (e.g. ‘Overlapping Modules’ and ‘Modules Taken Prior To Others’) take a longer time to load, thus fewer requests are completed. However, pages with little or no database retrieval (e.g. the login page and home page) are processed very quickly. The overall average time taken to load a page is 3429.853 ms (3.43 seconds), which meets our non-functional requirement of completing each user request in less than 5 seconds.

**Scenario 2 (Three users)**

| Page URL                | Completed requests | Failed requests | Average time per request (ms) |
| :----------------------:|:------------------:| :--------------:|:-------------------------:|
| /login                  | 49                 | 0               |   1576.482                |
| /                       | 52                 | 0               |   1392.202                |
| /viewModule?code=CS1010 | 31                 | 8               |   1794.003                |
| /modifiedModules        | 13                 | 9               |   3197.940                |
| /modules                | 0                  | 55              |   1180.604                |

* **Other pages are not tested due to application crashing repeatedly**

In Scenario 2, the application crashed when testing the ‘Module Information’ page (‘/modules’). We tested the scenario a few more times, but the application always crash at either ‘Modified Modules’ or ‘Module Information’. It is noteworthy that these 2 pages fetch a significantly larger amount of data than the pages that did not crash. 

Examination of the heroku logs revealed that internal errors raised by the Postgres database is the main cause of the application crashes. Our hypothesis was that the postgres database is unable to handle multiple concurrent requests effectively, especially when a large amount of data is retrieved from the database. 

## Improvement

We reviewed the database functions in our application’s database handler (database.py), and discovered that some of the functions, particularly those that are retrieving data from database, are not implemented to catch potential database errors.

To resolve this, try-except blocks are added to all data-retrieval functions to ensure that any error returned by Postgres can be caught. When an error is caught, the database handler is made to wait 1 second before re-attempting. The handler will keep attempting as long as the query keeps failing. In the extreme case where the maximum number of attempts is exceeded, the application will then abandon the request and redirect the user to the home page. 

## Second Stress Test

A second stress test is conducted after the necessary improvements have been made. The results of the second stress test are shown below:

**Scenario 1 (One user)**

| Page URL                | Completed requests | Failed requests | Average time per request (ms) |
| :----------------------:|:------------------:| :--------------:|:-------------------------:|
| /login                  | 18                 | 0               |   1112.213                |
| /                       | 20                 | 0               |   1017.178                |
| /viewModule?code=CS1010 | 15                 | 0               |   1343.478                |
| /modifiedModules        | 11                 | 0               |   1852.223                |
| /modules                | 12                 | 0               |   1737.894                |
| /oversubscribedModules  | 6                  | 0               |   3336.761                |
| /moduleMountingFixed    | 8                  | 0               |   2634.105                |
| /overlappingModules     | 8                  | 0               |   2634.459                |
| /nonOverlappingModules  | 7                  | 0               |   2931.852                |
| /moduleTakenPriorToOthers?aysem=AY+16%2F17+Sem+2  | 4                  | 0               |   5518.507                |
|**Average time per request (Overall):**|      |                 |**2411.867**               |

Once again, Scenario 1 passed with 0 failed requests.

**Scenario 2 (Three users)**

| Page URL                | Completed requests | Failed requests | Average time per request (ms) |
| :----------------------:|:------------------:| :--------------:|:-------------------------:|
| /login                  | 55                 | 0               |   1127.885                |
| /                       | 57                 | 0               |   1064.374                |
| /viewModule?code=CS1010 | 53                 | 0               |   1133.292                |
| /modifiedModules        | 24                 | 2               |   2855.831                |
| /modules                | 28                 | 0               |   2230.916                |
| /oversubscribedModules  | 37                 | 0               |   1643.361                |
| /moduleMountingFixed    | 23                 | 0               |   2667.353                |
| /overlappingModules     | 18                 | 0               |   3407.880                |
| /nonOverlappingModules  | 17                 | 0               |   3841.234                |
| /moduleTakenPriorToOthers?aysem=AY+16%2F17+Sem+2  | 9                  | 0               |   7525.053                |
|**Average time per request (Overall):**|      |                 |**2749.717**               |

Scenario 2 no longer causes the application to crash. All requests sent to the server were successful, with the exception of 2 requests to ‘Modified Modules’ page. Heroku log shows that the 2 requests returned a 303 response, meaning that the user is redirected to the home page after too many unsuccessful attempts.

Overall, the result shows that after refinements have been made to the database functions, the application is able to remain stable under high traffic conditions. The overall average time per request remains under 5 seconds, even when multiple requests are processed concurrently. Thus, we consider Scenario 2 to have passed the stress test.