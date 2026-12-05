---
date: "2026-12-05T15:30:00-05:00"
title: "COSE-MB: Encrypted Messaging for Microblogging Platforms"
---

I'm always sceptical of encrypted messaging apps. However well-intentioned and audited by 3rd-parties, too often there's just one implementation of the messaging client, and it just so happens to be the flagship one shipped on closed-sourced app stores. Some logic, like message deletion, may also depend on the well-behaviour of the messaging server, which just so happens is also hosted by the same people that defined the protocol *and* shipped the *de-facto* standard client.

It is true that some level of privacy and "working around government-imposed firewalls" involves clever server-side work. But I remain skeptical of those (nearly) single-vendor encrypted messaging stacks. Especially for larger corporations, like Apple or Meta, that can be pressured by large governments. While for smaller non-profit groups, you only need one supply-chain attack and a little bit of server-side backdoor to defeat the whole "encrypted, secure and private" edifice.

### PGP and Emails

I used to be a fan of PGP. While it can encrypt or sign any file or text message, I liked how it could be "ASCII armored" into plain text, making it easy to transport over email. With its open specifications ([RFC 1991](https://www.rfc-editor.org/info/rfc1991/)) eventually established as OpenPGP ([RFC 2440](https://www.rfc-editor.org/info/rfc2440/)), and its primary open-source implementation, [GnuPG](https://gnupg.org/), it became a sort of de-facto standard for file and message signature and encryption.

The problem is, it kind of sucks. Its whole system of key exchange and trust levels is just far too complex for most people, myself included. The tools, even more recent GUI ones (for example [Kleopatra](https://apps.kde.org/kleopatra/)), still end up being too complex to use. Even the simplest of use cases, encrypting a file with a password, is somehow difficult.

The truth is that if the security thing is not dead easy, people don't bother. Even if OpenPGP was available for email for decades now, everybody still sends plain text emails. Security is seen as a transport thing, not a client-side thing.

### S/MIME

On a quick aside, in the late 90s, there also was S/MIME, as in "secure MIME" encrypted and signed emails, that was natively supported by the most popular email clients. It built atop of X.509, with the difference that the certificate is for an email address rather than a host name. If fact, some email clients like Apple's NeXT Step based Mail.app, still support it in some form or another.

If you think that PGP had low adoption rate due to its barrier of entry, imagine if you had to *buy* your own email certificate, the same way you would buy an HTTPS SSL certificate. Yeah, not free, needs email client that supports it, nobody's going to bother. To this day it remains a niche enterprise thing.

But that also raises an uncomfortable truth about 2020s messaging: Most of it isn't done by email. It's social networks, text-messaging-like, [microblogging](https://en.wikipedia.org/wiki/Microblogging) and so on. S/MIME's and OpenPGP's formats are just too large and inconvenient for anything but file transfer and email.

### JOSE

A more modern take of encrypting and signing things is JOSE, a collection of specifications built atop [JSON Web Tokens](https://www.rfc-editor.org/info/rfc7519/): [JWK](https://www.rfc-editor.org/info/rfc7517/) for representing keys, [JWS](https://www.rfc-editor.org/info/rfc7515/) for signatures, [JWE](https://www.rfc-editor.org/info/rfc7516/) for encryption, and [JWA](https://www.rfc-editor.org/info/rfc7518/) to catalogue the various algorithms. It became popular mostly through its use as part of [OpenID Connect](https://en.wikipedia.org/wiki/OpenID), which would let a client software transport a signed JSON Web Token (JWS) which would contain authentication "claims" signed in a way that anybody that verify.

If you were to use JWE and JWS outside of the context of OpenID, you'll find that they are much more convenient to use for encrypting or signing small pieces for data than OpenPGP or S/MIME. The standards are far more modern, JSON is convenient to parse and it has better library support. OpenID Connect focuses on JWS, so for encryption library support is more limited, but even then library support is far more available than OpenPGP.

So, I had this initial idea: What if, using some "underlying transport", two parties exchanged JWK public keys, encrypted and signed messages wih JWS and JWE, and sent those as plain text, possibly broken up into smaller fragments to fit in message size limitations?

Looking at the message size limitations of X (280 characters) and Bluesky (300), JWE plus JWS would work, but even the simplest "hello world" message would take 4-5 messages each to transfer. Maybe if we used a binary format rather than JSON the messages would be smaller?

### COSE

I was always a bit of a fan of [CBOR](https://datatracker.ietf.org/doc/rfc8949/). Instead of being simply "binary JSON" like [MessagePack](https://msgpack.org/), it is closer to [ASN.1](https://en.wikipedia.org/wiki/ASN.1), but far more modern. It strikes a good balance between compactness, ease of serialization or parsing, support for common computing structures, and extensibility. It avoid supporting too many structures like [YAML](https://yaml.org/), requiring a pre-defined schema to parse like [Protocol Buffers](https://protobuf.dev/), or having too much ambiguity like JSON ("[Parsing JSON is a Minefield](https://seriot.ch/security/parsing_json.html)").

So I was pleasantly surprised to learn that there is such a thing as [COSE](https://datatracker.ietf.org/doc/rfc9052/), a sort of "JOSE but with CBOR instead of JSON". To be fair, COSE is more a generic set of data structures that can be used for cryptography and how to use them, and it diverges quite a lot from JOSE. It also has quite fewer libraries than JOSE, though implementing some of its structures from scratch seems easier than JOSE since it doesn't have all of the implementation bloat related to OpenID.

### COSE-MB Idea

So, back to my idea: Key exchange and signed + encrypted messages in COSE, encoded in plain text and split into smaller fragments. If we pick algorithms with smaller byte sizes for their keys, like P-256, the result should be quite small. (More about P-256 later, which in hindsight isn't much future-proof.)

With some minimal headers, the results are quite reasonable. A public key would look like this (hard-wrapper at 80 characters for clarity):

```
C1;S=k1;;ogBYS6QBAiABIVggsKUDQ8eKZnAnwgERnO2B1-ehHjmzlQntgcE9h0B4Ea0iWCBAW_372-w
VGoDbzWSvTKwCmhCIR6Ri_BRIrgwe-2hfHQEB
```

An encrypted "Hello, world!" message would then look like this, which is below Bluesky's 300 characters limit:

```
C1;;ogBYv9hghEOhAQOhBUwCVYGJBPtK5Sr5EMJYdK5i69j2h3IyZxwFXh6-JhN2wYVrqrHGSIHwD9nS
NvV74K-Q2wYejk4bTKR_zF46Ts62zx0VQe_RjLgwIin-TMhHRcAcIZAfZ5z0Hy8dEizgESx6XPUdnIqa
2sloKyQiz_nMPOPd-rpbvQDZLRMwGZv-UxLhgYNAogE4GCCkAQIgASFYIO2dE7_SfTf7MCYk6Lr5rk95
czCt7McHqQucv2aMX6zOIvRAAQI
```

There are other encodings like [Z85](https://rfc.zeromq.org/spec/32/) and [Base2048](https://github.com/qntm/base2048) that produce smaller "character" sizes, and while they seem to work well with X and Bluesky, base64 remains safer.

### Prototyping

So I built a prototype in GitHub: [benad/cose-mb-proto](https://github.com/benad/cose-mb-proto). The specs, "COSE for Microblogging" currently uses CBOR payload, COSE_Sign1, COSE_Encrypt with Ephemeral P-256 and IV, HKDF with SHA-256 and encryption with AES 256 GCM. To avoid the mess of writing a supported client for each microblogging platform, the prototype expects the user to copy-paste the message fragments from and to whatever is the messaging platform of their choice.

Apart for my custom header format, the whole stack is built on well-documented standards and should be straightforward to implement safely. In fact, a test of sorts of how easy it is to implement was measured in the cost of doing so with an AI coding agent. From my experience, it should cost less than $20 USD to implement a full client, maybe a lot less if you restrict yourself to CLI only.

### The Crypto Panic

By the time I was kind of ready to finish writing this post, everybody's panicking about "non-post-quantum-ready" cryptographic algorithms, especially P-256. Moving to P-384 for signatures would add 32 bytes, but if we're paranoid, moving to ML-DSA would add 2 to 4 KB per message. To avoid that, instead of using ephemeral keys per message, an initial largely-sized signed GCM "seed" could be sent from the sender to the recipient to be used with AES-GCM for the next "N" messages in a chat, or something like that.

I still think the original idea is good: Use well-documented modern standards, don't assume anything about the "transport" and prefer binary up to just before encoding. It's just that maybe using message encodings like images (a grid of QR codes, for example) might work better that plain text when doing the initial key and secret exchange.

And even if the idea becomes too impractical in this new landscape for cryptography, at least I can learn things from the code generated by GitHub Copilot regarding modern web development I wasn't familiar with: [TypeScript](https://www.typescriptlang.org/), [Deno](https://deno.com/) and using [Playwright](https://playwright.dev/) to test in multiple web browser engines.