<p align="center"><a href="https://visitward.netlify.app"><img src="images/01-cover.webp" alt="Visitward: it is 9:47 pm, the office is closed, someone just wrote" width="100%"></a></p>

# Visitward: every enquiry answered, every visit on the way

Visitward answers the people who write to or call a **home services company** (cleaning, plumbing, heating, roofing) the moment they do. It asks what is missing, offers only the times the van can really reach, books the visit, and calls a person when it does not know.

### [Try the live demonstration](https://visitward.netlify.app)

[How it works](#how-it-works) · [What it changes](#what-it-changes-for-a-company) · [Screens](#screens) · [What is proved](#what-is-proved-and-what-is-not) · [Contact](#contact) · [En français](#en-français)

> This repository shows the product in pictures. The source code is not published. The screens are real; the company and its customers are made up.

## The problem

A homeowner with a leaking gutter writes to several companies. A slow answer can cost the job. And the message arrives at night, during another job, or while driving. Then the visit lands at the other end of the city.

## How it works

<img src="images/02-how-it-works.webp" alt="Someone writes, it understands, it does the maths, the customer picks, the team drives" width="100%">

1. **Someone writes.** A text, a web form, or a call nobody picked up. The company's phone rings first; the caller only gets a text if nobody answers.
2. **It understands.** The service, the place, the wishes. It only asks for what is missing.
3. **It does the maths.** Opening hours, visits already booked, and driving time before and after. Short detours and short waits come first.
4. **The customer picks.** The time is checked again at the last second, then locked.
5. **The team drives.** The visit is in the diary, with the conversation behind it.

An AI can help to *read* a message. It never writes to the customer, never sets a time and never invents an answer.

## The visit that fits the round

<img src="images/03-round.webp" alt="The round of the day on the real streets of Austin, with the new visit on the way" width="100%">

The demonstration runs on the real streets of Austin, Texas. The new visit sits between two others, where the van was already going.

## Twelve people at once

<img src="images/04-twelve.webp" alt="Twelve enquiries in the same second, shown on the city" width="100%">

Twelve people write in the same second. Each gets an answer, and no time is given twice.

## It rains

<img src="images/05-rain.webp" alt="A day called off, every customer told with new times" width="100%">

One click calls off the day. Every customer is told, with new times worked out for them.

## What it changes for a company

| Today | With Visitward |
|---|---|
| Messages from the evening wait until morning | They are answered when they arrive |
| A missed call is often a lost customer | The caller gets a text straight away |
| Visits are scattered across the city | The times offered are the ones near the round |
| Two people promise the same hour | The database refuses the second one |
| Rain means an afternoon on the phone | One click, and everyone has new times |
| A robot that makes up prices and promises | Only answers the company wrote; the rest goes to a person |

## Screens

| | |
|---|---|
| <img src="images/06-unknown.webp" alt="A question nobody wrote the answer to"><br><sub>**It does not guess.** No answer written down: a person is called.</sub> | <img src="images/07-conversations.webp" alt="Conversations, with the one waiting for a person on top"><br><sub>**Conversations.** The customer who needs you is at the top.</sub> |
| <img src="images/08-diary.webp" alt="The diary, day by day"><br><sub>**Diary**, with a way to call off a whole day.</sub> | <img src="images/09-settings.webp" alt="Services, hours, and a test conversation"><br><sub>**Settings.** Services, hours, area and answers, with a trial before saving.</sub> |
| <img src="images/10-journal.webp" alt="Every decision and its reason"><br><sub>**Journal.** Every decision has its reason. A changed line shows.</sub> | <img src="images/11-phone.webp" alt="Visitward on a phone"><br><sub>**On a phone**, in English or French.</sub> |

## What it connects to

- **Phone line:** text messages and calls, through Twilio.
- **Calendar:** Google, Outlook or Apple, by iCal address, both ways.
- **CRM:** each event is sent, signed, to the address you choose (n8n, Make, Zapier or your own software).
- **Web forms:** one address to post to.

## What is proved, and what is not

<img src="images/12-proof.webp" alt="50 of 50 enquiries answered, one visit when fifty people chose the same hour, no message sent twice" width="100%">

- **Proved on test data:** the figures above, from the last full run, on one computer.
- **Not yet done:** no real company uses it, and no real Twilio, calendar, CRM or AI account has been connected. These parts follow the providers' documentation and were tested with simulated requests.
- **Driving times** come from real roads in the demonstration and are estimated from distance elsewhere. Traffic is not counted.

## Contact

[LinkedIn](https://www.linkedin.com/in/ismaelladjohounlou) · [Upwork](https://www.upwork.com/freelancers/~01498331f7c7800fc0)

**Built with:** TypeScript, Next.js, React, PostgreSQL, three.js.

## En français

Visitward répond aux personnes qui écrivent ou appellent une entreprise de services à domicile (nettoyage, plomberie, chauffage, toiture), à la minute où elles le font, même la nuit.

- Il demande ce qui manque, puis propose seulement les heures que la camionnette peut vraiment tenir.
- Le client choisit, l'heure est revérifiée puis bloquée : personne d'autre ne peut l'avoir.
- Il pleut ? Un clic décommande la journée, et chaque client reçoit de nouvelles heures.
- Il répond seulement avec ce que l'entreprise a écrit. Pour tout le reste, il appelle une personne.
- Il se relie à la ligne téléphonique (Twilio), à l'agenda et au CRM.

Les écrans sont réels, l'entreprise montrée est inventée, et aucune entreprise réelle ne l'utilise encore. Le code n'est pas publié. [Essayer la démonstration](https://visitward.netlify.app), en français en haut à droite.

---

Map © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, ODbL. Aerial photos and terrain: U.S. Geological Survey. Twilio, Google, Outlook, Apple, n8n, Make and Zapier are trademarks of their owners. Visitward is an independent project, not affiliated with them.
