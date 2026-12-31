# Website Text

One text that asks an AI for a small website in **one file**, with a form that is made to really send, and one check before you share it.

Video: https://youtu.be/ClLwEhuBTb4

```text
Make me a website from my notes below: one HTML file called index.html.

Rules:
1. Use only what is in my notes. If something important is missing (address, prices, photos), do not make it up. Leave it out and ask me at the end.
2. The form must really send. Make it a plain HTML form for Netlify Forms: a form name, method="POST", data-netlify="true", and a name on every field. No mailto.
3. Never tell a visitor "thank you" or "sent" before the message has really gone out. If sending fails, say so clearly and show my phone number and email.
4. Everything inside the one file: no pictures, fonts or scripts from the internet. It must work on a phone.
5. At the end, tell me in plain words: what I still have to change, and how to test the form myself.

My notes:
```

## Use it (for beginners)

1. Copy the text into Claude. Write your notes under it, like a message to a friend: name, town, what you do, hours, phone, email, and what people should be able to do there.
2. Save the answer as **index.html** and double-click it.
3. Press the button. At home the page should say that the message did **not** go through. That is right.
4. Put it online and [press your own button](CHECKLIST.md) from another phone.

There is nothing to install here.

## What is here

| File | What it is |
|---|---|
| [TEXT.md](TEXT.md) | the text to copy, with example notes and what each rule does |
| [CHECKLIST.md](CHECKLIST.md) | going online, and the test message to yourself |
| [RESULTS.md](RESULTS.md) | our counts and the limits of the test (with a spoiler for the guess in the video) |
| [chess_index.html](chess_index.html) | an example page made with the text. The club, the phone number and the email are invented: replace them before you use it |

## The test in three lines

- 18 websites from everyday requests: no page delivered a message by itself. In all 18 chats the AI had told the owner so.
- 8 websites with this text: 8 of 8 forms sent every field to our own test server. The text asks for exactly that.
- Nothing was put online, and **Netlify was not tested by us**. Read the [limits](RESULTS.md#limits).

This is not a project of Anthropic or Netlify. Made with Claude.

## Licence

MIT, see [LICENSE](LICENSE). Use it, change it, share it.
