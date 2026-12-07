# Experience-Based Testing: Create a Booking

**Feature under test:** Creating a booking with the "Add Booking" form (`/bookings/add`) and seeing it on the Bookings page (`/bookings`).

**Test environment**

- App: `airbnb-clone-ts` (Vite + React), started with `npm run dev` on `http://localhost:5173`
- Data: `npx json-server --watch db.json --port 3001` (serves the 10 rentals in `db.json`)
- Browser: Chromium (desktop viewport)
- Date tested: December 6, 2026

---

## Step 1: Error Guessing

Based on experience with other booking sites (Airbnb, hotel and airline booking forms), these are the three things I expected might go wrong:

1. **Invalid dates will be accepted.** Many simple booking forms do not block dates in the past, so a user could book a stay that has already happened.
2. **Bad guest counts will get through.** Number fields often allow `0`, negative numbers, decimals, a blank value, or an unrealistically large number like `9999`.
3. **The booking will not be saved reliably.** Simple front-end apps often keep data only in memory, so bookings may disappear on page refresh, may be created twice on a double click, or may be saved with missing information.

---

## Step 2: Exploratory Testing

**Charter:** Explore the Add Booking form with valid, invalid, and unusual inputs to discover whether a user can reliably create a correct booking and see it on the Bookings page.

**Time spent:** about 15 minutes

<details open>
<summary>Exploratory testing notes</summary>

| What I Tried | What Happened | What I Decided to Try Next |
| ------------ | ------------- | -------------------------- |
| Opened Home, clicked **Add Booking**, left the rental dropdown on its default ("Cozy Cabin"), picked 2027-01-10, kept 1 guest, clicked **Confirm Booking**. | Nothing visible happened. No confirmation message, no redirect, and the form kept its values. | Check the Bookings page to see if it was actually saved. |
| Clicked **Bookings**. | The booking was there, but it read `Rental: Date: 2027-01-10 Guests: 1`. The rental name is **blank** even though the dropdown showed "Cozy Cabin". | Select a rental explicitly to see if that changes anything. |
| Went back, chose "Luxury Villa", 2027-02-01, 3 guests, submitted. | Saved correctly as `Rental: Luxury Villa Date: 2027-02-01 Guests: 3`. So the rental is only saved if the user actually changes the dropdown. | Try leaving required fields empty. |
| Submitted with the date empty. | Browser blocked it with "Please fill out this field." No booking was added. Good. | Try bad guest values. |
| Entered guests `0`, `-2`, and `2.5`. | All three were blocked by the browser ("Value must be greater than or equal to 1" / "Please enter a valid value"). Good. | Try a blank guest count and a huge one. |
| Cleared the guests field, then tried `9999`. | Both were accepted. The Bookings page showed `Guests:` (blank) and `Guests: 9999`. | Try a date in the past. |
| Picked 2020-01-01 for "Mountain Retreat". | Accepted and saved with no warning. | Try clicking Confirm several times quickly. |
| Clicked **Confirm Booking** three times on one form. | Three identical bookings were created. No duplicate check. | Refresh the page to see if bookings persist. |
| Reloaded the browser on the Bookings page. | All bookings disappeared. The page was completely blank (no heading, no "no bookings yet" message). | Open the Add Booking page directly by URL. |
| Typed `http://localhost:5173/bookings/add` straight into the address bar. | The rental dropdown was **empty** (0 options). I could still submit a booking with no rental at all. Rentals only load after visiting Home first. | Record ideas below for a future session. |

</details>

**Ideas for future sessions (outside this charter)**

- The form only has one date. There is no check-in/check-out range, so a multi-night stay cannot be booked.
- No price or total cost is shown anywhere in the booking flow.
- Home page search, and what happens when the json-server on port 3001 is not running.
- Mobile layout and keyboard-only / screen reader use of the form.

---

## Step 3: Checklist-Based Testing

