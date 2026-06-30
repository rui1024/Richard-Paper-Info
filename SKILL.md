---
name: paper-info
description: Look up basic information for academic papers from a user-provided paper title, paper link, arXiv URL, method name, model name, or repository name. Use when the user asks for paper metadata, official paper/code links, publication venue, research team, task type, method type, clone command, or a concise Chinese summary for a paper or method.
---

# Paper Info

## Workflow

Use fresh web lookup unless the user explicitly provides enough source material and asks not to browse. Prefer primary or authoritative sources:

1. arXiv abstract page for the paper URL, title, authors, date, and abstract.
2. Official project page or authors' institution/lab page for team and official code links.
3. The paper PDF only when the abstract page lacks venue, team, task, or method details.
4. Conference/venue pages, OpenReview, ACL Anthology, IEEE, ACM, Springer, PMLR, NeurIPS/ICML/ICLR/CVPR/ICCV/ECCV/ACL/EMNLP/NAACL/AAAI/IJCAI official pages.
5. GitHub repositories only when they are clearly official.

If multiple papers match a method name, identify the most likely paper and mention ambiguity briefly before the fixed fields. If ambiguity cannot be resolved reliably, ask one concise clarification question.

## Reliability Rules

- Set `论文地址` only to an arXiv abstract URL in the form `https://arxiv.org/abs/...`.
- If no reliable arXiv abstract URL is found, write `未找到可靠信息` for `论文地址`.
- Set `源码地址` only to an official GitHub repository URL.
- Treat a GitHub repository as official only when at least one strong signal exists:
  - linked from the arXiv paper, PDF, official project page, authors' page, or venue page;
  - owned by an author, lab, institution, or organization clearly associated with the paper;
  - explicitly described as official by the authors or project page.
- Do not use Papers With Code, Hugging Face, blog posts, mirrors, forks, reimplementations, or third-party repos as the official source unless they link to an official GitHub repo.
- If official GitHub cannot be verified, write `未找到可靠信息` for `源码地址`.
- For `下载命令`, include the two-line command only when `源码地址` is a verified official GitHub repo. Otherwise write `未找到可靠信息`.
- Preserve uncertainty. Use `未找到可靠信息` rather than guessing.
- Keep the final answer in Chinese.

## Output Format

Return exactly these fixed Chinese fields in this order:

```text
论文名称：
论文地址：
发布时间：
相关团队：
会议/期刊：
源码地址：
下载命令：
    cd ~/Documents/code
    git clone <官方 GitHub 仓库地址>
任务类型：
方法类型：
一句话描述：
```

When the official GitHub repo is not found, format the download command as:

```text
下载命令：未找到可靠信息
```

## Field Guidance

- `论文名称`：Use the canonical paper title from arXiv or the official publication page.
- `发布时间`：Use the first arXiv submission date when available; otherwise use the official publication date. Include year-month-day when reliable.
- `相关团队`：List author-affiliated labs, companies, universities, or research groups when reliable; otherwise list key author affiliations or write `未找到可靠信息`.
- `会议/期刊`：Use the accepted venue if known. If only arXiv is known, write `arXiv` or `未找到可靠信息` depending on confidence.
- `任务类型`：Describe the research task, such as image generation, object detection, semantic segmentation, LLM reasoning, speech recognition, retrieval, recommendation, or reinforcement learning.
- `方法类型`：Describe the method family, such as Transformer, diffusion model, contrastive learning, graph neural network, retrieval-augmented generation, self-supervised learning, or benchmark/dataset.
- `一句话描述`：One concise sentence explaining what the paper proposes and why it matters.
