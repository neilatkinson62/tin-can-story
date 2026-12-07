# Teaching two kids' phones to call home — four days with a Tin Can, and the week after

*December 2026.*

> [!IMPORTANT]
> This is a personal family project. It is not affiliated with, endorsed by or supported by Tin Can. It is a story, not a how-to: there are no step-by-step instructions, no firmware, and nothing that would help anyone get into Tin Can's service. These phones are **not emergency phones** and cannot call emergency services.

Each section is a short story in plain English, followed by a fold-out **"Under the hood"** box for the technical detail.

---

## Why bother

My son and his cousin live in different houses in Zimbabwe. Both of them are at the age where they want to phone each other about nothing in particular, and neither of them needs a smartphone to do it.

Tin Can makes exactly the right thing: a chunky, screen-free phone that sits on a shelf, connects over Wi-Fi, and lets a child press a coloured button to call someone their parents have approved. We had two of them.

The catch: the Tin Can service only works in the US, Canada, the UK, Australia and New Zealand. You set the phone up through Tin Can's app and account, and the account sign-up simply doesn't offer anywhere else. Out of the box, here, they were two very nice paperweights.

So the question was simple. Could we make them work for our family, without Tin Can's service, without breaking anything we couldn't put back, and without turning a children's toy into a security problem?

Four days later, both phones ring through a small phone system I run myself, and the parents have a web page to decide who can call, what each button does, and when the phones go quiet at night. This is how that happened, including the bits that didn't work.

## Day 1 — Finding out what we'd actually bought

The first day involved no screwdrivers at all. The rule was: learn everything we can without opening the box or changing anything.

**Reading the paperwork.** Every radio device sold in the US has a public filing with the FCC, and Tin Can's is no exception. It told us the phone is built around an **ESP32-S3**, a cheap, very well-documented Wi-Fi chip that hobbyists use for everything from weather stations to light switches. That one fact changed the whole project: we weren't dealing with a mystery chip, but with something we already knew how to work with.

**Asking nicely.** I also drafted a polite request to Tin Can's support, asking whether there was any official way to use the phones outside their five countries. Self-service activation was clearly closed, so this was the "do the obvious, legitimate thing first" step.

**Plugging it in, carefully.** Next, the phone went on the bench with nothing but observation:

- **USB:** The USB-C port turned out to be power only. No data, in either orientation. There was no way in through the obvious door.
- **Bluetooth:** When idle, the phone advertises itself over Bluetooth using a standard Espressif setup service. That's how the Tin Can app gives it your Wi-Fi password.
- **Network:** I built a small, sealed test network on my laptop, with no route to the internet, and let the phone join it so I could watch what it tried to do. In 48 minutes it made it very clear: it wanted to talk to Tin Can's cloud over an encrypted, certificate-checked connection, and it would not talk to anyone pretending to be Tin Can.

That last result was the dead end, and a useful one. The phone checks who it's talking to, properly. There was no way to point it at our own server without defeating that security, and that wasn't something I was going to do. If the phones were going to work, it would have to be with software we controlled, on hardware we owned.

The same evening, I set up the other half of the problem: a small phone exchange (a "PBX") running on my laptop, using **Asterisk**, the open-source phone system. By bedtime, a scripted test caller could log in to it and place a call. We had a phone system. We just didn't have phones that could use it yet.

<details>
<summary><strong>Under the hood — Day 1</strong></summary>

- **Hardware ID:** the FCC filing names a module built on Espressif's ESP32-S3-WROOM-1. The phone's Bluetooth and Wi-Fi addresses belong to Espressif's address range, which matches.
- **USB:** CC-attach only; the host never sees a USB 2.0 device in either orientation.
- **BLE:** idle advertising exposes Espressif's BluFi provisioning service (0xFFFF, with characteristics 0xFF01 and 0xFF02).
- **Network lab:** a laptop acting as a Wi-Fi access point with IP forwarding switched off. Nothing could leave the lab, but everything could be captured. The phone's backbone was MQTT over TLS on port 8883. When its connection was redirected to a test endpoint, it rejected the certificate (`UNKNOWN_CA`). So the "redirect the cloud" route was closed.
- **PBX:** Asterisk 23 in Docker (chan_pjsip), four internal extensions, no connection to the public phone network, and a unique random password per extension. A scripted SIP client registered and completed a call to an echo test.

</details>

## Day 2 — Opening it up

On the second morning I gave myself permission to open one phone, and only one. The other stayed sealed as a reference, in case we broke something and needed to see what "normal" looked like.

Inside was a tidy board, the Espressif module, and a small row of six unlabelled pads. A multimeter and an hour of patient probing turned those pads into a map: power, ground, a "boot mode" pin, a reset pin, and the transmit and receive lines of a serial port. That is the service hatch every ESP32 product has somewhere. The trick is finding it.

