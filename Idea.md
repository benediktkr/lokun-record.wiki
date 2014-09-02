# Why

The problem with trusting a VPN provider (or anyone at that) is that you have to trust that they are actually doing what they say they are are doing. 

Open source is only a half-measure in this, as they could be lying and running something entierly different. They may say that they do not log, and their code shows that, but in reality they may be running software that logs. 

I want to know if there is a way to prevent this. I want to try to make a system that can prove to any user that it is indeed running the open source code. I dont know if this is possible, but I have some ideas I want to explore. 

# The idea

I will be focusing on the domain of a RESTful api and the dynamic languge Python, because that is what `lokun-record` is and it's easy to work with this idea within those paramters. A dynamic language that isn't compiled makes for a simpler reasonsing, I think. 

The end goal is a `HTTP GET` goal, with a challenge that returns a response that can be verified with a local clone of the code. This should prove the following things

 1. The software being run (in this case, the `.py` files) are as they are shown on github
 2. No additional files are being run
 
I belive that the first requirement will be the "easy" part and I haven't given a lot of thought to requirement 2 yet. 

## First steps towards a proof algorithm

## Ideas that do not work

 1. The API call `GET /proof` inputs a parameter `challenge`. 
 2. Concat the contents of all `.py` files in the source tree.
 3. Aggregate the hash of all of those files and the `challange` and return it to the user

This doesn't work, as it doesn't proove that the files are actually running, you just need to keep the files on the server and modify your `/proof` call to use them.

