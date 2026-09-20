# User Roles & Features

AdExcellence has three roles, distinguished by the `type` column in the `Login`
table (`user`, `howner`, `admin`) and the `status` column (`yes`/`no` for verified).

## Advertiser (`type = user`)

- Sign up (`SignUpU.aspx`) - account is active immediately (`status = yes`).
- Browse available hoardings and locations (`Products.aspx`).
- Review a booking summary (`HoardingSummary.aspx`).
- Make a payment (`Payment.aspx` → `PaymentSuccessful.aspx`).
- View their profile and reports (`UserProfile.aspx`, `UserReport.aspx`).

## Hoarding Owner (`type = howner`)

- Sign up (`SignUpH.aspx`) - starts **unverified** (`status = no`) pending admin approval.
- Manage locations (`LocationDetails.aspx`).
- Add and manage hoardings, including an image upload (`HoardingDetails.aspx`).
- View earnings/booking reports (`HoardingReport.aspx`, `HOwnerReport.aspx`).

## Administrator (`type = admin`)

- Verify or reject hoarding-owner accounts (`VerifyAccount.aspx`).
- View overall reports and bookings (`Reports.aspx`, `BookingReport.aspx`).

## Authentication

- Login (`Login.aspx`) looks the user up by email + `status = yes`, then verifies
  the password against the stored **PBKDF2 hash**.
- Redirects by role: admin → `VerifyAccount.aspx`, owner → `HProfile.aspx`,
  user → `UserProfile.aspx`.
