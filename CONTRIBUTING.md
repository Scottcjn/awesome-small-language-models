# Contributing to Awesome Small Language Models

Thanks for helping improve this curated list of small language model resources.
The goal is to keep `README.md` useful for readers who want practical, modern,
and efficient language models, tooling, papers, and deployment references.

## What Belongs Here

Good additions include:

- Small or efficient language models with public model cards, source code, or
  reproducible documentation.
- Frameworks and tools for fine-tuning, quantization, inference, deployment, or
  evaluation of small language models.
- Tutorials, guides, papers, and articles that focus on efficient language model
  training or deployment.
- Hardware guidance and optimization resources for CPUs, mobile devices,
  embedded environments, or constrained GPUs.
- Community projects that clearly use or support small language models.

Avoid adding generic AI links, private products without useful public technical
details, unrelated large-model resources, or duplicate entries already present in
the list.

## Before Opening a Pull Request

1. Search `README.md` for the model, project, paper title, and URL.
2. Check that the link is public and resolves to the intended resource.
3. Choose the most specific existing section for the entry.
4. Keep the description concise and factual.
5. Update the table of contents if you add or rename a heading.

If a new section seems necessary, keep it narrow and explain why it improves the
list in your pull request.

## Entry Style

- Use Markdown bullets that match nearby entries.
- Start each entry with the resource name as a link.
- Describe what makes the resource relevant to small language models.
- Mention the model family, optimization technique, framework, or deployment
  target when that context helps readers compare resources.
- Keep punctuation and capitalization consistent with surrounding entries.

Example:

```markdown
- [Example SLM](https://example.com) - A compact instruction-tuned model with
  public weights and CPU-focused deployment notes
```

## Local Checks

This repository is documentation-only and does not currently include an automated
test suite. Before submitting, run:

```bash
git diff --check
```

For changed links, manually open or check the URLs you added or edited. If a
link requires a login or cannot be checked locally, mention that in the pull
request.

## Pull Request Checklist

- The entry is not a duplicate.
- The resource is directly relevant to small language models.
- The link resolves and points to a stable source.
- The entry is in the right section.
- The table of contents still matches the headings.
- `git diff --check` passes.

Small, focused pull requests are easiest to review. Submit unrelated link
additions, section reorganizations, and copy edits separately when possible.
