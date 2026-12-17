---
title: "Lightstep: Privacy Policy"
lang: en
---

# Lightstep: Privacy Policy

Effective: 18 December 2026. Version 0.3 (beta). In-app consent version `2026-12-13.1`.

## Who we are

Lightstep is developed and run by **Ekke Helm Oja**, a private individual in Tallinn, Estonia ("I").
Questions and requests: lightstep.support@gmail.com. I am the controller of your data.

## In short

Your notes are on your phone. When you record a voice note or type text, and you have allowed it, it is
sent to AI services that turn speech into text and sort your thoughts. When you ask, AI splits one item
into small steps. My server does not store or log the
content of your notes. No account is needed.

## What happens to your data

1. **Voice note.** The audio passes through my server (Supabase) to speech-to-text (OpenAI). If you have
   separately allowed the comparison of two speech-to-text services, the audio also goes to ElevenLabs
   until 31.01.2027. My server does not store the audio.
2. **Sorting.** The text passes through my server to Anthropic's AI (Claude), which sorts it into to-dos,
   shopping, notes and ideas and finds dates. If the comparison is allowed and the two services heard
   different words, the second text goes to sorting too. My server does not store the text.

   **2b. Splitting into steps.** When you tap "Split into small steps" on an item, its title and notes pass
   through my server to Anthropic's AI (Claude), which suggests a few small steps. The item's kind and the
   app's language go along, nothing else: no recording, no words of yours and no personalisation answers.
   This happens only when you tap, and only if you have allowed processing in the cloud; never
   automatically, also not for items you added by hand. The steps stay on your phone. My server does not
   store the title, the notes or the steps.
3. **Support flag.** If sorting or splitting into steps finds thoughts of self-harm or danger to oneself
   in the text, the app gets one flag for it and shows support contacts; when splitting, no steps are
   added then. The flag stays on your phone only. It is not an assessment
   or a diagnosis.
4. **On your phone.** Notes, recordings, your words, places, personalisation answers, "Today I am" and the
   patterns the app learns stay on your phone only. They are never sent to my server or to any AI. The app
   does not use iCloud sync today; your phone's own backup may include app data, depending on your iCloud
   settings. Location is used on the phone only, to find places near you. Reminders on arrival come in a
   later version.
5. **On my server** I keep only:
   - request counters against abuse: a hashed install ID and a hashed IP address (the IP is hashed with a
     secret salt that changes every day), each in an hourly window;
   - the Apple App Attest key ID and public key, to check that requests come from the real app;
   - technical logs without content: status, duration, sizes, error codes;
   - my host Supabase's own network logs for each request: time, status, duration, the app and iOS
     version (user-agent) and, at network level, possibly the IP address. No note content (audio or text)
     reaches them. They are kept for up to 30 days.

## Sensitive information

Notes may include information about your health, feelings, family, work, money or location. I send such
data to AI services only with your explicit consent, which you give in the app before anything is sent.
No box is ticked in advance. You can withdraw consent at any time in **Settings › Privacy**. After that,
nothing is sent to the cloud, including notes that were waiting; your notes stay on your phone.

## Legal bases

- Processing your notes: providing the service you ask for (GDPR Art. 6(1)(b)) and your explicit consent
  (Art. 9(2)(a)).
- The comparison of two speech-to-text services: your separate consent (Art. 6(1)(a) and Art. 9(2)(a)),
  until 31.01.2027.
- Install ID, IP counter, App Attest and technical logs: my legitimate interest in keeping the service
  secure and free from abuse (Art. 6(1)(f)).
- Beta experiment counters on the phone: your consent (Art. 6(1)(a)).

## Who receives data

| Who | For what | Where |
|---|---|---|
| Supabase | server and database | database in Frankfurt; the server functions run in the Supabase region nearest to you |
| OpenAI Ireland Ltd | speech-to-text | USA / global |
| Anthropic Ireland, Limited | sorting; splitting into steps when you tap | USA / global |
| ElevenLabs | speech-to-text comparison, only with separate consent, until 31.01.2027 | USA |
| Apple | TestFlight and App Store, under Apple's own terms | — |

These providers process data on my behalf under contract. Transfers to the USA rely on the European
Commission's Standard Contractual Clauses and, for ElevenLabs, also on the EU–US Data Privacy Framework.
OpenAI and Anthropic do not use data sent through their APIs to train their models; model training is
turned off for our ElevenLabs account.

## How long data is kept

- **On your phone:** until you delete it (Settings › Privacy › Delete all data) or remove the app.
  Done tasks and shopping are deleted by themselves 7 days after they were ticked off, tasks with their
  steps. You can change this: Settings › Keep done tasks (7 days, 30 days or Don't delete). A voice note
  or text is deleted together with the last item made from it. A voice note or text that no items have
  been made from yet stays visible in the All view until you delete it.
- **On my server:**
  - request counters (hashed install ID and hashed IP): up to 2 hours; the beta's daily total, which holds
    no ID or IP: up to 2 days;
  - App Attest keys: up to 90 days after last use;
  - technical logs without content: up to 30 days.
- **At providers:** under their terms. OpenAI speech-to-text keeps no content in abuse-monitoring logs.
  Anthropic deletes inputs and outputs within up to 30 days under its terms, unless content is flagged as
  violating its usage policy (then up to 2 years). ElevenLabs: under its terms.

## Your rights

You can access, correct, delete, restrict and port your data, and object. Most of this you can do in the
app:

- **Export my data** (Settings › Privacy): a JSON file and a readable text file, through the share sheet.
- **Delete all data** (Settings › Privacy): deletes notes, recordings, words, places, personalisation, the
  beta log and consents from the phone, and makes a new install ID.
- The server holds only hashed counters and the App Attest key. To ask about them, send me your install ID
  (Settings › Privacy, "Copy").

I reply within one month. You can complain to the Estonian Data Protection Inspectorate
([www.aki.ee](https://www.aki.ee)).

## Age

The beta is for people aged 18 and over.

## Important

Lightstep is an everyday planning tool. It is not a medical service and does not replace professional
help. If things feel hard, you can find support contacts in the app (Settings › Help).

## Changes

I will tell you about significant changes in the app before they take effect; you will then be asked for
consent again.
