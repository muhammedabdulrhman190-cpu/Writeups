CyLab Security Academy (the new version of picoCTF)
---

## Introduction

Hello everyone! Today I am going to solve a CTF challenge on **CyLab Security Academy** (the new version of picoCTF) called **Fool the Lockout**.

![Challenge description](images/challenge.png)

As we can see, our friend has built a login system with an anti-bruteforce mechanism, and our job is to break that system and perform a **credential stuffing attack** against it.
All we have is the source code, a wordlist, and the server domain. So, let's read the source code.

---

## Analyzing the Source Code

![Source code](images/source_code.png)

As we can see, the lockout is performed after **10 failed attempts**. But if we take a closer look, we can see that the duration between our trials is **30 seconds**.

So the plan is:

1. Try **9 times** (stay under the lockout threshold).
2. Wait **35 seconds** for safety.
3. Repeat this over and over again to eventually obtain the username and password.

---

## Performing the Attack

By following the timing strategy above, we can bypass the lockout mechanism and continue our credential stuffing attack without triggering the block.
As we can see, we got the **username** and the **password**. Let's try them.

![Login success](images/attack.png)

**Hurray! We got the flag.**

![Flag](images/flag.png)

---

## Conclusion

This challenge demonstrates how a poorly implemented anti-bruteforce mechanism — based only on a fixed time delay and a simple attempt counter — can be bypassed by staying just under the lockout threshold and spacing out requests carefully. Proper rate limiting, account lockout with exponential backoff, CAPTCHAs, and monitoring are all needed to prevent this kind of attack.

Thank you for reading. See you in another write-up!