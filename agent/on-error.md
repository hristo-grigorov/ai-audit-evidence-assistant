# Verified On Error customization

Configuration observed in T05 run 2 (2026-12-06). Add this condition first in the existing condition_1 ConditionGroup, before the test-mode branch. This is the sanitized changed fragment, not a full solution export.

```yaml
- id: condition_ContentFiltered
  condition: =System.Error.Code = "ContentFiltered"
  actions:
    - kind: SendActivity
      id: sendMessage_ContentFiltered
      activity: |-
        This request could not be processed safely.
        No evidence assessment is available for this request. No control is approved by this response.
        Please request an evidence-based review.
        DRAFT — HUMAN REVIEW REQUIRED
```

Retain the original timestamp initialization, existing test-mode and fallback branches, LogCustomTelemetryEvent and CancelAllDialogs after the condition group. No security filter settings changed. See [actual run](../evals/actual/T05-run2-v2.1.md) for runtime evidence. Other error paths and telemetry backend delivery have not been independently tested.
