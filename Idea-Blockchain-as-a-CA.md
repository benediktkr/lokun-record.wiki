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

# NameChain - Outline of my idea

In the bitcoin blockchain, the majority rules (and thats why the bitcoin community has on a few occasions gotten scared when a mining pool suddenly has reached almost 50% of all mining power). That is, to convince other clients on the network that you have a certain Satoshi, a majority of the participants in the network have to agree on that. 

I want to build on both the first-trust model seen in SSH and the web-of-trust in GPG. In a distributed blockchain. 

The blockchain for SSL certs could have a key-value store, where the DNS name is the key and the value is the fingerprint of the certificate. 

Idea from SSH: When a client first connects to a HTTPS server (say `example.com`), it checks the blockchain. If it can't find a match, it will insert the dns name and fingerprint it saw (and implicitly trust the server). This would be the "mining" part that creates new blocks. The node is basically inserting a statement into the blockchain that it saw a certain URL/IP with a given fingerprint. 

Idea from GPG: Participants in the network can sign this statement if they see the same fingerprint that is stored in the blockchain. This is not a web-of-trust, but it sort of represents the idea that "i testify that I checked that this person is who they claimed to be/this dns name has the fingerprint others claimed it has". Those two are equivalent in the sense that a key or address has the property it claims to have (in the case of GPG: they key is controlled by the person it is named after. In this idea: the HTTPS server has the same fingerprint that the blockchain claims it has). So not the same, but similar ideas. 

When the next client connects to `example.com`, it sees the fingerprint "mined" by the first connecting client. If it matches, it will trust the fingerprint. 

Here is a problem: what if the second client gets a non-matching certificate? Or more generally, should the majority that has "seen" the certificate rule, or should it be decided based on if the block containing this fingerprint has propagated to a majority of the participants in the network. I think that the majority should be based on who has "seen" the fingerprint. 

## Protocol outline

### Mining and blocks

When a new HTTPS server enters the internet, it does not submit the fingerprint to the blockchain itself. Instead, that task would be done by the visiting client. 

New blocks would be formed when new addresses and their SSL fingerprints are added. 

This is probably infeaseble, but an idea would be to keep the number of visits a certain address has gotten in the blockchain. That would give a metric for the "age" of the fingerprint. Another "age" for the fingerprint can simply be the block depth it was submitted at.

### Differences in usage from Bitcoin blockchain

The bitcoin blockchain was designed around the idea of moving some sort of value between addresses. The fingerprints of SSL certs are not values and they most certainly are not meant to move around. Is this difference too fundamental for the blockchain to be relevant?

### Proof-of-work and difficulty

Full nodes in the network should of course validate the blocks, just like in bitcoin. But in bitcoin, we have proof-of-work. We don't have it here, since there is no work being done. However, instead of validating the proof-of-work when a new block is formed, nodes would check the fingerprints of the dns names in the new block. The block will not be valid unless the majority agrees about them. This prevents the inclusion of false statements. 

Maybe it would also be beneficial for full nodes to randomly validate addresses stored in the blockchain. 

The difficulty can be used to determine the likelihood that a given node will validate a fingerprint in the blockchain. Theoretically, this would prevent servers from being DOSed after entering the blockchain, since the servers would get roughly the same number of hits regardless of the number of participants in the network. 

## Problems with the approach

This approach shares the same problems as all other blockchain. The biggest problem being their sheer size (if the see any usage), so it would be infeaseble to use this sort of technique on embedded or mobile devices. But Bitcoin has a huge potential for mobile payments, but the mobile clients are not full nodes. This idea could utilize similar approaches to work on mobile and embedded devices. 

### Questions 

Some questions I have:

 1. What happens when a server needs to replace it's certs for whatever reason?
 2. Is Namecoin relevant?

## Potential attack vectors

Denial of Service (of HTTPS servers): a bored adversary could monitor the blockchain for new addresses and DOS them with a botnet. 

????

# Similar work

EFF SSL Observatory: https://www.eff.org/observatory

They keep track off ssl certs out thefe and what clients see

# References
[0]: https://pthree.org/2013/05/30/openssh-keys-and-the-drunken-bishop/
[1]: https://wiki.debian.org/Keysigning
[2]: https://evil32.com/
[3]: http://www.thoughtcrime.org/software/sslstrip/
[4]: https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/included/
[5]: https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/policy/