##Background##

FST publishes information using the [ATOM standard](https://tools.ietf.org/html/rfc4287) for newsfeeds. 

This document describes the use of ATOM feeds to publish Swedish legal information as Open Data. (text in Swedish):

http://dev.lagrummet.se/dokumentation/system/atom-insamling.pdf

##Notes about the current implementation##

###Complete feeds###
FST currently only publishes **complete** ATOM feeds. Every time the feed is updated it reflects the current state of all documents in the dataset. 

Consumers/aggregators of the feed who need to keep track of deleted documents are responsible for comparing with previous versions of the feed.

###Conditional GET is not supported###

Reading the feed multiple times returns the complete feed every time. 

A conditional GET is an HTTP GET request that may return an HTTP 304 response (instead of HTTP 200). An HTTP 304 response indicates that the resource has not been modified since the previous GET, and so the resource is not returned to the client in such a response. See RFC 7232 for details.

Support for conditonal GET is an open issue but it is currently not implemented. 


###W3C Atom feed validation - known warnings###

Publishing via FST should always produce valid Atom feeds. This can be verified using the [W3C feed validation service](https://validator.w3.org/feed/). Use this service to check if your feeds are correct.

There should never be errors. However, some warnings may occur.   

#### There will always be two warnings: "Use of unknown namespace" ####

These warnings can can safely be ignored. They occur because the validation service doesn't recognize two declarations of older extensions to the ATOM standard. FST currently doesn't use them and they may be removed in coming versions.

#### There may be a warning: "Relative href value on self link: /feed/" ####

For demo installations, this can safely be ignored. 

This happens if there is no URL specifying where the feed is published inside the feed itself. This is very valuable information for users of a live public feed. 

For production use, the file "fst/fst_web/templates/atomfeed.xml" should be configured to return a valid URL. However, note that this may have security implications. You should choose this URL with care.