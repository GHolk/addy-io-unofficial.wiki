# The websites blocking addy.io
This is an unofficial-wiki to document the usability of addy.io in common websites.
([why unofficial?](About))

[Take me to the list!](#List)

## Why

When [Addy.io][] (previous AnonAddy) users register on a website, they may be frustrated that they can't tell if the register mail is delayed or the website simply silently fail on the Addy mail address.

This wiki is to document the websites which do not accept addy.io's mail address, whether silent fail or block explicitly.

[Addy.io]: https://addy.io

## Term

A website (or service) in the list is in one of the following status:

- **work** : `addy.io` works fine.
- **delay** : The mail will take some time to arrive.
- **silent-fail** : No error reported while register, but the mail never arrive.
- **blocked** : The website show error message while register with addy.io's mail address.
- **prepare** : May work with some prepare or in some situation. please add more information after tags and period, or add it in another wiki page.
- **limited** : Does not work with all addy.io's built-in alias domain (anonaddy.me, anonaddy.com, ...) (Does this ever happen?)
- **broken** : This term mean **silent-fail** or **blocked**. Use this only if you forgot the detail.

A website can have <!-- an arbitratry kind of --> the following tags:

- **allow-plus** : The user can register with mail address containing a plus sign, like `john+work@some.address.example`.
- **no-plus** : The plus sign is not allowed.
- **allow-dot** : The user can register with mail address containing a dot in username, like `john.s@some.address.example`.
- **no-dot** : The dot in the username is not allowed.

## Example

The format in Markdown should be:

```Markdown
- [Discord](https://discord.com): **broken** **allow-plus** **allow-dot**. More information here. [ref](https://website.example/some-reference).
```

Please add service as a unorder-list in Markdown. \
One service per line, in the ascending alphabet order.

1. Before the colon is the service name and a optional url to its website.
2. Add the exclusive status after the colon in bold text.
3. Add optional arbitratry number of tag after it in bold text.
4. Add a period after the tag.
5. Add any descriptive text and references after the period.
6. If you use the **prepare** status, please add more information after the period, or link to the page containing more information.

## List
- 9gag: **broken**.

- [Adobe Creative Cloud](https://auth.services.adobe.com/en_GB/index.html#/signup:~:text=1%20of%202-,Create%20an%20account,-Or): **prepare**. Works in the website, but not work with app. [ref](https://www.reddit.com/r/AnonAddy/comments/lpi635/services_known_to_block_anonaddy_default_domains/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button#:~:text=Adobe%20Cloud%20(logging%20into%20their%20website%20works%20fine%2C%20but%20not%20into%20any%20of%20their%20smartphone%20apps))

- [Apple](https://www.apple.com/): **broken**.

- [character.ai](https://character.ai/): **broken**.

- [Discord](https://discord.com/register): **blocked** **allow-plus** **allow-dot**. Register page say "Please input a valid mail address".

- [Facebook](https://www.facebook.com/r.php?locale=en_GB): **prepare** **allow-plus**. Changing the e-mail to an Addy one after registration works:

   1. Change the email to receive ad to an AnonAddy mail.
   2. Then, we can receive the ad verification mail.
   3. Finally, change the contact mail to AnonAddy, and we can receive the verification mail. [ref](https://www.reddit.com/r/AnonAddy/comments/lpi635/comment/iu8nyaq/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button#:~:text=Ok%2C%20I%20got%20facebook%20accept%20anonaddy.%20First%2C%20I%20change%20the%20email%20to%20receive%20ad%20to%20an%20anonaddy%20mail.%20Then%2C%20I%20receive%20the%20ad%20verification%20mail.%20Finally%2C%20change%20the%20contact%20mail%20to%20anonaddy%2C%20and%20I%20can%20receive%20the%20verification%20mail.)

- [instacart](https://instacart.com/): **blocked**

- [mastodon.social](https://mastodon.social): **broken**. The official instance mastodon.social does not allow register with addy.io address. The other instances may have different policy.

- notion.so: **blocked**. The website reports "We could not reach the email address you provided. Please try again with a different email." (this is from anonymous report, I'm not sure whether all the notion block addy.io or just notion.so.)

- [OpenAI.com](https://platform.openai.com/signup): **broken**.

- [Pinterest](https://pinterest.com/): **broken**.

- [Spotify](https://www.spotify.com/uk/signup): **work**.

- [Steam](https://steampowered.com): **prepare**. One can contacting the support and asking them to change it (in [issue 6](https://github.com/GHolk/addy-io-unofficial/issues/6))

- [Vinted](https://www.vinted.co.uk/): **blocked**.
