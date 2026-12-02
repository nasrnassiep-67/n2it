# Privacy Policy

How N2IT handles personal information on our website, our hosted phone system and the Novamo app (formerly N2IT Phone).

Last updated: 2 December 2026

## 1. Who we are and what this policy covers

N2IT Solutions (“N2IT”, “we”) is the responsible party for the personal information described here, under the Protection of Personal Information Act 4 of 2013 (POPIA). We respect your privacy and never sell your personal information or share it with advertisers.

This policy covers:

- our website, www.n2it.co.za
- our hosted phone system (PBX) at voip.n2it.co.za, including its web portal
- the Novamo app for iPhone and Android
- the iPhone registration page used to install test versions of Novamo

Novamo is for staff of businesses that use N2IT’s phone system. Your employer gives you your extension and password. If your employer is our client, they decide how their phone system is used, and we process call information on their behalf.

## 2. Our website

You can browse our website without telling us who you are. We do not use analytics, advertising or tracking cookies, and we do not count or profile visitors.

**Cookies.** Ordinary visitors get no cookies from our pages. WordPress sets login cookies only for N2IT staff who sign in to manage the site. Cloudflare may set a security cookie if it needs to check that a visitor is not a robot.

**Cloudflare.** Our website runs behind Cloudflare, which protects it from attacks and delivers its pages. Cloudflare therefore receives your IP address and the pages you request. It also adds a small script that hides our email addresses from spam robots.

**Contact and support forms.** The contact form asks for your name, company, email, phone number, topic, whether you want a call back, and your message. The support form asks for your name, email, subject and message. We also record your IP address and the page you sent it from. The form is emailed to our team (support@n2it.co.za or helpdesk@n2it.co.za) and a copy is kept in our website system, so we can answer you and follow up. We use your IP address to block spam and limit repeated sends.

**Spam protection.** The forms and our login page use Cloudflare Turnstile, which checks that you are a person. Turnstile receives your IP address and basic browser information.

**Server logs.** Our web server records IP addresses and the pages requested, for security and fault finding.

**Other sites.** Our website links to other sites, such as our client portals and webmail. We are not responsible for the privacy practices of sites we do not run.

## 3. The Novamo app

Novamo lets you make and take calls on your company extension from your phone. It collects only what it needs to do that. It has no adverts, no tracking and no analytics.

| Information | Why we use it | Where it is kept |
| --- | --- | --- |
| Company code, extension number and extension password | To sign you in to your company’s phone system | On your phone (iPhone Keychain or Android secure storage), and on our PBX as part of your extension |
| Push token (a random code Apple gives your iPhone, or Google gives your Android phone) | To wake the app and ring your phone when it is locked | On our PBX, linked to your extension, until you sign out or it stops working |
| Phone numbers and names of callers, and the people you call | To connect calls and show who is calling | Shown on your phone and in the phone’s call list; call records are kept on our PBX |
| The sound of your calls | To carry the call | Sent live over an encrypted connection, not stored, unless your company turned on call recording |
| Your phone’s IP address and app version | To connect calls, stop password guessing and fix faults | In our PBX logs |

Permissions the app asks for:

- **Microphone**: so the other person can hear you during a call. It is used only while a call is in progress.
- **Notifications and calls (iPhone CallKit)**: so incoming calls ring like normal phone calls, also when the phone is locked.
- **Contacts** (if you allow it): so you can call people from your address book and see callers’ names. Your contacts are read on your phone only; we do not upload them or use them for anything else.
- **Phone calls** (Android): so N2IT calls work like normal phone calls on your phone. The app does not read your call history.
- **Camera and location** (iPhone): the calling software we use requires these entries. Novamo has no video calls, never turns on the camera and never reads your location.

The app does not collect your location, photos, browsing or other apps’ data. It does not track you across other companies’ apps or websites.

**Push notifications.** When someone calls your extension and your iPhone is locked, our PBX sends a wake-up message through Apple Push Notification service. The message contains the caller’s name and number and your extension number, so your phone can show who is calling. On Android, our PBX sends a wake-up message through Google Firebase Cloud Messaging. It says only that there is a call, and contains no caller details.

**Connecting calls.** To connect call audio across networks, the app contacts a Google connection server (STUN) during calls. That server sees your phone’s IP address, but not your audio or call details.

**Signing out.** When you sign out, the app deletes your sign-in details from the phone and our PBX deletes its push token. Deleting the app also removes everything it stored on the phone.

## 4. iPhone registration for test versions

Before Novamo is on the App Store, we install test versions on registered iPhones. If you register on voip.n2it.co.za/download, we collect your name, company, extension (optional), your iPhone’s device ID (UDID), model, iOS version and device name, and your IP address. We use these only to add your iPhone to Apple’s list of test devices. The registration profile is not left on your phone.

## 5. Who we share information with

We do not sell personal information or share it for advertising. We share it only:

- with **Apple** (Apple Push Notification service and TestFlight), to ring locked iPhones and to install test versions of the app
- with **Google** (Firebase Cloud Messaging and a STUN connection server), to wake the app on Android phones when a call comes in, and to help connect call audio
- with the **telephone network providers** that carry calls to and from outside numbers, which receive the numbers needed to connect each call
- with **Cloudflare**, which protects and delivers our website and checks that form senders are people
- with **your employer**, if they are our client, who can see call records and voicemail for their own extensions
- when the law requires it

**Outside South Africa.** Apple processes push messages and test-device details in the United States. Google processes Android wake-up messages and call connection requests on its global network, including the United States. Cloudflare, which protects our website, processes visitors’ IP addresses and requests on its global network. Under POPIA section 72, we send this information only to the extent needed for these services. Apple, Google and Cloudflare are bound by their own privacy terms and data protection law.

## 6. How we protect information

Our PBX runs on servers that N2IT manages. Sign-in and push requests use encrypted connections (HTTPS). Signing in to the push service needs the extension password, and repeated wrong passwords are blocked. Push tokens and registration records are kept outside the public web folders and only the service can read them.

## 7. How long we keep it

| Information | Kept for |
| --- | --- |
| Push token | Until you sign out, or Apple or Google reports it is no longer valid |
| iPhone registration (UDID) records | Until the app is on the App Store, or you ask us to remove them |
| Call records, voicemail and any call recordings | As agreed with your employer, and as long as the law requires |
| Server logs | A limited time, for security and fault finding |

## 8. Your rights

Under POPIA you can ask us to:

- tell you what personal information we hold about you, and give you a copy
- correct information that is wrong
- delete information we no longer need
- stop using your information for a purpose you object to

To stop using Novamo, sign out of the app and delete it. To remove your iPhone registration or other details, email us. If your extension belongs to your employer, we may also involve them.

## 9. Contact us and complaints

Information Officer, N2IT Solutions: privacy@n2it.co.za

If you are not happy with how we handled your personal information, you can complain to the Information Regulator (South Africa) at [inforegulator.org.za](https://inforegulator.org.za):

- about how we process your personal information: POPIAComplaints@inforegulator.org.za
- about a request for access to your information: PAIAComplaints@inforegulator.org.za

## 10. Changes to this policy

We will update this page when our services change. The date at the top shows the latest version.
