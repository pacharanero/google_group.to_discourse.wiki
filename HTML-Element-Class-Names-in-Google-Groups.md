The DOM content of a Google Group seems to be obfuscated - so the element class names are meaningless in English:

these are some Selenium snippets we used to capture certain items:

###message snippets (click on them to expand messages)
find_elements(:class, 'GFP-UI5CCLB')

###elements with name of author
find_elements(:class, 'GFP-UI5CA1B')

###elements with content of post
find_elements(:class, 'GFP-UI5CCKB')

###elements containing date
find_elements(:class, 'GFP-UI5CDKB') (and then use the attribute[:title] for a full length date string)