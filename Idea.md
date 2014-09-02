# Why

The problem with trusting a VPN provider (or anyone at that) is that you have to trust that they are actually doing what they say they are are doing. 

Open source is only a half-measure in this, as they could be lying and running something entierly different. They may say that they do not log, and their code shows that, but in reality they may be running software that logs. 

I want to know if there is a way to prevent this. I want to try to make a system that can prove to any user that it is indeed running the open source code. I dont know if this is possible, but I have some ideas I want to explore. 

# The idea

I will be focusing on the domain of a RESTful api and the dynamic languge Python, because that is what `lokun-record` is and it's easy to work with this idea within those paramters. A dynamic language that isn't compiled makes for a simpler reasonsing, I think. 

The end goal is a `HTTP GET` resource, with a challenge that returns a response that can be verified with a local clone of the code. This should prove the following things

 1. The software being run (in this case, the `.py` files) are as they are shown on github
 2. No additional files are being run
 
I belive that the first requirement will be the "easy" part and I haven't given a lot of thought to requirement 2 yet. 

## First steps towards a proof algorithm

## Ideas that do not work

 1. The API call `GET /proof` inputs a parameter `challenge`. 
 2. Concat the contents of all `.py` files in the source tree.
 3. Aggregate the hash of all of those files and the `challange` and return it to the user

This doesn't work, as it doesn't proove that the files are actually running, you just need to keep the files on the server and modify your `/proof` call to use them.

## Ideas that may work

As we saw in the example before, if the contents of the files are known beforehand, the server can just keep a copy of the "good" files and modify the proof-call to be evil. This means that the entire contents of the files cannot be known beforehand, which means that the challenge has to be written to the `.py` file. We would have to add userdata to our source code files. On runtime. Yikes. 

That means that the algorithm has to work something like this. 

 1. The API call `GET /proof` inputs a parameter `challenge`. 
 2. The `challenge` is then added to the `.py` that calculates the challenge. 
 3. The contents of all `.py` files are concatted 
 4. An aggregate hash is calculated and returned to use user. 

This means that the server has prooved that the file that was edited, is being run on the sever and it contains the same data as the user expected (given that it verifies). 

Handling user input is usually bad enough, but I'm proposing **adding user data to a source file**. How can we do this safely? I have some ideas that might (or might not) work:

 1. The actual proof would have to be let up to a file/class that only does this. Lets call it `proover.py`
 2. The file `prover.py` would contain references to the other files that are part of the hash. That way the user knows what files are included in the hash. Drawback: The user doesn't know that these are the files being run. 
 3. The challenge will have to follow a certain format, otherwise it should be denied. For example, maybe it has to be 512-bit long bytestring, Base64 or hex encoded. 
 4. The challenge will be added to the bottom of `proover.py` as a comment. 

This may not work, for some reasons;

 1. The file `prover.py` is the only file that the user can be certain about. Even though it contains references to the other important files, the service provider could be running some entirely different files. He could even have set up his HTTP server to serve `/proof` from somewhere else, a chroot or maybe even an entirely different server. 