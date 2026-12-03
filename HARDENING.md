<!-- markdownlint-disable -->

# Hardening Report: anothrNick--github-tag-action/1.75.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anothrNick--github-tag-action/1.75.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. In entrypoint.sh, the setOutput() function writes values to $GITHUB_OUTPUT using `echo "${1}=${2}" >> "${GITHUB_OUTPUT}"` without any newline sanitization. The values written — including $custom_tag (from CUSTOM_TAG env var), $tag, $new, $part, $default_semvar_bump (from DEFAULT_BUMP), and $suffix (from PRERELEASE_SUFFIX) — are all derived from environment variables set by the calling workflow. These are inherited process env vars that a calling workflow can set to arbitrary values, including values containing newlines that could inject additional key=value pairs into GITHUB_OUTPUT. The required sanitization step (`printf '%s' "$VAR" | tr -d '\n\r'`) is absent before every write.

Locations:

- `entrypoint.sh:68`
- `entrypoint.sh:69`
- `entrypoint.sh:70`
- `entrypoint.sh:71`
- `entrypoint.sh:72`
- `entrypoint.sh:73`
- `entrypoint.sh:74`
- `entrypoint.sh:75`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 7aaf4c6..0e98903 100755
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

I re-applied the earlier fix to setOutput() in entrypoint.sh. It now removes newline and carriage-return characters from each value before writing it to $GITHUB_OUTPUT, so a value with a newline in it can't add extra key=value lines. I didn't run anything to test the change. Every output the script writes goes through this one function, so the fix covers all eight lines in the finding. The script is bash, so using `local` there is fine.

