<style>
.phones { display: flex; flex-wrap: wrap; justify-content: space-between; margin-bottom: 20px; }
.phones figure { width: 47%; margin: 0 0 24px; }
.phones img { display: block; width: 100%; border: 1px solid #d5dcdf; border-radius: 18px; box-sizing: border-box; }
.phones figcaption { margin-top: 10px; text-align: center; }
</style>

<a href="https://walgreensbot.s3.amazonaws.com/Recbot/Recbot-Setup.exe"><img src="images/bezlio-app-badges-windows-version.png" width="150" alt="Download Recbot for Windows"></a>
<a href="https://walgreensbot.s3.amazonaws.com/Recbot/Recbot.dmg"><img src="images/bezlio-app-badges-macOS-version.png" width="150" alt="Download Recbot for Mac"></a>
<a href="https://testflight.apple.com/join/wn7n0duc"><img src="images/app-badge-iphone.png" width="150" alt="Join the iPhone beta on TestFlight"></a>
<a href="https://walgreensbot.s3.amazonaws.com/Recbot/Recbot.apk"><img src="images/app-badge-android.png" width="150" alt="Download Recbot for Android"></a>

The campground you want is booked solid, but people cancel. Tell Recbot where and when you want to camp, and it keeps checking recreation.gov for you. When a site opens, you get a notification and a quick way to book it.

We made it to level the playing field against paid robot booking services, for campsites that often get booked within seconds.

[On your phone](#on-your-phone) · [On your computer](#on-your-computer) · [Installing](#installing)

## On your phone

<div class="phones">
<figure><a href="/images/phone-home.png"><img src="/images/phone-home.png" alt="Recbot home screen on a phone, with a search box and popular parks"></a><figcaption>Search for a park or campground</figcaption></figure>
<figure><a href="/images/phone-search.png"><img src="/images/phone-search.png" alt="Search results for Yosemite National Park with two campgrounds selected"></a><figcaption>Pick one or several campgrounds</figcaption></figure>
<figure><a href="/images/phone-trips.png"><img src="/images/phone-trips.png" alt="A trip showing that North Fruita Desert Campground has open sites"></a><figcaption>See when a site opens</figcaption></figure>
<figure><a href="/images/phone-hold-a-site.png"><img src="/images/phone-hold-a-site.png" alt="The Hold a site list, with an Add to Cart button for each open site"></a><figcaption>Go straight to that site</figcaption></figure>
</div>

Recbot checks every minute while it's open on your screen. When it's closed, your phone decides how often it can check:

- **Android:** about every 15 minutes, or less often to save battery.
- **iPhone:** every few hours.

At popular campgrounds it can take days for a site to open, and it can be gone again in minutes. If you have a spare phone, plug it in and leave Recbot open on it.

The iPhone and Android apps look the same. These pictures are from Android.

## On your computer

### 1. Search for campgrounds

<a href="/images/find-campgrounds.png"><img style="filter: drop-shadow(0 0.2rem 0.25rem rgba(0, 0, 0, 0.2));" src="/images/find-campgrounds.png" alt="Searching for Yosemite National Park in Recbot on a computer"></a>

Search for a park or campground and pick as many as you like. You can narrow the list to places that take RVs.

### 2. Choose your dates

<a href="/images/choose-dates.png"><img style="filter: drop-shadow(0 0.2rem 0.25rem rgba(0, 0, 0, 0.2));" src="/images/choose-dates.png" alt="Choosing dates for a new trip"></a>

### 3. Say what you're camping in

<a href="/images/camping-type.png"><img style="filter: drop-shadow(0 0.2rem 0.25rem rgba(0, 0, 0, 0.2));" src="/images/camping-type.png" alt="Choosing a tent, RV or other camping type"></a>

Tent, RV, trailer, camper van and more. Recbot only tells you about sites that fit.

### 4. Leave it running

<a href="/images/my-trips.png"><img style="filter: drop-shadow(0 0.2rem 0.25rem rgba(0, 0, 0, 0.2));" src="/images/my-trips.png" alt="My trips, with a countdown to the next check"></a>

Recbot checks your campgrounds every 60 seconds for as long as it's open.

### 5. Get notified

![A Recbot notification](/images/024301.png)

You get a notification on your Windows PC or Mac. You can also have Recbot post to your own Discord channel through a webhook, so you hear about it when you're away from your desk.

## Hold a site the moment it opens

<a href="/images/add-to-cart.png"><img style="filter: drop-shadow(0 0.2rem 0.25rem rgba(0, 0, 0, 0.2));" src="/images/add-to-cart.png" alt="Hold a site, with an Add to Cart button for each open site"></a>

Press **Hold a site**, then **Add to Cart** next to the site you want. It opens on recreation.gov with your dates already chosen, so you can add it to your cart there. recreation.gov then holds it for 15 minutes while you pay.

On Windows, you can also sign in to your recreation.gov account in Recbot. Add to Cart then puts the site straight into your cart. Your password stays on your PC (saved encrypted, and only if you tick Remember) and is only ever sent to recreation.gov.

## Installing

**Windows:** run the downloaded file. Recbot keeps itself up to date.

**Mac:** needs macOS 12 or later. Open the downloaded file and drag Recbot to Applications. macOS blocks it the first time you open it. To allow it, go to System Settings, Privacy & Security, scroll down and click Open Anyway.

**iPhone:** this is a beta, and installs through Apple's free TestFlight app.

**Android:** needs Android 7 or later. It isn't in the Play Store: open the downloaded file, and allow your browser to install apps if Android asks. To update, download it here again and install it over the old one. If you have version 1.0.0, please update: on Android 14 and later it doesn't check while it's closed.

## Questions or bugs?

[Find us on Discord](https://discord.gg/upt6dW4RNM).

Data comes from the [Recreation Information Database (RIDB)](https://ridb.recreation.gov/landing) and [recreation.gov](https://recreation.gov). Recbot is not run by recreation.gov. It is built with [Flutter](https://flutter.dev/).

<!-- Global site tag (gtag.js) - Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-EBB344BF18"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-EBB344BF18');
</script>
