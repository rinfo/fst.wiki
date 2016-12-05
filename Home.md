##Technical background##
FST is a web service for publishing legal documents and associated metadata. It was developed for Swedish Goverment agencies who want to publish important legal documents as Open Data. 

FST is an easy and reusable way to publish Swedish legal documents and up-to-date, high-quality information about them. It was designed to complement existing IT solutions: agency users simply upload existing documents and enter metadata via a simple web interface. This information is automatically transformed to a well-defined structured format and published as a standard newsfeed.

The technical specifications behind FST can be found here: http://dev.lagrummet.se/dokumentation/#specifikationer (text in Swedish). In particular, the rich information model ([begreppsmodellen för svenska rättsinformationspublikationer](http://dev.lagrummet.se/dokumentation/model.pdf)), [use of newsfeeds for publishing](http://dev.lagrummet.se/dokumentation/system/atom-insamling.pdf) and [principles of persistent URI creation](http://dev.lagrummet.se/dokumentation/system/uri-principer.pdf) are the technical foundation of FST. 

_Note! Parts of the non-technical project documentation of [Rättsinformationsprojektet](http://dev.lagrummet.se/dokumentation) may be outdated._

##FST development##


[[Install FST on development machine |Install on development machine]]

[[Install FST on server]]

[User guide (in Swedish)](https://github.com/rinfo/fst/blob/develop/doc/anvandarhandledning_fst.pdf)


FST is implemented using the web framework [Django](https://www.djangoproject.com/), a proven Open Source framework with a strong community and excellent documentation. Working through [this tutorial](https://docs.djangoproject.com/en/1.10/intro/) will help you understand how the code works. In particular, pay attention to the parts about the [Django admin interface](https://docs.djangoproject.com/en/1.10/ref/contrib/admin/).


Anyone with an active interest in FST should fork this project. Here is a Github guide describing how you can [create a copy of a project and keep collaborating with the original](https://guides.github.com/activities/forking/). We also have a small page outlining [[Development practises]]. 

##Licence##

FST is Open Source and published under the MIT license. 


##Deployment and customization##

_Note! The current release of FST does not have detailed documentation for production use._

Here are some pages that may be useful.

[[Atom newsfeed]]

[[Configuration files]]

[[Database administration]]

[Info about domain names and HTTPS](https://github.com/rinfo/fst/wiki/Part-G-Optional-steps-after-installation)
