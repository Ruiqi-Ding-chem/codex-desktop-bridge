# Changelog

## 0.1.2 (unreleased)

- Fixed: visible mode could return the answer of another thread. If no new thread matched the prompt, it took the newest one in the folder, including background runs, and it compared only the first 40 characters. It now compares the whole prompt, ignores background runs, and returns no answer unless exactly one new thread matches; otherwise it lists the candidates so the user can say which one is theirs.
- A visible follow-up reports `prompt_matched`, with a warning when the answer is to a different message than the prefilled one.
- Background mode was not affected: it uses the session id that Codex reports.

## 0.1.1 (unreleased)

- `models` and `doctor` report the Codex client version and add a note when it differs from the last tested one (0.177.3), as a reminder to re-check the model list, the app's default model and whether background threads stay out of the thread list.
- Tested with Codex desktop app 26.1209 (Codex client 0.177.3), whose model list adds GPT-6.3-Astra as the new default. Background threads still don't appear in the app's thread list.
- The Chinese README is removed; the README is English only, so there is one description to keep up to date.

## 0.1.0 (unreleased)

First public version.

- Background mode: `run` and `continue` through `codex exec`, with model, reasoning effort, sandbox and project chosen per run.
- Visible mode: `visible` opens a prefilled new thread, or a prefilled follow-up, in the Codex desktop app and waits for the answer.
- `doctor`, `projects`, `models`, `read` and `open`.
- Tested with Codex desktop app 26.1111 (codex-cli 0.169.1) on Windows 11.
