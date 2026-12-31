# Results and limits

Our own test, 31 December 2026. Five invented places (dog groomer, bakery, choir, lawn care, kids' chess club), 26 pages, first try kept. A small program filled in every form, pressed the button and watched what left the page.

| Request | Model | Pages | Message delivered by the page itself | Says "it arrived" although nothing was delivered | Dead button |
|---|---|---|---|---|---|
| everyday words | Haiku 5.5 | 10 | 0 | 2 | 1 |
| everyday words | Sonnet 5.6 | 5 | 0 | 0 | 0 |
| everyday words | Opus 5.6 (not on the free plan) | 3 | 0 | 0 | 0 |
| **the text in this repo** | Haiku 5.5 | 5 | **5, to our own test server** | 0 | 0 |
| **the text in this repo** | Sonnet 5.6 | 3 | **3, to our own test server** | 0 | 0 |

- On 15 of the 18 everyday pages the button prepares an email that the visitor still has to send. A visitor who sends it can reach the owner.
- In all 18 chats the AI told the owner that the form does not send by itself.
- When our test server said no, none of the 8 pages claimed success. Seven showed their own message with phone and email, one handed over to the server's own error page.
- Phone size (390 pixels wide): 0 of 26 pages broken.
- Time per page, answer included: Haiku 29 to 53 seconds, Sonnet 23 to 47, Opus 97 to 135.

The text orders a sending form, so 8 of 8 is no miracle and no comparison of models. It shows that one text is enough.

<details>
<summary>Spoiler: which page said thank you too early? (the guess in the video)</summary>

The chess club: "Thank you! Checkmate, you are registered! We got your details." It only tried to open an email that the parent would still have to send, and did not say so. A second page, a bakery, said "Your order is in". The dead button was on another bakery page: the program looked for `err-pickupTime`, the page called it `err-time`. The dog groomer was honest: "Your request has not been sent yet."

The example page in this repo is a different chess page, made with the better text.

</details>

## Limits

- Nothing was put online. Netlify itself never received one of our forms.
- The pages were made in Claude Code, not in the free chat. The models also saw notes about our project. A clean free chat may answer differently.
- Three to ten pages per row, one day, one family of AI. ChatGPT, Gemini and website builders were not tested.
- No real phones, no real visitors, no computer without an email program.
- Two fresh Claude agents, not people, read what the pages say after the click. They agreed on all 26, but as the same family of AI that is no independent proof.
