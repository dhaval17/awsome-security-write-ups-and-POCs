# Contribution Guidelines

Thanks for helping the list grow. New write-ups, fixes to existing entries and repairs to broken links are all welcome, and so is your own work.

This project has a [Contributor Code of Conduct](code-of-conduct.md). By taking part you agree to follow it.

## Two ways to contribute

- **Open a pull request** if you're happy to edit `README.md` yourself. The steps are below.
- **[Open an issue](https://github.com/dhaval17/awsome-security-write-ups-and-POCs/issues/new)** if you'd rather just suggest something. Include the title, link, author and category.

## Before you add a write-up

Check that it:

- covers a real bug, technique, proof of concept or piece of security research in enough detail to learn from
- is already public, and opens without a login. Please don't use this repo to disclose a new bug
- is the original source, not a repost or a news summary
- isn't already listed. Search `README.md` for both the link and the title

## Entry format

Each entry is one numbered line in `README.md`:

```markdown
1. [Title](https://example.com/write-up) - [Author](https://twitter.com/author) - Optional short note
```

| Part | How to write it |
| --- | --- |
| Title | Use the write-up's own title. Add `(PDF)` at the end if the link opens a PDF. |
| Link | Link straight to the write-up, using `https` where the site supports it. Remove tracking parameters such as `utm_source`. |
| Author | Name the person who wrote it and link their Twitter/X profile if they have one. Otherwise use the plain name. |
| Several authors | Write `Name, Name & Name`. For papers with a long author list, write `First Author et al.` |
| No named author | Use the team or company, such as `Synacktiv`. |
| Note | Optional. Add one short line only if the title doesn't explain the bug. |

For a HackerOne report, put the report number in the title, with the program name if the title doesn't mention it. Credit the reporter's HackerOne username.

Some entries from the list:

```markdown
2. [Exploiting CORS misconfigurations for Bitcoins and bounties](https://portswigger.net/research/exploiting-cors-misconfigurations-for-bitcoins-and-bounties) - [James Kettle](https://twitter.com/albinowax)
14. [Digging for SSRF in NextJS apps](https://www.slcyber.io/research/digging-for-ssrf-in-nextjs-apps) - Shubham Shah & Adam Kues
9. [Open redirection in OAuth (Shopify, HackerOne #55525)](https://hackerone.com/reports/55525) - coolboss
```

## Pick a category

Add each write-up once, under the category that matches the main bug. The [table of contents](README.md#table-of-contents) lists them all. These are the less obvious ones:

| Write-up about | Category |
| --- | --- |
| Authentication bypass, race conditions, account or data exposure through flawed logic | [Application / Business Logic](README.md#applicationbusiness-logic) |
| Client-side path traversal | [Cross Site Request Forgery](README.md#cross-site-request-forgery---csrf) |
| Command injection, deserialization, sandbox escapes, privilege escalation | [Code Execution](README.md#code-execution) |
| Rate-limit and 2FA code bypass | [Brute-force](README.md#brute-force) |
| XXE and SAML | [XML Attacks](README.md#xml-attacks) |
| Firmware extraction, UART, JTAG, fault injection, Bluetooth and radio | [Hardware](README.md#hardware) |
| Academic and conference papers | [Research Papers](README.md#research-papers) |
| Cheat sheets, tutorials, wikis and reference pages | [Extras](README.md#extras) |
| Web cache attacks, OAuth flows and anything that fits nowhere else | [Miscellaneous](README.md#miscellaneous) |

If you think the list needs a new category, open an issue first so we can agree on it.

## Send a pull request

1. Fork the repo and create a branch from `master`.
2. Add your entry at the **end** of its category, using the next number. There's no need to reorder the rest.
3. Preview `README.md` and click your link to make sure it opens the write-up.
4. Open the pull request with a title that says what changed, such as `Add SSRF to GCP metadata write-up to SSRF section`.

You can add several write-ups in one pull request.

## Fix a broken link

Entries tagged `broken link` didn't open the article when last checked. We keep them instead of deleting them, so:

- **If you find the write-up's new address,** replace the link and remove the tag.
- **If you find a link that has stopped working,** add the tag straight after it:

```markdown
5. [Title](https://example.com/write-up) `broken link` - [Author](https://twitter.com/author)
```

Corrections to titles, author names and categories are welcome too.
