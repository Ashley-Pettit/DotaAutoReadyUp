# Dota Auto Ready Up

Clicks into your Dota 2 game when it's ready, so you don't miss it while you're making a coffee. It can also send a message to your phone.

## Get started (ask Claude to help)

You need a Windows PC and **Power Automate Desktop**, a free Microsoft app. Any Claude plan is fine for this one, and other AI apps should work too.

1. Open [the script](https://github.com/Ashley-Pettit/DotaAutoReadyUp/blob/main/Code) and press the copy button at the top right of the code.
2. Open [Claude](https://claude.ai) and paste in this message, with the script underneath it:

   ```
   I want to use this Power Automate Desktop script to click into my Dota 2 games when they're ready.
   I don't want the email messages. Remove those parts and give me the finished script to copy.
   Then walk me through setting it up, one step at a time. I'm not technical.
   The instructions are at https://github.com/Ashley-Pettit/DotaAutoReadyUp

   Here's the script:
   ```

3. Follow the steps Claude gives you.

**It doesn't click?** The script looks for the words "YOUR GAME IS READY" on one part of the screen, and that spot depends on your screen size. Send Claude a screenshot and your screen resolution, and ask it to fix the numbers.

---

# The nerdy bit

Everything below is for people who want to do it by hand or know how it works.

## Set it up by hand

1. Download Power Automate Desktop.
2. Create a new flow.
3. Copy the text in the file called `Code`.
4. Paste the text into your new flow.
5. Sort out the emails (see below), or the flow will try to use addresses that aren't yours.
6. Run the flow and enjoy!

## Emails and phone messages (optional)

The flow sends an email through Outlook on your PC when it starts searching and when a game is ready. That email can set off a notification on your phone.

**Don't want them?** Delete every step that starts with `Outlook`.

**Want them?**

1. Get a phone app that turns emails into notifications. On iPhone I use Pushover, which is a paid app on the App Store.
2. Open Pushover and find your email address.
3. Put that address in `YourEmailAddress` at the top of the flow.
4. Put your own Outlook address in `YourFromAddress`, and in the `Account` box of the two "Your Dota Game is Ready" steps.

## How it works

It reads the screen for the words "YOUR GAME IS READY" while Dota 2 is in front. When it sees them it clicks the button just below, then goes back to watching.
