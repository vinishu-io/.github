<p align="center">
  <img src="https://raw.githubusercontent.com/vinishu-io/.github/main/profile/banner.svg" width="100%" alt="Vinishu: Bot protection for your website. Invisible, with no CAPTCHA. GDPR-compliant, hosted in the EU, barrier-free, made in Germany. Next to it, a login form without a CAPTCHA. A person types, and the verify call returns valid true, score 98. Then a bot fills out the form in 40 ms and gets valid false, score 2.">
</p>

Vinishu protects your websites and web apps from bots and automated attacks, GDPR-compliant. The check is [barrier-free](https://vinishu.io/en/bfsg): your users never have to solve a [CAPTCHA](https://vinishu.io/en/captcha-alternative).

One script tag in the frontend, one HTTP request in the backend. The script on your page collects data, sends it to Vinishu and gets a session assigned. Your server asks us about that session and gets our assessment back: `valid` and a `score`. 0 is definitely a bot, 100 is a human. Use the score to set your own threshold. You decide what happens on a bot flag.

## Three requests, one login form.

Decide for each one whether a person or a bot sent it. Then open our answer.

**Request 1.** The browser says it's Chrome on Windows. Its TLS fingerprint and header order fit Chrome. The mouse wandered for a while before it found the password field.

<details>
<summary>Our answer</summary>

Human. Everything the browser says about itself checks out, and so does the timing.

```json
{ "valid": true, "score": 98 }
```

</details>

**Request 2.** This one also says it's Chrome on Windows. Its TLS fingerprint and header order belong to a Python library. The form went out 40 ms after the page loaded.

<details>
<summary>Our answer</summary>

Bot. TLS fingerprints and header order are where we catch automation libraries. Most of the time they can't fake that data perfectly. And nobody fills out a login form in 40 ms.

```json
{ "valid": false, "score": 2 }
```

</details>

**Request 3.** Real Chrome, real TLS fingerprint, a person at the keyboard. The password is correct. It was stolen yesterday.

<details>
<summary>Our answer</summary>

Human, and that's what our answer says. A stolen password typed in by hand isn't something we can stop. You still need 2FA: whoever logs in still has to prove who they are.

```json
{ "valid": true, "score": 93 }
```

</details>

---

[Check your website](https://vinishu.io/en/bot-check). Give us the link to your website. We check your public pages and show you every weak spot where we can't see any bot protection. Nothing gets submitted.

[Request a pilot](https://vinishu.io/en/pilot). See which bots you're dealing with, for free. In the pilot, your dashboard shows which sessions come from bots and which from people. We review every request before a pilot starts. Within one business day, you get a yes or a no.

[Talk to a developer - not a bot](https://vinishu.io/en/contact). Our sales team is developers, not salespeople.

For iOS apps there's [vinishu-shield-ios](https://github.com/vinishu-io/vinishu-shield-ios), the Swift package for Vinishu Shield, our iOS SDK. It only holds the manifest. The binaries come from packages.vinishu.io with a key from your dashboard. The rest of our code is private.

Found a vulnerability? Write us at security@vinishu.io.

<sub>Vinishu GmbH · Erfurt, Germany</sub>
