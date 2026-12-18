---
title: Let Freedom Reign Foundation
layout: default
---
<!-- TOP -->
<div id="top"></div>

<div class="hero-container">
  <img id="hero-banner" src="/assets/graphics/hero-banner/lfrf-hero-banner-key.png" alt="Let Freedom Reign Foundation Banner" class="hero-banner" />
</div>

<div class="sub-banner-container">
  <img src="/assets/graphics/sub-banner/lfrf-sub-banner.png" alt="Providing Funds to Those Unable to Afford Mental Health Services" class="sub-banner" />
</div>

<style>
.donation-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: stretch;
  gap: 3rem;
  margin-top: 2rem;
}
.donation-tile {
  flex: 0 1 280px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}
.donation-tile > img,
.donation-tile > div:first-child {
  flex-shrink: 0;
}
.donation-note {
  max-width: 300px;
  margin: 0 auto;
  font-size: 0.9rem;
}
.donation-tile > p:last-child {
  margin-top: auto;
}
@media (max-width: 640px) {
  .donation-grid { gap: 2rem; }
  .donation-tile { flex: 1 1 100%; }
}
</style>

---

# ***According to [Mental Health America](https://mhanational.org/resources/quick-facts-and-statistics-about-mental-health/)***
 
 ***19.87%*** of the population of the United States have a diagnosable mental illness. Approximately ***68 MILLION PEOPLE***.

***66%*** of these individuals Cannot afford to pay for Mental Health Service.

## **In Oklahoma**
that means approximately ***500,000*** individuals cannot afford Mental Health Services.

## **In Lawton / Fort Sill**
there are approximately ***13,000*** individuals or families that cannot afford the Mental Health Services they seek.

---
<!-- About Section -->
<div id="about"></div>
# **HOW WE HELP**

- We provide funds to those unable to afford mental health services.
- We partner with Accredited clinics that adhere to strict ethical standards .
- We advocate for underinsured and uninsured individuals.  

> *"FREEDOM IS THE ABILITY TO ASK FOR HELP - AND BE HEARD."*

## *MENTAL HEALTH IMPACT* - **A SURVIVORS STORY**
> **October 20, 2013 my world changed forever due to a very traumatic event in my life.** *I woke up that morning to a gun pointed my direction.* My husband shot me 6 times in my torso area and then committed suicide. I immediately went into fight or flight mode and drove over a mile to seek help. Was med flighted to a trauma hospital and spent 7 days in a medical induced coma and went through three surgeries, then was moved to a regular room and on to a skilled therapy center for two weeks. <a href="/impact-story">Read Their Full Story</a>


---
<!-- Donate Section -->
<a id="donate"></a>
<h1 style="text-align: center;">OUR MISSION</h1>

<p style="text-align: center; max-width: 600px; margin: 0 auto;">
  Your donation helps us provide mental health services to those who otherwise couldn’t afford them. Every dollar contributes to healing in your community.
</p>

<div class="donation-grid">

<!-- CASH APP Block -->
<div class="qr-block donation-tile">
  <div style="width: 150px; height: 150px; margin: 0 auto; display: flex; align-items: center; justify-content: center; border-radius: 12px; background: #00d54b; font-size: 3rem; font-weight: 700; color: #ffffff;">$</div>
  <p><a href="https://cash.app/$LETFREEDOMREIGN2023" target="_blank" rel="noopener">Donate via Cash App</a></p>
  <p class="donation-note">
      <em>Send to our cashtag:</em><br>
      <strong id="cashtag-value" style="letter-spacing: 0.03em;">$LETFREEDOMREIGN2023</strong><br>
      <small>Every dollar makes a difference towards someone's mental health.</small>
  </p>
  <p>
      <button type="button" id="cashtag-copy" style="padding: 0.4em 0.9em; background: #222; color: #fff; border: none; border-radius: 4px; font-size: 0.85rem; cursor: pointer;">Copy tag</button>
  </p>
</div>

