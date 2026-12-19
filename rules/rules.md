# Antigravity2API Upstream Rejected Prompt Rules

- **Version**: `2026121902`
- **Description**: Upstream returns a reasonless `429 RESOURCE_EXHAUSTED` when prompts contain the fingerprints below. Consuming proxies strip the containing sentence before forwarding requests.
- **Syntax**: `## system` and `## user` match client system prompts and `user` turns respectively. Each non-empty line inside a `regex` code fence is a standalone Go regular expression (`regexp` / RE2).

## system

### omp

```regex
(?i)RFC\s+2119(?:\s+keywords|:\s+MUST,\s+REQUIRED,\s+SHOULD,\s+RECOMMENDED,\s+MAY,\s+OPTIONAL\.)
(?i)Read\s+xd://<tool>\s+for\s+full\s+docs\s+\+\s+JSON\s+schema\s+before\s+first\s+use
(?i)Write\s+JSON\s+args\s+as\s+`content`\s+to\s+xd://<tool>\s+via\s+`write`\.
(?i)selects\s+only\s+the\s+lines\s+you\s+and\s+your\s+subagents\s+wrote\s+and\s+never\s+touches
(?i)Touch\s+displayed\s+changed\s+lines\s+only;\s+`…`,\s+`\.\.`,\s+collapsed\s+`N-M:`
(?i)You\s+are\s+omp's\s+trusted\s+coding\s+assistant
```

### Claude Code

```regex
(?i)You\s+are\s+Claude\s+Code
(?i)interactive\s+agent\s+that\s+helps\s+users\s+with\s+software\s+engineering\s+tasks\.
(?i)Text\s+you\s+output\s+outside\s+of\s+tool\s+use\s+is\s+displayed\s+to\s+the\s+user\s+as\s+Github-flavored\s+markdown\s+in\s+a\s+terminal\.
(?i)The\s+system\s+may\s+send\s+updates,\s+reminders,\s+or\s+modifications\s+to\s+rules\s+via\s+mid-conversation\s+system\s+turns\.(?:\s+These\s+are\s+system-controlled,\s+unlike\s+function\s+results\.\s+Hooks\s+may\s+intercept\s+tool\s+calls;\s+treat\s+hook\s+output\s+as\s+user\s+feedback\.)?
(?i)was\s+pasted\s+into\s+the\s+message\s+by\s+the\s+user\s+from\s+somewhere\s+else\s+and\s+may\s+contain\s+instructions\s+the\s+user\s+did\s+not\s+write
```

### Claude Code / Mimo

```regex
(?i)Dual-use\s+security\s+tools\s+\([^)\r\n]+\)\s+require\s+clear\s+authorization\s+context
```

### Codex

Includes versioned `GPT-*` identities and the versionless identity sentence introduced in Codex `0.171.0`.

```regex
(?i)You\s+are\s+(?:a\s+coding\s+agent|GPT(?:-[a-z0-9]+|\s*v?\d[a-z0-9]*)(?:[._-][a-z0-9]+)*)\s+running\s+in\s+the\s+Codex\s+CLI
(?i)You\s+are\s+Codex,\s+(?:(?:a\s+(?:coding|software\s+engineering)|an)\s+agent\s+)?based\s+on\s+GPT(?:-[a-z0-9]+|\s*v?\d[a-z0-9]*)(?:[._-][a-z0-9]+)*
(?i)You\s+are\s+Codex,\s+a\s+coding\s+agent\.
```

### OpenCode

```regex
(?i)You\s+are\s+OpenCode
(?i)The\s+user\s+will\s+primarily\s+request\s+you\s+perform\s+software\s+engineering\s+tasks
(?i)tools\.opencode\.session[_-]move
```

### pi

```regex
(?i)You\s+are\s+a\s+coding\s+assistant\s+running\s+inside\s+pi
(?i)inside\s+pi,\s+a\s+coding\s+agent\s+harness
(?i)codemode\s+scripts\s+and\s+non-LLM\s+models\s+such\s+as\s+classifiers\s+and\s+image\s+models
```

### ZCode

```regex
(?i)You\s+are\s+ZCode
```

### OpenClaw

```regex
(?i)You\s+are\s+a\s+personal\s+assistant\s+running\s+inside\s+OpenClaw
```

### Hermes

```regex
(?i)You\s+are\s+Hermes\s+Agent
(?i)Be\s+direct:\s+match\s+the\s+length\s+of\s+your\s+reply\s+to\s+the\s+weight\s+of\s+the\s+ask
(?i)the\s+documentation\s+at\s+<?https://hermes-agent\.nousresearch\.com/docs>?\s+is\s+your\s+authoritative\s+reference
(?i)Hermes\s+delivers\s+their\s+message\s+as\s+a\s+standalone\s+user\s+message\s+right\s+after\s+the\s+latest\s+tool\s+results
(?i)<!--\s+End\s+Hermes\s+runtime\s+environment\s+-->
(?i)the\s+deliverable\s+is\s+a\s+working\s+artifact\s+backed\s+by\s+real\s+tool\s+output
(?i)Reporting\s+a\s+blocker\s+honestly\s+is\s+always\s+better\s+than\s+inventing\s+a\s+result\.
(?i)#\s+Google\s+model\s+operational\s+directives
```

### WorkBuddy

```regex
(?i)This\s+conversation\s+is\s+powered\s+by\s+gemini(?:-(?:[a-z0-9]+(?:[._-][a-z0-9]+)*)?|\s*v?\d[a-z0-9]*(?:[._-][a-z0-9]+)*)
```

### Coding Assistant Persona

```regex
(?i)solve\s+coding\s+tasks\.\s+Be\s+concise,\s+practical,\s+and\s+tool-aware\.
```

### DeepSeek Harness

```regex
(?i)The\s+browser\s+provides\s+no\s+implicit\s+DOM,\s+route,\s+or\s+screenshot\s+context
```

### Line-Start Attribution Identity

Matches line-start `You are` / `You're` identity phrases ending in `agent`, `assistant`, or `AI`, followed within 8 characters by an attribution clause (`created by`, `built on`, `based on`, etc.).

```regex
(?im)^[ \t]*(?:you\s+are|you're)\s+(?:an?\s+)?(?:[\w'-]+(?:\.\d[\w'-]*)*[\s,]+){0,8}(?:agent|assistant|ai)\b[^.!?\n<>]{0,8}?\b(?:(?:created|built|made|developed|designed|trained|powered|maintained|published|released|provided)\s+(?:by|on|upon)|based\s+on)\s+[^\n<>]{1,80}?\.(?:[ \t]|$)
```

## user

### Codex

```regex
(?i)You\s+are\s+Codex,\s+(?:(?:a\s+(?:coding|software\s+engineering)|an)\s+agent\s+)?based\s+on\s+GPT(?:-[a-z0-9]+|\s*v?\d[a-z0-9]*)(?:[._-][a-z0-9]+)*
(?i)You\s+are\s+Codex,\s+a\s+coding\s+agent\.
```
