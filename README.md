<div align="center">

# Schema Validator

**Find syntax errors and missing properties in your JSON-LD structured data.**

[Validate your schema](https://royalplugins.com/tools/schema-validator/) · [All free tools](https://royalplugins.com/tools/) · [SEObolt](https://royalplugins.com/seobolt/)

</div>

---

One stray comma can make search engines ignore a whole block of structured data, and nothing on the page looks wrong. Test your JSON-LD here while you write it, or check what a live page is already serving.

## What you find out

- **Broken JSON:** where the syntax fails, with line and column when your browser reports them.
- **Missing basics:** no `@context` or `@type`.
- **Required and recommended properties:** compared for common types such as Article, Product, FAQPage, Event, Recipe, LocalBusiness and VideoObject.

Every item gets its own card listing what is there and what isn't, and the whole set gets a letter grade.

## How to use it

1. In the [validator](https://royalplugins.com/tools/schema-validator/), choose Check URL or Paste JSON-LD.
2. Fix errors first. Add recommended properties where you have real data for them.
3. Finish with Google's Rich Results Test, which has the final word on eligibility.

## Questions

**Is the code I paste uploaded?**
No. Pasted JSON-LD is checked in your browser. If you enter a URL instead, our server fetches that page and your browser does the checking.

**Does it read Microdata or RDFa?**
No, JSON-LD only.

**What if my schema type isn't covered?**
You still get the syntax, context and type checks, plus a list of the properties found. There is no required-property check for that type.

**Can I avoid writing schema by hand?**
Yes. On WordPress, our paid plugin [SEObolt](https://royalplugins.com/seobolt/) builds it from templates.

## About this repository

The validator is a page on royalplugins.com. This repository describes it and contains no source code.

---

More from Royal Plugins: [SEObolt](https://github.com/royalplugins/seobolt) · [Meta tag checker](https://github.com/royalplugins/meta-tag-checker) · [SERP preview](https://github.com/royalplugins/serp-preview) · [Royal MCP](https://github.com/royalplugins/royal-mcp)
