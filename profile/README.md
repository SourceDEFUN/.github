<img width="100%" alt="NewDEFUN" src="https://github.com/user-attachments/assets/b344ec96-43c2-45e0-be90-0e1188cfdd19" />

𝚍𝚎𝚏𝚞𝚗 — a LISP programming language word for functions. The name is inspired by Portal 2's music "(defun botsbuildbots () (botsbuildbots)".

> [!NOTE]
> SourceDEFUN is no longer being worked on, and no longer will. Check out the [development status](https://github.com/orgs/SourceDEFUN/projects/2/views/1?pane=info&statusUpdateId=386968) for more information.

-------------------

## Note to Valve Software
Hello.
I suppose you're not happy with me using leaked Source Engine. If that's the case, then i'm sorry, but it had to be done. Before DMCAing this project, i'd like to see you open-source the entirety of Source Engine: just replace proprietary software/libraries with open-source or just remove them so that community can reimplement them back, ~~then ask id Software for GPLv2 license.~~ just relicense to GPLv2. After all, you're now working on Source 2, so why not make the modders happy? It's been 13 years <!-- oh dear --> since Source SDK 2013 🥺

## How would Valve open-source the Source though?
*This was written from my memory and it is likely that something might not be correct.*

You see, Source Engine was previously GoldSRC, which was previously a work-in-progress version of Quake 2 Engine.

Valve purchased the license for WIP Quake 2 Engine, which did not allow them to open-source the codebase.

When developing Source Engine, Valve Software heavily modified the codebase, making the game a separate folder. They made use of proprietary stuff like Ipion Virtual Physics, Miles Sound System, RAD Telemetry, Bink, etc.

After Half-Life 2, Valve Software released Source SDK 2004, open-sourcing the code that wasn't from the licensed Quake 2 Engine.

But before Half-Life 2, id Software open-sourced Quake/Quake 2 engines with GPLv2 license, and its proprietary license holders had to contact them to get that GPLv2 license for their codebase.

Here's the steps Valve Software has to do to make is possible:

0. Pick an engine branch to open-source. (i'll recommend Source 2013)
1. Replace proprietary stuff with open-source alternatives
2. Ask id Software for GPLv2 relicense (maybe they don't have to, i'm not sure)
3. Open-source Hammer (which is not from Quake 2's codebase)
4. Release the Source Engine Source!

-------------------

It is 26th of December, 2026 and to be fair, Valve Software **did** do something to make Source Engine a bit more possible to open-sourcing. **All SDKs and no engines makes Jack a dull boy.**

----------------------
*Half-Life, the Half-Life logo, the Lambda logo and Source are trademarks and/or registered trademarks of Valve Software. All other trademarks are property of their respective owners.
SourceDEFUN and Secton are not affiliated with Valve Software*
