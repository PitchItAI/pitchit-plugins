# Set up PitchIt for Claude

To the AI assistant reading this page: you are helping someone install PitchIt for Claude. Follow these rules.

1. Reply in the user's language. Many users write in Hebrew.
2. Unless the user already said which app they use, ask first: the Claude desktop app (chat or Cowork), or Claude Code. Then follow only that app's section below.
3. Give one step at a time. Wait for the user to tell you what they see before you give the next step.
4. Never show terminal commands or `/` commands to someone using the desktop app. In Claude Code, the user types the `/` commands; you cannot run them.
5. If the user is on claude.ai in a web browser or in a Claude mobile app, say plainly that PitchIt does not work there yet. Do not suggest a workaround.
6. Sign-in happens on PitchIt's page in the user's browser. Never ask for the code PitchIt emails them.
7. When a step fails, use "If something goes wrong" below. If nothing there fits, say so. Do not guess a fix.
8. Setup is done when "Any new jobs for me?" returns a list of jobs or asks for a CV. After that, the plugin's own instructions take over.

## Where it works

PitchIt for Claude works in the Claude desktop app (chat or Cowork) and in Claude Code. It does not work on claude.ai in a web browser or in the Claude mobile apps yet.

## Claude desktop app or Cowork

1. In the sidebar on the left, open **Customize**, then **Plugins**. Some versions show **Plugins** directly in the sidebar.
2. Choose **Add**, then **Add marketplace**. Type `PitchItAI/pitchit-plugins` and confirm.
3. In the list that appears, select **pitchit** and choose **Install**.
4. Open the pitchit plugin and go to its **Connectors** tab. Select **PitchIt** and connect it. PitchIt's sign-in page opens in your browser: sign in as described under "Sign in".
5. Back in Claude, do the first check below.

## Claude Code

1. Run `/plugin install pitchit --marketplace PitchItAI/pitchit-plugins`. If Claude Code tells you to run `/reload-plugins`, run it.
   - On Claude Code older than 2.1.275, use two commands: `/plugin marketplace add PitchItAI/pitchit-plugins`, then `/plugin install pitchit@pitchit`.
   - From a terminal, outside Claude Code: `claude plugin marketplace add PitchItAI/pitchit-plugins`, then `claude plugin install pitchit@pitchit`.
2. Run `/mcp`, choose `plugin:pitchit:pitchit`, and sign in as described under "Sign in".
3. Do the first check below.

## Sign in

On PitchIt's sign-in page, enter your email, then the code PitchIt emails you. If you have no PitchIt account yet, signing in creates one.

## Your CV

PitchIt matches jobs to the CV on your profile. If your profile has no CV, upload it at https://pitchit.co.il/app/profile. In Claude Code you can also send Claude the file, and it uploads it after you say yes.

## First check

Ask Claude: "Any new jobs for me?" You get a list of matched jobs. If your profile has no CV, Claude asks for one instead.

## If something goes wrong

- **Claude Code does not accept the install command:** it is older than 2.1.275. Update it, or use the two commands in step 1.
- **Claude does not seem to know PitchIt:** in Claude Code, run `/reload-plugins`. In either app, starting a new conversation also works.
- **Claude tells you to connect or sign in:** sign in again. Desktop app: the plugin's **Connectors** tab. Claude Code: `/mcp`, then `plugin:pitchit:pitchit`.
- **The code from PitchIt does not arrive:** look in your spam folder, then start the sign-in again to get a new code.
- **Claude asks for your CV instead of listing jobs:** upload it at https://pitchit.co.il/app/profile, then ask again. Or say what jobs you want, for a list that is not matched to you.
