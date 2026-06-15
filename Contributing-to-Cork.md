# Contributing Translations

Cork uses [Crowdin](https://crowdin.com/) for translations. You can access the project [here](https://rikidar.crowdin.com/u/projects/2).

## Before You Begin

1. [Register a Crowdin account](https://accounts.crowdin.com/register)

## Joining the Crowdin Project

You have two options on how to join the project, depending on whether your language is already available.

### My Language is Already Available

If your language is already available:

1. In the list of languages, click the triangle on the right side of your language to expand it
<img width="1149" height="766" alt="Snímek obrazovky 2026-05-27 v 23 46 11" src="https://github.com/user-attachments/assets/3a9d6655-ff55-4396-af1e-4664bec574b6" />
2. Click `Join`
<img width="1149" height="766" alt="Snímek obrazovky 2026-05-27 v 23 46 11" src="https://github.com/user-attachments/assets/8a1ea70c-8d71-49cd-a3d7-1c95f478725b" />
3. In the `Join Translation Team` dialog, write the following: **I want to translate Cork into my language**. 
> [!NOTE]
> While this exact message is not a requirement to get accepted, it makes it easier to distinguish people from bots.
4. Wait to get accepted

### My Language is not yet Available 

If your language is not available yet, I will need to create the language entry for you and add you manually.

To get access:
1. Join the Cork [Discord](https://discord.gg/hhgC3mGwKK) or [Mattermost](https://chat.rikidar.eu) server
2. Send me a private message, stating which language you want to translate
   - On Discord, my name is `David Bureš`
   - On Mattermost, my name is `rikidar-david`
3. Wait to get accepted

# Contributing Code

## Code Style

Cork uses SwiftLint to enforce basic coding style, along with SwiftFormat to automatically format your code. Both configuration files are included in the repo. Before you submit code, make sure your code does not introduce any new SwiftLint warnings. If you have SwiftFormat installed, I'd really appreciate if you ran it on your files with the included configuration file.

## Submitting PRs

There are a few rules and tips regarding the submission of PRs:

- Always submit PRs to `main`
- I might change the branch of your PR, depending on what your code adds or changes. Don't be alarmed, this is pretty usual