<!-- PayPal Block -->
<div class="qr-block donation-tile">
  <img src="/assets/graphics/qr/paypal-qr.png" alt="Donate via PayPal QR" width="150" />
  <p><a href="https://www.paypal.com/donate/?hosted_button_id=2W28XMRRM5CDW&source=qr" target="_blank" rel="noopener">Donate via PayPal</a></p>
  <p class="donation-note">
      <em>Support long-term healing with a one-time or recurring donation.</em><br>
      <small>Every dollar makes a difference.</small>
  </p>
</div>

<!-- PHYSICAL DONATION Block -->
<div class="qr-block donation-tile">
  <img src="/assets/graphics/other/donation-photo.jpg" alt="Donate via Mail" width="150" />
  <p><a>Visit locations we contract with and donate in person:</a></p>
  <p class="donation-note">
      <a href="https://www.openarmsbehavioralhealth.com/" target="_blank" rel="noopener">Open Arms Behavioral Health</a><br>
      <small>Every dollar makes a difference towards someone's mental health.</small>
  </p>
</div>

</div>

<script>
  document.addEventListener("DOMContentLoaded", function () {
    const btn = document.getElementById("cashtag-copy");
    if (!btn) return;
    const tag = document.getElementById("cashtag-value").textContent.trim();

    btn.addEventListener("click", async function () {
      try {
        await navigator.clipboard.writeText(tag);
      } catch (e) {
        // Fallback for older browsers or non-secure contexts
        const ta = document.createElement("textarea");
        ta.value = tag;
        document.body.appendChild(ta);
        ta.select();
        document.execCommand("copy");
        ta.remove();
      }
      btn.textContent = "Copied";
      setTimeout(function () { btn.textContent = "Copy tag"; }, 1800);
    });
  });
</script>

<!-- LFRF Donation Tracker Block -->
<h2 style="text-align: center;">MISSION PROGRESS</h2>
<!-- PROGRESS BAR CONTAINER -->
<div id="service-progress" style="max-width: 400px; margin: 2rem auto; background: #e0e0e0; border-radius: 10px; height: 20px;">
  <div id="progress-bar" style="width: 0%; background: #5c6bc0; height: 100%; border-radius: 10px; transition: width 1s ease-in-out;"></div>
</div>

<!-- TEXT DISPLAYING PROGRESS COUNT -->
<p style="text-align: center; font-size: 0.9rem;" id="service-count">
  19 of 100 services funded
</p>

<!-- FUTURE AUTOMATION READY SCRIPT -->
<script>
  document.addEventListener("DOMContentLoaded", function () {
    const servicesFunded = 19; // <-- UPDATE this value
    const goal = 100;          // <-- UPDATE this if needed

    const percentage = (servicesFunded / goal) * 100;
    document.getElementById("progress-bar").style.width = percentage + "%";
    document.getElementById("service-count").innerText = `${servicesFunded} of ${goal} services funded`;
  });
</script>

<!-- INSTRUCTIONS FOR MAINTAINERS -->
<!-- FUTURE AUTOMATION:
- This block is structured to be easily adapted for automation.
- You can replace the "servicesFunded" and "goal" variables with values pulled from:
  - A CMS field
  - A remote JSON file (via fetch)
  - A connected Google Sheet with a public API
  - A server-side variable if integrated into a dynamic site
-->
---
---
<!-- Contact Section -->
<a id="contact"></a>
# CONTACT INFORMATION

> **8021 SW DEYO MISSION ROAD**

> **LAWTON, OKLAHOMA 73505**

> **580-351-9998**

<h2 style="text-align: center;">EMAIL US</h2>

<form action="https://formspree.io/f/mvgazyzg" method="POST" style="max-width: 600px; margin: 0 auto;">
  <label for="name">Name</label><br/>
  <input type="text" id="name" name="name" required style="width: 100%; padding: 0.5em; margin-bottom: 1em;" />

  <label for="email">Email</label><br/>
  <input type="email" id="email" name="_replyto" required style="width: 100%; padding: 0.5em; margin-bottom: 1em;" />

  <label for="message">Message</label><br/>
  <textarea id="message" name="message" rows="5" required style="width: 100%; padding: 0.5em;"></textarea>

  <br/><br/>
  <button type="submit" style="padding: 0.75em 1.5em; background-color: #222; color: #fff; border: none; border-radius: 4px; font-weight: bold;">
    Send Message
  </button>
</form>
