This is an unofficial-wiki to document the usability of addy.io in common websites.

## Why
When [Addy.io][] (previous Anonaddy) users register on a website,
they may be furstrated that they can't tell
if the register mail is delayed or the website simply slient fail on the addy mail address.

This wiki is to document the websites which do not accept addy.io's mail address,
whether silent fail or block explicity.

[Addy.io]: https://addy.io

## Term
A website (or service) in the list is in one of the following status:

- **work** : addy.io work fine.
- **delay** : the mail will take some time to arrive.
- **silent-fail** : no error reported while register, but the mail never arrive.
- **blocked** : the website show error message while register with addy.io's mail address.
- **prepare** : may work with some prepare or in some situation. please add more information after tags and period, or add it in another wiki page.
- **broken** : this term mean **silent-fail** or **blocked**. Use this only if you forgot the detail.

A website can has arbitratry kind of the following tags:

- **allow-plus** : user can register with mail address containing a plus sign, like `john+work@some.address.example`.
- **no-plus** : the plus sign is not allowed.
- **allow-dot** : user can register with mail address containing a dot in username, like `john.s@some.address.example`.
- **no-dot** : the dot in username is not allowed.

## Example
The format in markdown should be:

```markdown
- [discord](https://discord.com): **broken** **allow-plus** **allow-dot**. More information here. [ref](https://website.example/some-reference).
```

Please add service as a unorder-list in markdown.
One service per line, in the ascending alphabate order.

1. Before the colon is the service name and a optional url to its website.
2. Add the exclusive status after the colon in bold text.
3. Add optional arbitratry number of tag after it in bold text.
4. Add a period after the tag.
5. Add any descriptive text and references after the period.
6. If you use the **prepare** status, please add more information after the period, or link to the page containing more information.

## List
- adobe cloud: **prepare**. work in website but not work with app. [ref](https://www.reddit.com/r/AnonAddy/comments/lpi635/services_known_to_block_anonaddy_default_domains/)
- character.ai: **broken**.
- [discord](https://discord.com): **broken** **allow-plus** **allow-dot**.
- facebook: **prepare** **allow-plus**. Change email to addy after register does work. 1/ change the email to receive ad to an anonaddy mail. 2/ Then, we can receive the ad verification mail. 3/ Finally, change the contact mail to anonaddy, and we can receive the verification mail. [ref](https://www.reddit.com/r/AnonAddy/comments/lpi635/services_known_to_block_anonaddy_default_domains/#siteTable_t1_iu7no5o)
- openai.com: **broken**.
- pinterest: **broken**.
- spotify: **broken**.

## Report Anonymouse
TBC

## Discuss
If you have any question, [open an issue](https://github.com/GHolk/addy-io-unofficial/issues/new/choose)
or create an anonymouse report (if you want to stay anonymouse).