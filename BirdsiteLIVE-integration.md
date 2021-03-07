# BirdsiteLIVE integration 

(available since 1.1.0)

## Twitter bridge 

[BirdsiteLIVE](https://github.com/NicolasConstant/BirdsiteLive) is a Twitter to ActivityPub bridge, but Sengi can support any other service as long as `@twitter_handle@instance.tld` returns the related twitter account. 

We strongly encourage that whatever solution you choose, you auto-host your own instance for privacy reasons.

## Setup the instance 

You got a twitter bridge instance? Now go in the settings and activate the functionality:

![activate bridge](https://raw.githubusercontent.com/NicolasConstant/sengi/master/docs/images/tuto_bridge_2.png)

And provide the instance's name. 

## Using the integration 

Any search in Sengi using the following patterns: 
* `@handle@twitter.com`
* `https://twitter.com/handle`
* `https://twitter.com/handle/statuses/456xxxx` 

will search for `@handle@instance.tld` and therefore will provide a relay account. 
