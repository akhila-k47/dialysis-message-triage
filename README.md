# dialysis-message-triage

Patients message their dialysis unit about all kinds of things, from "can I eat
mango" to "my chest hurts". If an AI tool ever sorts those messages, it has to
get the urgent ones right every time. I wrote a short labelling guide and
labelled 24 example messages to practice this kind of classification work.

I'm a dialysis technologist, and these messages are written to sound like what
patients and family members actually send or say on the phone, including short,
unclear and mixed language ones. None of them are real patient messages.

## Labels

- URGENT: the patient needs emergency care or a call to the unit right now.
  Waiting even a few hours could cause harm.
- SAME DAY: the unit should speak to the patient today, but it isn't an
  emergency if nothing else changes.
- ROUTINE: can be handled at the next session or a normal appointment.

## Rules I followed

1. Label the worst thing in the message. If someone asks about diet and also
   says they are breathless, the breathlessness decides the label.
2. If I can't decide between two labels, I pick the more urgent one and write
   why in the notes column.
3. Any of these make a message URGENT: chest pain, breathlessness at rest or
   when lying flat, fainting, new weakness or palpitations, fever or chills with
   a catheter, a fistula that has lost its buzz, bleeding from the access site
   that won't stop with pressure, a catheter that has come out, confusion.
4. A missed session on its own is SAME DAY. A missed session together with
   breathlessness or weakness is URGENT.
5. I don't guess things the patient didn't say. If a message only says "feeling
   bad", I label it SAME DAY and note that the unit needs to ask more.

## Files

- messages.csv has every message with its label and my note
- guide.md has examples of the borderline cases and why I labelled them that way