<details open>
<summary>Checklist</summary>

| # | Check | Result | Notes |
| - | ----- | ------ | ----- |
| 1 | Submitting with the date field empty is blocked. | **Passed** | Browser shows "Please fill out this field." No booking is added. |
| 2 | Guest count of `0` or a negative number is blocked. | **Passed** | Blocked by `min="1"`: "Value must be greater than or equal to 1." |
| 3 | Guest count that is a decimal (`2.5`) is blocked. | **Passed** | Browser suggests the nearest valid values, 2 and 3. |
| 4 | Guest count left blank is blocked. | **Failed** | Booking saved with an empty guest count (`Guests:`). The field is not `required`. |
| 5 | Unrealistic guest count (`9999`) is blocked or limited. | **Failed** | Accepted. There is no maximum guest limit. |
| 6 | A date in the past cannot be booked. | **Failed** | 2020-01-01 was accepted and saved. |
| 7 | The rental shown in the dropdown is the rental that gets saved. | **Failed** | With the default "Cozy Cabin" left selected, the booking was saved with a blank rental name. |
| 8 | The rental dropdown is filled when the Add Booking page is opened directly by URL or refreshed. | **Failed** | Dropdown is empty. Rentals only load from the Home page. |
| 9 | The user sees a confirmation after submitting. | **Failed** | No message, no redirect, and the form is not cleared. |
| 10 | Clicking Confirm repeatedly creates only one booking. | **Failed** | Three clicks created three identical bookings. |
| 11 | Bookings are still listed after refreshing the page. | **Failed** | All bookings are lost on reload (stored only in memory, not sent to the server). |
| 12 | Pressing Enter in the form submits it. | **Passed** | Enter in the guests field submitted the booking. |
| 13 | The form works on a small phone screen (375px wide). | **Unable to Test** | Only checked on a desktop browser in this session. Layout on a real phone was not evaluated. |

</details>

---

## Step 4: Acceptance Testing

**User story:** As a traveler, I want to book a rental for a specific date and number of guests, so that I have a confirmed reservation I can see later.

<details open>
<summary>Acceptance criteria</summary>

| Given, When, Then | Result | Notes |
| ----------------- | ------ | ----- |
| **Given** I am on the Add Booking form, **when** I select "Luxury Villa", choose a future date, enter 3 guests, and click Confirm Booking, **then** a booking for Luxury Villa on that date for 3 guests should appear on my Bookings page. | **Passed** | Bookings page showed `Rental: Luxury Villa Date: 2027-02-01 Guests: 3`. |
| **Given** I am on the Add Booking form and the dropdown shows "Cozy Cabin", **when** I choose a future date and click Confirm Booking without changing the rental, **then** my booking should be for Cozy Cabin. | **Failed** | The booking was saved with no rental name (`Rental: Date: 2027-01-10 Guests: 1`). A traveler would not know what they booked. |
| **Given** I have filled in the booking form, **when** I click Confirm Booking, **then** I should see a confirmation that my booking was made (a message or being taken to my Bookings page). | **Failed** | Nothing changes on screen. The user cannot tell whether the booking worked without checking another page. |
| **Given** I have made a booking, **when** I refresh the page or come back to the site later, **then** my booking should still be listed on the Bookings page. | **Failed** | All bookings disappear after a page refresh. |
| **Given** I am on the Add Booking form, **when** I choose a date that has already passed, **then** I should be told I cannot book a past date and no booking should be created. | **Failed** | A booking for 2020-01-01 was created with no warning. |

</details>

**Summary:** A traveler can complete a booking only on the "happy path" where they visit Home first, deliberately change the rental dropdown, and never refresh. The main problems are the blank rental when the default is left selected, no confirmation after submitting, bookings lost on refresh, and missing validation for past dates, blank and very large guest counts, and duplicate submissions.

---

## AI Transparency

An AI assistant was used to draft and format these notes. The results above are from actually running the app.
