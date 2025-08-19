# WriteUp_VishwaCTF_One
A writeup for a web exploit challenge in Vishwa 2024 CTF.

---

This writeup is for a challenge from Vishwa CTF 2024 that I had completed. I only remember what I had done back then, so I cannot go into clear details on the specific flag values or the intermediate values. However, I am sure that the reader will be able to get the gist of it.

---

We were given a website zip and were asked to find the flag. The hint, after reading it again in tandem with some results, indicates AES.

One of the basic steps that I do in web exploitation in a challenge of this type is to go for the `/robots.txt` webpage.

That page had displayed an **encoded string** which, after **Base64 decoding**, results in a **destination URL** and another **string**.

The **destination URL** leads to a folder containing a text file with some **gibberish text**.

After some cryptanalysis and reading the hint again, I try the other **string** that I got from the `/robots.txt` page as the **key** and the **gibberish text** as the value in AES decryption.

This results in the flag.
