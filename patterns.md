# Patterns

These notes used to be the top half of this list's README. A list should be entries, so they live here now. They are opinions, not standards.

## Gate by irreversibility, not by money

Sort what an agent does by whether it can be undone.

- Reading, querying and drafting can run on their own.
- Sending a customer email, issuing an invoice or overwriting a deal stage cannot be taken back. Those wait for a person, and each one leaves a record of who approved it.

OWASP files unchecked write access under [LLM06: Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/). A smarter model does not fix that. Fewer permissions and an approval step do.

## Draft after the call, approve once

A rep should not click through a dozen tabs after every call. The call already happened; the record can be drafted from it.

```
[ Call: Zoom / Meet / phone ]
             |
             v
   [ Transcript and notes ]
             |
             v
      [ Extraction ]
             |
    +--------+--------+
    v        v        v
 [ CRM ]  [ Ticket ]  [ Recap email ]
 (draft)   (draft)     (draft)
    +--------+--------+
             |
             v
   [ One approval step ]
             |
             v
  [ Writes go out together ]
```

What makes this work in practice:

- The CRM field carries the buyer's own words, not a summary of them.
- The ticket carries the reproduction steps the customer described.
- The recap is drafted and waits. Nobody's name goes on an email they did not see.

## The CRM is a record, not a to-do list

If a field only gets filled because a rule forces a rep to fill it, the data is a guess typed under pressure. Pull it from the call or the inbox, show where it came from, and let a person confirm it.