To talk to it I needed a USB-to-serial adapter that runs at 3.3 volts. A 5-volt Arduino would have fried the phone, so I used a spare ESP32-S3 development board as a bridge, with its own chip held out of the way.

**The rule for the rest of the day: read before you write.** Before changing a single byte I:

- asked the chip what it was (16 MB of flash, 8 MB of extra memory);
- checked its security settings;
- made two complete copies of the phone's memory, and checked they were identical.

Those two matching copies are the safety net. If anything went wrong, the original software could be put back exactly as it shipped.

The security check was the moment the project became possible. The chip's secure-boot and encryption features were **switched off**, so it would run software we wrote. If they had been on, the honest answer would have been "this phone only runs Tin Can's software", and the project would have stopped there, or meant swapping the whole module.

Looking at how the original software worked also settled the bigger question. Everything the phone does is controlled from Tin Can's cloud, and the phone proves who it is with a certificate unique to each unit. There was no clean way to "just point it somewhere else". So we decided to write our own firmware, and to run our own small control system for it.

That meant learning the board: which pins drive the speaker amplifier, where the two audio chips sit, how the keypad is read, what turns the button lights on, and which sensor notices the handset being lifted. We worked that out by reading how the original software set the chip up, and then checking each answer on the real board. The first of our builds to run on the phone lit every key at once. It was the most satisfying light I have ever seen.

<details>
<summary><strong>Under the hood — Day 2</strong></summary>

- **Serial header:** six pads in two rows: 3V3, GND and IO0 (boot select) on one row; EN, TX and RX on the other. Holding IO0 low at power-up enters Espressif's ROM download mode.
- **Bridge:** an ESP32-S3 dev board's CH343 USB-UART, at 115200 baud only (faster rates weren't reliable).
- **Read-only first:** `esptool` chip ID and an `espefuse summary` showed no secure boot, no flash encryption, and download mode open. Two full 16 MB reads matched by SHA-256. A documented restore path came before any write. eFuses were never burned.
- **Board map:** two ES8311 audio codecs on I²C with I²S audio, a TPA2016 speaker amplifier, a PCAL9722 keypad expander on SPI (one input per key, not a matrix), an LP5024 LED driver (20 keys, each with its own LED), and a Hall-effect hook sensor on a GPIO.
- **Decision record:** "own firmware plus own control plane" was written down as a decision, with the alternatives and why they lost. That habit paid for itself later.

</details>

## Day 2, late — The first call

By late evening the phone could join Wi-Fi, register with the little Asterisk exchange on my laptop, and make a call. I dialled the echo test and heard my own voice come back out of a Tin Can, through software we'd written that day. A few minutes later a call went the other way and the phone rang.

The development loop that night was its own small victory. Each new build went onto the phone over the serial cable in about a minute and a quarter, with no unplugging and no special boot buttons.

<details>
<summary><strong>Under the hood — the first calls</strong></summary>

- **Firmware:** ESP-IDF v5.4, a minimal SIP stack, G.711 audio over RTP, and NVS for settings.
- **Updates over the serial cable:** a small update tool sends the image over the same UART and the phone writes it to its spare app slot. About 76 seconds for 850 KB.
- **First real bug:** the hook sensor flickers as the handset moves. Hang-up now needs the handset to sit on the base for two full seconds.

</details>

## Day 3 — Leaving the house

Day 3 was about turning a bench experiment into something that works in someone else's house.

**A grown-up on the other end.** I installed Linphone, a free phone app, on my own iPhone and gave it an extension, so a Tin Can had someone real to call. The first call worked. A phone like this has one speaker close to its microphone, so the next build added echo cancellation. With the handset lying face-up on the desk, the worst case for echo, the call was clear both ways.

**Moving the exchange out of my laptop.** My laptop's network address changed three times in two days, and every change broke the phones. So the exchange moved to a small cloud server I already rent. A nine-second delay on every call turned out to be the server slowly looking up its own name. One line of configuration fixed it.

**One private tunnel per phone.** The phones will live on whatever Wi-Fi a household has, usually behind a router that blocks incoming connections. Rather than open the exchange to the whole internet, each phone got its own **WireGuard** tunnel to the server. That's a small, modern VPN, and each phone makes its own private key, which never leaves the phone. The exchange now only listens inside those tunnels. From the open internet there is nothing to find.

Getting WireGuard onto a chip this small took three tries:

- the first build crashed at boot;
- the second crashed as the tunnel came up;
- the third refused to send any traffic.

Each one was a single missing setting, and each was found from the crash log. Then the tunnel came up, the phone registered through it, and a test call came back with every packet intact.

**Off the home network.** The real test was taking a phone off my Wi-Fi and onto my phone's mobile hotspot. The tunnel moved with it, the call worked without losing a packet, and a call from the exchange rang the phone while it was sitting idle on the hotspot. By the end of the day the phones remembered up to four Wi-Fi networks and switched between them on their own. When I turned the hotspot off, the phone was back on the home Wi-Fi in about seven seconds.

