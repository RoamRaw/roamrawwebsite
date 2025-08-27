# RoamRaw – Minimalist Landing Page UI Structure & Design

## Design System

- **Color Palette**:
  - Primary: #000000 (Black) – actions, headings, logo
  - Accent: #E7B85A (Gold) – buttons, highlights, limited slots, countdown
  - Background: #FFFFFF (White)
  - Text Secondary: #7C7C7C (Mid Gray)
- **Typography**:
  - Family: 'Inter', 'SF Pro', or system-ui, sans-serif
  - Headings: Extra Bold, sizes scale for hierarchy
  - Body: Regular, subtle gray for secondary info
- **Spacing**:
  - Min 32px padding/margin between sections and elements
  - Extra white space for breathability
- **Shapes**:
  - Only simple rectangles, underlines, or circles for buttons/avatars
  - No ornamental graphics; group photos = rectangles with subtle border radius

---

## Home Page Structure

### 1. Header (Sticky, White)
- Logo (left): “RoamRaw” (bold, black)
- Nav (right, spaced): Trips | RoamBoard | About | Contact
- CTA Button: “Join a Trip” (Accent, filled, rounded, 16px padding)

---

### 2. Hero Section

- **Tagline (H1, 56px, bold, black):**
  - No filters. Just footprints.
- **Subheadline (H2, 28px, gray, max width 560px):**
  - Join a tribe of raw explorers for authentic, experience-led group travel.
- **Primary Actions (side by side, gap 24px):**
  - [Explore Trips] (Accent, filled)
  - [Join the RoamBoard] (Outline, accent border, text black)
- **White space:** 64px top/bottom

---

### 3. Why RoamRaw? (About Section)

- **Section Title (H2, 36px):** Why RoamRaw?
- **Founder’s Vision (18px, gray, max width 640px):**
  - RoamRaw was born from a simple belief: travel should feel real—not curated for Instagram.
  - List (checkmarks, accent color):
    - ✔ Real connections
    - ✔ Unforgettable stories
    - ✔ Raw, meaningful adventures
  - Started as a passion, now a movement. Be part of it.

---

### 4. Upcoming RoamRaw Trips (Dynamic Section)

- **Section Title (H2, 36px):** Upcoming RoamRaw Trips
- **Subheadline (20px, gray):** Explore destinations like never before. Limited spots. Unlimited memories.

- **Trip Cards (Grid, 3 per row desktop, 1 per row mobile):**
    - **Trip name** (H3, 24px, black)
    - **Route** (16px, gray)
    - **Duration & Price** (bold, accent): "8 days / 7 nights, INR 70K (Early Bird Offer) + 5% taxes"
    - **Dates** (16px, black)
    - **Highlights** (bullets, gray)
    - **[Reserve Your Spot →]** (Accent, filled, 16px vertical)
    - **FOMO highlights:**
        - Countdown timer: “Next trip starts in 12 days” (accent, small)
        - Spots left: “Only 3 spots left!” (accent, bold)
    - **Social proof:** “Over 500 explorers have joined RoamRaw journeys.” (below grid, gray)

- **Trips List (Example):**
    1. Vietnam – Hanoi, Halong Bay, Phu Quoc  
       8 days/7 nights, INR 70K (Early Bird Offer) + 5% taxes  
       27th September – 4th October  
       Highlights: Food tours, Halong Bay cruise, community mixers
    2. Thailand – Phuket, Phi Phi, Koh Samui  
       8 days/7 nights, INR 70K (Early Bird Offer) + 5% taxes  
       18th October – 24th October  
       Highlights: Island hopping, beach parties, local experiences
    3. Sri Lanka (November) – Details to follow
    4. Bali (December) – Details to follow
    5. Philippines (TBD)
    6. Japan (TBD)

---

### 5. RoamBoard (Community Feature Section)

- **Section Title (H2, 36px):** RoamBoard – Match. Connect. Travel Together.
- **Subheadline:** Find your kind of traveler.
- **Bullets (gray):**
  - Build your RoamBoard profile
  - Match with like-minded explorers
  - Make plans together before you even hit the road
  - Start conversations, plan spontaneous adventures
- **[Create Your Profile →]** (Accent, filled)
- **[See who’s joining upcoming trips]** (Text link, accent underline)

---

### 6. What Makes Us Different

- **Section Title (H2, 36px):** What Makes Us Different
- **Bullets (checkmarks, accent):**
    - Experience > Itinerary – No cookie-cutter trips.
    - Community First – We host people, not just trips.
    - Affordable Adventures – Premium feels, affordable price.

