# This is the wiki for the SkroutzPseudoAPI created by github.com/Sxvaaze

## FAQ:

**[1] (Why?):** The SkroutzPseudoAPI module is a way to retrieve data from the official skroutz.gr site. Since the official skroutz.gr development team has shut down their official api, and many creative developers that would like to create apps or analyze data from data hosted on that domain have been left with no viable/as-is alternative, I have decided to create this "PseudioAPI" which attempts to imitate the original SkroutzAPI's functionality as much as it humanly can.

**[2] (How?):** You basically only need the download the main.py file, and import it to the file you'd like to make the api call. A demo is given in this repository (app.py) and more info on how it works and it's full potential can be found on sections (2a-2b-2c) of this wiki.

**[2a] (Functionality):** How can we imitate an accurate API call? Well, with python it's rather simple. This PseudoAPI uses the modules "Requests" and "BeautifulSoup" to imitate an HTTP request to the url provided from the API call on your program. If it passes the filter (is a valid skroutz.gr/s/ product) and receives an HTTP 200 OK, then it will execute all the checks on the HTML code to find the data to form a DICTIONARY (see  section 2b for more info) and return it to the API CALLPOINT on your app.

**[2b] (The Dictionary / Data Retrieved):** The PseudoAPI returns an object of class DICT. The structure of this dict and data types depend completely on your flags (see sections 2b-2c for more info). 

# Base data (constant regardless of API call flags)
### Key-Value pairs marked as CONSTANT will be of the same data-type regardless of call flags.

`base_data = { `<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "product_name": String #CONSTANT`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "base_price": String #NOT CONSTANT`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "store_names": None #NOT CONSTANT`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "store_count": String #CONSTANT`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "rating_count": String #CONSTANT`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "rating_score": Float #CONSTANT`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "discussion_count": String #CONSTANT`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "lowest_price": String #NOT CONSTANT`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "max_price": String #NOT CONSTANT`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "is_on_sale": Bool #CONSTANT`<br>`
}`

## The structure without ANY flags (Demo #1 on app.py)
`res1 = {`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "product_name": String`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "base_price": String`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "store_names": None`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "store_count": String`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "rating_count": String`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "rating_score": Float`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "discussion_count": String`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "lowest_price": String`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "max_price": String`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "is_on_sale": Bool`<br>`
}`

## The structure with show_all=True flag regardless of Limit (See section 2c for more info).
`res2 = {`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "product_name": String`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "base_price": List of Floats`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "store_names": List of Strings`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "store_count": String`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "rating_count": String`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "rating_score": Float`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "discussion_count": String`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "lowest_price": Float`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "max_price": Float`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`
        "is_on_sale": Bool`<br>`
}`

## [2c] (Flags): When making a PseudoAPI Call on your app, you can parameterize your request with Kwargs (app.py Demo #2 and Demo #3)
### The flags available in this version are:
(a): show_all=Bool, **(False by default)**. When True base data data from all stores will be returned, when False base data and data from the first store will be returned<br/><br/>
(b): limit=Int, **(64 by default)**. If show_all=True then you can use the limit flag to limit how many stores' data can be returned at once. (Will return base data and data for X first stores).

# [3] (Disclaimers): 
(a) This project was made for future use from anyone who wishes to make an app that requires skroutz.gr product data.<br/><br/>
(b) It's not perfect. And it will probably never be due to the nature of trying to "imitate" a real API.<br/><br/>
(c) If you run into any technical problems please contact me via github. This was not made to disrespect skroutz.gr or any of their partnered developers.<br/><br/>
(d) I do understand that this PseudoAPI is only usable with python, and can not be easily used for things such as websites without web frameworks Django or Flask. But transitioning this work to any other programming language is 10 times harder than just using python as an intermediate for data retrieval and storing the data. (e.g: develop a python app with this module and store everything in a DB. Then, retrieve the data from the DB from your main app with any backend language that supports Database requests.<br/><br/>
(e) I am considering making this a full-on API and to achieve that I am thinking of adding new flags that would allow you to retrieve data from stores, categories, & more but the technical difficulties (risk associated with the nature of the API, see section 2a) are huge drawbacks at the moment.<br/><br/>
**(F) Please, for the love of god, if you're going to use this PseudoAPI for any project that is intended to function more than once: add proper checks/ And DO NOT spaghetti it. This is not a normal API and could break AT ANY MOMENT (only 1 small routine change on the skroutz.gr site from the skroutz developers is enough to COMPLETELY BREAK THIS). If this happens feel free to inform me to patch it, or adapt to it yourself. In any case, please (pinky promise) add proper data checks for the data retrieved using this PseudoAPI.**
