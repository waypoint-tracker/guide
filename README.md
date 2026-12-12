# Waypoint Guide

Waypoint is a live departures board for your desk, shelf or wall. It shows real-time **trains, buses and Tube services**, the **aircraft flying overhead**, **live airport departure and arrival boards**, and **satellites passing over your home**, all on a crisp OLED display.

This guide takes you from the box to a working board in about ten minutes.

<img width="1772" height="982" alt="IMG_0293" src="https://github.com/user-attachments/assets/7ea9d35d-e186-4d52-a229-3d169c012749" />

## Quick start

1. **Plug it in** to a USB power supply.
2. **Join the "Waypoint" Wi-Fi network** on your phone and tell the board your home Wi-Fi details.
3. **Open the setup page** in your browser and run the **Setup Wizard** with your postcode. Based on your postcode, it should find all your local services and pinpoint your location for plane/satellite tracking.
4. **Enter your API keys** Paste in your API keys for the relevant services that you want.
5. Reboot and done! Use the **touch button** to flip between stations and modes.

The rest of this guide walks through each step with pictures.

---

## Contents

1. [What you need](#1-what-you-need)
2. [Plug in your Waypoint](#2-plug-in-your-waypoint)
3. [Connect to Wi-Fi](#3-connect-to-wi-fi)
4. [Open the setup page](#4-open-the-setup-page)
5. [Run the Setup Wizard](#5-run-the-setup-wizard)
6. [Getting your API keys](#6-getting-your-api-keys)
7. [Using the touch button](#7-using-the-touch-button)
8. [Changing things later](#8-changing-things-later)
9. [Updates](#9-updates)
10. [FAQ](#10-faq)
11. [Troubleshooting](#11-troubleshooting)
12. [Resetting your Waypoint](#12-resetting-your-waypoint)
13. [Support](#13-support)

---

## 1. What you need

- Your Waypoint
- A USB power supply and cable (your Waypoint uses a 5V supply, so requires an old-school USB-A to USB-C cable!)
- A **2.4 GHz Wi-Fi network** and its password. Waypoint can't use 5 GHz-only networks. Most home routers broadcast both, so you don't normally need to do anything.
- A phone, tablet or computer on the same Wi-Fi network

<img width="2364" height="966" alt="back" src="https://github.com/user-attachments/assets/503e60e2-5604-42a0-a927-cae5bc266497" />

> Note: there may be minor differences to the design of the 3D printed enclosure depending on the order batch - don't worry, the hardware will remain exactly the same and your Waypoint will work as intended!

Train times need an API key from National Rail (see [section 6](#6-getting-your-api-keys)). 
Normal operation of Buses, Tube, aircraft and satellites need no keys at all.
There is an optional API key for OpenWeather to display the weather on the screen.
There is also an API key for RapidAPI, which you need for full functionality of the **Flight tracker** (it fetches scheduled times for a flight you're tracking) and **Airport mode** (which shows no flights without it).

---

## 2. Plug in your Waypoint

Connect the power. After a moment the display lights up with a short animated splash.

> **Tip:** try not to touch the touch sensor during the first couple of seconds after power-up. Touching it during the splash starts the factory-reset countdown (see [section 12](#12-resetting-your-waypoint)). Letting go straight away cancels it.

---

## 3. Connect to Wi-Fi

A brand-new Waypoint doesn't know your Wi-Fi yet, so it creates a little Wi-Fi network of its own that you use to tell it.

**1.** After the splash, the display shows **"Waypoint first-time setup"**:

<img width="5712" height="3213" alt="setup" src="https://github.com/user-attachments/assets/51c690af-9968-4f5b-9fd7-51bc3c932874" />

<p>&nbsp;</p>

<img align="right" width="374" alt="Waypoint Wi-Fi network in the Windows Wi-Fi list" src="https://github.com/user-attachments/assets/4777da9e-a4ba-4356-b64f-f9945a868997" />

**2.** On your phone/laptop/tablet/PC, open **Wi-Fi settings** and join the network called **Waypoint**. There's no password.

<br clear="right">
<p>&nbsp;</p>

**3.** A setup page should open by itself. If it doesn't, open a web browser and go to **http://192.168.4.1**.

<img width="1143" height="860" alt="image" src="https://github.com/user-attachments/assets/9be8f6fd-f39e-4608-82fb-b35df4863257" />

<p>&nbsp;</p>

<img align="right" width="470" alt="Wi-Fi setup page with SSID and password fields" src="https://github.com/user-attachments/assets/4362b08c-a522-44c9-a277-154b36545df6" />

**4.** Tap **Configure WiFi**, choose your home network from the list and type its password. Then tap **Save**.

<br clear="right">

<p>&nbsp;</p>

<img align="right" width="415" alt="Saving credentials message" src="https://github.com/user-attachments/assets/88aad584-5b8e-4ac8-859c-f7f0026a50b7" />

**5.** Waypoint connects to your network. When it works, the display shows **"Wi-Fi Connected"** along with the board's **IP address** in the corner. Make a note of it; you may need it in the next step.

<br clear="right">

<p>&nbsp;</p>

---

## 4. Open the setup page

Now that Waypoint is on your home network, make sure your phone or computer is on the **same network** and open a browser.

Type **http://waypoint.local** and press Go.

If that doesn't load (some phones and routers don't support `.local` addresses), type the **IP address from the display** instead, for example `http://192.168.1.50`.

The display now shows **"Waypoint Setup – Complete setup in your browser"**, with the address to use:

<img width="2364" height="1330" alt="ip address" src="https://github.com/user-attachments/assets/4a568db9-b45a-450c-bc18-8a76d9441698" />

The page automatically opens the **Setup Wizard**.

---

## 5. Run the Setup Wizard

The wizard has four steps and sets up all of Waypoint's modes in one go. You can rerun it whenever you like using the **🧭 Setup Wizard** button at the top of the page.

### Step 1: Location

Type your **postcode** and tap **Find Stops**. Waypoint uses it to find your nearest stations and stops, to centre the aircraft and satellite tracking on your home, and for local weather.

<img width="1688" height="597" alt="image" src="https://github.com/user-attachments/assets/5c597924-6e3d-4643-8286-66d876f69fbd" />

### Step 2: Confirm and configure

Check the suggestions and change anything that isn't right.

<img align="right" width="70%" alt="Waypoint setup screen" src="https://github.com/user-attachments/assets/2437e316-4a5c-4bc8-82e1-0993370b783e" />

- **Nearest train station**: pick one, or **Skip**.
- **Nearest Tube / DLR / Elizabeth line station**: pick one, or **Skip** if you don't use them.
- **Nearest bus stop**: pick one, or **Skip**.
- **Air mode**: how Waypoint looks for aircraft near you.
- **Space mode**: choose which satellites to look for (space stations, Starlink, weather satellites and more).
- **Weather**: switch on to show the temperature and conditions. This needs a free OpenWeatherMap key (next step).
- **Hostname**: the name in `waypoint.local`. Leave it as it is unless you have more than one Waypoint.
- **Flip Display**: turn this on if the unit sits upside-down.
- **Sleep Mode**: blanks the display overnight between the hours you choose.
- **Firmware updates**: leave both ticked and Waypoint keeps itself up to date.

<br clear="right">

### Step 3: API keys

<img width="1712" height="946" alt="image" src="https://github.com/user-attachments/assets/23461f50-559f-4a78-b07f-9b27e0921bff" />

An API key is a free password that a data provider gives you so Waypoint can fetch their data. Which ones you need depends on what you want Waypoint to show. You can paste keys in here, or leave the boxes blank and add them later under **⚙ Settings → API Keys**.

| Key | Required? | Needed for | How to get it |
|---|---|---|---|
| **Rail Data Marketplace key** | **Required for train times** | Train departures | [Steps below](#rail-data-marketplace-key-train-times) |
| **OpenWeatherMap key** | Optional | Weather on the display | [Steps below](#openweathermap-key-weather) |
| **TfL key** | Optional (recommended) | Smoother Tube and bus lookups | [Steps below](#tfl-key-tube-and-bus) |
| **RapidAPI key** | **Needed for full Flight tracker and Airport mode functionality** | Airport departures/arrivals boards, and Flight Watch scheduled times | [Steps below](#rapidapi-key-airport-mode-and-flight-watch) |

Buses, Tube, overhead aircraft and satellites all work without any key at all. The Flight tracker and Airport mode are the exceptions: they need a RapidAPI key for full functionality (Airport mode shows no flights without one).

### Step 4: Default mode

<img width="1368" height="1624" alt="192 168 3 181_setup" src="https://github.com/user-attachments/assets/2c08ca77-a152-4164-a2b9-bdc02f789a7e" />

- **Modes This Board Uses**: untick anything you don't want. The touch button will skip those modes. Ground, Air and Space don't have a switch of their own: each is included automatically as long as at least one of its boards is ticked.
  - **Ground**: Rail, Bus, Tube, Combined
  - **Air**: Overhead plane tracker, Flight tracker, Airport mode
  - **Space**: Satellite overhead tracker
- **Default board mode**: Ground (trains, buses, Tube), Air (planes and airports) or Space (satellites). This is what Waypoint starts in.
- **Ground sub-mode**: if you chose Ground, pick Rail, Tube, Bus or Combined. *Combined* mixes all three into one board, sorted by time.
- **Air sub-mode**: if you chose Air, pick which board to start on:
  - **Overhead**: the aircraft flying near you, using the radius, filters and overhead distance from step 2. No key needed.
  - **Flight tracker**: type a flight number (IATA like `VS137`, ICAO like `VIR137`, or a full callsign like `VIR137Y`). When you apply, Waypoint looks the flight up and starts tracking it. A RapidAPI key is needed for full functionality: with one it fetches the scheduled times, without one the progress comes from the plane's live position.
  - **Airport**: a live departures or arrivals board for an airport. Choose the airport from the list (the main UK airports are included) or pick *Other* and enter any 3-letter IATA code such as `CDG`. Then choose **Departures** or **Arrivals**, and how often it refreshes (every 60 to 240 minutes). This needs a RapidAPI key, and the wizard warns you if you haven't added one yet.

Tap **Apply Everything to Board**. Your first departures will appear on the display shortly after.

> Each mode can hold up to **four** stations or stops. The wizard sets up the first one. You can add more later (see [section 8](#8-changing-things-later)) and flip between them with a tap.

---

## 6. Getting your API keys

Every key below is free. Only the **Rail Data Marketplace key** is needed for a standard setup, and only if you want train times. The rest are optional extras.

**Where to paste a key:** open your Waypoint page, go to **⚙ Settings**, find the **API Keys** box, paste the key into the matching field and tap **💾 Save API Keys**. Then reboot (**🖥 System → ⟳ Reboot**) so the new key is picked up. You can also paste keys straight into step 3 of the Setup Wizard.

> **Tip:** keep each key in a note on your phone or computer as you go, so you can paste them all in one go.

**Jump to:** [Rail](#rail-data-marketplace-key-train-times) · [Weather](#openweathermap-key-weather) · [TfL](#tfl-key-tube-and-bus) · [RapidAPI](#rapidapi-key-airport-mode-and-flight-watch)

---

## Rail Data Marketplace key (train times)

**Required if you want train departures.** Approval is usually the same working day, but can take **up to 3 working days**, so it's worth starting this first.

### Part A: Create your account

1. Go to [raildata.org.uk/registerPartner](https://raildata.org.uk/registerPartner).
2. Under *Account Information*, set the organisation type to **"Individual not affiliated with a company"**.
<img width="776" height="299" alt="image" src="https://github.com/user-attachments/assets/e9730a7c-b761-4169-8362-7fdb0a40cff2" />

3. Fill in the remaining fields and click **Register**.
4. Wait for the confirmation email, then for the **"Welcome to Rail Data Marketplace"** email. Follow its link to set your password.
<img width="586" height="680" alt="image" src="https://github.com/user-attachments/assets/faf524b2-ef5e-4efa-b03a-a6b9131c836e" />

5. Log in and set up multi-factor authentication (MFA) when asked. Accept the Terms of Use and Privacy Policy.
Refer to the MFA setup guide [here](https://raildata.org.uk/helpAndInformation/guides/how-to-set-up-mfa).

### Part B: Subscribe to the Live Departure Board

6. Go to the [Live Departure Board product page](https://raildata.org.uk/dataProduct/P-d81d6eaf-8060-4467-a339-1c833e50cbbe/overview).
7. Make sure **version 1.1** is selected, then click **Subscribe**.
<img width="1034" height="822" alt="image" src="https://github.com/user-attachments/assets/120ff23b-b7a8-4d30-b53d-660481271ce4" />

8. Check the charging model says **Free**. Tick **"I have read and accept the licence terms and conditions"** and click **Subscribe for free**.
9. On the confirmation screen, click **View subscriptions**, then click **Live Departure Board** in the list.
10. Open the **Specification** tab and scroll down to **API access credentials**.
11. Copy the **Consumer key**. **Not the Consumer secret.**
<img width="1034" height="1034" alt="image" src="https://github.com/user-attachments/assets/271f874d-8f75-4687-9a17-582e25dc4b3d" />

12. In Waypoint, set **National Rail Feed** to **Rail Delivery Group feeds (recommended)**, paste the key into **Rail Data Marketplace API Key** and save.

Until Waypoint has a Rail key, a unit set to show trains stays on its setup screen. Once the key is saved, it restarts by itself.

> **Already have an older National Rail "Darwin" token?** (It looks like `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`.) Choose **Legacy OpenLDBWS** as the feed and paste it in. New Darwin tokens are no longer issued, so most people should use the Rail Data Marketplace key above.

---

## OpenWeatherMap key (weather)

**Optional.** Only needed if you switch on the weather display.

1. Go to [openweathermap.org/users/sign_up](https://home.openweathermap.org/users/sign_up).
2. Fill in your details and click **Create Account**.
3. When asked *"How and where will you use our API?"*, answer **Personal** and **Other**.

<img width="609" height="401" alt="image" src="https://github.com/user-attachments/assets/e6bfc8d7-465f-41c9-a3e2-59a0435a13c8" />

4. Open the **account confirmation email** (check your spam folder) and click the verification link.
5. Sign in and choose **My API keys** under the drop-down menu on your username.

<img width="1406" height="630" alt="image" src="https://github.com/user-attachments/assets/4ce023c4-9a4a-4967-8442-e0d0c6e0bbac" />

6. Your **default key** has already been created. Copy it (a 32-character string of letters and numbers).

<img width="1396" height="449" alt="image" src="https://github.com/user-attachments/assets/52e87825-2908-4edb-b6fa-df675ae6d3a7" />

7. In Waypoint, paste it into **OpenWeatherMap API Key** and save.

> **Note:** new keys can take a while to activate. If Waypoint reports an invalid key straight after you sign up, wait a while and try again. The free "Current Weather" tier is plenty.

---

## TfL key (Tube and bus)

**Optional, but recommended.** Tube and bus work without a key, but a key makes it less likely that lookups are slowed or refused when TfL is busy (anonymous access is limited to 50 requests per minute).

1. Go to the [TfL API portal sign-up](https://api-portal.tfl.gov.uk/signup) and create an account.
2. Click the link in the **"Please confirm your new Transport for London API account"** email, then sign in.
3. Click **Products** at the top of the screen.

<img width="1272" height="94" alt="image" src="https://github.com/user-attachments/assets/a1a68593-49fa-462b-b7ac-d188d636a739" />

4. Choose **500 Requests per min**.

<img width="1287" height="590" alt="image" src="https://github.com/user-attachments/assets/208e4418-d81d-4f7c-b18d-b8fe34d110d9" />

5. Enter any name for the subscription (for example *Waypoint*) and click **Subscribe**.

<img width="1314" height="620" alt="image" src="https://github.com/user-attachments/assets/35fa6949-052b-4699-9493-14615e1c5d8d" />

6. Open your **Profile**, find your subscription and click **Show** next to the **Primary key**. Copy it (32 characters).

<img width="1314" height="719" alt="image" src="https://github.com/user-attachments/assets/f8533b41-bd45-499b-9637-688fe73d67ed" />

7. In Waypoint, paste it into **TfL API Key** and save.

---

## RapidAPI key (Airport mode and Flight Watch)

**Needed for full Flight Watch and Airport mode functionality.** One key covers both and they share the same free-plan quota.

- **Airport mode** shows live departures or arrivals for an airport. It can't show any flights without this key.
- **Flight Watch** tracks one particular flight. Without a key it can only use the plane's live position (or details you enter yourself). With a key, Waypoint fetches the scheduled times automatically.

### Steps

1. Go to [rapidapi.com](https://rapidapi.com/) and sign up or sign in.
2. Search for **AeroDataBox** and open its API page. Select the **Subscribe to run** button.

<img width="1686" height="1012" alt="image" src="https://github.com/user-attachments/assets/8a6eba38-cd53-4d57-8218-33e0f7f39e09" />

3. Subscribe to the free **Basic** plan.

<img width="1711" height="1036" alt="image" src="https://github.com/user-attachments/assets/113bf0a0-8bd8-437d-a783-c8f01911f9bc" />
<img width="1333" height="1036" alt="image" src="https://github.com/user-attachments/assets/6c0aab16-7e36-41f8-ad22-9e7e1a3ab9ed" />

4. Under your username, select the **User Settings** dropdown, then the **Applications** side tab, and then select the application.

<img width="1689" height="530" alt="image" src="https://github.com/user-attachments/assets/f412eb6c-4482-4118-a2ae-5cbfe41a8287" />

5. Inside the application there should be the **Application Key** listed for **RAPIDAPI**. Select the **Show** and **Copy** button to copy your API key.

<img width="1689" height="548" alt="image" src="https://github.com/user-attachments/assets/3aab1662-3f23-4d75-889e-7f0555c68638" />

6. In Waypoint, paste it into the **RapidAPI key** field and save.

> **About the quota:** the free plan is small, but plenty for occasional Flight Watch lookups. Each Airport mode refresh uses one request, which is why the board only updates every 60 minutes or more, and why its data may not be completely up to the minute.

<p>
<img height="220" alt="Flight tracking 1" src="https://github.com/user-attachments/assets/1a4c01e5-c671-4458-a51e-af2d10e0454d" /> <img height="220" alt="Flight tracking 2" src="https://github.com/user-attachments/assets/31686791-dcbd-483f-ae20-9b9dcea47445" />
</p>

---

## Last step: reboot

After saving any key, go to **🖥 System → ⟳ Reboot** so Waypoint picks it up. If something doesn't work, see [Troubleshooting](#11-troubleshooting).

---

## 7. Using the touch button

Waypoint has no screen buttons. Instead, there is a **touch sensor** you just tap or hold with a finger. This can be found on the left side of the unit.

- **Tap**: touch and let go quickly.
- **Hold**: keep your finger on it for about half a second or more.
- When Waypoint asks you to **hold to confirm**, a progress bar appears. Keep holding until it fills, or let go to cancel.

### Trains, buses and Tube

| Do this | And this happens |
|---|---|
| **Tap** | Show the next station or stop you've set up. A banner shows which one (for example *Slot 2/3*). |
| **Hold** | Switch between **Rail → Bus → Tube → Combined**. |
| **Keep holding** | A **"Switch to Air Mode"** prompt appears. Keep holding to confirm, or let go to stay put. |

<img width="2364" height="1330" alt="ground to air" src="https://github.com/user-attachments/assets/7c4c40a4-ae02-4e4d-bd4e-56379818e97b" />

### Aircraft (Air mode)

| Do this | And this happens |
|---|---|
| **Tap** | Flip through the details of each plane overhead, and back to the list. |
| **Hold** | Switch air board: **Overhead → Airport departures → Airport arrivals → Overhead**. The display shows which board you've switched to. |
| **Keep holding** | A **"Switch to Space Mode"** prompt appears. Keep holding to confirm, or let go to stay put. |

The airport boards only appear in the Hold cycle once a **RapidAPI key** has been saved (see [section 6](#rapidapi-key-airport-mode-and-flight-watch)), and they use the airport chosen on the **🛫 Airport** tab. Without a key, a hold goes straight to the "Switch to Space Mode" prompt instead.

Waypoint remembers the board you chose, so it comes back the same way after a restart, and the **🛫 Airport** tab shows the same selection.

> **Good to know:** switching between **Departures** and **Arrivals** fetches fresh flight data, which uses one request from your RapidAPI quota. Going from an airport board to Overhead and back again doesn't.

If you're tracking a specific flight with **Flight Watch**, a tap switches between the progress bar and the live panel, and a hold lets you cancel tracking.

On the **Airport** departures/arrivals board, a **tap** jumps to the next page of flights and wraps back to the first page after the last, so you can quickly get back to the start. The board also turns the pages by itself; a tap just does it sooner. A **hold** switches to the next air board, and **keep holding** goes on to Space mode.

<img width="2364" height="1330" alt="air to space" src="https://github.com/user-attachments/assets/93ebf2b4-7c12-4401-9711-c856eb4d6b33" />

### Satellites (Space mode)

| Do this | And this happens |
|---|---|
| **Tap** | Flip through the satellites overhead, and back to the list. |
| **Hold** | "Switch to Ground Mode" prompt. Keep holding to confirm. |

<img width="2364" height="1330" alt="space to ground" src="https://github.com/user-attachments/assets/54df5159-75ff-4ffa-9d12-6568a8caa55e" />

The hold cycle goes **Ground → Air → Space → Ground**. Any mode you've turned off is skipped.

You can also switch modes from the **Ground / Air / Space** tabs at the top of the Waypoint web page.

---

## 8. Changing things later

Open **http://waypoint.local** (or the IP address) any time to change settings. There are different Waypoint pages depending on what mode you are currently in, so the tabs you see will vary. Use the **🚉 Ground / ✈ Air / 🛸 Space** buttons at the top of the page to jump between modes.

<p>
<img width="32%" alt="Ground mode web page" src="https://github.com/user-attachments/assets/3d5a0eb4-ff09-4d90-9f52-5c54051e317e" /> <img width="32%" alt="Air mode web page" src="https://github.com/user-attachments/assets/8869048c-5f39-4ef5-a1c5-082bc0ca1c49" /> <img width="32%" alt="Space mode web page" src="https://github.com/user-attachments/assets/c3e5b77c-6979-4384-9475-7ff678ec0155" />
</p>

### 🚉 Ground mode (trains, buses and tubes)

- **🚂 Rail**: add up to four stations. Filter by platform or by a station the train calls at, and add a walking-time offset so you only see trains you can still catch.
- **🚌 Bus**: add up to four stops. Search by name or postcode, and optionally filter by route number.
- **🚇 Tube**: add up to four stations. Filter by line and direction.
- **⊞ Combined**: merge Rail, Bus and Tube slots into one board, sorted by departure time.

### ✈ Air mode (aircraft overhead)

- **✈ Air**: set where Waypoint looks (search for a postcode or enter coordinates), how far out it scans, your preferred units (aviation, imperial or metric), and how close a plane has to get before the full-detail view appears. A live scan preview shows what's overhead right now.
- **🛫 Airport**: choose an airport and whether to show **Departures** or **Arrivals**, and set how often the board refreshes (60 to 240 minutes). Needs a RapidAPI key. You can also switch between Overhead, Departures and Arrivals with a hold on the touch button (see [section 7](#7-using-the-touch-button)).
- **🎯 Flight Watch**: enter a flight number to follow one particular flight. The display shows its progress, altitude and speed while it's in range. Adding a free RapidAPI key in Settings lets Waypoint look up the scheduled times for you.

### 🛸 Space mode (satellites overhead)

- **🛸 Space**: set your location, choose which satellites to track (space stations, Starlink, weather, amateur radio, Galileo and others), and adjust when the detail view appears. A live preview shows what's overhead right now.
- **🎯 Sat Watch**: track one satellite by its NORAD number (the ISS is 25544). The display shows its altitude, speed, position in the sky and the country or ocean it's currently over.

### On every mode

- **⚙ Settings**: choose which modes to use, set brightness and scroll speed, flip the display, set sleep hours, weather, hostname, timezone (if you're outside the UK) and API keys. Tap **💾 Save Settings** when you're done.
- **🖥 System**: reboot, check for and install firmware updates, back up or restore your settings, erase Wi-Fi, factory reset, and see how well Waypoint is running (signal strength, uptime, free memory and so on).
- **📖 Guide**: a built-in version of this setup guide, plus a **🧭 Setup Wizard** that finds your nearest stops and configures the board for you.

It's a good idea to tap **Backup Config** on the System tab once you're happy with your setup.

---

## 9. Updates

Waypoint updates itself over the internet. By default it checks when it starts and once a night, and installs new versions automatically.

To update by hand: open the **🖥 System** tab, tap **↑ Install Firmware Update**, pick a version and tap **⬆ Install Selected**. Watch the display for progress. Waypoint restarts when it's finished.

> **Don't unplug it while it's updating.**

---

## 10. FAQ

**Do I need to pay for anything or subscribe to anything?**
No ongoing fees come with Waypoint itself. The data providers it uses are free, but train times need you to register for a free key (section 6). Weather needs a free OpenWeatherMap key if you want it.

**Do I need an app?**
No. Everything is done in a web browser on your phone or computer. You only need to be on the same Wi-Fi as Waypoint.

**Does it work outside the UK?**
Air and Space modes work anywhere. Trains, buses and the Tube use UK data. The data will still be live data, but might not help you get the train if it's 500 miles away! Set your timezone under Settings if you're outside the UK (for the clock.)

**Can I use it with 5 GHz Wi-Fi?**
Waypoint needs a 2.4 GHz network. If your router has separate names for 2.4 and 5 GHz, choose the 2.4 GHz one.

**Can it show more than one station?**
Yes: up to four stations, four bus stops and four Tube stations. Tap the touch sensor to flip between them. The **Combined** mode can also merge trains, buses and Tube into a single board.

**What does "Combined" mean?**
It's a board that mixes your trains, buses and Tube services into one list sorted by departure time.

**Is the screen a touchscreen?**
No. The display only shows information. The touch sensor is the separate button on the unit.

**Will the display burn in?**
OLED screens can wear if a picture is on all the time. To keep it looking great, turn on **Sleep Mode** (so it blanks overnight) and keep **Brightness** modest in Settings.

**What happens after a power cut?**
Waypoint remembers its settings. When the power returns, it restarts and reconnects to your Wi-Fi on its own.

**I changed my router or Wi-Fi password.**
Waypoint can't connect, so it brings back its own **Waypoint** network after a short wait. Join it and repeat [section 3](#3-connect-to-wi-fi). Your other settings are kept.

**The picture is upside-down.**
Open **⚙ Settings** and switch **Flip Display** on.

**Can I have two Waypoints in the same home?**
Yes. Give each a different name under **Hostname** (for example `waypoint-kitchen`) so you can tell them apart. Set the first one up completely before powering on the second, so you're always sure which unit you're talking to.

**Where is my information stored?**
Your settings and keys are stored on the Waypoint itself. It contacts the data providers to fetch departures, weather and so on.

---

## 11. Troubleshooting

**The display says "Waypoint first-time setup" and nothing changes**
Waypoint doesn't have your Wi-Fi details yet. Follow [section 3](#3-connect-to-wi-fi).

**The display says "Waypoint Setup – Complete setup in your browser"**
Wi-Fi is working but setup isn't finished. Open the address shown and finish the wizard. If you chose train times, it stays here until a Rail key has been saved.

**`waypoint.local` won't open**
Use the IP address shown on the display, and check that your phone or computer is on the same Wi-Fi network as Waypoint.

**"No services" or "No data available"**
Check that a station or stop is selected in its tab (pick from the drop-down list rather than just typing). For trains, check your Rail key. Then open **🖥 System** and look at **Last Result** for a clue.

**Trains show "Unauthorised"**
The Rail key is missing or wrong. Re-enter it under **⚙ Settings → API Keys** and reboot. Make sure you copied the **Consumer key**, not the secret, and that the feed type matches the key you have.

**Tube or bus shows no services**
TfL sometimes has maintenance windows, especially at weekends. Wait a few minutes. Adding a free TfL key helps.

**Airport mode shows no flights**
Airport mode needs a RapidAPI key. Add one under **⚙ Settings → API Keys** (see [section 6](#rapidapi-key-airport-mode-and-flight-watch)) and reboot. Also check you entered a valid 3-letter IATA code. The board only refreshes every 60 minutes or more to save your key's free quota, so give it time after changing airport. If the server replies without sending any flight data, the board automatically tries again after a few seconds.

**Holding the button in Air mode doesn't switch to Departures or Arrivals**
The airport boards are only part of the Hold cycle when a RapidAPI key has been saved. Add one under **⚙ Settings → API Keys** and reboot. Without a key, a hold goes straight to the "Switch to Space Mode" prompt.

**Weather isn't showing**
Weather needs an OpenWeatherMap key, and brand-new keys can take a couple of hours to start working.

**The touch button won't switch to Air or Space**
Check the mode is ticked under **⚙ Settings → Modes**; switched-off modes are skipped. Air and Space also need your location, which the wizard sets from your postcode.

**Something is still wrong**
Open **🖥 System** and note down the diagnostics (Wi-Fi signal, free memory, last result), then use **⟳ Reboot**. Rebooting fixes most one-off problems. If it keeps happening, get in touch (section 13).

---

## 12. Resetting your Waypoint

| Reset | How | What's erased |
|---|---|---|
| **Wi-Fi only** | Web page → **🖥 System → Erase WiFi** | Your Wi-Fi details only. Waypoint brings back its own network so you can join a new one. |
| **Ground settings** | **🖥 System → Clear Ground Mode Settings** | Your Rail, Bus, Tube and Combined stations |
| **Factory reset** | **🖥 System → Factory Reset** | Everything: settings, keys and Wi-Fi |
| **Factory reset using the touch button** | Unplug and replug the power, then **touch and hold the sensor during the start-up splash** (the first couple of seconds). A "Factory Reset" screen appears. Keep holding until the bar fills. | Everything: settings, keys and Wi-Fi |

<img width="1330" height="830" alt="factory reset" src="https://github.com/user-attachments/assets/5a6c2964-3ccc-403f-80ac-9218a11c1857" />

The touch-button reset is useful if you can't reach the web page. Let go before the bar fills to cancel.

---

## 13. Support

If you have any issues with your Waypoint at any time, or have an suggestions for potential improvement, do not hesitate to contact me directly via the means you purchased your Waypoint from.

If you need help, please include your **firmware version** (shown at the top of the Waypoint page, and on the System tab) and a description of what the display shows.

---

## Data sources

Waypoint uses data from National Rail / Rail Delivery Group, Transport for London, BusTimes, adsb.lol (with adsb.fi as a fallback), OpenWeatherMap, AeroDataBox and public satellite orbital data. Each is credited on the display when Waypoint starts, and each is subject to its own licence and terms.

<video src="https://github.com/user-attachments/assets/68b31c33-4a73-4b8a-9041-37643a6ddedb" width="1080" controls></video>
<video src="https://github.com/user-attachments/assets/56fcefb6-40df-44b3-b35a-c7f0f2518c48" width="1080" controls></video>
<video src="https://github.com/user-attachments/assets/920f7a9e-de8d-4567-ae98-e5d02b140d80" width="1080" controls></video>