---

### 7. More Than Trips. It’s a Tribe.

- **Section Title (H2, 36px):** More Than Trips. It’s a Tribe.
- **Carousel/Gallery:** Real group photos (rectangular, subtle border radius)
- **Testimonial (italic, gray, centered):**
    - “I came solo, left with 15 new friends and memories for life.” – A RoamRaw Traveler

---

### 8. Final CTA

- **Section Title (H2, 36px):** Ready to Roam Raw?
- **Subheadline:** Join the community that’s redefining travel. No fluff, no filters—just the raw experience.
- **Actions (centered):**
    - [Join a Trip Now →] (Accent, filled)
    - [Create Your RoamBoard Profile →] (Outline)
- **Newsletter Signup:** 
    - [Email field] [Sign Up →] (Accent, filled)
    - Caption: Never miss the next trip. Be the first to know.

---

### 9. Footer

- **Social Links (inline, accent underline):** Instagram | TikTok | YouTube
- **Contact:** hello@roamraw.com
- **Legal:** Privacy Policy | Terms & Conditions

---

## About Us Page

### 1. Header (same as Home)

### 2. Section: Our Vision

- **Title (48px bold):** Our Vision
- **Founder's Vision (Blessen Thomas John):**
    - "RoamRaw was born from a simple yet powerful idea: travel should feel raw, real, and deeply personal.
    - I started this journey as a solo traveler searching for more than just destinations. I wanted stories. Perspectives. A way to escape the routine and experience life through the eyes of strangers who soon felt like family. Along the way, I realized something—it wasn’t just me. There are countless travelers out there craving the same: connection, authenticity, and adventure that goes beyond curated itineraries.
    - RoamRaw is not just a travel company; it’s a movement for experience-led travel. Here, we create spaces where like-minded souls come together to share moments, break barriers, and build memories that feel raw and unforgettable.
    - Because for us, it’s never about hosting trips—it’s about hosting experiences. Where raw stories meet real connections. Welcome to RoamRaw.
- **Founder’s profile:** Name, countries visited (28+), contact (blessen@roamraw.com, phone numbers)

- **[Add co-founder vision here if/when ready]**

---

## RoamBoard Page (Separate Route)

- **Header (same as Home)**
- **Create Your RoamBoard Profile (Form):**
    1. **Name**
    2. **Email**
    3. **Profile Image Upload**
    4. **Countries Visited** (multi-select, chips or list)
    5. **Countries Planning to Visit** (add country, tentative dates)
    6. **Travel Stories** (Text + Image upload)
- **Fellow Traveler Matching:**
    - Matches shown based on similar future travel plans (country/dates overlap)
    - [Start Conversation] button for each match
    - Simple, clean card layout for each fellow traveler
- **See who’s joining upcoming trips**
- **Back to Home** (link)

---

## FOMO & Engagement Features (Throughout Site)

- **Countdown Timer**: Prominent in Trips section (“Next trip starts in 12 days”)
- **Spots Left Indicator**: Each trip card (“Only 3 spots left for Sapa Adventure”)
- **Social Proof**: “Over 500 explorers have joined RoamRaw journeys.” (below Trips grid)
- **Mobile:** All elements stacked, 32px vertical spacing, buttons full-width

---

## Minimalism Enforcement

- Only 2 core colors (black/accent gold), plus white and subtle gray for text
- No drop shadows, gradients, or extraneous graphics
- Large, readable type; clear section breaks via whitespace only
- Buttons: Rectangle with 4px radius, 16px vertical padding, no icons unless necessary
- All images (photos, avatars): Rounded rectangles, no borders

---

# For Designers/Devs

- Use Figma or similar tool; base frame width: 1440px desktop, 375px mobile
- Font sizes: H1 (56px), H2 (36px), H3 (24px), Body (18px), secondary (16px), captions (14px)
- Primary color (#000), Accent (#E7B85A), Gray (#7C7C7C), White (#FFF)
- Minimum 32px padding/margin for every block, 64px between main sections
- Use only geometric shapes (rectangles, lines, circles for avatars)
- Keep all actions accessible (high contrast, clear labels)

---

## Contact Details (for About/Contact sections)

- Founder & CEO: Blessen Thomas John
    - Countries Visited: 28+
    - Email: blessen@roamraw.com
    - Phone: +447880192181 (UK), +919526270697 (IN)
- General Contact: hello@roamraw.com

---

**Hand this structure to your designer or dev—it's ready to go!**