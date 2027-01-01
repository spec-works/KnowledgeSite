# KnowledgeSite

Copilot CLI plugin for creating, extending, curating, and validating semantic
HTML knowledge bundles.

## Included skill

- `html-bundle`: Treats HTML as the canonical knowledge source and covers concept
  authoring, relationships, tags, structured data, evidence, lifecycle
  management, and validation.

## Try locally

```powershell
copilot --plugin-dir D:\github\spec-works\KnowledgeSite
```

Then run `/knowledge-site:html-bundle`.

## Install from the SpecWorks marketplace

```powershell
/plugin marketplace add spec-works/plugins
/plugin install knowledge-site@spec-works-plugins
```

You can also install the plugin directly from its source repository:

```powershell
copilot plugin install spec-works/KnowledgeSite
```
