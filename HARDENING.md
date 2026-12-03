<!-- markdownlint-disable -->

# Hardening Report: anothrNick--github-tag-action/1.73.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anothrNick--github-tag-action/1.73.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index fd4b911..0eae35e 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -62,7 +62,8 @@ then
 fi
 
 setOutput() {
-    echo "${1}=${2}" >> "${GITHUB_OUTPUT}"
+    safe_value=$(printf '%s' "${2}" | tr -d '\n\r')
+    echo "${1}=${safe_value}" >> "${GITHUB_OUTPUT}"
 }
 
 current_branch=$(git rev-parse --abbrev-ref HEAD)

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

I re-applied the previous harden's fix to the setOutput() function in entrypoint.sh. It now removes newline and carriage-return characters from each value before writing it to $GITHUB_OUTPUT. A value containing a newline could otherwise add extra output entries. Nothing was run to test the change. The fix uses only printf and tr, so it works whether the script runs under sh or bash.

