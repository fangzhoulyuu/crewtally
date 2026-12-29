# Crewtally Demo

An interactive portfolio demo of a staffing coordination tool for warehouses. It shows how a coordinator turns agency emails into a daily roster, and how the design handles what goes wrong on the way: follow-up replies, duplicate emails, extra workers, dropouts and overlapping shifts.

Best viewed on a desktop browser.

- All companies, people, phone numbers and emails are fictional.
- Nothing is sent. The page makes no network requests, and changes stay in your own browser.
- **Reset demo** at the bottom left restores the samples.

## Try this

The AI suggestions are simulated: every result was prepared in advance, and no AI service is connected. Two are wrong on purpose.

In **Agency Inbox**, open:

1. **SR-2104**, a clear email. Six names are filled in. Select **View source** to see where each one comes from, then confirm once.
2. **SR-2108**, an unclear email. "We're at 5 now" can mean two things, so you choose.
3. **SR-2109**, a wrong number. The AI read a start time as a headcount. The business rules stop it and point to the likely fix.
4. **SR-2110**, a wrong person. Every rule passes, but one person should stay. Only a careful reader catches it.
5. **SR-2111**, an unreadable email. The AI makes no suggestion instead of guessing.

Your original request, the earlier emails and the last jobs with that agency are next to every reply, so an odd email can be read in context.

Every recording can be undone, and AI suggestions can be switched off at the top of the inbox. Open **Roster** and choose **Past** to look back over the last two weeks.

Font and library licenses are in the `licenses` folder.
