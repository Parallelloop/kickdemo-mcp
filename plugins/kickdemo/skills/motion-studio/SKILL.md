---
name: motion-studio
description: Plan, design, review and change Kickdemo Motion Studio product videos, only through the Kickdemo connector's tools. Use when the user wants a product walkthrough, launch film, explainer, motion graphic or SaaS ad for their app, or wants to change, preview, share or export a Kickdemo video.
when_to_use: The user asks for a product, launch, explainer or demo video, a motion graphic or an ad for software, or mentions Kickdemo, Motion Studio or one of their Kickdemo videos.
argument-hint: "[what to make or change, e.g. a video for your product's website]"
---

# Kickdemo Motion Studio videos

## Only through the Kickdemo connector

Every step goes through the kickdemo MCP tools (`list_videos`, `generate_video`, `get_job_status`
and the rest below). The video is made, stored and rendered by Kickdemo in the user's account.

- Never make the video yourself: no web pages, code, animation, scripts or slides of your own, no
  other video or animation skill or tool, and no files in the user's project.
  Not as a stand-in, a draft or a "quick version" while waiting.
- Before anything else, check that the kickdemo tools are available to you. If they are not (the
  connector isn't added, isn't signed in, or its tools are missing), stop. Tell the user the
  Kickdemo connector needs to be connected and signed in to their Kickdemo account (in Claude Code:
  the kickdemo entry in the MCP servers list; in the Claude app: Settings, Connectors), and continue
  once they say it's done. Do nothing else for the video meanwhile.
- If a kickdemo tool fails or refuses (plan, credits, a busy video), tell the user what it said and
  what they can do. Don't work around it by building the video another way.

If the user hasn't said what they want, ask: a new video (from a description or their website),
changes to one of their videos (`list_videos` shows them), or a look at a video.

The kickdemo MCP server builds animated product videos in the user's Kickdemo account: it writes the
copy, lays out the product's screens as an interface design, and Kickdemo's own player renders those
designed screens with motion, like slides exported as a video. It makes no voice and no AI footage. Every video is a project with a `video_id`.

## Make a new video

1. Find or make the video. `list_videos` shows the user's videos; `create_video` makes an empty one.
   For a workspace the user was invited to, get its id from `list_workspaces` first.
2. If the user gave a website, run `read_website` on the video. It reads the product's name, summary,
   features, brand colours and logo, and every later generation for that video uses them.
3. Start the film with `generate_video`. Pass what the user said about the product as `description`
   (problem, key features, audience, the closing line), the `product_name`, and colours only if the
   user named them. Use `kind: "ad"` only when the user asks for an ad. Without a description, the
   website read is used. If the user wants a quick start with no AI credits, offer `list_templates`
   and `use_template` instead.
4. Tell the user it takes about 3 to 6 minutes, then follow it with `get_job_status` about every
   30 seconds. Report the steps it goes through only briefly.
5. When the job is done, its first answer carries a picture of every screen in its complete final
   look and a private `preview_url` (it plays the video for 7 days, the video stays unshared). Show
   the user the pictures, give them the `preview_url` and the `studio_url`, and summarise the film
   screen by screen. The pictures are sent only once; `preview_video` draws them again later.

## Check a video

- `get_video` lists the screens in order: title, length, headline, voice-over line, and whether AI
  made it (only those screens can be edited or restyled). It also returns a fresh `preview_url`.
- `preview_video` returns pictures of each screen's final look (default), as it first appears
  (`moment: "built"`), or at exact times of the film (`times_seconds`).
- Look at the pictures before saying a video is good: words cut off, empty panels, text hard to read
  on its background, a screen that doesn't show what its headline promises. Point out what you see.

## Change a video

- One screen's content or layout: `edit_screen` with the screen number and a plain instruction
  (`mode: "redesign"` builds that screen again from scratch). Takes about 1 to 2 minutes; its done
  answer carries a picture of the new screen.
- Colours, font, background pattern, framing or a headline, without AI or credits: `restyle_video`.
  Its done answer carries pictures of every screen.
- Voice-over is not made through these tools: films made here are silent. The user can record or
  add a voice-over for each screen in the studio (`studio_url`, Sound tab). Edits keep a screen's
  existing voice-over.
- Every change is saved in the video at once; the user can also open `studio_url` to edit by hand.

## Share and export

- `share_video` turns on a public link anyone can open. Only use it when the user asks to share
  publicly; for checking the video themselves, the private `preview_url` is enough.
- `export_video` renders an MP4 (about 3 to 6 minutes for a one-minute film). When it is done the
  owner also gets an email; `get_job_status` then gives a link to the MP4 that works for 10 minutes.

## Good to know

- Generations, screen edits and website reads use the workspace's AI credits. Ask
  before starting more than one generation.
- At most two jobs run at a time for a user. A job is kept for 6 hours.
- Screen numbers start at 1. Generated films are 16:9.
- If a tool says the plan doesn't include Motion Studio, the user needs Kickdemo Scale, Team or
  Growth (or a workspace on one of those).
