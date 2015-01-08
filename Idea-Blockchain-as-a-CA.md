# Idea

The CA system is flawed by design. But trust is still needed to connect to an assymetrically encrypted endpoint. 

I think it is possible to model this trust with the Blockchain from Bitcoin. 

# Other designs

Of course, HTTPS/SSL isn't the only instance of this problem. A few other protocols have use different approaches to attempt to solve this problem.

## SSH

SSH uses trust-on-first-use. The first time you connect to a server, you are presented with the fingerprint of the SSH keys. You are then supposed to use an alternative channel to verify the fingerprint. 

```
$ ssh example.com
The authenticity of host 'example.com (10.0.0.1)' can't be established.
RSA key fingerprint is d4:d3:fd:ca:c4:d3:e9:94:97:cc:52:21:3b:e4:ba:e9.
Are you sure you want to continue connecting (yes/no)?
``` 

The OpenSSH implementation of the SSH protocol also supports something called "randomart" for a visual fingerprint of the keys, which is easier to recognize [0]. The algorithm used is dubbed "The Drunken Bishop" and looks like this

```
The authenticity of host 'example.com (10.0.0.1)' can't be established.
RSA key fingerprint is d4:d3:fd:ca:c4:d3:e9:94:97:cc:52:21:3b:e4:ba:e9.
+--[ RSA 2048]----+
|             o . |
|         . .o.o .|
|        . o .+.. |
|       .   ...=o+|
|        S  . .+B+|
|            oo+o.|
|           o  o. |
|          .      |
|           E     |
+-----------------+
Are you sure you want to continue connecting (yes/no)?
```

## GPG/PGP

GPG (Gnu Privacy Guard) is a free implementation of the PGP (Pretty Good Privacy) protocol and program. Today, it is mostly used to sign and/or encrypt emails and is pretty widely supported. It can be considered the de-facto way to encrypt or sign emails. 

If you receive a signed email, the signature is mostly useless unless you can verify that it was signed by the person it claims to come from. To achieve this, GPG uses a web of trust. People can sign each others keys (after proving their identities to each other[1]) and then upload them to so-called keyservers. Key-signing parties are frequently held, where participants can submit their keys for signing and sign the keys for others. The keyservers are repositories of public keys. The keyservers are almost decentralized, as they syncronize with each other. 

This system is based on a good idea, but it's execution is poor. It's relatively trivial to generate a GPG key with a colliding ID and upload to keysevers[2]. An unknowing client might retrieve the "faked" key and trust it. 

## HTTPS/SSL

SSL ceriticates in SSL rely on centralized Certificate Authorities (CA) to verify the ownership of domains and sign the keys. This approach has a number of problems:

 * Browsers emit visually loud and scary-looking messages when it encounters a certificate it cannot validate. This includes self-signed certificates. 
 * There are a number of possible ways to defeat the scary-looking messages on browsers. It is possible to MITM a victims computer and strip away the SSL layer[3], insert a padlock favicon and a number of other approaches. The problem here originates from the fact that the software relies on user feedback. 
 * Browsers and operating systems come pre-installed with a list of certificates to trust. Some certificates only exist in some browsers. Different vendors have different audit processes (some are closed). [I think I read sometime that there was found a certificate in firefox (?) that nobody knew where it came from]. 
 * Adoption of new CA certs is slow, it is requires software to update these hardcoded lists. 

# Using the blockchain

A rough outline of my idea:

1. In the bitcoin blockchain, the majority rules (and thats why the bitcoin community has on a few occasions gotten scared when a mining pool suddenly has reached almost 50% of all mining power). That is, to convince other clients on the network that you have a certain Satoshi, a majority of the participants in the network have to agree on that. 
2. I want to build on both the first-trust model seen in SSH and the web-of-trust in GPG. 
3. The blockchain for SSL certs could have a key-value store, where the DNS name is the key and the value is the fingerprint of the certificate. 
4. Idea from SSH: When a client first connects to a HTTPS server (say `example.com`), it checks the blockchain. If it can't find a match, it will insert the dns name and fingerprint it saw (and implicitly trust the server). This would be the "mining" part that creates new blocks. 
5. When the next client connects to `example.com`, it sees the fingerprint "mined" by the first connecting client. If it matches, it will trust the fingerprint. 
6. Here is a problem: what if the second client gets a non-matching certificate? Or more generally, should the majority that has "seen" the certificate rule, or should it be decided based on if the block containing this fingerprint has propagated to a majority of the participants in the network. I think that the majority should be based on who has "seen" the fingerprint. 

# References
[0]: https://pthree.org/2013/05/30/openssh-keys-and-the-drunken-bishop/
[1]: https://wiki.debian.org/Keysigning
[2]: https://evil32.com/
[3]: http://www.thoughtcrime.org/software/sslstrip/
[4]: https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/included/
[5]: https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/policy/