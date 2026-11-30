# Documentation

Skills for docs, READMEs, API refs, and knowledge bases.

> Part of **[Skill Bazaar](../README.md)** · Browse all bazaars at the **[Mega AI Bazaar](https://drvivek34.github.io/Mega-AI-Bazaar/)**.

## How entries are stored
Each skill lives in **its own sub-folder** inside this category, named in `kebab-case`:

```
documentation/
└── <entry-name>/
    ├── README.md     # what it is, source, author, license, link
    └── ...           # the actual files (full copy)
```

## Add to this category
- Open a PR following the [contribution guide](../CONTRIBUTING.md), **or**
- Submit via the [submission form](https://github.com/Drvivek34/Skill-Bazaar/issues/new/choose).

## Entries

| Entry | Description |
|---|---|
| [govisit-get-blog-post](govisit-get-blog-post/) | Read the current GoVisit blog article or a selected section. Use it to extract the article's published content and context, including available FAQs and related posts. Returns structured content with source and coverage information. Public GoVisit data use is governed by the GoVisit Data Use License. |
| [govisit-get-documentation-page](govisit-get-documentation-page/) | Read a specific GoVisit documentation article or one of its sections. Use it to retrieve instructions or reference material after identifying the right page. Returns structured published content, its canonical URL, and any truncation information. Public GoVisit data use is governed by the GoVisit Data Use License. |
| [govisit-get-page-faq](govisit-get-page-faq/) | Read the published questions and answers on the current GoVisit blog or documentation page. Use it to find an answer already provided by that page. An optional search narrows the returned entries, which include links back to their source. Public GoVisit data use is governed by the GoVisit Data Use License. |
| [govisit-get-policies](govisit-get-policies/) | Read current published policies for a facility. Choose a language and filter by category or booking channel. Each matching document includes the full approved Markdown and a publisher link. Results also show effective dates and available languages. Public GoVisit data use is governed by the GoVisit Data Use License. |
| [govisit-search-blog-posts](govisit-search-blog-posts/) | Find articles among the posts shown on the current GoVisit blog index. Use it to identify relevant articles by topic, title, or author. Returns matching summaries and links, with coverage information for the index page searched. Public GoVisit data use is governed by the GoVisit Data Use License. |
| [govisit-search-documentation](govisit-search-documentation/) | Find relevant published documentation linked from the current GoVisit documentation index. Use it to locate a guide or reference before reading its content. Returns matching document titles and canonical links from that index. Public GoVisit data use is governed by the GoVisit Data Use License. |
| [API Documentation Generator](api-documentation/) | Guides agents in standardizing public API documentation, drafting schemas, and verifying response examples. |
