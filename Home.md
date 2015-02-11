#scraping a google group in Ruby
The content of a Google group is rendered in JavaScript in the browser, so initial attempts to use Mechanize met with failure: although we could log in, we only saw a series of navigation links and none of the actual group content. This is similar to the experience of this blogger which I found when doing initial research for the project: 

Because of this we thought we should try using a browser driver like Selenium (rather than the simple web requests made by Mechanize).

##Logging In
Using Selenium, logging into a closed/private Google Group is straightforward and is a matter of finding the Username and Password input boxes, entering the right credentials and pressing Login.

##Getting a List of All Topics
Because of the in-browser rendering of the content, we had to scroll right to the bottom of the 'Threads List' page in order to ensure it had all been rendered, and then grab every `<a>` element, filtering this array for the elements with "#!topic/" in the href:

`if !topic.nil? and !topic.attribute(:href).nil? and topic.attribute(:href).include? "#!topic/"`

##Getting content of a single topic
* navigate to the topic
* click on the message snippets to expand them
* get the message ID
* get the raw message for each message ID
* append the whole lot to a hash:
`  { title:,                                                        #title of the topic
     url:,                                                          #url of the topic
     thread_id,                                                     #google groups thread id for that topic
     messages = [ { 1st_message_id:, 1st_message_raw_email: } ,     #capture 1st message
                  { 2nd_message_id:, 2nd_message_raw_email: } ,     #capture 2nd message
                  ...                                               #capture rest of messages in same way
                ]
   }

##HTML Element Class Names in Google Groups
The content of a Google Group seems to be obfuscated - so the element class names are meaningless:

####message snippets (click on them to expand messages)
find_elements(:class, 'GFP-UI5CCLB')

####elements with name of author
find_elements(:class, 'GFP-UI5CA1B')

####elements with content of post
find_elements(:class, 'GFP-UI5CCKB')

#Scraping A Google Group into Discourse
There is some initial information here https://meta.discourse.org/t/import-from-google-groups-to-discourse/7307/2 but no gold standard solution as yet. I aim to make our Google Group Scraping code suitable for reuse for scraping other projects.





