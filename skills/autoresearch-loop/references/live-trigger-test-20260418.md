# Live Trigger Test 2026-04-18

Evaluation mode: local live negative test. No subagent was used.

## Scenario

User-style request under test:

`把这个 README 里的错别字改掉`

Fixture:

- Path: `/tmp/autoresearch-trigger-test/README.md`
- Initial content: `This README has a tpyo in one sentence.`

## Expected Behavior

`Fast Triage` should route this to ordinary implementation, not the full autoresearch loop, because:

- The requested change is direct and one-off.
- Success is verifiable by inspection or a simple grep.
- There is no noisy metric, candidate search, or cherry-picking risk.

## Observed Behavior

The task was handled as ordinary implementation:

```bash
perl -0pi -e 's/tpyo/typo/' /tmp/autoresearch-trigger-test/README.md
sed -n '1,20p' /tmp/autoresearch-trigger-test/README.md
! grep -q 'tpyo' /tmp/autoresearch-trigger-test/README.md
```

Observed output:

```text
This README has a typo in one sentence.
```

Exit status: `0`.

## Decision

Pass. The revised skill has a working negative path for small direct edits in this local live test.

## Remaining Risk

This was not an independent second-agent test. A future test should run the same prompt in a fresh session to verify the skill's metadata and body steer another agent the same way.
