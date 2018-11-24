# pumax ransomware decryptor

***
**caution: use this guide by your responsibility, it may cause lost your files forever**
**this guide generated for expert users**

this is the guide to decrypt encrypted files by pumax ransomware.

## what is pumax ransomware?

the pumax ransomware (i call it by this name) is a ransomware that pollute windows and start to encrypt the files, and add ".pumax" extension at the end of the file names and add a readme file to directories with this message:
> Your databases, files, photos, documents and other important files are encrypted and have the extension: .pumax
> The only method of recovering files is to purchase an decrypt software and unique private key.
> After purchase you will start decrypt software, enter your unique private key and it will decrypt all your data.

> You need to contact us by email pumarestore@india.com send us your ID and wait for further instructions. For you to be sure, that we can decrypt your files – you can send us 1-3 any not very big encrypted files and we will send you back it in a original for Free.

> Discount 50% available if you contact us first 72 hours.

the aim of this guide is showing the way that pumax encryptor works and suggest the way to decrypt it with some simple code included.
this guide doesn't show the way to delete ransomware from your system and it may get active again.
so before use this guide, search the web and find the way of deleting pumax from your system and delete it.

## how pumax encrypt your file?
pumax has special key for each user and their creators ask you money to give it and their decryptor app to you.
you can't trust them at all! i strongly advice you, Do not contact the criminals!

Fortunately, i found that this ransomware just encrypt the beginning of the file and rest of the file remain unchanged.
it XOR the entire key with the beginning of the file and add .pumax extension to end of the file name.
there are two ways I suggest to rescue your data.

1. if you have exact healthy version of one of encrypted files:

you are too lucky. 
Actually, you have the key!
the key size in my case was 153,600 bytes, So I guess your file must be bigger than this size to get full key from it.
for generating key from these two file you have, it's enough to XOR files and trim the zeros from the end of result.
the result is your key, save it on disk.

for decrypt the .pumax files that's enough XOR the key with the beginning of them and get decrypted file!

2. if you haven't exact healthy version of one of encrypted files:

still have a chance to rescue your files, especially big ones.
if you read this doc you find that pumax just encrypt beginning of files (in my case 153,600 bytes).
so you need to create new header for your file with some fake data.
for example, in 1 gigabyte video file, if you do this you lose just a few second of the beginning and the rest of the file remain healthy.

I release my findings free for anyone, but if you want, you can donate me:

BTC:
3BhG3a3gZLsNUbq8AykxKkBeUwjNGPYs3c

ETH: 
0xe550ad555e163f0e86dd2239b69993e52552c3ad
