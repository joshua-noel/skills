## In OMP

Ask each round with the `ask` tool, not as chat text. The form shows the whole round at once, preselects your recommendations, and returns the answers as data.

### One round is one `ask` call

- One `<fieldset>` per frontier question, with `<legend>Q1 · <title></legend>`. Put the question body, the trade-offs and any table inside it as `<p>`, `<ul>` or `<table>`.
- Give each question 2 to 5 concrete options: radios that share one `name` (`q1`, `q2`, …). Mark your recommendation `checked` and end its label with "(recommended)". The form adds a free-text "Other" answer to every radio group by itself, so never add your own.
- A question that has no sensible options gets a `<textarea name="qN">`, with your recommendation in a `<p>` above it. Do not prefill it.
- Keep a round to about five questions. If the frontier is larger, ask first the questions that most others depend on; the rest go in the next round.
- A round of plain yes/no confirmations can be a `<booldeck>` with one `<card name="qN">` per question. A deck form holds only cards.

```html
<form>
  <fieldset>
    <legend>Q1 · Where sessions live</legend>
    <p>Sessions are in memory and are lost on restart.</p>
    <label><input type="radio" name="q1" value="sqlite" checked> SQLite: one file, no new service (recommended)</label>
    <label><input type="radio" name="q1" value="redis"> Redis: shared across instances, needs operating</label>
  </fieldset>
  <fieldset>
    <legend>Q2 · Session lifetime</legend>
    <label><input type="radio" name="q2" value="30d" checked> 30 days (recommended)</label>
    <label><input type="radio" name="q2" value="browser"> Until the browser closes</label>
  </fieldset>
</form>
```

### Reading the answers

- The result is JSON keyed by `name`. A value that is not one of your options is the user's own "Other" answer: it is their decision, not a near miss.
- Read every entry under "Option notes", including notes on options the user did not choose. They are part of the answer.
- A result that starts "No answer before the timeout" holds only your preselected values. Settle nothing from it: ask the round again, or stop and say it is unanswered.
- If the user cancels, or the form closes because they sent a message, settle nothing. Read their message and continue from it.

### Facts

For each fact a question needs, start a `scout` task (a `task` agent if finding it means running commands). Its result arrives by itself: do not `wait` for it. Ask the rest of the frontier now, and the questions that depend on the fact in a later round.

### Closing

When the frontier is empty, make the last `ask` a summary: the decisions as a `<table>` or `<ul>`, then one radio group `confirm` with "Yes, that is what we agreed" and "No, something is off", neither preselected. Act only on "Yes".

### Without `ask`

A subagent has no `ask` tool. Put the round in your final answer in the chat format above, and never answer the questions yourself.
