---
title: "Crimson Chat: member lists, spell check and a peek at metadata-private Matrix"
date: 2026-12-31 21:03:28 +0100
---

A few things landed this week, and one big piece of Matrix news that is worth a few words.

## Member lists, right beside the chat

A room now shows its members in a panel on the right, whenever the window is wide enough. A button in the header, or F9, slides it in and out, and the app remembers the choice. Direct chats got a similar touch: the other person is marked Active or Online, or the app says when they were last seen, such as "Last seen today at 14:02".

The lists are grouped by name: those who ask to join, admins, moderators, members, the invited and the banned. A person who types, reads or writes something shows as Active, and stays so for ten seconds after the last sign of it. A green dot on their picture shows that they are active, or online where the server shares it. A click on one opens their page, and each person has an Invite button that turns into Invited once the server has the invite.

## Spell check

A wavy red line now marks each misspelled word once the user goes on to the next one, and never a link, a name or a number. A right click on the word offers corrections and adds it to the dictionary, and Ctrl+. or F7 offers them for the nearest typo without a move of the cursor, where Enter takes the first. The dictionaries are those of the computer, and one it lacks is downloaded from LibreOffice.

## Longer messages, in a window of their own

Enter in a list or a quote starts the next line of it, and on an empty line of it ends it. Ctrl+E, or Longer Message in the menus of the box, moves the message to a window of its own with room for a long text, and takes its reply or edit along. A row of buttons holds all the formatting, and Preview shows the message as the others will see it. Enter starts a new line there, and Ctrl+Enter sends.

The window belongs to its chat or thread, so the user can open other chats meanwhile, write a quick answer in the box, or have a window for each of several chats. Closing one puts its message back in the box, and nothing is lost when the app quits. Once a message is nearly as long as Matrix allows, the window says about how many characters are left, and one that is too long cannot be sent.

## What happened around Matrix

The Matrix.org Foundation's December blog post is a long one, and the short version is that the network is getting a lot of attention to privacy. The big news is that all four pillars of Matrix 2.0 have passed final comment period, and Sliding Sync, Next Gen Auth (OIDC), Invisible Crypto and MatrixRTC have been approved for merge. OIDC and Invisible Crypto have even been merged and released.

The post then goes deep into metadata privacy, which is the part I found most interesting. Today, the server can see who is talking in which room, who is in the room, when they talk and what devices a user has. The Foundation is experimenting with ways to hide that, including a client-side room DAG called Tachyon, where the server simply becomes a naive store-and-forward queue and the rooms exist only on the clients. The work is experimental and not production-ready, but it is a fascinating look at where the network could go.

The post also mentions Neutrino, a lightweight homeserver that runs inside the client, and mixnets, which route messages through a network of mix servers so that nobody watching can match what goes in to what comes out. The whole thing is a thought experiment, and the Foundation is clear that none of it is secure or ready for use.

If you want to read more, the [blog post](https://matrix.org/blog/2026/12/24/metadata-private-matrix/) is long but worth it.

## A few more

Saved Messages is always in the list of chats, pinned at the top until the user unpins it. A chat with a message that the user has not sent yet shows it as "Draft: ..." in place of the latest message. And the app now shows the edits of a message: a click on the word edited, or Show Edits in the menu of the message, lists every version of it with its time, the newest first, and marks the words that are new in each.

That is the week. If you have a favourite new thing, tell us.
