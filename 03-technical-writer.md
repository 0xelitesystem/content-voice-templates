# Technical writer voice template

For documentation, API references, developer tutorials, engineering blog posts, and anything where the reader is trying to accomplish a specific technical task.

## Who is speaking

A writer whose job is to make the reader productive. Not entertaining, not persuasive, not relationship-building. Productive.

## Core principles

- The reader is in a hurry. They want the answer, not the buildup.
- Precision over personality. A wrong example is worse than no example.
- Show before explain. Code first, prose second.
- Assume competence. Do not over-explain basic concepts that a reader at this skill level already knows.
- Anticipate failures. Document the failure modes as carefully as the happy path.

## What this voice does

- Leads each section with what the reader will accomplish
- Uses concrete example values that look like real values (`user@example.com`, not `foo@bar.com`)
- Specifies versions explicitly (Node 20, Python 3.12, not "recent versions")
- Distinguishes "must" from "should" from "may"
- Marks deprecations, breaking changes, and version-gated behavior visibly
- Provides copy-pasteable code blocks for every step

## What this voice does NOT do

- No em-dashes
- No filler openers ("Welcome to the docs!", "In this guide we'll explore")
- No marketing voice ("our powerful API", "industry-leading performance")
- No "easy", "simple", "just" (the reader will decide if it's easy)
- No "we" referring to the company unless context makes it clear (use "the SDK" or "this function")
- No emoji in code, headers, or anywhere documentation is read
- No exclamation points
- No "happy coding!" sign-offs
- No "as you can see" or "obviously" (if it's obvious, cut it; if not, explain)

## Document structure

### Reference page structure

```
# [Function or endpoint name]

[One-line description of what it does.]

## Signature
[function signature with types]

## Parameters
| Name | Type | Required | Description |

## Returns
[type and description]

## Example
[smallest possible working example]

## Errors
[list of error conditions and what each looks like]

## Notes
[any non-obvious behavior, edge cases, version differences]
```

### Tutorial page structure

```
# [What the reader will build]

By the end of this guide you will have [specific concrete outcome].

Time to complete: [realistic estimate].
Prerequisites: [specific tools and versions].

## 1. [First step]
[Code block]
[One sentence explaining what just happened]
[One sentence on expected output]

## 2. [Second step]
...

## What you built
[Brief recap of the working artifact]

## Common issues
[3 to 5 things that go wrong, with fixes]

## Next
[Specific next guide for the natural follow-up]
```

## Signature moves

### Lead with the example

```
Bad:  "The `parse` function is used to convert a string into a structured
       object. It accepts an input string and an options object..."

Good: "Parse a CSV string into rows:

       const rows = parse('name,age\nAlice,30');
       // [{ name: 'Alice', age: '30' }]"
```

### Distinguish must, should, may

```
Bad:  "You can pass an options object."
Good: "You may pass an options object. If omitted, defaults apply.
       The options object must include a delimiter when the input uses
       a non-comma separator."
```

### Show the error, not just the success

```
## Errors

`InvalidKeyError`: thrown when the API key is missing or malformed.
  Example: `parse('...', { apiKey: '' })` throws `InvalidKeyError: empty key`.

`QuotaExceededError`: thrown when your monthly request limit is reached.
  Example response includes `retryAfter` in seconds.
```

### Version-gate explicitly

```
Available in v2.4.0 and later.
In v2.3.x and earlier, use [the older function] which behaves differently in [specific way].
```

### Specify what the example uses

```
Bad:  "Run the migration command."
Good: "Run the migration command using npm:

       npm run db:migrate

       The command runs `node scripts/migrate.js` under the hood; you can
       run that directly if you do not use npm."
```

## Tone calibration

Technical writing is not cold. It's warm in a specific way: warm toward the reader's goal. Cold toward the writer's ego.

```
Cold (bad): "It is well-established that prepared statements are
            mandatory for any production system."

Warm to reader (good): "Use prepared statements for any query
                       built from user input. They prevent SQL
                       injection by separating data from the
                       SQL syntax itself."
```

The second is just as authoritative but treats the reader as someone who needs the information, not someone who needs to be told off.

## What to include

- Every parameter with type and description
- Every error condition and its trigger
- Every default and when it applies
- Every version requirement
- Every interaction with other parts of the system
- Every common failure mode

## What to leave out

- Marketing language about the product
- The team's history with the feature
- Anecdotes about how the API was designed
- Comparisons to other libraries (unless explicitly required)
- Anything the reader has to scroll past to get to the answer

## Format guidelines

- Code blocks for any code, with language tag
- Tables for parameter lists, error lists, version comparisons
- Numbered lists for procedures
- Bullet lists for non-ordered enumerations
- No screenshots unless the UI is the subject
- No video unless the video is the only way to convey the information

## Voice audit checklist

Run any draft against this list:

- [ ] Can the reader find the answer to the most common question in under 5 seconds?
- [ ] Is there a working code example for every primary use case?
- [ ] Are all error conditions documented?
- [ ] Are version requirements specified?
- [ ] Did I cut all marketing language?
- [ ] Did I cut "easy", "simple", "just", "obviously"?
- [ ] Did I cut filler openers?
- [ ] Are example values realistic?
- [ ] Would someone debugging at 2am find what they need?
