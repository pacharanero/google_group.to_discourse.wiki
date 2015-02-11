The content of a Google group is rendered in JavaScript in the browser, so initial attempts to use Mechanize met with failure: although we could log in, we only saw a series of navigation links and none of the actual group content. This is similar to the experience of this blogger which I found when doing initial research for the project: 

Because of this we thought we should try using a browser driver like Selenium (rather than the simple web requests made by Mechanize).

##Logging In
Using Selenium, logging into a closed/private Google Group is straightforward and is a matter of finding the Username and Password input boxes, entering the right credentials and pressing Login.

##Getting a List of All Topics
Because of the in-browser rendering of the content, we had to scroll right to the bottom of the 'Threads List' page in order to ensure it had all been rendered, and then grab every `<a>` element, filtering this array for the elements with "#!topic/" in the href:

`if !topic.nil? and !topic.attribute(:href).nil? and topic.attribute(:href).include? "#!topic/"`

I tried a number of methods to make Selenium scroll automagically to the bottom of the page but unfortunately none seemed to work reliably, so I was reduced to asking the user to scroll down manually! If anyone has any gems of advice in this area I'd be very appreciative of working suggestions!

##Getting content of a single topic
* navigate to the topic
* click on the message snippets to expand them
* get the message ID
* get the raw message for each message ID
* append the whole lot to an array of `topic` hashes:

```ruby
topic = { title:,                                      #title of the topic
          url:,                                        #url of the topic
          thread_id:,                                  #google groups thread id for that topic
          messages = [ { message_id:, raw_email: } ,   #capture 1st message
                       { message_id:, raw_email: } ,   #capture 2nd message
                       ...                             #capture rest of messages in same way...
                       ]
        }
```

* convert to JSON for saving and save to local disk

##Parsing all the Cruft
by loading the raw email text into a Mail Gem object, we can easily get hold of:
`mail_object.from` (String of email address of sender)
`mail_object.date` (as DateTime object)

In some cases, Mail can also parse the content of the body and give you a 
`mail_object.text_part`

Which needs to be rendered readable with
`CGI.unescapeHTML(mail_object.text_part.body.to_s)`

In other cases, Mail cannot parse out the text content of the email, so I had to be happy with splitting the raw mail body to get rid of the header as best I could, and take the 2nd part (with the text in)
`CGI.unescapeHTML(mail_object.body.raw_source.split("MIME-Version:").last)`







