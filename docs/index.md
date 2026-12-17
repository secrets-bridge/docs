---
title: Secrets Bridge
# Quoted: the value contains a `:`, which YAML would otherwise read as a
# second mapping and drop the whole frontmatter.
seo_title: "Secrets Bridge: request and approve access to secrets"
description: "Request and approve access to secrets in AWS Secrets Manager and HashiCorp Vault, with an audit trail. Self-hosted. Values stay in your provider."
hide:
  - navigation
  - toc
---

<div class="sb-home" markdown>

<section class="sb-hero" aria-labelledby="sb-hero-title" markdown>

<p class="sb-eyebrow"><span class="sb-tag">Self-hosted · pre-1.0</span></p>

<h1 id="sb-hero-title" class="sb-display">Request and approve access to secrets.</h1>

<p class="sb-lede">
Secrets Bridge adds requests, approvals and an audit trail to the AWS
Secrets Manager or HashiCorp Vault you already use. The values stay there.
</p>

<div class="sb-actions" markdown>
[Try it locally](operations/docker-compose.md){ .md-button .md-button--primary }
[View on GitHub](https://github.com/secrets-bridge){ .md-button }
</div>

<p class="sb-note"><a href="operations/#production-deployment">Self-host with Helm</a></p>

</section>

<section class="sb-section" aria-labelledby="sb-how" markdown>

<h2 id="sb-how" class="sb-section-title">How it works</h2>

<ol class="sb-steps sb-steps--3">
<li>
<h3>Request access</h3>
<p>Name the secret, the keys you need and why.</p>
</li>
<li>
<h3>Approve or deny</h3>
<p>An approver decides with who, what, where and why in front of them. Approving never shows them the value.</p>
</li>
<li>
<h3>Review the audit trail</h3>
<p>Every request, decision and reveal is recorded: who, what, when and why. Never the value.</p>
</li>
</ol>

<p class="sb-note sb-after"><a href="overview/architecture/#follow-a-request">Follow a request step by step</a>, from the console to the agent in your infrastructure and back.</p>

</section>

<section class="sb-section" aria-labelledby="sb-keep-title" markdown>

<div class="sb-split" markdown>

<div markdown>

<h2 id="sb-keep-title" class="sb-section-title">Keep your secret manager</h2>

<p class="sb-lede sb-lede--small">
Your provider stays the source of truth. Secrets Bridge records who asked,
who approved and when, not the secret value.
</p>

<p class="sb-lede sb-lede--small">
Production never allows direct reveal, the shortcut that skips approval.
The rule is enforced in code, and a refused attempt is audited.
</p>

<p class="sb-note">The <a href="overview/threat-model/">threat model</a> shows how each boundary is kept.</p>

</div>

<aside class="sb-keep" aria-label="What Secrets Bridge keeps and never keeps">
<div class="sb-keep__col">
<h3 class="sb-keep__title sb-keep__title--ok">We keep</h3>
<ul>
<li>Requests, and who approved them</li>
<li>The audit trail: who, what, when and why</li>
<li>Which secret paths and key names a project may use</li>
</ul>
</div>
<div class="sb-keep__col">
<h3 class="sb-keep__title sb-keep__title--never">We never keep</h3>
<ul>
<li>Secret values in plain text. In transit a value exists only as an encrypted, single-use wrap with a short lifetime.</li>
<li>Provider credentials. The agent uses its own, inside your infrastructure.</li>
</ul>
</div>
<p class="sb-keep__foot">The agent runs inside your infrastructure and only calls out, so you open no inbound port.</p>
</aside>

</div>

</section>

<section class="sb-section" aria-labelledby="sb-run" markdown>

<h2 id="sb-run" class="sb-section-title">Run it your way</h2>

<div class="sb-cards">
<div class="sb-card">
<h3>Try it on your laptop</h3>
<p>Docker compose starts Postgres and Redis; the console and the agent run from their own repos against a dev Vault. For local development only: never load real secrets into it.</p>
<p><a href="operations/docker-compose/">Local guide</a></p>
</div>
<div class="sb-card">
<h3>Deploy on Kubernetes with Helm</h3>
<p>Install the charts from GHCR with your own Postgres, Redis and KMS key. The operations guide has the values and the hardening checklist.</p>
<p><a href="operations/#production-deployment">Operations guide</a></p>
</div>
</div>

</section>

<section class="sb-section sb-end" aria-labelledby="sb-status-title" markdown>

<h2 id="sb-status-title" class="sb-section-title">Project status</h2>

<p class="sb-lede sb-lede--small">
Pre-1.0. The AWS Secrets Manager and HashiCorp Vault connectors are
implemented. GCP Secret Manager, Azure Key Vault and Kubernetes Secret
connectors are in progress: built, not yet certified, so don't depend on
them yet.
</p>

<ul class="sb-links">
<li><a href="overview/product-status/">Product status and roadmap</a></li>
<li><a href="https://github.com/secrets-bridge">Source on GitHub</a></li>
<li><a href="https://github.com/secrets-bridge/.github/blob/main/CONTRIBUTING.md">Contributing</a></li>
<li><a href="https://github.com/secrets-bridge/.github/blob/main/SECURITY.md">Security policy</a></li>
</ul>

</section>

</div>
