Welcome to the shaqo_doon_crawlers wiki!


See the Project : [here](https://github.com/sebiboga/shaqo_doon_crawlers/projects/1)

> ## About crawler
1. manually find the CAREER page for each company
2. investigate if the open positions are presented in response for that page or there's an AJAX call to a specific feed that return jobs
3. check the method used : GET or POST

> ## About scrapper

 * The process of getting some data from a webpage is called scraper.
 * we are going to scrape some data related to jobs from company's webpages
 * data we are interested in are:
1. title of the open position
2. company
3. city
4. country
5. link to original job offer detail   

> ## How to create a scrapper in JMeter?
 * WORKFLOW 
   1. set the ${company} variable's value to a unique key corresponding to the company you are about to get the open positions
   2. using a HTTP REQUEST, get the page with open position
   3. using RegEx, split the data in corresponding array 
   4. using the API to insert in shaqo doon database, use HTTP REQUEST sampler with POST method and send the data grabbed at previous step
Special notes:
* you can use Debug Sampler when developing the JMeter script
* you can use View Results tree to see everything is working fine
* once script is working do not forget to push the script in this repository (use SourceTree app to make this easy)
* from time to time you need to review the script because webpages are continuously changing


 **WF.step.1)**

* you can set the ${company} value using Test Plan section if you want
* you can use User Defined Variables to set the value for ${company}
* Value for ${company} need to be unique within the whole database, therefore you can use the name of the company but don't use spaces
 

 **WF.step.2)**
* use HTTP REQUEST sampler and get the data in JMeter 
* do not forget about parameters you need to send along with the URL; maybe query string is needed or a specific payload
* do not forget about HTTP Headers needed for this specific call
* please be aware of the fact that in JMeter javascript is not ran, therefore one check is to be sure what you have in Browser (Chrome, Firefox, IE) you also have in JMeter


> *  ## Special [[settings](https://github.com/sebiboga/shaqo_doon_crawlers/wiki/Settings)] for JMeter tool