<details>
<summary><strong>Under the hood — Day 3</strong></summary>

- **Echo:** acoustic echo cancellation runs on the phone, in 16 ms chunks at 16 kHz.
- **Server:** Asterisk 23 in Docker with host networking. Published Docker ports can bypass a host's firewall, so host networking keeps the host firewall in charge.
- **WireGuard on ESP32:** the `esphome/wireguard` component. The three fixes:
  1. never call `sodium_init()` (it aborts with no `/dev/urandom`);
  2. enable `CONFIG_LWIP_PPP_SUPPORT` (otherwise esp-netif crashes on the tunnel interface);
  3. raise the allowed-IPs limit above 1.
- **Keepalive:** 25 seconds holds the home router's door open, so incoming calls reach the phone.
- **Numbers:** tunnel test calls lost 0 of 580 and 0 of 635 packets each way. The hotspot test included an idle incoming call after five minutes.
- **Recovery:** when one build boot-looped, the fix was to hold the chip in download mode and rewrite only the app slot, after checking the chip's MAC address.

</details>

## Day 4 — Two phones, one family

**The second phone.** The reference phone had done its job, so it became my niece's phone. It got the same treatment as the first: two matching backups, and only then our firmware. It joined the Wi-Fi, made its own tunnel key and registered. A test call came back with 843 of 843 packets.

**The first cousin call — and it hung up on itself.** My niece's phone rang my son's, I picked up, and the line went dead half a second later. Twice. The call setup was perfect; my son's phone was hanging up of its own accord. Its log points to a likely culprit. On the bench, the phone wasn't sitting on its magnetic stand, and the hook sensor reported "on the base" while I was holding it. Combined with the two-second hang-up rule, a quick answer can look like a hang-up. That was the theory on the day, and it was wrong in an instructive way (the real cause is in "Week two" below). It's a good reminder that the first test on the real thing finds bugs no bench test does.

**A page for the parents.** Two households means two sets of parents who should decide things for their own child, without asking me. So the exchange learned a few family rules:

- **Contacts:** only the people on a child's list can call them, and the child can only call those people.
- **Always:** a "can always get through" mark for the people who should reach the child at any hour. For us, that's the child's own parents.
- **Bedtime:** quiet hours when the phone neither rings nor calls out. Ours is 18:30 to 07:00.
- **Buttons:** the four coloured buttons on the phone. One calls the cousin, one calls Mum, one calls Dad, and one calls a grandparent.

The parents change all of this on a small web page designed to look like the chart on a family fridge. Each button is a coloured sticker with a name on it. A tick in a box means "can always get through". Bedtime is a strip of seven nights. A design review threw out the first version: the stickers looked like plastic pucks and the switches looked like every other settings app. The second version passed.

The page sits behind Cloudflare Access, so parents sign in with a one-time code sent to their email and there are no passwords to manage. Each parent sees only their own child's phone.

The adults use Linphone, with a WireGuard app on their phone for the same private tunnel. The honest trade-off: Linphone only rings while the app is open. A phone app that rings when closed needs a push service. That would mean a third party holding everyone's login and the exchange being opened to the internet, so I chose not to, for now.

<details>
<summary><strong>Under the hood — Day 4</strong></summary>

- **Rules engine:** one Asterisk dialplan routine checks every call: is the caller on the callee's list and the callee on the caller's, and is either side in quiet hours unless marked "always"? The caller's identity comes from the authenticated SIP account, never from caller ID.
- **Quiet hours:** stored per weekday the night *starts*, so Saturday 06:00 is judged by Friday night's window.
- **Testing:** 23 timed rule cases (midnight crossings, weekend mornings, exact start and end minutes) and 9 real SIP calls on a test exchange.
- **Admin app:** FastAPI and SQLite, writing the rules into Asterisk's database over its management interface (localhost only). It re-pushes everything whenever Asterisk restarts.
- **Three locks on the portal:**
  1. Cloudflare Access;
  2. a server that only accepts web traffic from Cloudflare;
  3. the app itself checks Cloudflare's signed login token on every request. A forged token is refused.
- **Design:** the page's look was chosen from a handful of written design directions, then built, reviewed, rebuilt and re-reviewed before it shipped.

</details>

## What it looks like now

![Tin Can Phone architecture](img/tincan-architecture-public.png)

In plain English:

