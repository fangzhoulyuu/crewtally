# Crewtally Demo

An interactive portfolio demo of a staffing coordination tool for warehouses. It shows how a coordinator turns agency emails into a daily roster, and how the design handles what goes wrong on the way: follow-up replies, duplicate emails, extra workers, dropouts and overlapping shifts.

Works on phones and computers.

- All companies, people, phone numbers and emails are fictional.
- Nothing is sent. The page makes no network requests, and changes stay in your own browser.
- **Reset demo** at the bottom left restores the samples.

## Try this

The AI suggestions are simulated: every result was prepared in advance, and no AI service is connected. Two are wrong on purpose.

The demo opens with five scenarios to try. You can also link straight to one:

1. `#tour/1`, confirm the roster. Six names are filled in. Check them and confirm once.
2. `#tour/2`, clarify the headcount. "We're at 5 now" can mean two things, so you choose.
3. `#tour/3`, check the start time. The AI read a start time as a headcount. Business rules stop it.
4. `#tour/4`, verify who's leaving. Every rule passes, but one person should stay. Only a careful reader catches it.
5. `#tour/5`, ask for missing details. The AI makes no suggestion instead of guessing.

`#app` skips the guide and opens the full product.

Your original request, the earlier emails and the last jobs with that agency are next to every reply, so an odd email can be read in context.

Every recording can be undone, and AI suggestions can be switched off at the top of the inbox. Open **Roster** and choose **Past** to look back over the last two weeks.

Font and library licenses are in the `licenses` folder.
