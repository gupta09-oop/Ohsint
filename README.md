# Ohsint

ChatGPT said:
OhSINT — TryHackMe Walkthrough (clean, edited version)

Author: Kshitij Gupta
Room: OhSINT (TryHackMe) — OSINT challenge
Goal: Use passive open-source intelligence techniques (image inspection, metadata, web searching, etc.) to answer a set of questions about a target from a single image.

Quick summary

This room gives you one image and asks you to extract passive intelligence from it — no active scanning or hacking. I used metadata extraction, Google searching, code inspection, and open databases to find the answers. Tools used: ExifTool (online), Google search, Twitter/X, GitHub, Wigle.net, website source inspection.

Step-by-step process
1. Inspect the image metadata

First step: extract EXIF/metadata from the image with ExifTool (I used an online ExifTool GUI). Metadata often contains author info, social handles, or other hints.

From the metadata I found a copyright/author handle which pointed to a social profile. That profile was our entry point.

2. Find the social profile and avatar

A quick search of the handle revealed a social account (X/Twitter). The profile picture (avatar) is clearly a cat — that answers one of the questions immediately.

3. Follow breadcrumbs to GitHub and blog

From the social profile I found links to other sites: a GitHub account and a personal blog. Inspecting those pages yielded location, email, and other leaked info.

4. Use Wigle.net for Wi-Fi/BSSID lookup

The target had posted a BSSID. Using Wigle.net’s advanced search with that BSSID reveals the network (SSID) associated with that access point.

5. Inspect the blog source code

Opening the blog’s page source (right-click → View Source) revealed a string that looked like a leaked password — another direct find.

Answers (from the investigation)

Q1. What is this user’s avatar of?
Answer: Cat

Q2. What city is this person in?
Answer: London

Q3. What is the SSID of the WAP he connected to?
Answer: UnileverWifi

Q4. What is his personal email address?
Answer: OWoodflint@gmail.com

Q5. What site did you find his email address on?
Answer: GitHub

Q6. Where has he gone on holiday?
Answer: New York

Q7. What is the person’s password?
Answer: pennYDr0pper.!

Tools & techniques used (concise)

ExifTool (online) — extract metadata from the image.

Google / site searches — follow handles, usernames, and image clues.

Twitter/X — profile & posted content (avatar, BSSID).

GitHub — found email address on profile.

Wigle.net — BSSID → SSID lookup.

Browser → View Source — inspect blog HTML for leaked secrets.

Notes & lessons learned

Metadata can leak surprisingly useful info; always strip it from public images if you care about privacy.

Social accounts often cross-link — a single handle can lead you to other profiles (GitHub, blog).

Publicly posted BSSIDs can be used with Wi-Fi location databases (Wigle) to identify networks.

Site source code sometimes accidentally exposes secrets — developers should never leave passwords in client-side code.

This room is a good practical demonstration of passive OSINT: observe, extract, and follow public breadcrumbs without interacting with the target’s infrastructure.
