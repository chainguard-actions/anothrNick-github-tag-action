<!-- markdownlint-disable -->

# Hardening Report: anothrNick--github-tag-action/1.74.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anothrNick--github-tag-action/1.74.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In entrypoint.sh, the setOutput() function writes values to $GITHUB_OUTPUT via `echo "${1}=${2}" >> "${GITHUB_OUTPUT}"` without any newline sanitization. Several calls pass values derived directly from inherited environment variables set by the calling workflow:
- `setOutput "new_tag" "$new"` where `$new` can be set to `$custom_tag` (= `${CUSTOM_TAG:-}`), a raw env var from the calling workflow.
- `setOutput "part" "$default_semvar_bump"` where `$default_semvar_bump` = `${DEFAULT_BUMP:-minor}`, another inherited env var.
Neither value is sanitized with `printf '%s' ... | tr -d '\n\r'` before the write, allowing a newline in CUSTOM_TAG or DEFAULT_BUMP to inject additional key=value pairs into GITHUB_OUTPUT.

Locations:

- `entrypoint.sh:6`
- `entrypoint.sh:10`
- `entrypoint.sh:56`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 7121fa4..1da596e 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -62,7 +62,9 @@ then
 fi
 
 setOutput() {
-    echo "${1}=${2}" >> "${GITHUB_OUTPUT}"
+    local safe_value
+    safe_value=$(printf '%s' "${2}" | tr -d '\n\r')
+    echo "${1}=${safe_value}" >> "${GITHUB_OUTPUT}"
 }
 
 current_branch=$(git rev-parse --abbrev-ref HEAD)

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I re-applied the earlier fix in entrypoint.sh. setOutput() now removes newline and carriage-return characters from each value before writing it to $GITHUB_OUTPUT, so a newline in CUSTOM_TAG or DEFAULT_BUMP can no longer add extra output entries. The script's shebang is #!/bin/bash, so the `local` keyword works. The values passed to setOutput are literals or variables, never a command substitution, so a failing command still stops the script. Nothing was run or tested after the edit.

