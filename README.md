# EXONIDE CODEX

Professional modular structure.

## Layout

```
app/
  main.py              # Entry point
  core/                # Config, security, state
  protocol/            # Game protocol engine + protobuf
    engine.py
    message_ids.py
    pb2/
  accounts/            # Guest account generation
  web/                 # HTTP layer
    server.py          # Main web application
    handlers/          # Domain handlers (ready for split)
  utils/               # Shared helpers
templates/
static/
data/                  # Runtime data (gitignored)
tests/
```

## Run

```bash
python -m app.main
```

or with Docker / Railway (already configured).

## Notes

- Old monolithic `app.py` + `br_engine.py` have been converted into this structure.
- Protocol engine lives in `app/protocol/engine.py`.
- Web server lives in `app/web/server.py`.
- Further handler extraction into `app/web/handlers/` is the next recommended step.
