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


 **WF.step.3)**
* using Regular Expression Extractor is one of the fastest way of getting data from a webpage
* you can use a different method if it's easier
* you can use https://regex101.com/ to create the Regular Expression for a specific data to be extracted
* data is saved in an array in JMeter
* an array in JMeter is addressed like this:  ${a_1}, ${a_2}, ${a_3}, so using "_" is a way of specifying the index from the array
* you cannot use construct ${a_${i}} if you want to address dynamically different index from the array, but the way you can address it is to use __V function
* you can address ${__V(a_${i})} this way if ${i}==5, then you are actually addressing ${a_5}; so first it's evaluated the ${i} variable and after that it simply address the index from that specific array
* you can validate the values returned during the run using Debug Sampler and View Results Tree listener. In the View Results Tree look for Debug Sampler and click on it. Go to Results and find the variable you are looking for. The important thing is to have the Debug Sampler after that step where you are getting the data in the array. 
* not all expression from regex101 is working same way in JMeter, therefore you need to revalidate the expression in JMeter (in View Results Tree on the Response of a specific controller tick the checkbox: RegEx and then just write the regEx in the Find input text area)
* feel free to use Dummy Sampler ; this is not added by default in JMeter so you need to install it through [Plugins Manager](https://jmeter-plugins.org/get/). Download it and copy it to JMeter folder /ext/lib/, then restart the JMeter GUI 

> *  ## Special [[settings](https://github.com/sebiboga/shaqo_doon_crawlers/wiki/Settings)] for JMeter tool
