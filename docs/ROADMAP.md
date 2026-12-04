# Roadmap

This is informative direction, not operational state. Current checkpoint state belongs in [`WORK_QUEUE.md`](WORK_QUEUE.md).

## Now

- GOV-015 delivered the bounded deterministic consumer synchronization tooling
  for the reviewed GOV-013 contract ([implementation PR #31](https://github.com/rmolck/my-own-governance/pull/31)).

## Next

- Reconcile GOV-015 implementation evidence before deciding whether any real
  consumer adoption/synchronization checkpoint is justified. No consumer
  mutation is admitted by this direction.

## Later

- Add proportionate CI/hygiene for governance validation.
- Evaluate other execution adapters and schedulers.
- Consider a bounded finalizer text-format hardening checkpoint for CRLF/LF and
  end-of-file handling if later durable reconciliation admits it.

Codex CLI and systemd reference implementations are not normative requirements of the portable autonomy protocol.
