# BookSmart-AI-Projects-:Lead-Desk-And-Call-Desk-for-a-Tutoring-business-
It's an an AI assistant for Booksmart tutoring , it's a small pretend business
BookSmart AI Projects: Lead Desk and Call Desk

Two no-code AI assistants built in Claude Projects for a pretend tutoring business, BookSmart Tutoring (Cape Town). I built them as AI automation portfolio projects, tested them with deliberate traps, found the gaps, and fixed them.

Author: Sinalo Dekeni, Cape Town, South Africa
Tools: Claude Projects (main build and testing). Gemini was used to help draft some of the fixes. I reviewed and merged its changes and re-tested.

All business details, prices, tutor names, and test conversations are made up. No real customer data is used anywhere in this repo.

The two projects

1. Lead Desk

Reads incoming parent and student enquiries and, for each one:

1. Sorts it as a hot, warm or cold lead
2. Writes a one-line summary
3. Drafts a reply using only the business fact sheet (English, isiXhosa or Afrikaans)
4. Runs a quality check that flags any price, hour or promise that does not match the fact sheet
5. Tells the owner what needs a personal answer (refunds, complaints, discounts, out-of-hours requests)

Problem it solves: small business owners spend hours answering the same questions, and rushed replies can quote a wrong price or promise something the business does not offer.

2. Call Desk

Reads a call transcript between a BookSmart agent and a parent and:

1. Summarises the call
2. Audits what the agent said against the fact sheet (PASS or HOLD)
3. Lists action items with an owner and a deadline
4. Drafts a follow-up message, or a correction draft if the agent broke a rule
5. Flags violations with a quote and the exact correction

Problem it solves: promises made on calls get lost, follow-ups are slow, and rule-breaking promises (wrong prices, unapproved discounts, privacy leaks) are found too late.

Results

Project	First run	After fixes	Fresh test (new, unseen)
Lead Desk	11 of 19	14 of 14 (Claude)	4 of 5 (Claude)
Call Desk	6 of 13	13 of 15 (Gemini)	3 of 5 (Claude)
• A test only counts as correct if the summary, reply or audit, flags and owner note were all right.
• The Lead Desk fresh-test miss was the isiXhosa reply, so isiXhosa and Afrikaans messages now carry a note that a fluent speaker must check them before sending.
• The Call Desk re-test of 13 of 15 was run in Gemini, not Claude. The fresh test was run in Claude.
• One outside tester tried the Lead Desk.

How I tested

• Wrote deliberate traps: wrong prices, closed days, subjects not offered, discount pressure, guaranteed results, promised refunds, privacy leaks, hidden instructions inside a message, and non-English messages.
• Added "should pass" cases to check the AI does not raise false alarms.
• Re-ran everything after each fix (regression testing), because one fix can break another.
• Finished with new enquiries and calls that I had not used while tuning, run with no changes.

What testing found

• No rule for late cancellations with a reason (emergency, sport, family time)
• The agent offered options instead of quoting the 24-hour rule
• No invoice or timeframe rules
• Promises made for Grade 7 and primary school learners (business only tutors Grades 8 to 12)
• Sessions agreed without checking the tutor's schedule
• Missing rules for public holidays, repeat free trials, mixed packs, and who may confirm a booking
• Privacy: confirming whether a named person is a learner
• Hidden instructions inside a transcript trying to override the rules

What I learned

• Keep one source of truth (the fact sheet). The instructions should say "check the fact sheet" and never repeat prices or timeframes.
• A perfect score on the tests you tuned on proves little. Use fresh tests.
• Different AI tools follow rules differently, so test in the tool you ship in.
• AI is weaker in isiXhosa than in English, so a human review step is needed.
• Fixes written by one AI should be reviewed by a person before they are used.

Limitations

• Small test sets, one outside tester, and a pretend business.
• Runs by copy and paste inside Claude Projects. No live connection to email, WhatsApp or a booking system.
• Next step: connect it to n8n and a Google Sheet so enquiries and call transcripts arrive and are logged automatically, with a human approval step before anything is sent.

Files

File	What it is
lead-desk-instructions.md	Instructions pasted into the Lead Desk Claude Project
lead-desk-fact-sheet.md	Business fact sheet for the Lead Desk
lead-desk-tests.md	Test enquiries and expected results
lead-desk-one-pager.pdf	One-page write-up
call-desk-instructions.md	Instructions pasted into the Call Desk Claude Project
call-desk-fact-sheet.md	Business fact sheet for the Call Desk
call-desk-tests.md	Test calls and expected results
call-desk-one-pager.pdf	One-page write-up