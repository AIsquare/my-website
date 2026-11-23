# How to Write Articles, Notebooks & Documents in Your Portfolio

This guide explains how to add content directly to your portfolio, how to embed images, and how to publish Jupyter Notebooks and PDFs.

---

## 1. How to Add a Markdown Article with Images

### Step 1: Add the Markdown file
Create `posts/<article-id>.md`, for example `posts/my-new-article.md`.

### Step 2: Add the article's images
Place images in a folder under `public/articles/` named with the same article ID:
```text
public/
  articles/
    my-new-article/
      architecture.png
```

Reference an image relative to the Markdown file:
```markdown
![System Architecture](../public/articles/my-new-article/architecture.png)
```
This relative path works in VS Code's Markdown preview and is mapped to the correct public URL by the article page.

### Step 3: Register the article
Add its metadata to the `ARTICLES_DATA` list in `lib/articlesData.ts`:
```typescript
{
  id: 'my-new-article',
  title: 'Optimizing Latency in High-Throughput RAG Systems',
  date: 'Nov 2026',
  format: 'md',
  category: 'GenAI & Systems',
  readTime: '7 min read',
  tags: ['RAG', 'Pinecone', 'Latency', 'FastAPI'],
  excerpt: 'A practical breakdown of high-throughput retrieval-augmented generation systems.',
}
```
The article ID must match the Markdown filename and image folder. The article will then appear in the portfolio and open in the in-app reader.

---

## 2. How to Bring Jupyter Notebooks (`.ipynb`) Directly In-App

You **do not need** to point visitors to external repositories like GitHub. Your portfolio features a native **In-App Jupyter Notebook Viewer** that renders cells (`In [1]:`, `Out [1]:`), Python code blocks, and outputs directly.

To add a notebook:
1. Open your `.ipynb` notebook file in VS Code or Jupyter.
2. Add its code and markdown cells to `lib/articlesData.ts`:
```typescript
{
  id: 'my-new-notebook',
  title: 'Bayesian Approaches to Customer Propensity',
  date: '2026',
  format: 'ipynb',
  category: 'Statistics & ML',
  readTime: '14 cells · 6 min read',
  tags: ['Bayesian', 'Propensity', 'Decile Lift'],
  excerpt: 'Exploring beta-binomial priors for skewed customer conversion datasets.',
  notebookCells: [
    {
      type: 'markdown',
      source: '# Bayesian Customer Propensity Analysis\n\nFormulating prior distributions for conversion rates.'
    },
    {
      type: 'code',
      executionCount: 1,
      source: `import numpy as np
import scipy.stats as stats

# Beta-binomial prior
alpha_prior, beta_prior = 2, 50
print("Prior Mean Conversion Rate:", alpha_prior / (alpha_prior + beta_prior))`,
      output: `Prior Mean Conversion Rate: 0.03846`
    }
  ],
  content: '...'
}
```

---

## 3. How PDF Documents Open Directly

When a visitor clicks a PDF publication (e.g., your Thomson Reuters Case Law Whitepaper):
- It opens inside the **PDF Document Viewer** modal.
- Includes pagination (`Page 1 of 2`), whitepaper typography, and a direct **"Download PDF"** button.
- To add a real downloadable PDF file, place it in `public/documents/my-paper.pdf` and link it!

---

## 4. How to Update Your Profile Photo

1. Save your photograph as `public/profile.jpg`.
2. The portfolio will automatically detect and render your headshot in the hero micro-card.