- **The phones (left):** each Tin Can joins its home Wi-Fi, or a parent's hotspot, and opens its own encrypted tunnel to the cloud server.
- **The adults (left):** Linphone on their phones, through the same kind of tunnel.
- **The cloud server (right):** a firewall that only lets tunnel traffic in, the WireGuard endpoint, the Asterisk exchange, and the family rules.
- **The parents' page:** comes in through Cloudflare, then a web proxy, to the small admin app that writes those rules.
- **Inside each phone (top):** the chip, the audio, the keypad and lights, the hook sensor, and the firmware pieces we wrote.
- **The bench (bottom):** my laptop and the little serial bridge, used to build, test and deploy.

## What I'd tell anyone trying this

1. **Back up before you touch anything.** Make two complete copies and check they match before the first write. Everything else is easier when you know you can go back.
2. **Make each risky step a gate.** Every write to a phone needed an explicit "yes", and a check that it was the right phone.
3. **Don't defeat security you don't own.** When the phone refused to trust anyone but its maker's cloud, that was a stop sign, not a puzzle.
4. **Test on the real thing.** The rules got real calls, the portal a real login on a real phone. The most interesting bug only appeared on the very first cousin-to-cousin call.
5. **Write the decisions down.** A short decision log meant that each time something changed, the "why" was still there.

> [!NOTE]
> **How this was built.** Most of the investigation, firmware and server work was done with an AI coding assistant (Claude Code) working at my bench and on my server, with me approving every step that wrote to a phone or changed a server.

## Week two — closing the cases

The four days got the phones talking. The week after was about making them something you can hand to a child and stop thinking about.

**The cousin call, solved.** The theory from Day 4 was close but not right. The real cause was simpler: I had the hook sensor backwards. The phone thought "in the cradle" meant "lifted" and the other way round. So holding the handset to your ear looked like putting it down, and two seconds later the phone hung up, exactly as it had been told to. The first fix, built on the wrong theory, only made the call last seven seconds instead of half a second. With the sensor read the right way round, my niece's phone called my son's, I answered by lifting the handset, and the call held. The same evening turned up a "ghost call": a phone that had answered but never heard the other side confirm it, and sat there for thirteen minutes thinking it was in a conversation. That is fixed too.

**Updates without a cable.** Each phone now checks in through its tunnel for new software. Every update is signed, and the phone refuses anything that isn't. I tested that by changing an update after signing it, and the phone turned it down. An update takes about a minute.

**A safety net for bad updates.** If a new version starts but can't get back onto the network and its tunnel within five minutes, the phone goes back to the version it had before, and refuses to install the bad one again. I proved that on both phones with a deliberately broken release. This needed one last wired step on each phone. After that, the cases went back on for good.

**A ringer you can hear.** The first ring was at earpiece volume, which is no use from across a room. Now the phone rings loudly while it sits on its stand, and drops to a comfortable level the moment it is lifted.

**Wi-Fi setup from a parent's phone.** Hold two keys for five seconds and the phone opens a five-minute Bluetooth window. A parent adds the new Wi-Fi network from an app on their own phone, using a setup code that belongs to that one Tin Can. It works on both phones. The first attempt left the app spinning: the phone restarted the instant it had the password, before the app had been told it worked.

**The coloured buttons.** These are partly done. One phone has the new software, and on that phone the logs show a button press turning into the right call at the exchange. The other buttons, and the second phone, still need testing.

<details>
<summary><strong>Under the hood — Week two</strong></summary>

- **Hook polarity:** found with a 30-second heartbeat log rather than key presses, because the keypad faces into the cradle. In the cradle reads 0, lifted reads 1.
- **Ghost call:** the phone sent its `200 OK` once and never resent it. It now retransmits until it sees the `ACK` and gives up with a `BYE` after about 32 seconds. A call with no incoming audio for 20 seconds is also ended.
- **Hang-up before answer:** `CANCEL`, and the `ACK` to a refused call, now reuse the original `INVITE` branch, as the SIP rules require.
- **Signed updates:** a manifest per phone, fetched over the tunnel, signed with ECDSA P-256. The public key is built into the firmware; the signing key never goes near the server.
- **Rollback:** ESP-IDF's app rollback. A new image is marked good only once the network and tunnel are up, and marked bad after five minutes without them.
- **Ringer:** full volume only while the hook sensor says "on the stand"; calls are always at a fixed, lower level.
- **Bluetooth setup:** Espressif's Wi-Fi provisioning with its "Security 2" scheme (a password-proof exchange, so the setup code never crosses the air). Setup mode always ends in a restart. The lesson: keep Bluetooth up until the app has read the result.
- **Buttons:** each coloured button dials a short code, and the exchange looks up who that button means for that phone. So parents change a button on the web page without touching the phone.

</details>

## What's next

- **Finish the buttons.** Test every button, then put the same software on the second phone.
- **The other adults.** Only my own phone is connected so far. The rest of the family get the phone app and their own tunnel, one household at a time.
- **A status page.** So a parent can see at a glance whether a phone is online.
- **A real field test.** A phone living at my niece's house, on Wi-Fi I don't run.
